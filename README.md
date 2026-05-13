# debian-awg

Docker image based on Debian Slim with pre-installed [WireProxy AWG](https://github.com/artem-russkikh/wireproxy-awg) — a userspace WireGuard/AmneziaWG proxy that exposes a SOCKS5 interface.

The image automatically routes traffic through Cloudflare WARP and provides a SOCKS5 proxy on `127.0.0.1:25344`.

---

## Features

- 🐧 Based on `debian:stable-slim`
- 🔒 AmneziaWG (AWG) support via [wireproxy-awg](https://github.com/artem-russkikh/wireproxy-awg)
- 🌐 Cloudflare WARP pre-configured out of the box
- 🧦 SOCKS5 proxy exposed at `127.0.0.1:25344`
- ⚙️ Configurable via environment variables
- 🎲 Random WARP endpoint selection if not specified

---

## Quick Start

### Use as a Base Image

You can use this image as a base for your own Dockerfiles. All traffic from your application will be automatically routed through WARP.

```dockerfile
FROM ghcr.io/prolapser/debian-awg:latest

# Install your dependencies
RUN apt-get update && apt-get install -y python3

# Copy your application
COPY . /app

# Your command will run after WARP is initialized
CMD ["python3", "/app/main.py"]
```

Or:

```dockerfile
FROM ghcr.io/prolapser/debian-awg:latest
RUN apt-get update && apt-get install -y python3
COPY . /app

# Configure
ENV AWG_PRIVATE_KEY="IOl4+IGfskb/OaXC+We1r/tGu7tq/paqdXyWZXPnhEI="
ENV AWG_ENDPOINT="162.159.192.18:7152"
CMD ["python3", "/app/main.py"]
```

Build and run with custom WARP PrivateKey:

```bash
docker build -t my-app .
docker run -it --rm \
  -e AWG_PRIVATE_KEY="your_private_key_here" \
  my-app
```

### Pull the image

```bash
docker pull ghcr.io/prolapser/debian-awg:latest
```

### Run interactively

```bash
docker run -it --rm ghcr.io/prolapser/debian-awg:latest
```

### Run with custom credentials

```bash
docker run -it --rm \
  -e AWG_PRIVATE_KEY="your_private_key_here" \
  -e AWG_ENDPOINT="162.159.192.1:4500" \
  ghcr.io/prolapser/debian-awg:latest
```

---

## Environment Variables

| Variable          | Required | Description                                                                    |
|-------------------|----------|--------------------------------------------------------------------------------|
| `AWG_PRIVATE_KEY` | No       | WireGuard private key. If not set, the default built-in key is used            |
| `AWG_ENDPOINT`    | No       | WARP endpoint in `host:port` format. If not set, a random endpoint is selected |


---

## SOCKS5 Proxy

Once the container starts, a SOCKS5 proxy is available at:

```
socks5h://127.0.0.1:25344
```

### Test the proxy manually

```bash
curl -x socks5h://127.0.0.1:25344 2ip.me
```

### Use in applications

```bash
export http_proxy="socks5h://127.0.0.1:25344"
export https_proxy="socks5h://127.0.0.1:25344"
export all_proxy="socks5h://127.0.0.1:25344"
```

---

## How It Works

1. On container start, `/entrypoint.sh` is executed
2. DNS is configured via `/etc/resolv.conf` (Cloudflare DNS)
3. If `AWG_PRIVATE_KEY` is set — it replaces the default key in `awg.conf`
4. If `AWG_ENDPOINT` is set — it replaces the endpoint in `awg.conf`, otherwise a random one is picked
5. `wireproxy-awg` starts in the background and establishes a WARP tunnel
6. SOCKS5 proxy becomes available at `127.0.0.1:25344`
7. System-wide proxy environment variables are exported
8. Your `CMD` is executed via `exec "$@"`

---

## Startup Output Example

```
AWG_PRIVATE_KEY is not set, use defauly WARP PrivateKey
AWG_ENDPOINT is not set, use random WARP endpoint:
162.159.192.1:4233
run awg...
test w/o awg:
 ip		: 50.17.198.149
 hostname	: ec2-50-17-198-149.compute-1.amazonaws.com
 provider	: Amazon.com Inc.
 location	: United States Of America (US), Ashburn
test with awg:
 ip		: 104.28.196.75
 provider	: Cloudflare Inc.
 location	: United States Of America (US), Washington
setup proxy...
test system-wide proxy:
 ip		: 104.28.196.75
 provider	: Cloudflare Inc.
 location	: United States Of America (US), Washington


==================================
WARP ON: socks5h://127.0.0.1:25344
==================================
```

---

## Building from Source

```bash
git clone https://github.com/prolapser/debian-awg.git
cd debian-awg
docker build -t debian-awg .
```

The image is automatically built and published to [GitHub Container Registry](https://ghcr.io/prolapser/debian-awg) on every push to `main`/`master` via GitHub Actions.

---

## Obtaining a WARP Private Key

You can register a free Cloudflare WARP account and get credentials using tools like [wgcf](https://github.com/ViRb3/wgcf)

```bash
# Example with wgcf
wgcf register
wgcf generate
# Your PrivateKey will be in wgcf-profile.conf
```

---

## License

MIT