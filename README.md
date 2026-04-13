# Google Maps Demo

<p align="center">
<img width="1920" height="1079" alt="Image" src="https://github.com/user-attachments/assets/89e65bdd-f934-4774-a002-2804c931fafe" />
</p>

A small TypeScript demo that renders a Google Map and drops random markers for a user and a company. Clicking a marker opens an info window with generated details from `@faker-js/faker`.

## What It Does

- Renders a full-screen Google Map
- Generates a random user and a random company
- Places both on the map as markers
- Shows a custom info window when a marker is clicked

## Project Structure

- `src/index.ts` wires everything together
- `src/CustomMap.ts` wraps the Google Maps API and handles markers
- `src/User.ts` creates random user data
- `src/Company.ts` creates random company data
- `index.html` provides the map container and loads the Google Maps script

## Requirements

- Node.js and npm
- A Google Maps API key

## Install

```bash
npm install
```

## Run

This project currently does not define npm scripts. The simplest way to run it is with Parcel:

```bash
npx parcel index.html
```

If you prefer another static dev server or bundler, make sure it can handle TypeScript entrypoints and the Google Maps browser API.

## Configuration

The Google Maps script is loaded from `index.html`. Replace the API key there with your own before sharing or deploying the app.
