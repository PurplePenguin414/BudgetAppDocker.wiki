# What you need

- A server or computer that can run Docker (recommended) or Node.js 20+
- A domain and a reverse proxy with HTTPS if you want to reach it from outside your network

# Option A: Docker (recommended)

```bash
git clone https://github.com/YOUR-USER/YOUR-REPO.git budget-dashboard
cd budget-dashboard
cp .env.example .env
```

Edit `.env` (see [[Configuration]]). At minimum, set `APP_PASSWORD_HASH` and `SESSION_SECRET`.

Create a password hash. It needs Node.js on the machine you run it on, or you can use any bcrypt tool:

```bash
npm install bcryptjs
node hash-password.js "your-password-here"
```

Paste the printed hash into `APP_PASSWORD_HASH` in `.env`. Then start it:

```bash
docker compose up -d --build
```

The container listens on port 3000 inside Docker. The included `docker-compose.yml` publishes it on **`127.0.0.1:3011`** only, so it is not reachable from other machines until you put a reverse proxy in front.

Check it works:

```bash
curl -I http://127.0.0.1:3011
```

# Option B: Plain Node.js

```bash
npm install
cp .env.example .env     # then edit it
node server.js
```

It listens on `PORT` (default 3000). `better-sqlite3` is a native module, so on a minimal system you may need build tools (`build-essential` and `python3` on Debian/Ubuntu).

# Put it behind HTTPS

Point your reverse proxy at `127.0.0.1:3011` (Docker) or `127.0.0.1:3000` (plain Node), and get a certificate for your domain. Example for Nginx:

```nginx
server {
    server_name budget.example.com;
    location / {
        proxy_pass http://127.0.0.1:3011;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $remote_addr;
    }
    # listen 443 ssl; plus your certificate lines (certbot adds these)
}
```

Also add login rate limiting at the proxy. The app doesn't do it itself.

# First login

Open the site and enter your password. On the first run the app creates `data/budget.db` and fills in starter income and expense categories and starter debts. Add, rename or tune them to fit your life.

Next: [[Using the Dashboard]].
