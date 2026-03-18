# Better Directions

A Bun + Vue web app for planning one journey with mixed transport legs using the Google Maps Directions API.

Example journey in one route plan:
- Leg 1: Walk
- Leg 2: Train
- Leg 3: Bus
- Leg 4: Drive

## Stack

- Bun
- Vue 3 + TypeScript + Vite
- Google Maps JavaScript Directions API

## Prerequisites

- Bun installed
- A Google Maps API key with billing enabled and these APIs turned on:
	- Maps JavaScript API
	- Directions API

## Setup

1. Install dependencies:

```bash
bun install
```

2. Create environment file:

```bash
cp .env.example .env
```

3. Add your API key to `.env`:

```bash
VITE_GOOGLE_MAPS_API_KEY=your_real_api_key
```

## Run

```bash
bun run dev
```

Then open the local URL shown in the terminal.

## Build

```bash
bun run build
```

## How Mixed Modes Work

The app uses sequential legs. Each leg has:
- A destination
- A travel mode (`WALKING`, `TRANSIT`, `DRIVING`, `BICYCLING`)

For `TRANSIT` legs, you can also set a preferred transit sub-mode (`TRAIN`, `BUS`, `SUBWAY`, `TRAM`, `RAIL`, or `ANY`).

Google Maps decides the exact service for each leg based on availability and schedule data.
