# HuisInZicht – Privacy policy

_Last updated: 30 November 2026_

HuisInZicht is a free, independent tool for home buyers: a browser extension (Chrome, Edge, Firefox) that shows
public data about a home you are viewing on funda.nl, pararius.nl / pararius.com or jaap.nl, and a website with a
phone web app and calculators at https://huisinzicht.vercel.app.

**In short: no cookies, no account, no analytics, no ads, no tracking, no server of our own that stores your data.
What is remembered stays in your own browser, and some of it only if you switch it on.**

## Cookies, analytics and third parties
- The extension and the website set **no cookies**.
- There is **no analytics, advertising or tracking**, and the website loads no fonts, scripts or images from
  other companies.

## What the extension and web app do with data
- **On listing pages only**, the extension reads the address, asking price, living area, house type, energy label,
  ownership type (e.g. ground lease), owners' association fee and listing date shown on the page, inside your own
  browser. In the web app you type or share the address yourself.
- Only that address or its map coordinates is sent to public Dutch government and open-data services to look up
  information about that address: PDOK / Kadaster (address register, BAG, WOZ-waardeloket, monument register),
  CBS (statistics), Leefbaarometer (Ministry of BZK), RIVM Atlas Leefomgeving and the Klimaateffectatlas
  (hosted at cas.cloud.sogelink.com).
- The extension downloads a public file with regional market figures from GitHub (`raw.githubusercontent.com`);
  no address is sent with that request.
- It does not read other websites, your browsing history, or anything else you type.
- The calculators run entirely in your browser; your income and other numbers are never sent anywhere.

## What is stored, and where
Everything below stays on your own device. Nothing is sent to us.

| What | Where | When | How to delete |
|---|---|---|---|
| Lookup results for the listing you opened | extension session storage | automatically, for the current browser session | cleared when the browser closes |
| Regional market figures (public data) | extension / web app local storage | automatically | remove the extension, or clear site data |
| Checklist items you tick | extension / web app local storage | only when you tick them | untick, remove the extension, or clear site data |
| Map-layer on/off setting | extension sync storage | only when you change it | remove the extension |
| Houses you save with ☆ (web app) | browser local storage | only when you tap ☆ | tap ★ again, or clear site data |
| Recently viewed houses (web app) | browser local storage | **only if you switch on "Remember recently viewed houses"** | switch it off (the list is deleted at once), or clear site data |
| Your own numbers in the calculators (income, age, own money, loans, rate choice) | browser local storage | **only if you tick "Remember my numbers in this browser"** | untick it or click "Forget my details" (deleted at once), or clear site data |
| Language choice (NL/EN) on the website | browser local storage | only when you click NL or EN | clear site data |

House details you enter in the calculators (bid, valuation, energy label, owners' association fee, ground rent)
are never stored.

## Hosting
The website is hosted by Vercel and the public data files by GitHub. Like any web server, their servers keep
technical logs of requests, such as your IP address and the time of the request. We do not use those logs to
track or profile you.

## Not advice
All results are indications based on public data. They are not a valuation, building survey or mortgage advice.

## Contact
HuisInZicht is a free hobby project by S.M. Contact: me@sasanm.de. Not affiliated with Funda, Pararius, Jaap or the NVM.

You can also open an issue at https://github.com/sasi2400/huisinzicht-data/issues
