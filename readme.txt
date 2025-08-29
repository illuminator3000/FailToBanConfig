1. Устанавливаем библиотеку Fail2Ban 
Для CentOS/R

sudo yum install epel-release
sudo yum install fail2ban
Для Ubuntu/Debian
Для Ubuntu/Debian:

sudo apt update
sudo apt install fail2ban

2. Запустите  включите и проверить установку Fail2Ban  

sudo systemctl start fail2ban
sudo systemctl enable fail2ban
sudo systemctl status fail2ban

3. Настроить файлы конфигурации 

jail.local - основной файл настроек 

/filter.d/fileName.conf - Правила фильтров (создаем свои)


Для установки глобальных парамметров редактируем файл /etc/fail2ban/jail.local (пример файла во вложении)
[DEFAULT]
ignoreip = 127.0.0.1/8 <ваш_IP_сервера> <другие_доверенные_IP>
bantime = 3600
findtime = 120
maxretry = 100
backend = auto
action = %(action_)s

ignoreip: Укажите IP-адреса, которые не должны блокироваться (например, ваш сервер или админский IP).

bantime: Время блокировки в секундах (3600 = 1 час).

findtime: Время (в секундах), за которое подсчитываются попытки.

maxretry: Максимальное количество попыток перед блокировкой.

action: Используйте iptables для блокировки.


Добавляем в jail.local раздел с nginx-http-flood  устанавливаем переменные 

[nginx-http-flood]
enabled = true
port = http,https
logpath = /var/log/nginx/access.log
maxretry = 100
findtime = 120
bantime = 3600
backend = auto
banaction = iptables-multiport
action = %(banaction)s[port="http,https", protocol="tcp", name=nginx-http-flood]


Создаем файл /etc/fail2ban/filter.d/nginx-http-flood.conf

[Definition]
failregex = ^<HOST> -.*"(GET|POST|HEAD) .*HTTP/1\.[01]" (4\d{2}|5\d{2}) \d+$
ignoreregex = Googlebot|YandexBot|Bingbot


4. перезапускаем fail2ban

sudo systemctl restart fail2ban



5. Проверка работы 

Проверьте статус jail

sudo fail2ban-client status nginx-http-flood

Покажет список заблокированных ip адресов 



6. Полезные команды 

Забанить IP вручную
sudo fail2ban-client set nginx-http-flood banip 192.168.1.1

Разбанить IP
sudo fail2ban-client set nginx-http-flood unbanip 192.168.1.1

Список забаненных IP
sudo fail2ban-client get nginx-http-flood banip

Проверка фильтра с логами
sudo fail2ban-regex /var/log/nginx/access.log /etc/fail2ban/filter.d/nginx-http-flood.conf
Тестирует фильтр (например, nginx-http-flood.conf) на соответствие строкам в логе. Показывает, какие строки матчатся.

Просмотр логов Fail2Ban
sudo tail -f /var/log/fail2ban.log


Добавление IP в белый список
sudo fail2ban-client set nginx-http-flood addignoreip 192.168.1.1


