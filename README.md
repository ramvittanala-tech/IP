import tkinter as tk
from tkinter import filedialog, messagebox
import re

def search_ips():
    # Open a file dialog to select a .txt file
    file_path = filedialog.askopenfilename(filetypes=[("Text files", "*.txt"), ("All files", "*.*")])
    if not file_path:
        return
    
    try:
        with open(file_path, 'r') as file:
            content = file.read()
            # Regular expression pattern to find IPv4 addresses
            ip_pattern = r'\b(?:\d{1,3}\.){3}\d{1,3}\b'
            found_ips = re.findall(ip_pattern, content)
            
            # Validate that each segment is between 0 and 255
            valid_ips = [ip for ip in found_ips if all(0 <= int(part) <= 255 for part in ip.split('.'))]
            
            # Clear previous results and display new ones
            result_display.delete('1.0', tk.END)
            if valid_ips:
                # Use set() to remove duplicates
                unique_ips = sorted(list(set(valid_ips)))
                result_display.insert(tk.END, "\n".join(unique_ips))
            else:
                result_display.insert(tk.END, "No valid IP addresses found.")
                
    except Exception as e:
        messagebox.showerror("Error", f"Could not read file: {e}")

# Set up the main application window
app = tk.Tk()
app.title("IP Address Finder")
app.geometry("450x500")

# UI Elements
instructions = tk.Label(app, text="Select a Notepad file to extract IP addresses", pady=10)
instructions.pack()

open_btn = tk.Button(app, text="Open Notepad File", command=search_ips, bg="#4CAF50", fg="white", padx=10)
open_btn.pack(pady=10)

result_label = tk.Label(app, text="Extracted IPs:", font=("Arial", 10, "bold"))
result_label.pack(anchor="w", padx=20)

result_display = tk.Text(app, height=18, width=50)
result_display.pack(pady=10, padx=20)

app.mainloop()
