==============================================================
 AKASH MULTISPECIALITY HOSPITAL - WEBSITE (PRODUCTION BUILD)
==============================================================

A fast, responsive marketing and information website for Akash
Multispeciality Hospital, Bhimrad-Althan Road, Surat, Gujarat.

This package is the compiled production build, ready to upload
to Hostinger shared hosting (or any Apache static host). It is
a single-page app (SPA): there is no server code and no database.


--------------------------------------------------------------
 1. DESCRIPTION
--------------------------------------------------------------

The site presents the hospital's services to patients and lets
them reach the hospital quickly: emergency call numbers,
doctor contacts, department and treatment details, health
checkup packages, a location map, and a link to online
appointment booking.

Pages (client-side routes)
  /                  Home (hero, stats, featured departments,
                     ICU / OT highlights, chairman's message)
  /about             About, vision and values
  /departments       All departments
  /treatments        Treatments grouped by specialty
  /doctors           Doctor profiles with direct call links
  /facilities        ICU, modular OT, digital diagnostics,
                     cashless insurance, patient rooms
  /health-packages   Preventive checkup packages with pricing
  /gallery           Photo gallery
  /testimonials      Patient reviews
  /blog              Health articles
  /faq               Frequently asked questions
  /contact           Address, phones, email, hours, Google Map

Key features
  - 24x7 emergency number with tap-to-call
  - Floating WhatsApp button
  - "Book Appointment" buttons linking to the online booking app
  - Embedded Google Map of the hospital
  - Per-page SEO titles and meta descriptions
  - Mobile-first responsive layout


--------------------------------------------------------------
 2. TECH STACK
--------------------------------------------------------------

  - React 19 (single-page app)
  - Vite (build tool, hashed asset filenames)
  - Tailwind CSS
  - Wouter (client-side routing)
  - Radix UI primitives, Lucide icons
  - Google Fonts (Inter, Plus Jakarta Sans, Outfit)

Note: this zip contains only the built output. The original
source project (src/, package.json, etc.) is not included.
To change page content, edit the source project and rebuild.


--------------------------------------------------------------
 3. PACKAGE CONTENTS
--------------------------------------------------------------

  index.html     App entry point, meta tags, font links
  .htaccess      Apache config: SPA routing, caching, gzip
  robots.txt     Allows all search engine crawlers
  favicon.svg    Site icon
  assets/        Hashed JS bundle, CSS bundle, and images
                 (hero, ICU, OT, cardiology, patient care,
                 hospital logo)

Total size is roughly 2.2 MB.


--------------------------------------------------------------
 4. DEPLOYING TO HOSTINGER
--------------------------------------------------------------

  1. Log in to hPanel and open File Manager for your domain.
  2. Go to public_html/ (remove any default index.php or
     default.php placeholder first).
  3. Upload the zip and extract it so that index.html,
     .htaccess, robots.txt, favicon.svg and the assets/
     folder sit directly inside public_html/ (not inside a
     sub-folder).
  4. Make sure the hidden file .htaccess is present. Turn on
     "Show hidden files" in File Manager if you can't see it.
  5. Enable SSL (free Let's Encrypt in hPanel) and force HTTPS.
  6. Open your domain and test a deep link such as
     /doctors or /contact directly. If it loads, the SPA
     rewrite rules are working.

Deploying in a sub-folder (e.g. example.com/hospital/)?
This build uses absolute paths (/assets/..., /favicon.svg) and
RewriteBase /, so it must be served from the domain root. A
sub-folder deployment requires rebuilding with a different base
path.


--------------------------------------------------------------
 5. HOW .htaccess WORKS
--------------------------------------------------------------

  - Rewrite: any URL that is not a real file or folder is
    served index.html, so refreshing or sharing a link to
    /about, /faq, etc. does not return a 404.
  - Caching: CSS, JS, JPG, PNG and SVG are cached for 1 year
    (safe because filenames are content-hashed). HTML is never
    cached, so updates show immediately.
  - Compression: gzip for HTML, CSS, JS, JSON and SVG.


--------------------------------------------------------------
 6. UPDATING THE SITE
--------------------------------------------------------------

  1. Make changes in the source project and run the build.
  2. Delete the old assets/ folder on the server (filenames
     change on every build).
  3. Upload the new index.html and assets/ folder.


--------------------------------------------------------------
 7. CONTENT YOU SHOULD REVIEW BEFORE GOING LIVE
--------------------------------------------------------------

  - index.html still has the placeholder meta description:
    "built on Replit. Update this description to reflect the
    app." Replace it (and the og:/twitter: descriptions) with
    real text, for example:
    "Akash Multispeciality Hospital, Surat: 24x7 emergency
    care, 12+ specialties, expert doctors, ICU, modular OT and
    health checkup packages."
  - The chairman's message on the home page shows the
    placeholder name "Dr. [Name]". Replace it with the real
    name.
  - favicon.svg is currently a plain orange square. Consider
    replacing it with the hospital logo mark.
  - The CSS imports Google Fonts at runtime, so visitors need
    internet access to see the intended fonts.
  - Online booking links point to a Replit-hosted app
    (medi-book--fenilbpatel2310.replit.app). Move it to a
    stable domain or subdomain for production.
  - Confirm prices, doctor details, phone numbers, testimonials
    and blog dates are current and approved by the hospital.
  - Add a sitemap.xml and reference it in robots.txt for
    better SEO.


--------------------------------------------------------------
 8. CONTACT DETAILS SHOWN ON THE SITE
--------------------------------------------------------------

  Address : 3rd Floor, Square One Commercial,
            Bhimrad-Althan Road, Near Dhiraj Sons,
            Surat, Gujarat 395007
  Phone   : +91 90999 30507 (24x7 emergency)
  Email   : info@akash-hospital.com
  Facebook: facebook.com/aakashhospital
  Instagram: instagram.com/akashmultispecialityhospital


--------------------------------------------------------------
 9. LICENSE / OWNERSHIP
--------------------------------------------------------------

  All content, branding and images belong to Akash
  Multispeciality Hospital. Do not reuse without permission.

==============================================================
