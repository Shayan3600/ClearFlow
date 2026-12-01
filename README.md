# Clearflow

We built Clearflow at HackNC 2026 to make it easier to report clogged drains and standing water in Chapel Hill. You can send a photo by iMessage or file a report on the website. Once you confirm the location, the report shows up on a shared map.

[Demo walkthrough](docs/demo-script.md)

## How it works

- **Send a report.** Photon Spectrum handles iMessages. If you attach a photo, Gemini describes what it sees and suggests a category you can edit. Cloudinary stores the photo after we strip its metadata.
- **Confirm the location.** Drop a pin on the map. Clearflow suggests nearby reports. If you find the same drain, you can add a photo or note to the existing report and see its history.
- **See what’s happening.** Search and filter reports on the map, check reporting trends, or see local National Weather Service alerts. The employee demo has its own map and filters for reviewing reports and photos.

On iMessage, you can reopen a draft with `RESUME`, check a report’s status, or opt in to updates.

Clearflow is a student project. For an official report, use the Town of Chapel Hill link in the app.

## Run it locally

You’ll need Node.js 22 or newer. These commands are for PowerShell.

```powershell
npm ci
if (!(Test-Path .env)) { Copy-Item .env.example .env }
```

In `.env`, give `WORKER_TOKEN` and `MODERATOR_TOKEN` different random values of at least 32 characters each. The example uses a local database and photo storage, so you can try web reporting without any service accounts.

```powershell
npm run dev
```

Open [localhost:5173](http://localhost:5173). To try the project with sample reports, build and start the demo:

```powershell
npm run build
node --import tsx scripts/city-showcase.ts
```

Open the address it prints. Turn on **Include labeled demo reports** to see sample pins. Sample reports stay out of the live totals. Use **Employee login → Continue to demo** to try the staff view without an account.

## Behind the scenes

The site uses React, TypeScript, and Leaflet. An Express API handles reports, and a separate worker listens for iMessages. For the hackathon demo, we used Tiger Data’s PostgreSQL and Timescale to store reports and track activity over time.

Run `npm test` for backend tests. For more, see the [setup guide](docs/setup.md), [architecture](docs/architecture.md), and [integration tests and live verification](docs/integration-status.md).
