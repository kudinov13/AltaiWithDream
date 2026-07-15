# Деплой AltaiWithDream на firstvds

Домен: `altaiwithdream.ru`  
Репозиторий: `https://github.com/kudinov13/AltaiWithDream.git`

---

## 1. Подготовка репозитория (локально)

Откройте терминал в папке проекта и выполните:

```bash
git init
git remote add origin https://github.com/kudinov13/AltaiWithDream.git
git branch -M main

git config user.name "Your Name"
git config user.email "your@email.com"

git add .
git commit -m "init: static site for altaiwithdream.ru"
git push -u origin main
```

> При первом `git push` GitHub запросит логин/пароль или Personal Access Token. Для удобства лучше настроить SSH-ключ:
> ```bash
> ssh-keygen -t ed25519 -C "your@email.com"
> cat ~/.ssh/id_ed25519.pub
> ```
> Скопируйте ключ в GitHub → Settings → SSH and GPG keys → New SSH key.  
> После этого замените remote:
> ```bash
> git remote set-url origin git@github.com:kudinov13/AltaiWithDream.git
> ```

---

## 2. Настройка сервера (firstvds / Ubuntu)

Подключитесь к серверу по SSH:

```bash
ssh root@YOUR_SERVER_IP
```

### 2.1. Установка необходимых пакетов

```bash
apt update && apt upgrade -y
apt install -y git nginx certbot python3-certbot-nginx
```

### 2.2. Создание папки сайта и клонирование репозитория

```bash
mkdir -p /var/www/altaiwithdream.ru
cd /var/www/altaiwithdream.ru
git clone https://github.com/kudinov13/AltaiWithDream.git .
```

Если репозиторий приватный, используйте SSH:

```bash
cd /var/www/altaiwithdream.ru
git clone git@github.com:kudinov13/AltaiWithDream.git .
```

> Для приватного репозитория на сервере тоже нужен SSH-ключ GitHub.

### 2.3. Права доступа

```bash
chown -R www-data:www-data /var/www/altaiwithdream.ru
chmod -R 755 /var/www/altaiwithdream.ru
```

---

## 3. Настройка Nginx

Создайте конфиг:

```bash
nano /etc/nginx/sites-available/altaiwithdream.ru
```

Содержимое:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name altaiwithdream.ru www.altaiwithdream.ru;
    root /var/www/altaiwithdream.ru;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Кеширование статики
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    access_log /var/log/nginx/altaiwithdream.ru.access.log;
    error_log /var/log/nginx/altaiwithdream.ru.error.log;
}
```

Активируйте сайт:

```bash
ln -s /etc/nginx/sites-available/altaiwithdream.ru /etc/nginx/sites-enabled/
rm /etc/nginx/sites-enabled/default
nginx -t
systemctl reload nginx
```

---

## 4. SSL (HTTPS) через Certbot

```bash
certbot --nginx -d altaiwithdream.ru -d www.altaiwithdream.ru
```

Следуйте инструкциям. Certbot автоматически обновит Nginx-конфиг и включит HTTPS.  
Автопродление проверяется командой:

```bash
certbot renew --dry-run
```

---

## 5. Настройка DNS

В панели управления доменом (firstvds / регистратор) укажите A-записи:

```
altaiwithdream.ru.     A    YOUR_SERVER_IP
www.altaiwithdream.ru. A    YOUR_SERVER_IP
```

Распространение DNS занимает от нескольких минут до 24 часов.

---

## 6. Обновление сайта после изменений

Локально:

```bash
git add .
git commit -m "описание изменений"
git push origin main
```

На сервере:

```bash
cd /var/www/altaiwithdream.ru
git pull origin main
systemctl reload nginx
```

Для автоматического деплоя можно настроить GitHub Actions или webhook, но это необязательно.

---

## 7. Проверка после деплоя

- Открыть `https://altaiwithdream.ru` в браузере.
- Проверить `https://altaiwithdream.ru/robots.txt` и `https://altaiwithdream.ru/sitemap.xml`.
- Убедиться, что favicon отображается во вкладке.
- В Chrome DevTools → Network убедиться, что ресурсы отдаются с 200.
