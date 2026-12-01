# Pawsome Pet Care – test website (Pet Service)

A small static website for a **fictional** business, used to test the **SEO Strategy** module of Reppoo for the
**Pet Service** industry. The business, people, phone number and address are made up.

- Live site: https://sunny-kanlas.github.io/test-website-pet-service/
- Industry template: `Pet_Services_SEO_Strategy_Bible.xlsx`
- Business schema type: `VeterinaryCare`

## Pages

The pages follow the columns of the "SEO Page Checklist" tab of the industry workbook.

| Page | URL | Checklist column |
|---|---|---|
| Home | `index.html` | Homepage |
| About | `about.html` | About / Our Story |
| Vet care | `veterinary-care.html` | Veterinary Care |
| Grooming | `grooming-spa.html` | Grooming & Spa |
| Boarding | `boarding-daycare.html` | Boarding & Daycare |
| Training | `training.html` | Training |
| Prices | `pricing.html` | Pricing |
| Book | `book-now.html` | Book Now |
| Contact | `contact.html` | Contact |
| Blog | `blog.html` | Blog (template) |

Also on the site: `thank-you.html` (form landing page, `noindex`), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Gaps left on purpose

The site is good but not perfect, so the SEO checks have something to find:

- `training.html` has no meta description.
- The main menu links to `book.html`, an old URL that redirects (meta refresh) to `book-now.html`.
- `pricing.html` shows an FAQ but has no FAQPage schema.
- No GA4 / Google Tag Manager code on any page.

## Host it

GitHub Pages, deploy from branch `main`, folder `/ (root)`. Plain HTML and CSS, no build step.
