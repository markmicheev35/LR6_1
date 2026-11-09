Запуск Nginx
#Проверка конфигурации
sudo nginx -t

#Перезапуск
sudo systemctl restart nginx

#Проверка статуса
sudo systemctl status nginx

Запуск Node.js
#Переход в папку проекта
cd /home/ubuntu/server

#Запуск сервера
node server.js

Проверка работоспособности
#Проверка статуса сервера
curl http://127.0.0.1/apihealth

#Проверка задач
curl http://127.0.0.1/api/tasks
