# github-user-finder
import tkinter as tk
from tkinter import ttk, messagebox
import requests
import json
import os

class GitHubUserFinder:
    def __init__(self, root):
        self.root = root
        self.root.title("GitHub User Finder")
        self.root.geometry("600x500")
        
        # Поле поиска
        tk.Label(root, text="Введите имя пользователя GitHub:").pack(pady=5)
        self.search_entry = tk.Entry(root, width=50)
        self.search_entry.pack(pady=5)
        
        tk.Button(root, text="Поиск", command=self.search_user).pack(pady=5)
        
        # Список результатов
        self.results_listbox = tk.Listbox(root, width=70, height=10)
        self.results_listbox.pack(pady=10)
        
        tk.Button(root, text="Добавить в избранное", command=self.add_to_favorites).pack(pady=5)
        
        # Избранное
        tk.Label(root, text="Избранные пользователи:").pack()
        self.favorites_listbox = tk.Listbox(root, width=70, height=10)
        self.favorites_listbox.pack(pady=10)
        
        self.load_favorites()
        
    def search_user(self):
        username = self.search_entry.get().strip()
        if not username:
            messagebox.showwarning("Ошибка", "Поле поиска не может быть пустым!")
            return
            
        url = f"https://api.github.com/users/{username}"
        try:
            response = requests.get(url)
            if response.status_code == 200:
                data = response.json()
                self.results_listbox.delete(0, tk.END)
                self.results_listbox.insert(tk.END, f"{data['login']} - {data.get('name', 'Нет имени')}")
                self.current_user = data['login']
            else:
                messagebox.showerror("Ошибка", "Пользователь не найден")
        except Exception as e:
            messagebox.showerror("Ошибка", f"Ошибка API: {e}")
    
    def add_to_favorites(self):
        if hasattr(self, 'current_user'):
            if self.current_user not in self.favorites:
                self.favorites.append(self.current_user)
                self.save_favorites()
                self.update_favorites_list()
                messagebox.showinfo("Успех", f"{self.current_user} добавлен в избранное")
            else:
                messagebox.showinfo("Информация", "Пользователь уже в избранном")
    
    def load_favorites(self):
        self.favorites = []
        if os.path.exists("favorites.json"):
            with open("favorites.json", "r") as f:
                self.favorites = json.load(f)
        self.update_favorites_list()
    
    def save_favorites(self):
        with open("favorites.json", "w") as f:
            json.dump(self.favorites, f)
    
    def update_favorites_list(self):
        self.favorites_listbox.delete(0, tk.END)
        for user in self.favorites:
            self.favorites_listbox.insert(tk.END, user)

if __name__ == "__main__":
    root = tk.Tk()
    app = GitHubUserFinder(root)
    root.mainloop()
