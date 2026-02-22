# CLAUDE.md — Kitsilano Physiotherapy Website Redesign

## Project Overview
Redesign of kitsilanophysio.com homepage using a dark, premium glassmorphism aesthetic inspired by Myodetox.com. Single-page site with an integrated multi-step JaneApp booking drawer.

## Tech Stack
- **HTML** single-file (index.html)
- **Tailwind CSS** via CDN
- **Alpine.js 3.x** via CDN (drawer state, transitions)
- **Fonts:** Inter (body) + Playfair Display (headings) via Google Fonts
- **Booking:** JaneApp at https://kitsilanophysio.janeapp.com/
- **Deployment target:** Vercel (static)

## Design System

### Colors (Tailwind config)
- `kitsNavy: #0D1B2A` — primary dark background
- `activeTeal: #00A896` — CTA buttons, accents, marquee text
- `matteStone: #F4F4F9` — light background
- `cedarBlack: #1E1E24` — footer, deep dark sections
- `driftwood: #EAE0D5` — warm neutral card bg

### Typography
- Headings: Playfair Display (serif), italic accents
- Body: Inter (sans-serif), light/regular weight
- Tracking: wide on uppercase labels, normal on body

### UI Patterns
- Glassmorphism navbar (blur + semi-transparent navy)
- Full-height immersive hero with gradient overlay
- Continuous marquee ticker (CSS keyframe, no JS)
- Split-screen hover-reveal sections
- Bento grid with mixed card sizes (2-col span + single cards)
- Rounded-full pill buttons for CTAs
- Slide-out drawer from right (Alpine.js transitions)

## Real Brand Data

### Business Info
- **Name:** Kitsilano Physiotherapy
- **Address:** Suite 306, 2902 West Broadway, Vancouver, BC V6K 2G8
- **Phone:** (604) 731-7319
- **Hours:** Mon 7am-7pm, Tue-Thu 8am-7pm, Fri 7am-6pm, Sat 8:30am-3:30pm
- **Est.:** 1979 (45+ years)
- **Logo:** https://www.kitsilanophysio.com/wp-content/uploads/2025/06/logo-new-1.jpg
- **30yr Seal:** Also on their site (bright green badge)

### Brand Colors (from actual logo — NOT used in current design, kept for reference)
- Primary green: #78B035
- Dark charcoal: #404040
- Award burgundy: #801010

### Awards
- Consumer's Choice Award 2023, 2024, 2025
- CityTV Featured Clinic
- Direct Billing Available

## JaneApp Team Data (REAL — extracted from live JaneApp)

### Physiotherapists (8)

| Name | Credentials | Staff ID | Specialties | Photo URL |
|------|------------|----------|-------------|-----------|
| Justin Kim | MScPT | 54 | Sports, Manual Therapy, IMS | `assets-jane-cac1-23.janeapp.net/pub/...Justin%20Kim.jpg` |
| Bade Ologunde | MPT, BKin | 77 | Return to Sport, Knee/Ankle, Neck/Back | `assets-jane-cac1-23.janeapp.net/pub/...bade%2011.png` |
| Paul Chang | DPT | 3 | Manual Therapy, TMJ, Acupuncture | `assets-jane-cac1-23.janeapp.net/pub/...Paul%202.jpg` |
| Gail Mattuck | B.M.R. (P.T.) | 4 | Posture, Shoulder, MVA (since 1998) | `assets-jane-cac1-23.janeapp.net/pub/...Gail%20Edited%202-3.jpg` |
| Greg Cugnet | MScPT | 42 | IMS Level 1&2, Running, Back/Hip/Knee, BFR | `assets-jane-cac1-23.janeapp.net/pub/...Greg%203.jpg` |
| Sarah Leong | MPT | 5 | Pelvic Health, Sports Taping, Neuro | `assets-jane-cac1-23.janeapp.net/pub/...Sarah%20Edited-3.jpg` |
| Parmis Atashzay | MScPT | 65 | Vestibular Rehab (certified), IMS, TMJ, BPPV | `assets-jane-cac1-23.janeapp.net/pub/...Parmis%20400x380.jpg` |
| Shirley Estey | MPT, CAFCI, CGIMS | 2 | Manual Therapy Level 3, IMS, Vestibular, Chronic Pain (10+ yrs) | `assets-jane-cac1-23.janeapp.net/pub/...Shirley%20Edited%20BG%20400x380.jpg` |

### Other Practitioners (2)

| Name | Credentials | Staff ID | Specialties | Photo URL |
|------|------------|----------|-------------|-----------|
| Christine Wang | R.Ac | 63 | TCM Acupuncture, Cosmetic Acupuncture, Herbal Medicine | `assets-jane-cac1-23.janeapp.net/pub/...Christine%202.jpg` |
| Angela Gray | RMT | 61 | Massage Therapy, Manual Lymphatic Drainage | (no photo — use initials avatar AG) |

### JaneApp Deep Links
- Practitioner booking: `https://kitsilanophysio.janeapp.com/#/staff_member/{ID}`
- Service booking: `https://kitsilanophysio.janeapp.com/#/{service-slug}`

### JaneApp Services (12 categories with URL slugs)
1. `physiotherapy` — Physiotherapy (all 8 physios)
2. `shockwave-therapy` — Shockwave Therapy (all 8 physios)
3. `vestibular-rehabilitation` — Vestibular Rehab (Parmis, Shirley)
4. `intramuscular-stimulation-ims` — IMS / Dry Needling (Justin, Greg, Sarah, Parmis, Shirley)
5. `pelvic-health-physiotherapy-women-s-health` — Pelvic Health (Sarah only)
6. `spinal-decompression` — Spinal Decompression (all 8 physios)
7. `icbc-physiotherapy` — ICBC Motor Vehicle (all 8 physios)
8. `worksafebc-physiotherapy` — WorkSafe BC (all 8 physios)
9. `massage-therapy` — Massage Therapy (Angela)
10. `traditional-chinese-medicine-tcm-acupuncture` — TCM Acupuncture (Christine)
11. `cosmetic-acupuncture` — Cosmetic Acupuncture (Christine)
12. `temporo-mandibular-joints-tmj` — TMJ (Paul, Parmis, Shirley)

### Pricing (reference)
- Initial Assessment 30min: $100 | 60min: $190
- Subsequent Visit 30min: $100 | 60min: $190
- Senior/Student: $90/30min, $180/60min
- Shockwave: $105
- ICBC/WorkSafe: Covered by claim

## Page Structure (current)

1. **Glassmorphism Nav** — fixed, blurred navy bg, teal "Book Now" pill
2. **Full-screen Hero** — "Mastery in Motion." headline, Unsplash bg, teal CTA
3. **Marquee Ticker** — continuous scroll, teal on dark
4. **Split-screen Demographic** — "Athletes & Professionals" | "Aging Healthily" with hover reveals
5. **Bento Services Grid** — Manual Therapy (large), IMS, Shockwave + "View All 15"
6. **Footer CTA** — "Your body isn't waiting." with inline service selector → drawer
7. **Booking Drawer** — 3-step Alpine.js slide-out:
   - Step 1: New vs Returning patient fork
   - Step 2A (Returning): Practitioner cards with photos → JaneApp deep link (new tab)
   - Step 2B (New): Service dropdown → "Find Next Available Time" → JaneApp deep link (new tab)

## TODO / Future Enhancements
- [ ] Replace Unsplash stock photos with real clinic/Vancouver photography
- [ ] Add "Our Team" section to main page (grid of practitioner cards)
- [ ] Add Google Reviews / rating badge
- [ ] Mobile hamburger menu (currently mobile just shows Book Now)
- [ ] SEO: structured data (LocalBusiness schema)
- [ ] Analytics: GA4 + conversion tracking on JaneApp clicks
- [ ] Consider adding real logo image to nav instead of text wordmark
