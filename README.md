# Real estate portal: case study

A listings portal for a network of real estate agencies in Portugal. Visitors search and contact agencies; each agency sees how its own listings perform.

I built it alone, from July to September 2026, on top of screens designed by the client's designer.

> Client work, so the **source code is private** and the client is not named. The screenshots come from the real interface, with the branding removed. Every agency, listing, price and number in them is **fictional**, and the property photos are AI-generated.

![Home page with the search form and a featured listing](images/showcase-desktop.png)

## What it does

**For visitors**
- Search by type, location and price, with sorting and pages of results
- A page per property, with a photo gallery, details, map and contact form

**For agencies**
- A private dashboard with views, visitors, contact clicks, leads and conversion
- Results for each listing, and where visitors come from
- CSV export

**For the network owner**
- The same numbers across every agency, with a way into each one

Listings come in from the agencies' own software, so nobody types them twice.

## What I worked on

- **Keeping agencies apart.** Each agency only sees its own data, and automated tests try to cross that line.
- **Measuring without tracking people.** No third-party analytics. Visit statistics are the portal's own, and the map only loads if the visitor asks for it.
- **Pages search engines can read.** Listings are rendered on the server, so they work as plain HTML.
- **A real phone version.** On small screens, wide tables become cards with the same numbers.
- **Handover.** The client received the code, an operations manual and an inventory of third-party licences.

## Screens

### Property page

![Property page with photo, price, description and details table](images/listing-desktop.png)

### Agency dashboard

![Agency dashboard with key numbers, a table per listing, traffic sources and a daily chart](images/agency-dashboard-desktop.png)

### Network overview

![Network overview with totals and a table of agencies](images/network-admin-desktop.png)

### On a phone

| Home | Property | Agency | Network |
| --- | --- | --- | --- |
| ![Home page on a phone](images/showcase-mobile.png) | ![Property page on a phone](images/listing-mobile.png) | ![Agency dashboard on a phone](images/agency-dashboard-mobile.png) | ![Network overview on a phone](images/network-admin-mobile.png) |

## Stack

Next.js, React, TypeScript, Tailwind CSS, Supabase (Postgres), Vercel. Tests with Vitest and Playwright.

## Credits

Design by the client's designer. Development by [David Lucca](https://github.com/davidvlucca).

© The portal and its interface belong to the client. Shown here for portfolio purposes.
