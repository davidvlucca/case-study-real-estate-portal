# Real estate portal: case study

A listings portal for a network of real estate agencies in Portugal. Visitors search and contact agencies; each agency sees how its own listings perform.

I built it alone, from July to September 2026, on top of screens designed by the client's designer.

**[Try the live demo](https://portal-demo-imobiliario.vercel.app)** (in Portuguese, no login needed)

This page covers two versions:

1. **[The portal I delivered](#1-the-portal-i-delivered)** to the client.
2. **[What I built on top of it](#2-what-i-built-on-top-of-it)** afterwards, on my own. This is the version in the live demo.

> Client work, so the **source code is private** and the client is not named. Every agency, listing, price and number you see here is **fictional**.

## 1. The portal I delivered

The screenshots in this part come from the real interface, with the branding removed. The property photos in them are AI-generated.

![Home page with the search form and a featured listing](images/showcase-desktop.png)

### What it does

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

### What I worked on

- **Keeping agencies apart.** Each agency only sees its own data, and automated tests try to cross that line.
- **Measuring without tracking people.** No third-party analytics. Visit statistics are the portal's own, and the map only loads if the visitor asks for it.
- **Pages search engines can read.** Listings are rendered on the server, so they work as plain HTML.
- **A real phone version.** On small screens, wide tables become cards with the same numbers.
- **Handover.** The client received the code, an operations manual and an inventory of third-party licences.

### Screens

#### Property page

![Property page with photo, price, description and details table](images/listing-desktop.png)

#### Agency dashboard

![Agency dashboard with key numbers, a table per listing, traffic sources and a daily chart](images/agency-dashboard-desktop.png)

#### Network overview

![Network overview with totals and a table of agencies](images/network-admin-desktop.png)

#### On a phone

| Home | Property | Agency | Network |
| --- | --- | --- | --- |
| ![Home page on a phone](images/showcase-mobile.png) | ![Property page on a phone](images/listing-mobile.png) | ![Agency dashboard on a phone](images/agency-dashboard-mobile.png) | ![Network overview on a phone](images/network-admin-mobile.png) |

## 2. What I built on top of it

After the handover I kept going, to try ideas that were not part of the client's project. This version has its own name, colours, photos and listings. The client did not order it and does not use it.

### A photo that opens into its page

Click a listing and its photo grows into the top of the property page. People who ask their device for less motion get a plain page change.

![A listing photo growing from the results grid into the property page](images/v2-open-listing.gif)

### Results on a map

Listings that would overlap are grouped, and open up as you zoom in. Positions are approximate, never the exact address.

![Search results on a map of Portugal, with prices and grouped listings](images/v2-map-desktop.jpg)

### Favourites and comparison

Save listings, or put up to three side by side, with the price per square metre worked out. No account needed: the choices stay in the visitor's browser.

![Three properties compared side by side](images/v2-compare-desktop.jpg)

### Mortgage calculator

Move the down payment, the term or the rate, and see the monthly payment and how much of the total is interest.

![Mortgage calculator with three sliders and the monthly payment](images/v2-calculator-desktop.jpg)

### From the contact form to the dashboard

Send a request on a property page and it shows up in that agency's dashboard, in the network totals and in the CSV exports. The demo keeps only the property and the time, in a cookie. It never stores the name, contact or message.

![Agency dashboard showing one new request and the updated number of leads](images/v2-request-desktop.jpg)

### On a phone

| Listings | Map | Calculator | Dashboard |
| --- | --- | --- | --- |
| ![Listings on a phone](images/v2-listings-mobile.jpg) | ![Map on a phone](images/v2-map-mobile.jpg) | ![Mortgage calculator on a phone](images/v2-calculator-mobile.jpg) | ![Agency dashboard with a new request on a phone](images/v2-request-mobile.jpg) |

## Stack

**Delivered portal:** Next.js, React, TypeScript, Tailwind CSS, Supabase (Postgres), Vercel. Tests with Vitest and Playwright.

**Live demo:** Next.js, React, TypeScript, Tailwind CSS, Leaflet, Vercel. It runs on made-up data, with no database or login.

## Credits

Design by the client's designer; the demo keeps that layout. Development by [David Lucca](https://github.com/davidvlucca).

In the demo, the sliders and the dashboard's daily chart are adapted from [ProfitizeBuild](https://www.profitizebuild.com/) components. Photos are CC0 (public domain). Maps © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.

© The portal and its interface belong to the client. Shown here for portfolio purposes.
