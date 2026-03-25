# Vercel Deployment Guide

## Deployment Fit

This project is a static site. In its current form, Vercel can serve it without a build step because the main experience is `index.html` and the documentation hub is `docs/index.html`.

## Recommended Setup

1. Push this folder to a Git repository.
2. Import the repository into Vercel.
3. Use the project root as the Root Directory.
4. Leave the Build Command empty unless you later add tooling.
5. Leave the Output Directory empty for a plain static deployment.
6. Deploy.

## What Gets Served

- `/` serves `index.html`
- `/docs/` serves `docs/index.html`
- Markdown files in `docs/` remain available as source documentation files

## Post-Deploy Check

After deployment, verify these paths:

- `/`
- `/docs/`
- `/docs/architecture.md`
- `/docs/customization.md`
- `/docs/vercel-deployment.md`

## Maintenance Notes

- Keep documentation links relative so they continue to work in previews and production.
- If you add build tooling later, update this guide and the root `README.md`.
- If you rename `index.html` or the docs hub, update both the page link and this guide together.

## Linked Documentation

- [Back to docs hub](index.html)
- [Architecture notes](architecture.md)
- [Customization guide](customization.md)
