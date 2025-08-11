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
git clone -b static-site https://github.com/pratikgondkar/Nginx.git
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
<img width="1914" height="940" alt="image" src="https://github.com/user-attachments/assets/8fd70201-c915-4dd5-946c-9cebd50c9673" />

## 📂 Project-2 | Nginx As a Reverse Proxy

### 1️⃣ Clone the Application
```bash
git clone -b reverse-proxy https://github.com/pratikgondkar/Nginx.git
```

---


### 2️⃣ Setup Frontend
```bash
sudo mkdir -p /var/www/frontend
sudo cp -r nginx-node-proxy/frontend/* /var/www/frontend/
sudo chown -R www-data:www-data /var/www/frontend
```

### 3️⃣  Configure Nginx
Go to the Nginx sites-available directory:
```bash
sudo vi /etc/nginx/sites-available/nginx-node-proxy 
```

Add the following configuration:
```nginx
server {
 listen 80;
 server_name pratikgondkar.online; # Use _ or your IP if no domain yet
 root /var/www/frontend;
 index index.html;
 # Serve static files
 location / {
 try_files $uri $uri/ =404;
 }
 # Reverse proxy to Node.js API
 location /api/ {
 proxy_pass http://13.233.99.75:3000;
 proxy_http_version 1.1;
 proxy_set_header Host $host;
 proxy_set_header X-Real-IP $remote_addr;
 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
 }
 # WebSocket support
 location /socket.io/ {
 proxy_pass http://localhost:3000;
 proxy_http_version 1.1;
 proxy_set_header Upgrade $http_upgrade;
 proxy_set_header Connection "upgrade";
 proxy_set_header Host $host;
 }
}
```

### 4️⃣ Backend setup
```bash
cd nginx-node-proxy/backend
npm init -y
npm install express cors socket.io
node index.js
```

### 5️⃣ Enable site & reload nginx
```bash
sudo ln -s /etc/nginx/sites-available/nginx-node-proxy /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx

```

### 🌐 Now Visit:
```
http://pratikgondkar.online
```
You should see your website
<img width="1920" height="938" alt="image" src="https://github.com/user-attachments/assets/c8db292a-da32-46db-8a92-85f9ed96c25b" />
<img width="714" height="249" alt="image" src="https://github.com/user-attachments/assets/df367f61-a916-4cc4-8731-a75f04d90e6e" />


## 📂 Project-3 | Nginx As Load Balancer

### 1️⃣ Clone the Application
```bash
git clone -b load-balancer https://github.com/pratikgondkar/Nginx.git
```

---


### 2️⃣ Setup Frontend
```bash
sudo mkdir -p /var/www/frontend
sudo cp -r frontend/* /var/www/frontend/
sudo chown -R www-data:www-data /var/www/frontend
```

### 3️⃣  Configure Nginx
Go to the Nginx sites-available directory:
```bash
sudo vi /etc/nginx/sites-available/nginx-loadbalancer 
```

Add the following configuration:
```nginx
upstream backend_apis {
 least_conn;
 server 13.233.99.75:3001;
 server 13.233.99.75:3002;
}
server {
 listen 80;
 server_name pratikgondkar.online;
 root /var/www/frontend;
 index index.html;
 # Serve frontend (HTML, CSS, JS, etc.)
 location / {
 try_files $uri $uri/ =404;
 }
 # Proxy API requests to backend Node.js apps
 location /api/ {
 proxy_pass http://backend_apis;
 proxy_http_version 1.1;
 proxy_set_header Host $host;
 proxy_set_header X-Real-IP $remote_addr;
 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
 }
}
```

### 4️⃣ Backend setup
In separate terminals, install dependencies and start backend servers:
```bash
cd backend1
npm init -y
npm install express
node index.js
```
```bash
cd backend2
npm init -y
npm install express
node index.js
```

### 5️⃣ Enable site & reload nginx
```bash
sudo ln -s /etc/nginx/sites-available/nginx-loadbalancer /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 🌐 Now Visit:
```
http://pratikgondkar.online
```
You should see your website
<img width="1008" height="573" alt="image" src="https://github.com/user-attachments/assets/4ea11e04-e035-4903-b56d-4c907e550812" />
<img width="1008" height="573" alt="image" src="https://github.com/user-attachments/assets/9b7e2b2d-5005-4af3-8477-30d7e5aebb81" />

### Traffic Simulation
Use Apache Benchmark (ab) tool to simulate load testing:
<img width="675" height="725" alt="image" src="https://github.com/user-attachments/assets/fc63fc9c-fdc2-4c3a-9faf-c3225170d7cc" />
<img width="553" height="745" alt="image" src="https://github.com/user-attachments/assets/56c8331a-7b39-4156-b513-55cc45ab4972" />
<img width="556" height="869" alt="image" src="https://github.com/user-attachments/assets/f7e22da1-45cc-46eb-9fc4-940346befeff" />










