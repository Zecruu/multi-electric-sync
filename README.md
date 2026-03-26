# Multi Electric Supply - Sync Agent

Desktop agent that automatically syncs products from your inventory management software to the Multi Electric Supply ecommerce platform.

## Features

- Watches a folder for `.xls`/`.xlsx` export files
- Smart diff — compares against live website data, only uploads changes
- Email notifications via Resend on sync events
- Auto-updates from GitHub releases
- System tray with dashboard UI
- YAML configuration
- Detailed logging with rotation

## Installation

1. Download the latest `.exe` from [Releases](https://github.com/Zecruu/multi-electric-sync/releases)
2. Run the installer
3. Follow the setup wizard to configure your watch folder and sync key

## Configuration

Get your sync key from **Admin Panel > Sync Agent > Generate Sync Key**.

## Development

```bash
npm install
npm start
```

## Building

```bash
npm run build
```

Produces a Windows installer in `dist/`.
