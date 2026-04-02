import tkinter as tk
from tkinter import messagebox
import random

def show_prank():
    # List of funny "scary" messages
    messages = [
        "Virus.exe has found your snack stash.",
        "Downloading more RAM... 1% complete...",
        "Your computer is now owned by a cat.",
        "Error: User is too cool for this PC.",
        "Initiating self-destruct in 9999 days."
    ]
    
    while True:
        # Create a hidden root window
        root = tk.Tk()
        root.withdraw() 
        
        # Pick a random message
        msg = random.choice(messages)
        
        # Show the message box
        messagebox.showwarning("System Alert", msg)
        
        # Destroy the root to reset for the next loop
        root.destroy()

if __name__ == "__main__":
    show_prank()
