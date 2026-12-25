# Ramesh Choudhary – fact check and visibility plan

Prepared 7 Nov 2026. Internal document: `.vercelignore` keeps it off the deployed site.


## 0. Update, 7 Nov 2026: new sources the client supplied

| Source | What it adds | How much weight it carries |
|---|---|---|
| *Virasat Bhi Vikas Bhi: Rajasthan's Global Icons*, Rajasthan Foundation (Govt. of Rajasthan) / Maneesh Media, 28 Oct 2025, ISBN 978-81-990726-1-9, pp. 128–129 | Born in **Nadol, Pali, Rajasthan**; "at 45" in 2025, so born about 1980; grandfather was a freedom fighter; MR Surya Social Foundation; the awards list (2017–2025) | Government-backed book with an ISBN, so it is citable. The profile text was most likely supplied by the subject, so Wikipedia editors may treat it as semi-independent. |
| *Forbes India*, 15 May 2026, p. 45 | Moved to Pune at 17; worked as a cleaner, shop assistant and technician; "Nation First"; the foundation's work | **Marked "BRAND CONNECT"**, which is paid promotional content. The site labels it honestly. **It does not count toward Wikipedia notability**, and calling it "featured in Forbes" without the label would be misleading. |
| TradeFlock magazine PDF, Vol. 26 Issue 01, 15 Nov 2023 | Confirms the print issue and date of the "10 Best Leaders" feature | A nomination-style list, so it carries low weight. |
| Event photos (Customer Loyalty Awards, Raaga Palace) and the Surya logo | Used for the hero portrait, the gallery and the OG image | The client provided them and confirms the right to use them. |

The awards come from the Rajasthan Foundation book's list, which the subject most likely supplied. Before pitching to Wikipedia, collect proof of each one: a newspaper report, a photo of the certificate, or the organiser's post. Lokmat's Marudhar Samman and the Pimpri-Chinchwad/Pune Achievers Awards were probably covered by Lokmat or Sakal at the time. Those news clippings would be the most valuable sources you could find.

Still needed: exact date of birth, if he wants it public.


## 0a. Update, 11 Dec 2026: re-verification

**Fresh web search (English and Hindi):** no new independent coverage found. No Lokmat, Sakal, Times of India, Punekar News or trade-press report of any of his awards turned up. Notability for Wikipedia is unchanged: not yet met.

**New registry facts (via Tofler / Qorpiq / Paperli aggregators; confirm on mca.gov.in):**
- Ramesh Gheesaram Choudhary, **DIN 06696028**.
- **MR Surya Social Foundation**, CIN U85300PN2020NPL196723, incorporated **10 Dec 2020**, Chinchwad, Pune. Directors: Ramesh and Meena Ramesh Choudhary. Now on the site and in the JSON-LD.
- **Surya Eco Electronics Appliances Pvt Ltd**, CIN U32204PN2014PTC150779, incorporated 26 Feb 2014 (manufacturing). He is a director. This explains the "Surya Eco Electronics" Crunchbase snippet listed under section 2. Not added to the site; ask the client what it does first.
- **MR Surya India Pvt Ltd**, CIN U47590PN2024PTC234381, incorporated 20 Sep 2024 (retail). He is listed as a *former* director. Not added.
- Other directors on the group companies include Govind and Ranjeet Peetharam Choudhary and Harshita Ramesh Choudhary. Family relationships are unsourced, so none are on the site.

**Corrections made on the site:**
- The book profile is on **pp. 128–129** (one spread; the contents page lists p. 128). It was cited as p. 129.
- Forbes India piece is now labelled "sponsored" wherever it appears. The issue itself says Brand Connect pages "are equivalent to paid-for advertisements".
- JSON-LD: removed an invalid `founder` property from the Person (schema.org has no such property on Person; the Organization's `founder` already makes the link). The foundation is now its own node with its CIN, linked by `memberOf`. Added the Surya Electronics YouTube channel to the company `sameAs`. LinkedIn URL normalised to `www.linkedin.com`.

**Verified against sources:** MyNation (13 Nov 2024, Ishwi Singh, not labelled sponsored) supports childhood, Pawan Electronics, ₹1,500, 2001, 200 sq ft, ₹1 Cr, ₹300 Cr (2024), Bajaj Finance, IIM-A EMBA. TradeFlock supports 2 helpers, 1 lakh sq ft, 300+ staff, ₹300 Cr, school in grandfather's name, 15 years. TradeFlock still says 11 stores; the store locator lists 13. The quotations on the site all appear on the earlier profile (ramesh-choudhary.vercel.app, home, /about and /journey).

**Problem found:** the earlier profile at ramesh-choudhary.vercel.app is still live. It says 11 stores and repeats the unsourced "Kenstar" award. Two official-looking sites with different facts confuse Google. Redirect it (301) to the new site, or update it to match.


## 0b. Client edits, 25 Dec 2026

- All marriage and wife details removed from the page at the client's request (childhood marriage, first wife, IIM-A EMBA line, father-in-law loan, now "borrowed capital" per Forbes). Chapter 2 rewritten as "Finding discipline". Quick facts now show "Marital status: Married" (client-supplied, no published source).
- Tax quote removed at the client's request. The quote band now uses a line from the TradeFlock interview: "I embarked on this journey with a singular goal: to empower as many people as possible."
- **Hadapsar showroom added on the client's instruction (14 showrooms).** It is not on suryaelectronics.in/ourstores yet, and no street address has been supplied. Add the address and update the store locator so the two sources agree.
- "Thermax Chowk" is the existing Chinchwad flagship (Kasturi Plaza, GP 56, Thermax Chowk). It is now labelled "Chinchwad (Thermax Chowk)". If the client meant a *second* store at Thermax Chowk, add it once the address is known.
- DIN 06696028 and a Companies table (4 companies, from registry aggregators) are now on the page and in the JSON-LD.

## 1. What is verified, and how well

| Claim | Status | Source |
|---|---|---|
| Director of Mr Surya Electronics India Pvt Ltd (CIN U74999PN2017PTC174042), appointed 28 Dec 2017, listed as "Ramesh Gheesaram Choudhary" | **Registry data** (via aggregators Tofler / TheCompanyCheck). Confirm on mca.gov.in | Registry |
| Company incorporated 28 Dec 2017, RoC Pune, registered at Kasturi Plaza, Thermax Chowk, Chinchwad, Pune 411039; formerly "Mr Surya Eletromart Ind Pvt Ltd" | Registry data | Registry |
| Surya Electronics founded 2001 from a 200 sq ft shop | Consistent across MyNation, TradeFlock, Hashtechy, own site. **All trace back to his own account.** | [2][3] |
| ₹1 crore first-year turnover; ₹300 crore turnover in 2024 | Reported by MyNation (Nov 2024). Not independently audited. Registry financials are paywalled. | [2] |
| **13 showrooms** (12 in Pune district + Phaltan, Satara district), confirmed by the client and the official store locator, 7 Nov 2026. Older sources said 11. 300+ staff, ~1 lakh sq ft | Store locator; TradeFlock interview | [3][8] |
| Childhood: cattle herding, 5 km walk, married at 10, addiction at 14, Jain-school hostel, Class 10/12 with grace marks, cycling 50 km/day, Pawan Electronics at ₹1,500/month, father-in-law loan | Self-reported, repeated in MyNation | [2][3] |
| 2008 Bajaj Finance EMI partnership | MyNation | [2] |
| Wife completed Executive MBA at IIM Ahmedabad | MyNation | [2] |
| School set up in grandfather's name | TradeFlock interview only | [3] |

## 2. Left OFF the website (unverified or conflicting)

- **"Kenstar award"** (claimed on the old site). No issuer, year or source found. Add it back only with a link or a photo of the certificate.
- **"Surya Eco Electronics" MD role** (Crunchbase snippet). Not found anywhere else.
- **"₹360 crore"** (title of a Recapio summary of a YouTube video by Himeesh Madaan). The video couldn't be identified, so we kept the sourced ₹300 crore (2024) figure.
- **Spouse's name.** The registry lists a director "Meena Ramesh Choudhary" (appointed 20 Mar 2018). That is probably his wife, but no source says so. Confirm with the family before adding it.
- **Exact date of birth, parents' names.** Birthplace is now sourced (Nadol, Pali). No source found for the rest. These matter most for Wikipedia/Wikidata and the Knowledge Panel. Get them from the family, and ideally in a published interview.
- **"Ramesh Gheesaram Choudhary"** is confirmed as his full name (by the client, 7 Nov 2026). As requested, the page shows only "Ramesh Choudhary". The full name stays only in the hidden JSON-LD `alternateName`, so Google can link him to the company registry record.

## 3. Inconsistencies to fix on the old site and on his profiles

- "23 years" vs "24+ years". Use "since 2001" everywhere instead.
- "Founder & CMD" vs "Chairman & Managing Director" vs Crunchbase "Founder". Pick one title and use it on LinkedIn, Crunchbase and the company website.
- Company name: "Surya Electronics Pvt. Ltd." (old site) vs registry "Mr Surya Electronics India Private Limited". The new site uses the registry name as the legal name.
- Old site says it converted to a company "after 16 years". The registry shows 2017, so 16 years from 2001 is right, but the old site also says "Private Limited — 2017". The two are consistent, so keep 2017.

## 4. About Wikipedia (please read)

A website cannot get someone onto Wikipedia. Wikipedia's notability rule for people (WP:BIO / WP:GNG) requires **significant coverage in multiple reliable, independent, secondary sources**. Today the coverage is:

- MyNation "India Untold" profile: a promotional-style success story, probably weak.
- TradeFlock "10 Best Leaders" list: a nomination/advertising-funded list, which Wikipedia editors generally treat as not independent.
- Crunchbase, LinkedIn, the company website and this site: self-published, so they don't count.

An article created now would very likely be **deleted**. Also, writing or paying for an article about your own client is a conflict of interest, and Wikipedia requires disclosure (WP:COI / WP:PAID). Undisclosed paid editing breaks Wikipedia's terms of use.

What actually moves the needle:
1. Earn real editorial coverage, for example a feature in the Pune edition of the Times of India, Lokmat, Sakal, Pune Mirror, Indian Express Pune, the Economic Times retail section, or YourStory. Journalists cover stories with a hook: the 2001→₹300 Cr growth, the honesty/tax stance, the school.
2. Win awards from recognised bodies (industry associations, brand partners with press releases).
3. Once 3 or more independent articles exist, request an article via **Wikipedia:Articles for creation** with a COI disclosure, and let a volunteer decide.

## 5. Google Knowledge Panel – practical steps

These are in your control:
1. **Deploy this site on a domain he owns** (e.g. rameshchoudhary.in). A custom domain is a stronger entity signal than *.vercel.app. Update the `canonical`, `og:url`, JSON-LD `@id`/`url`, `robots.txt` and `sitemap.xml` to match.
2. **Google Search Console**: verify the domain and submit `sitemap.xml`.
3. **Wikidata**: create an item for *Surya Electronics* (company, CIN, founded 2001, official website), and one for Ramesh Choudhary only if it can cite the registry and the news article. Wikidata's bar is lower than Wikipedia's, but items with no references get deleted. Disclose your connection on the item's talk page. Once an item exists, add its URL to the JSON-LD `sameAs`.
4. **Make every profile say the same thing**: LinkedIn, Crunchbase, the company website "About" page, Facebook, and a Google Business Profile for each store. Use the same name spelling ("Ramesh Choudhary"), title, founding year and a link back to this site.
5. **Link this site from suryaelectronics.in** (About / Founder page) and from his LinkedIn "Website" field.
6. **Add a real photograph** (high-res headshot, licensed for use) as `/ramesh-choudhary.jpg`, and point the JSON-LD `image` to it. Panels usually show a photo.
7. Once a panel appears, he can **claim it** ("Claim this knowledge panel", verified via Search Console or his official profiles) and suggest edits.

## References used

1. Official profile – https://ramesh-choudhary.vercel.app/ (+ /about, /journey, /surya, /contact)
2. MyNation, Ishwi Singh, updated 13 Nov 2024 – https://www.mynation.com/india-untold/ramesh-choudhary-s-remarkable-journey-to-entrepreneurial-success-with-surya-electronics-iwh-smviyc
3. TradeFlock, 10 Best Leaders from Electrical & Electronics in India 2023 – https://tradeflock.com/10-best-leaders-from-electrical-electronics-in-india-2023-ramesh-choudhary/
4. Registry: https://www.tofler.in/mr-surya-electronics-india-private-limited/company/U74999PN2017PTC174042 and https://www.thecompanycheck.com/company/mr-surya-electronics-india-private-limited/U74999PN2017PTC174042
5. LinkedIn – https://in.linkedin.com/in/ramesh-choudhary-3567b421a
6. Hashtechy case study (vendor marketing) – https://www.hashtechy.com/case-studies/surya-electronics

Could not be read: suryaelectronics.in, Crunchbase, LinkedIn (all block automated access).
