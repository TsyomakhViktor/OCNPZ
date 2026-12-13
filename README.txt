Практична робота №7. Сторінка книжкового клубу «Між рядків» (варіант 29)

ЛОКАЛЬНИЙ ПЕРЕГЛЯД
Відкрийте index.html у браузері (подвійний клік). Інтернет не потрібен.
Адаптивність: F12 -> Ctrl+Shift+M (режим пристрою) -> оберіть ширину 768 або 390 px.

ПУБЛІКАЦІЯ НА GITHUB (GitHub Pages)
1. Створіть на github.com новий публічний репозиторій bookclub (без README).
2. У цій папці відкрийте термінал і виконайте (замініть <логін>):
     git init
     git add .
     git commit -m "Add book club page"
     git branch -M main
     git remote add origin https://github.com/<логін>/bookclub.git
     git push -u origin main
   (Або на сторінці репозиторію: Add file -> Upload files -> перетягніть index.html і папку css.)
3. Репозиторій -> Settings -> Pages -> Source: Deploy from a branch -> Branch: main, папка / (root) -> Save.
4. Через 1-2 хвилини сторінка буде за адресою https://<логін>.github.io/bookclub/
