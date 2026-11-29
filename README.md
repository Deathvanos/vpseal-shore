# vpseal-shore

![nginx](https://img.shields.io/badge/nginx-1.31-009639?logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

Static landing page of **[cm-lab.online](https://cm-lab.online)**, served by nginx behind Traefik.

Part of a self-hosted server: requires **[vpseal](https://github.com/Deathvanos/vpseal)**
(Traefik, `proxy` network, shared middlewares).

## Repository structure

```
docker-compose.yml   nginx container + Traefik labels (cm-lab.online, www.cm-lab.online)
src/                 website content (index.html, main.js, fonts.css, fonts/ (OFL fonts), robots.txt)
.github/             Dependabot (monthly nginx upgrade pull requests)
```

## Requirements

- [vpseal](https://github.com/Deathvanos/vpseal) installed and running.
- DNS: A records `@` and `www` → server IP.

## Installation

🖥️ On the server (SSH session, as your sudo user):
```bash
git clone https://github.com/Deathvanos/vpseal-shore /srv/website/vpseal-shore
cd /srv/website/vpseal-shore && docker compose up -d
```
The HTTPS certificate is issued automatically on the first request.

## Maintenance

Commands run on the server, in `/srv/website/vpseal-shore`.

| Task | How |
|---|---|
| Edit the content | change `src/`, commit, push, then on the server `git pull` (nginx serves the new files immediately) |
| nginx patches | automatic every Monday (`vpseal/scripts/update.sh`, tag `nginx:1.31-alpine`) |
| nginx upgrades | Dependabot pull request: merge, then `git pull && docker compose up -d` |
| Logs | `docker logs home` or Dozzle |

No runtime data, nothing to back up.
