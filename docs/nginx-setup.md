Nginx Setup

1. Установка Nginx

sudo apt update
sudo apt install nginx -y

2. Запуск службы

sudo systemctl start nginx

3. Автоматический запуск

sudo systemctl enable nginx

4. Проверка состояния

sudo systemctl status nginx

Ожидаемый результат: active (running).

5. Проверка HTTP

curl -I http://localhost

Ожидаемый HTTP-ответ: 200 OK.

6. Расположение сайта

Стандартная директория:

/var/www/html/

Главная страница:

/var/www/html/index.html

7. Просмотр логов

Журнал службы:

sudo journalctl -u nginx -n 20 --no-pager

Лог ошибок:

sudo tail -n 20 /var/log/nginx/error.log

Лог запросов:

sudo tail -n 20 /var/log/nginx/access.log
