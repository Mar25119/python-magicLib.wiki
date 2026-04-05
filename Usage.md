# Использование

Скрипт принимает один аргумент — путь к файлу:

- python file_detector.py document.pdf

Вывод:
- Файл: document.pdf
- MIME-тип: application/pdf
- Описание: PDF document, version 1.5


Функция `detect_file_type(filepath)` возвращает словарь:
```python
{
    "mime": "image/jpeg",
    "description": "JPEG image data, progressive, ... "
}
```

- Подходит для интеграции в веб-приложения, боты и скрипты обработки файлов.