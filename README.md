pip install watchdog azure-storage-blob tkinter
import os
import time
import json
import logging
import tkinter as tk
from tkinter import ttk, scrolledtext, messagebox, filedialog
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler
from azure.storage.blob import BlobServiceClient
from datetime import datetime
import threading
import hashlib

class BackupEventHandler(FileSystemEventHandler):
    def __init__(self, backup_manager, restore_manager):
        self.backup_manager = backup_manager
        self.restore_manager = restore_manager

    def on_created(self, event):
        if not event.is_directory:
            self.backup_manager.backup_file(event.src_path)
            logging.info(f"File created and backed up: {event.src_path}")

    def on_modified(self, event):
        if not event.is_directory:
            self.backup_manager.backup_file(event.src_path)
            logging.info(f"File modified and backed up: {event.src_path}")

    def on_deleted(self, event):
        if not event.is_directory:
            self.restore_manager.restore_file(event.src_path)
            logging.info(f"File deleted and restored: {event.src_path}")

class BackupManager:
    def __init__(self, blob_service_client, container_name, watch_folder):
        self.blob_service_client = blob_service_client
        self.container_name = container_name
        self.watch_folder = watch_folder
        self.container_client = self.blob_service_client.get_container_client(container_name)
        
    def get_file_hash(self, file_path):
        """Calculate MD5 hash of file for integrity check"""
        hash_md5 = hashlib.md5()
        with open(file_path, "rb") as f:
            for chunk in iter(lambda: f.read(4096), b""):
                hash_md5.update(chunk)
        return hash_md5.hexdigest()

    def backup_file(self, file_path):
        try:
            if not os.path.exists(file_path):
                return
                
            relative_path = os.path.relpath(file_path, self.watch_folder)
            blob_name = f"{relative_path.replace(os.sep, '/')}"
            
            # Get file hash for versioning
            file_hash = self.get_file_hash(file_path)
            timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
            versioned_blob_name = f"{blob_name}_{timestamp}_{file_hash}"
            
            with open(file_path, "rb") as data:
                self.container_client.upload_blob(
                    name=versioned_blob_name, 
                    data=data, 
                    overwrite=True
                )
            
            # Log backup
            log_entry = {
                "timestamp": timestamp,
                "action": "backup",
                "file": relative_path,
                "hash": file_hash
            }
            self.log_action(log_entry)
            
        except Exception as e:
            logging.error(f"Backup failed for {file_path}: {str(e)}")

    def log_action(self, log_entry):
        """Log actions to file"""
        log_file = "backup_logs.json"
        logs = []
        if os.path.exists(log_file):
            with open(log_file, 'r') as f:
                logs = json.load(f)
        logs.append(log_entry)
        with open(log_file, 'w') as f:
            json.dump(logs, f, indent=2)

class RestoreManager:
    def __init__(self, backup_manager, watch_folder):
        self.backup_manager = backup_manager
        self.watch_folder = watch_folder

    def restore_file(self, deleted_file_path):
        try:
            relative_path = os.path.relpath(deleted_file_path, self.watch_folder)
            
            # Find the latest backup
            latest_blob = self.find_latest_backup(relative_path)
            if latest_blob:
                self.download_blob(latest_blob, deleted_file_path)
                log_entry = {
                    "timestamp": datetime.now().strftime("%Y%m%d_%H%M%S"),
                    "action": "restore",
                    "file": relative_path,
                    "blob_name": latest_blob.name
                }
                self.backup_manager.log_action(log_entry)
                return True
        except Exception as e:
            logging.error(f"Restore failed for {deleted_file_path}: {str(e)}")
        return False

    def find_latest_backup(self, relative_path):
        """Find the most recent backup for a file"""
        blobs = list(self.backup_manager.container_client.list_blobs(name_starts_with=relative_path))
        if blobs:
            # Sort by name (latest timestamp first)
            latest_blob = max(blobs, key=lambda x: x.name)
            return latest_blob
        return None

    def download_blob(self, blob, local_path):
        """Download blob and create necessary directories"""
        local_dir = os.path.dirname(local_path)
        os.makedirs(local_dir, exist_ok=True)
        with open(local_path, "wb") as download_file:
            download_stream = self.backup_manager.container_client.download_blob(blob)
            download_file.write(download_stream.readall())

class BackupSystemGUI:
    def __init__(self, root):
        self.root = root
        self.root.title("Cloud Backup & Restore System")
        self.root.geometry("800x600")
        
        self.watch_folder = tk.StringVar()
        self.is_monitoring = False
        self.observer = None
        self.blob_service_client = None
        
        self.setup_logging()
        self.create_widgets()
        
    def setup_logging(self):
        logging.basicConfig(
            level=logging.INFO,
            format='%(asctime)s - %(levelname)s - %(message)s',
            handlers=[
                logging.FileHandler('system.log'),
                logging.StreamHandler()
            ]
        )

    def create_widgets(self):
        # Folder selection frame
        folder_frame = ttk.Frame(self.root, padding="10")
        folder_frame.grid(row=0, column=0, sticky=(tk.W, tk.E), padx=10, pady=5)
        
        ttk.Label(folder_frame, text="Watch Folder:").grid(row=0, column=0, sticky=tk.W)
        ttk.Entry(folder_frame, textvariable=self.watch_folder, width=50).grid(row=0, column=1, padx=5)
        ttk.Button(folder_frame, text="Browse", command=self.browse_folder).grid(row=0, column=2)
        
        # Azure config frame
        azure_frame = ttk.LabelFrame(self.root, text="Azure Blob Storage", padding="10")
        azure_frame.grid(row=1, column=0, sticky=(tk.W, tk.E), padx=10, pady=5)
        
        ttk.Label(azure_frame, text="Connection String:").grid(row=0, column=0, sticky=tk.W)
        self.connection_string = tk.StringVar()
        ttk.Entry(azure_frame, textvariable=self.connection_string, width=70, show="*").grid(row=0, column=1, padx=5)
        ttk.Label(azure_frame, text="Container Name:").grid(row=1, column=0, sticky=tk.W)
        self.container_name = tk.StringVar(value="backup-container")
        ttk.Entry(azure_frame, textvariable=self.container_name, width=30).grid(row=1, column=1, sticky=tk.W, padx=5)
        
        # Control buttons
        button_frame = ttk.Frame(self.root)
        button_frame.grid(row=2, column=0, pady=10)
        
        self.start_btn = ttk.Button(button_frame, text="Start Monitoring", command=self.start_monitoring)
        self.start_btn.pack(side=tk.LEFT, padx=5)
        
        self.stop_btn = ttk.Button(button_frame, text="Stop Monitoring", command=self.stop_monitoring, state="disabled")
        self.stop_btn.pack(side=tk.LEFT, padx=5)
        
        ttk.Button(button_frame, text="View Logs", command=self.view_logs).pack(side=tk.LEFT, padx=5)
        ttk.Button(button_frame, text="Manual Restore", command=self.manual_restore).pack(side=tk.LEFT, padx=5)
        
        # Status frame
        self.status_var = tk.StringVar(value="Ready")
        status_frame = ttk.Frame(self.root)
        status_frame.grid(row=3, column=0, sticky=(tk.W, tk.E), padx=10, pady=5)
        ttk.Label(status_frame, textvariable=self.status_var, foreground="green").pack()
        
        # Log display
        log_frame = ttk.LabelFrame(self.root, text="Activity Log", padding="10")
        log_frame.grid(row=4, column=0, sticky=(tk.W, tk.E, tk.N, tk.S), padx=10, pady=5, fill=tk.BOTH, expand=True)
        
        self.log_text = scrolledtext.ScrolledText(log_frame, height=20, width=80)
        self.log_text.pack(fill=tk.BOTH, expand=True)
        
        # Configure grid weights
        self.root.columnconfigure(0, weight=1)
        self.root.rowconfigure(4, weight=1)

    def browse_folder(self):
        folder = filedialog.askdirectory()
        if folder:
            self.watch_folder.set(folder)

    def connect_azure(self):
        try:
            self.blob_service_client = BlobServiceClient.from_connection_string(self.connection_string.get())
            self.blob_service_client.get_container_client(self.container_name.get()).get_container_properties()
            return True
        except Exception as e:
            messagebox.showerror("Azure Error", f"Failed to connect to Azure:\n{str(e)}")
            return False

    def start_monitoring(self):
        if not self.watch_folder.get():
            messagebox.showwarning("Warning", "Please select a folder to monitor")
            return
            
        if not self.connect_azure():
            return
            
        try:
            # Create container if it doesn't exist
            container_client = self.blob_service_client.get_container_client(self.container_name.get())
            container_client.create_container()
            
            # Initialize managers
            self.backup_manager = BackupManager(
                self.blob_service_client, 
                self.container_name.get(), 
                self.watch_folder.get()
            )
            self.restore_manager = RestoreManager(self.backup_manager, self.watch_folder.get())
            
            # Start watchdog
            event_handler = BackupEventHandler(self.backup_manager, self.restore_manager)
            self.observer = Observer()
            self.observer.schedule(event_handler, self.watch_folder.get(), recursive=True)
            self.observer.start()
            
            self.is_monitoring = True
            self.start_btn.config(state="disabled")
            self.stop_btn.config(state="normal")
            self.status_var.set(f"Monitoring: {self.watch_folder.get()}")
            
            self.log_message("System started. Monitoring active.")
            
            # Initial backup of all files
            threading.Thread(target=self.initial_backup, daemon=True).start()
            
        except Exception as e:
            messagebox.showerror("Error", f"Failed to start monitoring:\n{str(e)}")

    def stop_monitoring(self):
        if self.observer:
            self.observer.stop()
            self.observer.join()
        
        self.is_monitoring = False
        self.start_btn.config(state="normal")
        self.stop_btn.config(state="disabled")
        self.status_var.set("Stopped")
        self.log_message("Monitoring stopped.")

    def initial_backup(self):
        """Backup all existing files on startup"""
        try:
            for root, dirs, files in os.walk(self.watch_folder.get()):
                for file in files:
                    file_path = os.path.join(root, file)
                    self.backup_manager.backup_file(file_path)
            self.log_message("Initial backup completed.")
        except Exception as e:
            self.log_message(f"Initial backup failed: {str(e)}")

    def log_message(self, message):
        timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        log_entry = f"[{timestamp}] {message}\n"
        self.log_text.insert(tk.END, log_entry)
        self.log_text.see(tk.END)
        self.root.update_idletasks()

    def view_logs(self):
        """Open logs in separate window"""
        log_window = tk.Toplevel(self.root)
        log_window.title("Backup Logs")
        log_window.geometry("600x400")
        
        text_widget = scrolledtext.ScrolledText(log_window, wrap=tk.WORD)
        text_widget.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)
        
        try:
            with open("backup_logs.json", 'r') as f:
                logs = json.load(f)
                for log in reversed(logs[-100:]):  # Last 100 entries
                    text_widget.insert(tk.END, f"{log}\n")
        except:
            text_widget.insert(tk.END, "No logs found.")

    def manual_restore(self):
        """Manual restore dialog"""
        file_path = filedialog.askopenfilename(initialdir=self.watch_folder.get())
        if file_path and self.restore_manager:
            if self.restore_manager.restore_file(file_path):
                self.log_message(f"Manual restore successful: {file_path}")
                messagebox.showinfo("Success", "File restored successfully!")
            else:
                messagebox.showerror("Error", "Failed to restore file.")

def main():
    root = tk.Tk()
    app = BackupSystemGUI(root)
    root.mainloop()

if __name__ == "__main__":
    main()

3. Azure Setup Instructions
  Create Azure Storage Account:
# Go to Azure Portal → Storage Accounts → Create
# Choose Standard performance, Locally-redundant storage (LRS)
Get Connection String:
Azure Portal → Your Storage Account → Access Keys → Connection String
Create Container:
Storage Account → Containers → Create container named backup-container
4. Configuration File (config.json)
{
    "connection_string": "your_azure_connection_string_here",
    "container_name": "backup-container",
    "watch_folders": ["C:/Users/YourName/Documents"]
}

