# NUA documentation

NUA is a registration and membership site for Nahdlatul Ulama in Kecamatan Banjarnegara. People register from their phone in four steps, and an ID card (KTP) scan fills in the form on the device itself. Staff check each registration and approve it, which issues a member number and a card that can be printed on A4 or on a PVC card printer. Members look up their status with their full name and date of birth, and see their card in 3D once they are verified. The people and cards in the previews and videos are sample data.

## Contents

- [Try it](#try-it)
- [Features](#features)
- [Platforms and technology](#platforms-and-technology)
- [Source code](#source-code)

## Try it

- Open the [live demo](https://nua.web.id) in a browser.
- Watch the [promo video](../assets/promo.mp4).
- See the screenshots in the [README](../README.md).

## Features

- Open registration in four steps, with a photo from the camera or gallery
- ID card scan that fills in the form; the image is read on the device and is not uploaded
- Limited to the 13 villages of Kecamatan Banjarnegara
- Status check by full name and date of birth, with a limit on attempts
- 3D membership card that flips, with a QR code to check membership
- Staff panel with super admin, admin and verifier roles
- Custom member number format
- Card printing on A4 or PVC card printers

## Platforms and technology

| | |
|---|---|
| Version | 1.0.0 |
| Category | Government & Civic |
| Platforms | Web |
| Built with | TanStack Start, React, TypeScript, Tailwind CSS, GSAP, Motion, Supabase, Tesseract.js |

## Source code

This repository is the public showcase. The source code is kept in a private repository and is available on request for hiring and client reviews.

Changes are listed in the [changelog](../CHANGELOG.md).
