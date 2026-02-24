# [← Python](Python)

# Установка requests в условиях ограниченной сети

## Проблема
При выполнении команды `pip install requests` возникает ошибка таймаута
или сообщение об отсутствии подходящей версии пакета.

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/3de27da2-965a-49a8-8da0-95ad691b2d32" />

## Причина
В вузовской сети ограничен или заблокирован доступ к репозиторию PyPI.

## Решение
### Вариант 1. Установка через зеркало
```bash
pip install requests -i https://mirror.yandex.ru/pypi/simple
```

### Вариант 2. Оффлайн-установка
1) На ПК с доступом в интернет выполнить:
```bash
pip download requests
```

2) Скопировать файлы на целевой компьютер.

3) На целевом компьютере выполнить:
```bash
pip install requests-*.whl
```

## Альтернатива
Использовать встроенный модуль `urllib.request` 

💬 Обсуждение: https://github.com/ErnestMatskevich/kb-knowledge/issues/1



