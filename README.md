# Файлы для игроков

Каталог файлов, которые можно скачивать с сайта:

**https://petyshok12.github.io/files/**

## Как загрузить файл

1. Откройте в репозитории папку [`files`](../../tree/main/files).
2. Нажмите **Add file → Upload files**.
3. Перетащите файлы в окно браузера и нажмите **Commit changes**.
4. Через 1–2 минуты файл появится на сайте: список обновляет GitHub Actions.

Можно загружать и через git:

```
git clone https://github.com/petyshok12/files.git
cd files
# скопируйте файлы в папку files/
git add files
git commit -m "add files"
git push
```

## Как это работает

- `index.html` — сам сайт (GitHub Pages).
- `files/` — папка с файлами для скачивания.
- `files.json` — список файлов; его автоматически пересобирает workflow при изменении папки `files/`.
- `.github/workflows/update-files.yml` — GitHub Actions, обновляющий `files.json`.

## Ограничения GitHub

- один файл — до 100 МБ (при загрузке через веб-интерфейс — до 25 МБ);
- размер сайта GitHub Pages — до 1 ГБ;
- для файлов крупнее 100 МБ используйте GitHub Releases и добавляйте на них ссылки.
