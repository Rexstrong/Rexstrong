import tkinter as tk

def show_message(event):
    x = event.x_root
    y = event.y_root
    popup = tk.Toplevel()
    popup.overrideredirect(True)
    label = tk.Label(popup, text="Кнопка снова готова к нажатию!")
    label.pack(padx=10, pady=5)
    popup.geometry(f"+{x+10}+{y+10}")
    root.after(1000, lambda: popup.destroy())
root = tk.Tk()
root.title("Пример GUI")
button = tk.Button(root, text="Нажмите меня", command=lambda: button.event_generate('<Button-1>', x=root.winfo_pointerx(), y=root.winfo_pointery()))
button.pack(pady=20)
button.bind("<Button-1>", show_message)
root.mainloop()
