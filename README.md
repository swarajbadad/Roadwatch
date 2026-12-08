# RoadWatch

A responsive neighborhood road-condition reporting and tracking platform built with React, Vite and Mapbox GL JS with OpenStreetMap tiles.

## Features
- Separate Civilian and BMC Official workspaces
- Account sign-up and login (local demo authentication)
- Interactive India-first map and location picker using OpenStreetMap
- Report road issues with severity, description and optional photo
- Duplicate report detection within 50 metres
- Automatic report priority scoring
- Report tracking and status progression
- Dashboard statistics and severity analytics
- Search and filter report records
- Settings interface with dark mode and compact layout
- Notification preference controls (stored locally for the demo)
- Export report records to CSV
- Local browser persistence using localStorage
- Responsive desktop, tablet and mobile layouts

## Run locally
1. Install Node.js (LTS).
2. Extract this project and open the folder in VS Code.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL printed by Vite. The map does not require a Mapbox token; an internet connection is needed to load OpenStreetMap tiles.

## Notes
Map tiles are provided by OpenStreetMap and require an internet connection. Authentication and report storage are demonstration features using browser localStorage; use a secure backend before deploying for real public use.
