# Helix Peptide Lab — Full Build Instructions

## OVERVIEW
Build a complete 11ty static site for HelixPeptideLab.com — a research-grade peptide e-commerce site.
Style: Match https://aminopharm-site.vercel.app/ (clean, dark medical aesthetic with gradient accents).
Also reference dwellpaint.com for layout inspiration.

## TECH STACK
- **11ty (Eleventy)** static site generator
- **Stripe Checkout** for payments (client-side redirect to Stripe hosted checkout)
- **Vanilla CSS** (no frameworks — custom CSS matching the Amino Pharm dark theme)
- **No emojis on the website** — use SVG icons or nothing
- Deploy to **Vercel** (add vercel.json)

## DESIGN DIRECTION (Amino Pharm Style)
- Dark background (#0a0f1a or similar deep navy/black)
- Gradient accents (blue-to-purple or teal-to-blue)
- Clean sans-serif typography (Inter or similar)
- Card-based product layout with hover effects
- Trust badges row (99%+ Purity, COA Verified, Made in USA, Fast Shipping)
- Professional, medical/scientific feel
- Mobile-first responsive

## SITE STRUCTURE
```
src/
  _data/
    products.json          # All products with Stripe price IDs (placeholder)
    site.json              # Site metadata
  _includes/
    layouts/
      base.njk             # Base HTML layout
      product.njk          # Product page layout
    partials/
      header.njk
      footer.njk
      product-card.njk
  pages/
    index.njk              # Homepage
    products.njk           # All products grid
    about.njk              # About page
    research/
      best-peptides-for-healing-2026.njk  # AEO answer hub
    legal/
      terms.njk
      privacy.njk
      research-use-policy.njk
      shipping-policy.njk
    contact.njk
  products/                # Individual product pages (generated from data)
    products.njk           # Template using pagination from products.json
  css/
    style.css              # Main stylesheet
  js/
    cart.js                # Shopping cart (localStorage + Stripe Checkout redirect)
    main.js
  images/                  # Placeholder directory
.eleventy.js
package.json
vercel.json
```

## PRODUCTS DATA (products.json)
Include ALL of these with exact pricing:

### Individual Products:
| Product | Price | Category | Description |
|---------|-------|----------|-------------|
| BPC-157 | $73 | Recovery | Body Protection Compound for tissue repair research |
| TB-500 | $73 | Recovery | Thymosin Beta-4 fragment for regenerative studies |
| GHK-Cu | $83 | Anti-Aging | Copper peptide for wound healing and collagen synthesis |
| Semaglutide | $70 | Metabolic | GLP-1 receptor agonist for metabolic research |
| GLP-1 (S) | $115 | Metabolic | Natural GLP-1 peptide research compound |
| GLP-2 (T) 10mg | $125 | Metabolic | Intestinal health research peptide |
| GLP-2 (T) 30mg | $250 | Metabolic | Extended intestinal research peptide |
| GLP-3 (R) | $121 | Metabolic | Metabolic enhancement research compound |
| Ipamorelin | $73 | Growth | Growth hormone releasing peptide |
| Tesamorelin | $115 | Growth | GH stimulation and body composition research |
| MOTS-C | $67 | Longevity | Mitochondrial-derived peptide for cellular research |
| NAD+ | $93 | Longevity | Cellular energy and aging research |
| Glutathione | $83 | Longevity | Master antioxidant for detoxification research |

### 3-Packs:
| Bundle | Price | Contains |
|--------|-------|----------|
| BPC-157 3-Pack | $184 | 3x BPC-157 (Save $35) |
| GLP-2 (T) 3-Pack | $313 | 3x GLP-2 10mg (Save $62) |
| GLP-3 (R) 3-Pack | $313 | 3x GLP-3 (Save $50) |

### Starter Kits:
| Kit | Price | Contains |
|-----|-------|----------|
| Healing Research Kit | $229 | BPC-157 + TB-500 + GHK-Cu |
| Weight Management Kit | $305 | Semaglutide + GLP-1 + GLP-2 10mg (Save $5) |
| Complete Research Suite | $567 | Top 8 peptides (Save $20) |

## SHOPPING CART (cart.js)
- localStorage-based cart
- Add to cart buttons on product pages and product grid
- Cart icon in header with item count badge
- Cart drawer/page showing items, quantities, totals
- "Checkout" button redirects to Stripe Checkout (use placeholder Stripe publishable key: pk_test_PLACEHOLDER)
- Free shipping over $200, $15 standard, $35 express
- Show shipping cost in cart

## STRIPE INTEGRATION
- Use Stripe Checkout (client-side redirect mode)
- Each product in products.json should have a `stripePriceId` field (use "price_PLACEHOLDER_productname" format)
- Checkout button calls Stripe.redirectToCheckout with line items from cart
- Include stripe.js CDN script

## AEO / SEO REQUIREMENTS
- Dynamic sitemap using collections.all
- Organization + LocalBusiness schema in head
- FAQPage schema on service/product pages
- BreadcrumbList schema on all pages
- Open Graph + Twitter Card meta tags
- Proper title tags and meta descriptions on every page
- .well-known/peptides.json file for machine-readable catalog

## COMPLIANCE
Every page must include a research-use disclaimer in the footer:
"All peptides are sold for laboratory research purposes only. Not intended for human or animal consumption. Must be 18+ and engaged in legitimate research activities."

## HOMEPAGE SECTIONS
1. Hero: Bold headline + subtext + CTA button, gradient background
2. Trust badges row (99%+ Purity, COA Verified, Made in USA, Fast Shipping, GMP Certified)
3. Featured products grid (BPC-157, TB-500, Semaglutide, GHK-Cu, Ipamorelin, NAD+)
4. "The Science" section (HPLC testing, COA, GMP protocols) — match Amino Pharm style
5. About section with stats (Orders Shipped, Average Purity, Researchers Served, COAs Published)
6. Testimonials (use placeholder researcher names)
7. CTA section

## FOOTER
- GullStack footer credit
- Navigation links
- Contact: support@helixpeptidelab.com
- Research use disclaimer
- Copyright 2026

## ANSWER HUB PAGE (research/best-peptides-for-healing-2026)
- Long-form guide (~2000 words)
- Structured with H2/H3 headers for each peptide
- FAQ section with FAQPage schema
- Internal links to product pages
- Comparison table
- "Last updated" date
- Author attribution for E-E-A-T

## GIT
After building everything:
- git add -A
- git commit -m "Bot Melvin: Initial Helix Peptide Lab site - 11ty + Stripe + AEO"
- git push origin main

