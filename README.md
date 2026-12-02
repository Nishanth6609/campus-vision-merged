# Campus Vision AI — merged PoC

This bundle joins the Campus Vision graphics dashboard and VehicleTrace AI in one site.

## Cloud VehicleTrace API

The Netlify site is a static frontend. Its Python YOLO + ByteTrack API is a separate Render web service. For a Render Blueprint created from the repository root, choose `Campus-Vision-AI-Merged/render.yaml` as the Blueprint file. The service listens on Render's assigned `$PORT`, allows CORS only from the public Netlify site, and generates an `API_ACCESS_TOKEN`; keep that token private and enter it in the VehicleTrace page's API key field on each device.

The included Blueprint uses Render's Free plan as a no-cost proof-of-concept setup. Free web services can sleep when idle, and their local filesystem is ephemeral, so a cold start may delay the first API request and local SQLite search history may be lost after a restart or deploy. This does not meet an always-on or durable-storage requirement. Those require a paid always-on service and persistent storage/database; choose a plan only after reviewing its current price and limits.

After the Render service finishes deploying, copy its HTTPS service URL into the VehicleTrace API address field and verify that `/api/health` reports `VehicleTrace AI`. The URL and generated token are not available until a Render account connects the repository and creates the service.

## Website options

- Open `site/index.html` and choose Campus Operations or VehicleTrace AI.
- Both workspaces include an “All workspaces” link back to the chooser.
- Publish only the `site/` folder as a static site on Netlify.

## VehicleTrace live inference

The browser interface is static; YOLO inference and ByteTrack run in the FastAPI service under `api/`. Install Python 3.11 and packages with `python -m pip install -r requirements.txt`, then run `uvicorn api.main:app --host 127.0.0.1 --port 8010` from this folder (or use `scripts/start-api.ps1`). Configure the API URL in VehicleTrace. For remote devices, host this API separately over HTTPS, set `CORS_ORIGINS` to the exact site origin, and set a private `API_ACCESS_TOKEN` in the host's secret settings. Enter that API URL and key in the page on each device. Netlify hosts only the static interface, not Python/PyTorch inference.

The Campus Operations dashboard is a simulation unless connected to a compatible WebSocket service. Do not present simulated values as live camera observations.

## Included source

- `site/` — Netlify-ready website pages and assets.
- `api/` — VehicleTrace Python API and tracker configuration.
- `requirements.txt`, `.env.example`, and `scripts/` — setup support.

No model weights, local database, environment secrets, or Python virtual environment are included.

## Keep the API connected on every device

1. Deploy the API with the Render Blueprint (this includes the updated `api/main.py`).
2. Put the service's HTTPS URL in `site/vehicletrace/config.js` (`apiUrl`), then publish `site/` again. Never put the key in that file.
3. Check that `CORS_ORIGINS` on Render exactly matches your site's address.
4. On one device, enter the key once. Choose **Copy device link** and open that link on your other devices. The link contains the key, so share it only privately. If it leaks, change `API_ACCESS_TOKEN` on Render.

Each device saves the address and key, checks the connection while the page is open, and reconnects after errors. Live tracking restarts its session automatically (temporary track IDs start again).

### Server sleep

A Render Free web service spins down after 15 minutes without inbound traffic and can take about a minute to wake (https://render.com/docs/free). Options:

- **Reliable:** use a paid instance type, which avoids idle spin-down.
- **Free, best effort:** have an uptime monitor (for example UptimeRobot or cron-job.org) request `https://YOUR-SERVICE.onrender.com/api/health` every 10 minutes. This uses free instance hours (750 per workspace per month, shared by all free services). Check that Render's current terms allow it.

Neither option prevents outages or restarts for deploys. On the Free plan, SQLite search history is lost on spin-down, restart or deploy.

## Public website on GitHub Pages

The `site/` folder is published by the GitHub Actions workflow in `.github/workflows/pages.yml`. After the first successful workflow run and enabling Pages to use GitHub Actions in repository settings, the site URL will be `https://nishanth6609.github.io/campus-vision-merged/`.

The vehicle API is a separate Render Python service. The website's `site/vehicletrace/config.js` API address is intentionally blank until that service has been created. The UI can be public without it, but vehicle detection, live tracking, and search require the cloud API to be deployed and its HTTPS address configured. Never commit API keys.
