# Homepage
This project contains the source code of the homepage of Philipp Schöneberg.

# Project structure
```
src/
  frontend/    Contains the html, css, js and assets of the homepage
    html/      Contains HTML files
    css/       Contains Stylesheet files
    js/        Contains JavaScript files
    assets/    Contains Images and Papers
  backend/     Contains FastAPI + SQL backend (not implemented yet)
```
All paths inside the pages are relative, so the pages work both from the source tree and from the deployed site.

# Local preview
Open `src/frontend/html/index.html` in a browser, or serve the frontend and open http://localhost:8000/html/index.html:
```bash
python3 -m http.server 8000 --directory src/frontend
```

# Deployment
The site runs on the Oracle server, cloned to `/opt/homepage`. It has no container of its own: a shared Caddy web server in `/opt/proxy` (a separate project, not part of this repository) serves the files straight from disk. That Caddy mounts `/opt/homepage/src/frontend` read-only, owns ports 80 and 443 for all sites on the server, and handles the Let's Encrypt certificates and the redirect from http to https automatically.

Updating the live site is therefore just a pull — no docker command, because nothing needs to be rebuilt or restarted:
```bash
cd /opt/homepage && git pull
```

The proxy expects this URL layout, which has to stay intact when moving files around:

| URL | Served from |
|---|---|
| `/` and `/*.html` | `src/frontend/html/` |
| `/css/*`, `/js/*`, `/assets/*` | `src/frontend/` |

`www.philipp-schoeneberg.de` redirects to `philipp-schoeneberg.de`.

# Contributors
- Philipp Schöneberg
