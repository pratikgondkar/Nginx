# 🚀 Nginx Complete Guide with Projects

## 📌 What is Nginx?
Nginx (pronounced **"Engine-X"**) is a high-performance, open-source web server that can also be used as:
- **Reverse Proxy Server**
- **Load Balancer**
- **HTTP Cache**

**Advantages:**
- Handles thousands of concurrent connections
- Lightweight and fast
- Easy configuration
- Low resource usage

---

## 📥 Installation

```bash
sudo apt update
sudo apt install nginx -y
```

## 📂 Project-1: Serving Static Website Using Nginx

### ✅ Check Nginx Status
```bash
systemctl status nginx
```

Visit in your browser:
```
http://<YOUR_SERVER_IP>
```
to confirm installation.

---

### 1️⃣ Clone the Application
```bash
git clone https://github.com/jaiswaladi246/static-site.git
```

---

### 2️⃣ Move Files to Web Directory
```bash
cd /var/www/
sudo cp -r /home/ubuntu/static-site .
```

---

### 3️⃣ Set Permissions
```bash
sudo chown -R www-data:www-data static-site
```

---

### 4️⃣ Configure Nginx
Go to the Nginx sites-available directory:
```bash
cd /etc/nginx/sites-available/
sudo vi static-site
```

Add the following configuration:
```nginx
server {
    listen 80;
    server_name pratikgondkar.online;

    root /var/www/static-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

### 5️⃣ Enable the Site
```bash
sudo rm /etc/nginx/sites-enabled/default
sudo ln -s /etc/nginx/sites-available/static-site /etc/nginx/sites-enabled/
```

---

### 6️⃣ Test & Reload Nginx
```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

### 🌐 Now Visit:
```
http://pratikgondkar.online
```
You should see your website
<img width="1914" height="940" alt="Screenshot from 2025-08-11 15-57-47" src="https://github.com/user-attachments/assets/e24ebf1d-a636-42e8-a581-2685edcceabe" />

