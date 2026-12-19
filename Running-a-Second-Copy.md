# Running a Second Copy Is Possible With Docker

You can run a completely separate instance, for example a business budget next to your personal one. Each copy has its own database, password and port.

```bash
cp -r budget-dashboard budget-business
cd budget-business
rm -rf data && mkdir data        # start with an empty database
```

Edit `docker-compose.yml` in the new folder:

```yaml
    container_name: budget-business
    ports:
      - "127.0.0.1:3012:3000"
```

Keep the right-hand `3000` and the `./data:/app/data` volume as they are. The volume path is relative, so the copy gets its own data.

Edit `.env` in the new folder:

- `SESSION_SECRET`: a new random value
- `APP_PASSWORD_HASH`: reuse the same hash or generate a new one
- `WIDGET_API_KEY`: a new value if you use widgets

Start it, and give it its own hostname in your reverse proxy:

```bash
docker compose up -d --build
```

Starter categories are seeded on first run. Remove or rename what doesn't fit (Software, Hosting, Contractors, Taxes and Client income are typical for a business).
