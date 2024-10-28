sudo apt update && sudo apt upgrade -y
sudo apt install python3 python3-pip -y
pip3 install django
django-admin startproject myproject
cd myproject
python3 manage.py startapp blog
nano settings.py

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'blog',
]

ALLOWED_HOSTS = ['*']

python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py createsuperuser
python3 manage.py runserver 0.0.0.0:8000