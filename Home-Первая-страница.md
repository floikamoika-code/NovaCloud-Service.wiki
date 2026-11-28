# Добро пожаловать в Wiki проекта NovaCloud Service / Welcome to the NovaCloud Service Wiki!

**[Русский](#русский) | [English](#english)**

---

## Русский

### О проекте
**NovaCloud Service** — это концепт-приложение для Windows, созданное на базе веб-технологий (HTML/CSS/JS) и упакованное в автономный десктопный клиент с помощью **Electron** и установщика **Inno Setup**.

> **Напоминание:** Проект находится на стадии бета-тестирования и создан как демонстрационный шаблон для изучения сборки десктопных приложений и дизайна интерфейсов.

### Архитектура и файлы репозитория
* `index.html` — основной интерфейс приложения и стили.
* `main.js` — главный процесс Electron, отвечающий за запуск полноэкранного окна без лишних рамок.
* `package.json` — конфигурация проекта и список зависимостей.
* `setup.iss` — сценарий компиляции двуязычного установщика Windows (`NovaCloud_Service_Setup.exe`).
* `icon.ico` — иконка приложения и мастера установки.

### Как собрать `.exe` самостоятельно из исходников
1. Установите **Node.js** (версии 18 или выше).
2. Скачайте файлы репозитория в отдельную папку и откройте в ней терминал.
3. Установите зависимости:
   ```bash
   npm install electron @electron/packager --save-dev
   ```
4. Запустите сборку приложения:
   ```bash
   npx electron-packager . "NovaCloud Service" --platform=win32 --arch=x64 --icon="icon.ico" --overwrite
   ```

### Дорожная карта (Roadmap)
- [x] Разработка адаптивного интерфейса (`index.html`)
- [x] Упаковка в автономный `.exe` клиент на базе Electron
- [x] Создание двуязычного установщика (`Inno Setup`)
- [x] Публикация релиза и документации на GitHub
- [ ] Интеграция интерактивных демо-виджетов и смены тем оформления

---

## English

### About the Project
**NovaCloud Service** is a Windows desktop concept application built with web technologies (HTML/CSS/JS) and packaged into a standalone native client using **Electron** and **Inno Setup**.

> **Note:** This project is in Beta and serves as a demo template for learning desktop app packaging and UI design.

### Repository Structure
* `index.html` — core application UI and styling.
* `main.js` — Electron main process handling the borderless/maximized window.
* `package.json` — project metadata and dependencies.
* `setup.iss` — Inno Setup script for building the bilingual Windows installer (`NovaCloud_Service_Setup.exe`).
* `icon.ico` — application and installer icon.

### How to Build the `.exe` from Source
1. Install **Node.js** (v18 or higher).
2. Download the repository files into a folder and open a terminal inside it.
3. Install dependencies:
   ```bash
   npm install electron @electron/packager --save-dev
   ```
4. Build the executable:
   ```bash
   npx electron-packager . "NovaCloud Service" --platform=win32 --arch=x64 --icon="icon.ico" --overwrite
   ```

### Roadmap
- [x] Responsive UI design (`index.html`)
- [x] Standalone Electron `.exe` packaging
- [x] Bilingual Windows installer (`Inno Setup`)
- [x] GitHub Release and documentation setup
- [ ] Interactive demo widgets and theme switcher
