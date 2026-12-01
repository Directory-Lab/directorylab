<p align="center"><img src="brand/local-lab.svg" width="72" height="72" alt="The Local Lab mark: a paper D in green with a map pin"></p>

<h1 align="center">Local Lab</h1>

<p align="center"><strong>Local service directories with the revenue already wired in.</strong></p>

<p align="center">
  <a href="https://directorylab.io/local-lab">Kit page</a> ·
  <a href="https://directorylab.io/docs/local-lab">Docs</a> ·
  <a href="https://directorylab.io/pricing">Pricing</a> ·
  <a href="../README.md">Back to the tour</a>
</p>

The codebase behind real directories for detailers, locksmiths, roofers, pool cleaners and window cleaners. One install becomes any local niche from the admin panel: import the businesses, set your prices, and every city you add is a new page and a new thing to sell. Runs on a $5 a month host. Starts on SQLite with no setup and moves to PostgreSQL when you grow.

![Local Lab: the two-step setup wizard, the Greenkeep directory it produced, the CSV import result, the featured listings and leads screens in the admin, and a city page](gifs/local-lab.gif)

Every admin screen below is from a demo directory called Greenkeep, filled with made-up businesses and numbers. Nothing here is a mock-up.

## The setup wizard, step by step

A new install opens on a two-step wizard. It asks for the directory, then the admin account, and lands on the admin. It shows once.

<table>
  <tr>
    <td width="50%"><img src="screenshots/local-lab/setup-wizard.webp" alt="Step one of the Local Lab setup wizard, Your directory: the two steps listed down the left beside the Local Lab mark, and on the right the site name, the industry and the country, with a Continue button"></td>
    <td width="50%"><img src="screenshots/local-lab/setup-wizard-account.webp" alt="Step two of the Local Lab setup wizard, Your account: boxes for the username, email, password and the password again, and a Create directory button"></td>
  </tr>
  <tr>
    <td>The setup wizard, shown once on a new install.</td>
    <td>The second step makes the admin account.</td>
  </tr>
</table>

Guide: [Install Local Lab on your computer](https://directorylab.io/docs/local-lab/install).

## See it running

<table>
  <tr>
    <td width="50%"><img src="screenshots/local-lab/public-home.webp" alt="The home page of a Local Lab directory called Greenkeep: a blue and purple banner reading Find the Best Lawn Care Services over a search bar with All Types, All Categories, a City box and a Search button, then Browse by Category with tiles for Lawn Mowing, Landscaping, Tree Service, Irrigation and Yard Cleanup"></td>
    <td width="50%"><img src="screenshots/local-lab/public-city.webp" alt="The Austin city page of the Greenkeep directory: the heading Lawn Care in Austin over Austin, United States and 8 businesses, a breadcrumb, a Category and Search filter with a Filter button, and the start of the listings, 8 businesses found, with Featured badges on the first two"></td>
  </tr>
  <tr>
    <td>The home page of a directory built with Local Lab.</td>
    <td>Every city with listings gets its own page.</td>
  </tr>
  <tr>
    <td><img src="screenshots/local-lab/public-listing.webp" alt="The business page for Greywell Lawn Care in Austin, TX, United States, with Verified and Featured badges, 5.0 stars from 3 reviews and Lawn Mowing and Fertilization tags; below, its About description and a Location & Map section with Get Directions and View on Google Maps buttons, beside a Get a Quote from Local Experts box with a Request Quote button and a sponsored ad for Cedarline Mowers"></td>
    <td><img src="screenshots/local-lab/public-best-of.webp" alt="The Best Lawn Mowing in Chicago page on Greenkeep: businesses ranked No. 1, No. 2 and No. 3, each with its rating, review count, categories and Call and View profile buttons, beside a panel headed How this list is ranked that says a place on the list cannot be bought, and links to more Best Of lists"></td>
  </tr>
  <tr>
    <td>A business page, built from one row of the import file.</td>
    <td>A Best Of page, ranked from the directory’s own data.</td>
  </tr>
  <tr>
    <td><img src="screenshots/local-lab/admin-dashboard.webp" alt="The Local Lab admin Overview page: tiles for 64 listings, 22 verified, 13 users, 162 reviews with 4 awaiting approval and revenue of 242.97 dollars, above a Growth chart of new listings per day over the last 30 days, with Add listing and Settings buttons at the top"></td>
    <td><img src="screenshots/local-lab/admin-customize.webp" alt="The Customize page: on the left a list of sections to change (Banner, Categories, Filter bar and listings, Cards, Call to action, Header), on the right a live preview of the Homepage with the headline Find the Best Lawn Care Services, a Click to edit button and desktop, tablet and phone sizes. No changes, Undo all and Save sit at the top."></td>
  </tr>
  <tr>
    <td>The admin opens on Overview, with a side menu to every screen.</td>
    <td>Customize shows each change on the live page before you save it.</td>
  </tr>
  <tr>
    <td><img src="screenshots/local-lab/admin-csv-upload-result.webp" alt="The Listings page after importing the same file a second time, with a notice at the top right reading Import completed! Skipped: 64, above the table of 64 businesses"></td>
    <td><img src="screenshots/local-lab/admin-featured.webp" alt="The Featured listings page: 9 active placements and 143.97 dollars revenue, tiles for Homepage 3 / 3, City 6, Category 0 and Revenue, tabs for Homepage, City and Category with the note 29.99 dollars for 30 days, 0 of 3 slots free, and a Homepage placements table of Juniper Row Tree Service, Copperleaf Lawn & Garden and Greywell Lawn Care with each owner, end date and payment"></td>
  </tr>
  <tr>
    <td>After an import you land on Listings with the result in a notice at the top.</td>
    <td>Admin, Featured: three paid placements, home page, city and category.</td>
  </tr>
  <tr>
    <td><img src="screenshots/local-lab/admin-leads.webp" alt="The Leads page: tiles for 14 leads, 3 pending, 7 subscribers and a Leads MRR of 63 dollars, a Recent cold outreach table of three businesses emailed about one request, then Recent leads on the left and Recent subscriptions on the right, with Analytics, Add subscriber and All leads buttons at the top"></td>
    <td><img src="screenshots/local-lab/admin-plans.webp" alt="The Plans page: tiles for Currently on a plan 11, Paying 8, Complimentary 3 and Ending within 30 days 1, a Grant a plan form with Business, Plan set to Standard, Returns to Free on, Reason and a Grant plan button, and the top of the table of businesses on a plan, starting with Larkspur Greens on Standard, Paid, Past due, ending 12 Dec 2026"></td>
  </tr>
  <tr>
    <td>Admin, Leads: quote requests and the businesses paying to receive them.</td>
    <td>Admin, Plans: listings on a paid plan, and plans given free.</td>
  </tr>
</table>

## Five ways to charge, already built

- **Lead marketplace.** Customers request quotes for free. Businesses pay monthly per city to receive them, with a limited number of places per city.
- **Homepage featured listings.** One-off or monthly, with limited slots, paid through Stripe and expired automatically.
- **City and category sponsorship.** Businesses pay to appear at the top of their own city or category page.
- **Listing plans.** Free, a paid plan and a top plan on each listing, monthly or yearly through Stripe. A plan unlocks contact details, direct enquiries, photos, review replies and top placement.
- **Ad slots.** AdSense placements built into the layouts, so income can start from the first visitor.

## What it does

- **Fill a city in minutes.** The Google Places importer finds businesses for any city and category. CSV import handles thousands of rows with duplicate detection.
- **A page for every city and service.** City, state, category, brand and "near me" pages are generated from your data, with sitemaps and structured data. Best Of lists rank the top businesses for each category and city.
- **AI clean-up.** Claude rewrites scraped descriptions and writes selling points before import.
- **No code between niches.** Name, logo, colours, categories, wording and pricing are admin settings. Eight themes, a brand kit, and a Customize screen that previews each change on the live page.
- **Owners claim their listings.** A claim journey with review, drafts and reversal, certifications and badges, and listing analytics the owner can see.
- **Your own pages.** About, legal pages and any page of your own, written in an editor with FAQ sections.
- **Outreach built in.** Email campaigns to listed businesses with an unsubscribe list, and cold outreach when a city has leads but no subscriber.
- **Run it from your phone.** A Telegram bot sends new listings, claims and payments with one-tap approve buttons.

## Wired in

| Part | What it does |
|---|---|
| Flask | Python 3.11, Gunicorn, 215 admin routes |
| Tailwind | Eight themes, a brand kit, changes previewed live |
| Stripe | Checkout, listing plans, subscriptions, webhooks, refunds ledger |
| Google sign-in | One click, verified email, password reset |
| Email | Any SMTP, 28 emails, campaigns, send log |
| reCAPTCHA | Or Cloudflare Turnstile, chosen form by form |
| Claude | Rewrites descriptions, writes selling points |
| Google Places | Scrape businesses by city, import-ready CSV |
| Geocoding | OpenCage, map embeds, directions |
| PostgreSQL | Or SQLite, 58 migrations |
| Docker + nginx | HTTPS, multi-site deploy, nightly backups, a backup before each update |
| Telegram | Alerts, approve listings from your phone |
| Google Analytics | GA4 or Tag Manager, AdSense slots |

And the rest: sitemap and robots, LocalBusiness JSON-LD, OG tags, rate limits, CSRF, legal pages, branded error pages.

## The guides

Every guide was written from the code and checked on a fresh copy of each release. All of them are free to read.

**Start here**
[What Local Lab is](https://directorylab.io/docs/local-lab/what-is-local-lab) ·
[Install](https://directorylab.io/docs/local-lab/install) ·
[Admin tour](https://directorylab.io/docs/local-lab/admin-tour) ·
[Make it your niche](https://directorylab.io/docs/local-lab/make-it-your-niche) ·
[The owner's side](https://directorylab.io/docs/local-lab/the-owner-side)

**Design your site**
[Customize and themes](https://directorylab.io/docs/local-lab/customize-and-themes) ·
[Pages](https://directorylab.io/docs/local-lab/pages) ·
[Homepage and footer](https://directorylab.io/docs/local-lab/homepage-and-footer)

**Fill the directory**
[The data pipeline](https://directorylab.io/docs/local-lab/data-pipeline) ·
[Google Places](https://directorylab.io/docs/local-lab/google-places-scraper) ·
[Claude clean-up](https://directorylab.io/docs/local-lab/claude-clean-up) ·
[Import a CSV](https://directorylab.io/docs/local-lab/import-csv) ·
[Cities and map pins](https://directorylab.io/docs/local-lab/cities-and-geocoding) ·
[Listings and claims](https://directorylab.io/docs/local-lab/listings-and-claims) ·
[Claims](https://directorylab.io/docs/local-lab/claims) ·
[Certifications](https://directorylab.io/docs/local-lab/certifications)

**Earn**
[Connect Stripe](https://directorylab.io/docs/local-lab/stripe-setup) ·
[Plans and enquiries](https://directorylab.io/docs/local-lab/plans-and-enquiries) ·
[Featured listings](https://directorylab.io/docs/local-lab/featured-listings) ·
[Sell leads](https://directorylab.io/docs/local-lab/sell-leads) ·
[Ads](https://directorylab.io/docs/local-lab/ads)

**Grow**
[SEO](https://directorylab.io/docs/local-lab/seo) ·
[Best Of lists](https://directorylab.io/docs/local-lab/best-of) ·
[State, brand and definition pages](https://directorylab.io/docs/local-lab/states-brands-and-definitions) ·
[Email and campaigns](https://directorylab.io/docs/local-lab/email-campaigns) ·
[Cold outreach](https://directorylab.io/docs/local-lab/cold-outreach) ·
[Telegram and sign-in](https://directorylab.io/docs/local-lab/telegram-and-sign-in) ·
[Analytics](https://directorylab.io/docs/local-lab/analytics)

**Go live**
[Deploy](https://directorylab.io/docs/local-lab/deploy) ·
[On Hetzner](https://directorylab.io/docs/local-lab/host-on-hetzner) ·
[On DigitalOcean](https://directorylab.io/docs/local-lab/host-on-digitalocean) ·
[On PythonAnywhere](https://directorylab.io/docs/local-lab/host-on-pythonanywhere) ·
[Domains and HTTPS](https://directorylab.io/docs/local-lab/domains-and-https) ·
[Backups and PostgreSQL](https://directorylab.io/docs/local-lab/backups-and-postgresql)

**Keep it running**
[Updating](https://directorylab.io/docs/local-lab/updating) ·
[Health check and demo mode](https://directorylab.io/docs/local-lab/health-and-demo-mode) ·
[Spam protection](https://directorylab.io/docs/local-lab/spam-protection) ·
[Troubleshooting](https://directorylab.io/docs/local-lab/troubleshooting)

**Reference**
[Settings reference](https://directorylab.io/docs/local-lab/settings-reference) ·
[Glossary](https://directorylab.io/docs/local-lab/glossary) ·
[Upgrading from 1.x](https://directorylab.io/docs/local-lab/upgrading-from-1x) ·
[Changelog](https://directorylab.io/docs/local-lab/changelog)

## Built with it

[mobiledetailing.io](https://mobiledetailing.io), mobile car detailers across the US ·
[usalocksmith.io](https://usalocksmith.io), a US locksmith directory ·
[windowcleaners.io](https://www.windowcleaners.io), window cleaning companies by city ·
[usaroofers.io](https://usaroofers.io), roofing contractors across the US ·
[poolcleaners.io](https://poolcleaners.io), pool cleaning and maintenance services

## Tiers

- **Starter.** Just the code: the full source as a download, every revenue stream, unlimited sites you own, and the documentation. No updates and no support.
- **Professional.** Everything in Starter, plus the private GitHub repository, updates for life by git pull, the buyers' community and email support.
- **Enterprise.** Everything in Professional, plus the tooling for running a portfolio of sites, priority support and a 30 minute one-to-one setup call.

What each tier adds for this kit, and the prices, are on the [kit page](https://directorylab.io/local-lab#tiers).
