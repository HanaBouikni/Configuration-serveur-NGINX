# TP Nginx – Proxy, Load Balancer, Streaming et Haute Disponibilité

## Objectif

Ce TP a pour but de comprendre et mettre en pratique les concepts suivants avec Nginx :

1. Site web simple
2. Reverse Proxy avec cache
3. Load Balancer pour plusieurs backends
4. Forward Proxy
5. Streaming vidéo
6. Haute disponibilité (failover)
7. HTTPS pour sécuriser les communications

Chaque étape est expliquée avec son utilité pédagogique.

---

## 1️⃣ Installation et préparation

**Installer Nginx et Python pour les backends :**

```bash
sudo apt update
sudo apt install nginx-full python3 -y
```

* `nginx-full` : version complète de Nginx avec tous les modules nécessaires (proxy, SSL, cache, etc.)
* `python3` : pour simuler des serveurs backends simples

**Créer le dossier pour le site principal :**

```bash
sudo mkdir -p /var/www/mon-site
echo "Hello World" | sudo tee /var/www/mon-site/index.html
```

* `mon-site` : dossier racine de notre site
* `index.html` : page principale

---

## 2️⃣ Création des backends

On crée deux backends Python pour simuler des serveurs d’application :

```bash
mkdir -p /tmp/backend1
echo "Backend 1" > /tmp/backend1/index.html

mkdir -p /tmp/backend2
echo "Backend 2" > /tmp/backend2/index.html
```

**Lancer les serveurs :**

```bash
cd /tmp/backend1
python3 -m http.server 3001

cd /tmp/backend2
python3 -m http.server 3002
```

* `3001` et `3002` : ports des backends
* Chaque backend renvoie son propre contenu (`Backend 1` ou `Backend 2`)
* Test : `curl http://127.0.0.1:3001` ou `curl http://127.0.0.1:3002`

---

## 3️⃣ Configuration du site principal avec HTTPS

### 3.1 Création d’un certificat auto-signé

```bash
sudo mkdir -p /etc/ssl/nginx
sudo openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /etc/ssl/nginx/nginx.key \
  -out /etc/ssl/nginx/nginx.crt
```

* `openssl req` : crée un certificat auto-signé
* `-nodes` : pas de mot de passe sur la clé
* `-days 365` : valable 1 an

### 3.2 Configuration Nginx (`/etc/nginx/sites-available/mon-site`)

```nginx
# Redirection HTTP -> HTTPS
server {
    listen 80;
    server_name _;

    return 301 https://$host$request_uri;
}

# Site principal HTTPS
server {
    listen 443 ssl;
    server_name _;

    root /var/www/mon-site;
    index index.html;

    ssl_certificate /etc/ssl/nginx/nginx.crt;
    ssl_certificate_key /etc/ssl/nginx/nginx.key;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Test HTTPS :**

```bash
curl -k https://127.0.0.1
```

* `-k` : pour accepter le certificat auto-signé
* Vérifie que la page `Hello World` s’affiche

---

## 4️⃣ Reverse Proxy avec cache

### 4.1 Créer le répertoire cache

```bash
sudo mkdir -p /var/cache/nginx/proxy_cache
sudo chown -R www-data:www-data /var/cache/nginx/proxy_cache
```

### 4.2 Configuration (`/etc/nginx/sites-available/proxy`)

```nginx
proxy_cache_path /var/cache/nginx/proxy_cache levels=1:2 keys_zone=my_cache:10m max_size=100m inactive=60m use_temp_path=off;

server {
    listen 8080;
    server_name _;

    location / {
        proxy_cache my_cache;
        proxy_cache_valid 200 302 10m;
        proxy_cache_valid 404 1m;

        proxy_pass http://127.0.0.1:3001;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

* `proxy_cache_path` : définit le dossier, la taille, la durée de vie et la zone mémoire
* `proxy_cache_valid` : durée de cache selon le code HTTP

**Test cache :**

```bash
curl -i http://127.0.0.1:8080
```

* `X-Proxy-Cache: HIT` apparaît après la première requête

---

## 5️⃣ Load Balancer

### Configuration (`/etc/nginx/sites-available/lb`)

```nginx
upstream app_backends {
    server 127.0.0.1:3001 max_fails=3 fail_timeout=10s;
    server 127.0.0.1:3002 max_fails=3 fail_timeout=10s;
}

server {
    listen 8081;
    server_name _;

    location / {
        proxy_pass http://app_backends;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

* Répartition des requêtes entre backend1 et backend2
* `max_fails` et `fail_timeout` : haute disponibilité, Nginx ignore le backend si indisponible

---

## 6️⃣ Forward Proxy

### Configuration (`/etc/nginx/sites-available/forward-proxy`)

```nginx
server {
    listen 8888;
    server_name _;

    resolver 8.8.8.8;

    location / {
        proxy_pass $scheme://$http_host$request_uri;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

* Permet aux clients d’accéder à Internet via ce proxy
* Test : `curl -x http://127.0.0.1:8888 http://example.com`

---

## 7️⃣ Streaming vidéo

### Copier une vidéo

```bash
sudo mkdir -p /var/www/streaming
sudo cp /chemin/vers/video.mp4 /var/www/streaming/
```

### Configuration (`/etc/nginx/sites-available/streaming`)

```nginx
server {
    listen 8090;
    server_name _;

    root /var/www/streaming;

    location / {
        types { video/mp4 mp4; }
        mp4;
        mp4_buffer_size 1m;
        mp4_max_buffer_size 5m;
    }
}
```

* Lecture progressive de la vidéo
* Test : `curl http://127.0.0.1:8090/video.mp4 --output test.mp4`

---

## 8️⃣ Activation des sites Nginx

```bash
sudo ln -sf /etc/nginx/sites-available/mon-site /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/proxy /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/lb /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/forward-proxy /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/streaming /etc/nginx/sites-enabled/

sudo nginx -t
sudo systemctl reload nginx
```

---

## 9️⃣ Tests

```bash
# Site principal HTTPS
curl -k https://127.0.0.1

# Reverse Proxy avec cache
curl http://127.0.0.1:8080

# Load Balancer
for i in {1..5}; do curl -s http://127.0.0.1:8081; echo; done

# Forward Proxy
curl -x http://127.0.0.1:8888 http://example.com

# Streaming vidéo
curl http://127.0.0.1:8090/video.mp4 --output test.mp4
```

* `-k` : pour bypasser le certificat auto-signé
* `X-Proxy-Cache: HIT` pour tester le cache

---

## 10️⃣ Explications pédagogiques

* **HTTPS** : sécurise la communication entre le client et Nginx
* **Reverse Proxy + Cache** : réduit la charge backend et accélère les réponses
* **Load Balancer** : répartition de la charge + haute disponibilité
* **Forward Proxy** : accès Internet via le serveur
* **Streaming** : lecture progressive des vidéos
* **Failover** : backends indisponibles ignorés automatiquement


