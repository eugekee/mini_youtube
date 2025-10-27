Мини клон youtube с загрузкой видео с:

- Регистрацией и авторизацией

- Видео с превью

- Просмотром видео

- Лайками (с AJAX)

- Комментариями

- Личным кабинетом с моими видео

Установка и настройка:

pip install django pillow
django-admin startproject mini_youtube
cd mini_youtube
python manage.py startapp videos

Запуск в терминале:

python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver