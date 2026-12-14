# Local Business Schema Templates

Ready-to-use **JSON-LD structured data** for local service businesses. Copy a template, replace the example values, and add it to your website so Google understands **what you do, where you are, and which areas you serve**.

Maintained by [Samina Gullfam](https://www.linkedin.com/in/samina-gullfam), founder of [SEO In Boots](https://seoinboots.com/), a local SEO consultancy.

## Templates

| File | Schema type | Use it for |
|---|---|---|
| [`roofing-contractor.json`](templates/roofing-contractor.json) | `RoofingContractor` | Roofers, roof plumbers, gutter specialists |
| [`plumber.json`](templates/plumber.json) | `Plumber` | Plumbers, drain and hot water specialists |
| [`hvac-business.json`](templates/hvac-business.json) | `HVACBusiness` | Heating, cooling and air conditioning |
| [`dentist.json`](templates/dentist.json) | `Dentist` | Dental clinics |
| [`service-area-business.json`](templates/service-area-business.json) | `HomeAndConstructionBusiness` | Mobile trades with no public shopfront (no street address shown) |

## How to use

1. Copy the template that matches your business.
2. Replace every example value: name, URL, phone, address, coordinates, suburbs, services, opening hours and social links.
3. Wrap it in a script tag and place it in the `<head>` (or anywhere in the body) of your homepage:

```html
<script type="application/ld+json">
{ ...your edited template... }
</script>
```

4. Test it with Google's [Rich Results Test](https://search.google.com/test/rich-results) and the [Schema Markup Validator](https://validator.schema.org/).

## Rules that keep schema helpful (not harmful)

- **Match your Google Business Profile exactly.** Name, address and phone must be identical everywhere (NAP consistency).
- **Only mark up what is on the page.** Don't add services, reviews or hours that visitors can't see.
- **Service-area businesses:** if you hide your address on Google Business Profile, use `service-area-business.json` and leave out the street address.
- **Use real coordinates.** Get them by right-clicking your location in Google Maps.
- **One business, one `@id`.** Reuse the same `@id` if you reference the business from other pages.
- **WordPress users:** check your SEO plugin (Yoast, Rank Math) first so you don't output two conflicting LocalBusiness blocks.

## Common mistakes found in local business audits

- Only `WebSite` or `Organization` schema, with no LocalBusiness type at all
- Page titles that target the wrong city (e.g. "Melbourne" for a Geelong business)
- No suburb or service-area names anywhere on the site
- Phone number not marked up as a tap-to-call link on mobile
- Default CMS pages left live (WordPress "Sample Page", Wix placeholder pages)

## Need help?

Want this set up and checked as part of a full local SEO audit? Contact me at [seoinboots.com](https://seoinboots.com/).

## License

MIT. Free to use, copy and modify.
