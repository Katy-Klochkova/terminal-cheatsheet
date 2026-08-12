# Терминал и Git без слабых мест 🧠

Шпаргалка для подготовки к собеседованию: **CMD, Git, bash/Git Bash, PowerShell, SSH и Python-окружение** в одном лендинге, с пояснениями, фриланс-сценариями и кнопками копирования.

> Сделано для тех, кто боится терминала и Git перед техсобесом — особенно для начинающих Python-разработчиков и ИИ-фрилансеров.

🔗 **Живая страница:** `https://katy-klochkova.github.io/terminal-cheatsheet/`

---

## Что внутри

Один HTML-файл (`shpargalki.html`), 6 вкладок:

| Вкладка | Что покрывает |
|---|---|
| **CMD** | Команды Windows: навигация, сеть, процессы, файлы, пользователи, диагностика, .bat-скриптинг |
| **Git** | Базовый цикл, GitHub, ветки, `diff`, `stash`, merge-конфликты, откаты, `.gitignore` — с разбором `fetch` vs `pull`, `HEAD`, `reset` vs `revert` |
| **bash / Git Bash** | Реальный терминал на Windows: `ls`, `cat`, `grep`, `find`, пайпы и перенаправление (`|`, `>`, `>>`, `2>`) |
| **PowerShell** | Аналоги CMD/bash (`Get-ChildItem` ↔ `dir` ↔ `ls`), формат «Глагол-Существительное» |
| **SSH** | Ключи для GitHub и сервера, `scp`/`rsync`, цикл деплоя бота/FastAPI |
| **Python** | `venv`, `pip` + `requirements.txt`, запуск FastAPI (`uvicorn main:app --reload`), `.env` и секреты |

Особенности:
- 📋 Кнопка «Копировать» у каждого блока команд
- 🎯 Блок «Что точно спросят на собеседовании» с короткими ответами
- ⚠️ Callout-блоки с типовыми ловушками (`ls` в CMD не работает, `rm -rf` не прощает, `.env` в `.gitignore` всегда)
- 📱 Адаптив под телефон, без внешних зависимостей кроме Google Fonts

## Для кого

- Начинающие Python-разработчики перед первым техсобесом
- ИИ-фрилансеры (Telegram-боты, лендинги, автоматизации) — закрывает «красную зону» деплоя
- Все, кто путает CMD / PowerShell / bash

## Как запустить локально

Просто открой `shpargalki.html` в браузере. Двойной клик — работает.

## Как разместить у себя (GitHub Pages)

```bash
# 1. Создай публичный репозиторий terminal-cheatsheet на GitHub
# 2. Залей файлы:
git init
git add shpargalki.html README.md
git commit -m "Шпаргалка: терминал и Git для собеса"
git branch -M main
git remote add origin https://github.com/Katy-Klochkova/terminal-cheatsheet.git
git push -u origin main

# 3. Settings → Pages → Branch: main / root → Save
# 4. Готово — страница откроется по адресу katy_klochkova.github.io/terminal-cheatsheet/
```

## Автор

Екатерина Клочкова — [GitHub](https://github.com/Katy-Klochkova)

10+ лет в B2B-продажах, сейчас осваиваю Python и ИИ-автоматизацию. Шпаргалка собрана для собственной подготовки к собеседованию — делюсь, вдруг поможет ещё кому-то.

## Лицензия

MIT — бери, форкай, адаптируй под себя. Будет полезно — звезда ⭐ приветствуется.