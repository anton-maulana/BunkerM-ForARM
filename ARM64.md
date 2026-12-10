# BunkerM on ARM64

This fork adds an ARM64 source build for hosts such as aarch64 Armbian systems. The upstream `bunkeriot/bunkerm:latest` image may not publish an ARM64 manifest; build the local image with the included Dockerfile instead.

## Requirements

- ARM64/aarch64 Linux host
- Docker Engine and Docker Compose plugin
- At least 2 GB RAM and sufficient free disk space for the image build

## Configure and start

Set the required values in the shell or a local, untracked `.env` file. Use unique random values for all secrets; do not commit `.env`.

Required variables:

- `HOST_ADDRESS`: device IP or public DNS name used by clients
- `FRONTEND_URL`: URL used to access the web UI, e.g. `http://HOST:2000`
- The bundled initial dynsec administrator is `bunker` / `bunker`. Change these credentials before exposing the broker publicly, and keep `MQTT_USERNAME`, `MQTT_PASSWORD`, `MOSQUITTO_ADMIN_USERNAME`, and `MOSQUITTO_ADMIN_PASSWORD` consistent with the configured dynamic-security database.
- `JWT_SECRET`, `API_KEY`, `AUTH_SECRET`: independent random secrets

Then build and start:

```sh
docker compose -f docker-compose.arm64.yml up -d --build
```

The compose file maps host MQTT port `1883` to container port `1900`, and exposes the web UI on host port `2000`. The Next.js data, Mosquitto data, and message history use persistent Docker volumes.

Open `http://HOST:2000` and complete the first-run administrator setup. Restrict access to the UI and broker at the host firewall or reverse proxy as appropriate. If using HTTPS, configure the reverse proxy and set `COOKIE_SECURE=true`.

## Notes

- The first ARM64 build can take a long time, especially on low-memory systems.
- The Dockerfile sets a 1 GB Node.js heap ceiling to accommodate small ARM boards.
- Do not publish the default/example secrets to a public network.
