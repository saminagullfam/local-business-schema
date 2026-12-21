# Local SEO Audit Checklist

A practical checklist for auditing a local service business website (roofers, plumbers, HVAC, dentists and similar). Each item comes from real audits of small business sites.

Use it together with the [schema templates](templates/) in this repo.

## 1. Google Business Profile

- [ ] Primary category matches the main service (e.g. *Roofing contractor*, not *Plumber*)
- [ ] Website link works (no 404 or "site not found")
- [ ] Name, address and phone (NAP) match the website exactly
- [ ] Service areas listed (suburbs or towns actually served)
- [ ] Recent photos of real work, not only stock images
- [ ] Reviews answered, including negative ones

## 2. Page titles and headings

- [ ] Homepage title names the service **and** the city (not a CMS default like "Home - Business Name")
- [ ] Title targets the city where the business ranks on Google Maps, not a different city
- [ ] Every important page has exactly one H1 that says what the page is about
- [ ] Meta descriptions mention the service and area and stay under ~160 characters

## 3. Local relevance

- [ ] Main city and nearby suburbs are mentioned naturally in page content
- [ ] Separate pages for key services (repairs, replacement, restoration...)
- [ ] Location or service-area pages with unique content, not copy-paste
- [ ] Contact page shows full NAP and an embedded map

## 4. Structured data

- [ ] LocalBusiness (or a specific type such as `RoofingContractor`, `Plumber`, `Dentist`) schema on the homepage
- [ ] Schema NAP matches the Google Business Profile
- [ ] `areaServed`, `openingHoursSpecification` and `sameAs` filled in
- [ ] Only one LocalBusiness block (watch for duplicates from SEO plugins)
- [ ] Validated with Google's Rich Results Test

## 5. Technical basics

- [ ] `robots.txt` exists and points to the sitemap
- [ ] XML sitemap lists only real, indexable pages
- [ ] No template or placeholder pages live (WordPress "Sample Page", Wix "This is a Title" pages)
- [ ] No important pages returning 404 (check old URLs after renames)
- [ ] Canonical tags point to the correct page
- [ ] Mobile page loads in under ~2.5 s (check Largest Contentful Paint in PageSpeed Insights)
- [ ] Images compressed, with width and height set

## 6. Conversions

- [ ] Phone number is a tap-to-call link (`tel:`) on mobile
- [ ] Contact form actually sends (not a `mailto:` link that triggers browser warnings)
- [ ] Clear call to action above the fold
- [ ] Images have descriptive alt text

## 7. Competitor check

- [ ] Note the top 3 Google Maps results for "[service] [city]"
- [ ] Compare review counts, categories and number of service/suburb pages
- [ ] List what the top 3 have that this site is missing

---

Maintained by [Samina Gulfam](https://www.linkedin.com/in/samina-gullfam), [SEO In Boots](https://seoinboots.com/). Free to use under the MIT license.
