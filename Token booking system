import ttkbootstrap as tb
from tkinter import messagebox
import sqlite3
from datetime import datetime

# Database setup
conn = sqlite3.connect("token_booking.db")
cursor = conn.cursor()
cursor.execute('''
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password TEXT NOT NULL
)
''')
cursor.execute('''
CREATE TABLE IF NOT EXISTS bookings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    service TEXT NOT NULL,
    datetime TEXT NOT NULL
)
''')
conn.commit()

class CenteredFrame(tb.Frame):
    def __init__(self, master, **kwargs):
        super().__init__(master, **kwargs)
        self.place(relx=0.5, rely=0.5, anchor="center")

class LoginApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Login")
        self.root.geometry("450x250")
        self.root.configure(bg="#00CED1")

        self.username_var = tb.StringVar()
        self.password_var = tb.StringVar()

        self.setup_ui()

    def setup_ui(self):
        frm = CenteredFrame(self.root, padding=20, bootstyle="info", style="info.TFrame")

        # Username icon + label + entry
        tb.Label(frm, text="👤", font=("Segoe UI Emoji", 14), background="#00CED1", foreground="white").grid(row=0, column=0, pady=8, sticky="e")
        tb.Label(frm, text="Username:", font=("Segoe UI", 12, "bold"), background="#00CED1", foreground="white").grid(row=0, column=1, pady=8, sticky="w")
        tb.Entry(frm, textvariable=self.username_var, width=25).grid(row=0, column=2, pady=8, padx=(5,0))

        # Password icon + label + entry
        tb.Label(frm, text="🔒", font=("Segoe UI Emoji", 14), background="#00CED1", foreground="white").grid(row=1, column=0, pady=8, sticky="e")
        tb.Label(frm, text="Password:", font=("Segoe UI", 12, "bold"), background="#00CED1", foreground="white").grid(row=1, column=1, pady=8, sticky="w")
        tb.Entry(frm, textvariable=self.password_var, width=25, show="*").grid(row=1, column=2, pady=8, padx=(5,0))

        # Buttons
        btn_login = tb.Button(frm, text="Login", bootstyle="light", command=self.login, width=15)
        btn_login.grid(row=2, column=1, pady=15, sticky="e")

        btn_signin = tb.Button(frm, text="Sign In", bootstyle="light", command=self.open_signin, width=15)
        btn_signin.grid(row=2, column=2, pady=15, sticky="w")

    def login(self):
        username = self.username_var.get()
        password = self.password_var.get()
        if not username or not password:
            messagebox.showwarning("Input Error", "Please enter username and password")
            return
        cursor.execute("SELECT * FROM users WHERE username=? AND password=?", (username, password))
        user = cursor.fetchone()
        if user:
            self.open_booking()
        else:
            messagebox.showerror("Login Failed", "Invalid username or password")

    def open_signin(self):
        self.root.destroy()
        root2 = tb.Window(themename="flatly")
        SignInApp(root2)
        root2.mainloop()

    def open_booking(self):
        self.root.destroy()
        root3 = tb.Window(themename="flatly")
        TokenBookingApp(root3)
        root3.mainloop()

class SignInApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Sign In")
        self.root.geometry("450x250")
        self.root.configure(bg="#00CED1")

        self.username_var = tb.StringVar()
        self.password_var = tb.StringVar()
        self.confirm_password_var = tb.StringVar()

        self.setup_ui()

    def setup_ui(self):
        frm = CenteredFrame(self.root, padding=20, bootstyle="info")

        tb.Label(frm, text="Username:", font=("Segoe UI", 12, "bold"), background="#00CED1", foreground="white").grid(row=0, column=0, pady=8, sticky="e")
        tb.Entry(frm, textvariable=self.username_var, width=30).grid(row=0, column=1, pady=8, padx=5)

        tb.Label(frm, text="Password:", font=("Segoe UI", 12, "bold"), background="#00CED1", foreground="white").grid(row=1, column=0, pady=8, sticky="e")
        tb.Entry(frm, textvariable=self.password_var, show="*", width=30).grid(row=1, column=1, pady=8, padx=5)

        tb.Label(frm, text="Confirm Password:", font=("Segoe UI", 12, "bold"), background="#00CED1", foreground="white").grid(row=2, column=0, pady=8, sticky="e")
        tb.Entry(frm, textvariable=self.confirm_password_var, show="*", width=30).grid(row=2, column=1, pady=8, padx=5)

        btn_register = tb.Button(frm, text="Register", bootstyle="light", command=self.register, width=20)
        btn_register.grid(row=3, column=0, columnspan=2, pady=15)

        btn_back = tb.Button(frm, text="Back to Login", bootstyle="light", command=self.back_to_login, width=20)
        btn_back.grid(row=4, column=0, columnspan=2)

    def register(self):
        username = self.username_var.get()
        password = self.password_var.get()
        confirm_password = self.confirm_password_var.get()
        if not username or not password or not confirm_password:
            messagebox.showwarning("Input Error", "All fields are required")
            return
        if password != confirm_password:
            messagebox.showerror("Error", "Passwords do not match")
            return
        try:
            cursor.execute("INSERT INTO users (username, password) VALUES (?, ?)", (username, password))
            conn.commit()
            messagebox.showinfo("Success", "Registration successful! You can now login.")
            self.back_to_login()
        except sqlite3.IntegrityError:
            messagebox.showerror("Error", "Username already exists")

    def back_to_login(self):
        self.root.destroy()
        root1 = tb.Window(themename="flatly")
        LoginApp(root1)
        root1.mainloop()

class TokenBookingApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Token Booking System")
        self.root.geometry("600x400")
        self.root.configure(bg="#00CED1")

        # Variables
        self.name_var = tb.StringVar()
        self.service_var = tb.StringVar()
        self.datetime_var = tb.StringVar()

        # UI Components
        self.setup_ui()
        self.view_bookings()

    def setup_ui(self):
        frm = CenteredFrame(self.root, padding=15)

        # Labels and Entries
        tb.Label(frm, text="Name:", font=("Segoe UI", 12, "bold"), background="#00CED1", foreground="white").grid(row=0, column=0, pady=5, sticky="e")
        tb.Entry(frm, textvariable=self.name_var, width=30).grid(row=0, column=1, pady=5, padx=5)

        tb.Label(frm, text="Service:", font=("Segoe UI", 12, "bold"), background="#00CED1", foreground="white").grid(row=1, column=0, pady=5, sticky="e")
        tb.Entry(frm, textvariable=self.service_var, width=30).grid(row=1, column=1, pady=5, padx=5)

        tb.Label(frm, text="Date/Time (YYYY-MM-DD HH:MM):", font=("Segoe UI", 12, "bold"), background="#00CED1", foreground="white").grid(row=2, column=0, pady=5, sticky="e")
        tb.Entry(frm, textvariable=self.datetime_var, width=30).grid(row=2, column=1, pady=5, padx=5)

        # Buttons
        tb.Button(frm, text="Add Booking", bootstyle="light", command=self.add_booking, width=15).grid(row=3, column=0, pady=15)
        tb.Button(frm, text="Update Selected", bootstyle="light", command=self.update_booking, width=15).grid(row=3, column=1, pady=15)
        tb.Button(frm, text="Delete Selected", bootstyle="light", command=self.delete_booking, width=15).grid(row=3, column=2, pady=15)

        # Booking list
        columns = ("ID", "Name", "Service", "DateTime")
        self.tree = tb.Treeview(frm, columns=columns, show="headings", bootstyle="info")
        for col in columns:
            self.tree.heading(col, text=col)
            self.tree.column(col, width=130, anchor="center")
        self.tree.grid(row=4, column=0, columnspan=3, pady=10)
        self.tree.bind("<ButtonRelease-1>", self.select_row)

    def add_booking(self):
        name = self.name_var.get().strip()
        service = self.service_var.get().strip()
        datetime_str = self.datetime_var.get().strip()
        if not name or not service or not datetime_str:
            messagebox.showwarning("Input Error", "Please fill all fields")
            return
        try:
            datetime.strptime(datetime_str, "%Y-%m-%d %H:%M")
        except ValueError:
            messagebox.showerror("Error", "Invalid date/time format! Use YYYY-MM-DD HH:MM")
            return
        cursor.execute("INSERT INTO bookings (name, service, datetime) VALUES (?, ?, ?)", (name, service, datetime_str))
        conn.commit()
        self.view_bookings()
        self.clear_fields()

    def view_bookings(self):
        for i in self.tree.get_children():
            self.tree.delete(i)
        cursor.execute("SELECT * FROM bookings")
        for row in cursor.fetchall():
            self.tree.insert("", "end", values=row)

    def select_row(self, event):
        selected = self.tree.focus()
        if selected:
            values = self.tree.item(selected, "values")
            self.selected_id = values[0]
            self.name_var.set(values[1])
            self.service_var.set(values[2])
            self.datetime_var.set(values[3])

    def delete_booking(self):
        if hasattr(self, "selected_id"):
            cursor.execute("DELETE FROM bookings WHERE id=?", (self.selected_id,))
            conn.commit()
            self.view_bookings()
            self.clear_fields()
        else:
            messagebox.showinfo("Select a record", "Please select a booking to delete")

    def update_booking(self):
        if hasattr(self, "selected_id"):
            name = self.name_var.get().strip()
            service = self.service_var.get().strip()
            datetime_str = self.datetime_var.get().strip()
            if not name or not service or not datetime_str:
                messagebox.showwarning("Input Error", "Please fill all fields")
                return
            try:
                datetime.strptime(datetime_str, "%Y-%m-%d %H:%M")
            except ValueError:
                messagebox.showerror("Error", "Invalid date/time format! Use YYYY-MM-DD HH:MM")
                return
            cursor.execute("UPDATE bookings SET name=?, service=?, datetime=? WHERE id=?", (name, service, datetime_str, self.selected_id))
            conn.commit()
            self.view_bookings()
            self.clear_fields()
        else:
            messagebox.showinfo("Select a record", "Please select a booking to update")

    def clear_fields(self):
        self.name_var.set("")
        self.service_var.set("")
        self.datetime_var.set("")
        if hasattr(self, "selected_id"):
            del self.selected_id

if __name__ == "__main__":
    root = tb.Window(themename="flatly")
    LoginApp(root)
    root.mainloop()
