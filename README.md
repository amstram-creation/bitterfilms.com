# bitterfilms.com
Don Hertzfeldt = stick figures having an existential crisis, forever.

# External Audit
## 1. High‑level summary (for your pitch)

**What works**

* **Authentic voice & archive value** – the site is a deep well of interviews, production notes, comics (“temporary anesthetics”), behind‑the‑scenes galleries, etc. It feels very “Don,” which is rare and worth preserving. ([bitterfilms.com][1])
* **Strong off‑site reputation** – the domain is widely cited by articles, theses, Wikipedia, Reddit AMAs, and social posts as the *official* home of Bitter Films, which means good authority and backlinks. ([Wikipedia][2])

**What’s hurting it**

* **Very old structure & stack** – domain created in 1999, lots of pages still dated 1995–2003, no modern CMS visible, and traces of old Vanilla/phpFreeChat code. ([Technofizi.net][3])
* **No (or historically no) HTTPS** – a 2022 scan reports *“SSL: Disable”* for bitterfilms.com, and Don still links to it as `http://bitterfilms.com` in 2024. ([Technofizi.net][3])
* **Possible reliability issues** – from my side, multiple URLs (root, news page, bluray page, etc.) are currently returning `502 Bad Gateway`, which suggests hosting or reverse‑proxy problems, at least from some regions. 
* **Security surface** – public indexing of `/Vanilla/extensions/PFC/phpfreechat-1.2/src/commands/` indicates old PHP components and open directory listings. ([bitterfilms.com][4])

**Biggest opportunities you can sell**

1. Modern **responsive redesign** that keeps the handmade Bitter Films aesthetic but actually works on phones.
2. **Hardening & reliability** – HTTPS, security headers, removal of legacy PHP/forum bits, uptime monitoring.
3. **Better structure for new viewers** – clear paths for “Watch,” “Buy,” “Learn,” rather than wandering through ancient pages.
4. **SEO & rich media** – structured data for films, Blu-rays, screenings; better previews when shared; safer long‑term discoverability.

---

## 2. Infrastructure & hosting

* **Hosting & DNS**

  * A‑record points to **192.241.198.180** with nameservers `ns1/ns2/ns3.digitalocean.com` – so it’s on a **single DigitalOcean VPS** (no CDN or load balancer in front, at least at DNS level). ([Technofizi.net][3])
  * Whois data shows the domain created in **1999**, with Network Solutions as registrar. ([Technofizi.net][3])

* **Availability**

  * External DNS tools say “Status: up” with ~0.8s response time in older scans, which suggests a small, lightly loaded box. ([Technofizi.net][3])
  * Right now, attempts to fetch the homepage and several internal URLs return **502 Bad Gateway** from my environment. That could be:

    * a misconfigured reverse proxy or web server
    * a temporary droplet/network issue
    * or regional blocking / firewall behavior
      (Either way, it’s a red‑flag you can use to justify uptime monitoring + a more robust setup.) 

**Proposal angle**

> Migrate the site to a modern, globally cached stack (e.g. static or headless CMS behind a CDN) with proper HTTPS, monitoring, and automated backups, so the “official home of Bitter Films” is reliable everywhere and doesn’t depend on one aging VPS.

---

## 3. Architecture & tech stack

What we can see externally:

* **Static HTML + small PHP bits**

  * URLs look like classic flat‑file pages: `prod01.html`, `prod03.html`, `prod09.html`, `prod14.html`, `trilogy.html`, `anesthetics.html`, `forum.html`, etc. ([bitterfilms.com][5])
  * No evidence in external scanners of a major CMS (WordPress, Drupal, Shopify, etc.) – the “Technologies Used” section for bitterfilms.com on Technofizi is effectively empty. ([Technofizi.net][3])

* **Legacy forum / chat components**

  * There is a **/Vanilla/** directory containing `phpfreechat-1.2` with PHP command classes like `who2.class.php`, `whois.class.php`, etc., visible via directory listing. ([bitterfilms.com][4])
  * Vanilla Forum + phpFreeChat 1.2 are **old PHP stacks** that are almost certainly out of maintenance by now.

* **Age of content**

  * Some product pages explicitly say *“All content, animation, and photographs are 1995–2003 by Don Hertzfeldt/Bitter Films”*. ([bitterfilms.com][6])
  * Articles/interviews on the site are dated around 2003–2007. ([bitterfilms.com][7])

**Risks**

* Old PHP libraries and exposed directories increase the attack surface.
* Manual flat‑file maintenance = more fragile editing & more chance to break links.
* No obvious deployment pipeline or versioning – likely edited by hand on the server.

**Proposal angle**

> Replace the flat‑file / legacy‑PHP mix with a **small modern stack**: either a static site generator plus a headless CMS, or a lightweight framework. Keep all content, but put it into a maintainable structure with version control, staging, and one‑click deploys. Disable or archive the old Vanilla/phpFreeChat components and close public directory listings.

---

## 4. Content & information architecture

From the pages we can see in snippets:

* **Content types present now**

  * Articles/interviews archives: `articles-f.html`, `articles-g.html`, `articles-h.html`, `articles-m.html`, `articles-n.html`, `articles-r.html`, etc. ([bitterfilms.com][7])
  * “Temporary Anesthetics” comics and small strips (e.g., Bobby Neurotic). ([bitterfilms.com][1])
  * Film/product pages with production notes and gallery images: `prod01.html`, `prod03.html`, `prod09.html`, `prod14.html`. ([bitterfilms.com][5])
  * Journal / forum page with long text posts: `forum.html`. ([bitterfilms.com][8])
  * Special archive pages like `trilogy.html` for the Animation Show cartoons and DVD material. ([bitterfilms.com][9])

* **How it probably feels for a new visitor**

  * Tons of interesting material, but scattered across old‑school filenames (`prod03.html`, `articles-m.html`, etc.).
  * Navigation likely grew organically over 20+ years rather than being planned around user journeys like:

    * *“I just saw World of Tomorrow; where do I watch more?”*
    * *“I want to buy Blu‑rays or merch.”*
    * *“I’m a journalist / programmer looking for press info or stills.”*

**Proposal angle**

> Reorganize the content into **clear, modern sections**:
>
> * **Watch** – shorts & features with viewing options (Blu‑ray, Vimeo, streaming)
> * **Shop** – Blu‑rays, books, prints, etc.
> * **About & Press** – biography, stills, press kit, contact.
> * **Archive** – the deep fan stuff: old interviews, forum/journal pages, “Temporary Anesthetics,” production notes, etc.
>   This keeps the weird, rich archive intact but makes the *front door* accessible to someone who’s just heard of Don yesterday.

---

## 5. UX, mobile & accessibility

Because I can’t render the pages directly (they’re 502’ing from here), I can’t inspect the CSS in detail, but given:

* original site era (late 90s / early 2000s),
* file naming,
* and the absence of any modern frontend stack in external scans, ([Technofizi.net][3])

it’s very likely that:

* Layout is **not responsive** in a modern sense (no mobile‑first grid, heavy reliance on fixed widths).
* Text size, contrast, and spacing will be tuned for old desktop displays, not phones or tablets.
* No ARIA roles, semantic landmarks, or clear accessibility strategy.

You can validate quickly on your side by:

* Opening the site on a phone + resizing the browser to narrow widths.
* Checking keyboard navigation (Tab through links).
* Using a basic accessibility checker (WAVE, Lighthouse).

**Proposal angle**

> Keep the minimalist, hand‑drawn feel, but rebuild the front‑end with:
>
> * responsive layout
> * better typography and color contrast
> * keyboard‑/screen‑reader‑friendly markup
> * consistent navigation patterns
>
> so new people can actually use it on modern devices without losing the charm.

---

## 6. SEO & discoverability

**Off‑site SEO (good news)**

* Bitterfilms.com is treated everywhere as the canonical Don Hertzfeldt site:

  * Cited in academic work as the source for the Bitter Films FAQ and other pages. ([open.bu.edu][10])
  * Linked from Wikipedia for Rejected and other films. ([Wikipedia][11])
  * Shared regularly on X/Twitter, Reddit, and Facebook posts as *the* link for Blu‑rays and info. ([X (formerly Twitter)][12])

So domain authority/backlinks are strong. You don’t need to “growth hack” this; you just need to **stop wasting that authority.**

**On‑site / technical SEO (likely issues)**

From external search snippets and scans:

* Search results for the homepage show a simple text snippet, no structured rich result (no film schema, no breadcrumbs, no event/show schema, etc.). ([bitterfilms.com][13])
* External scan reports **“SSL: Disable”**, which hurts rankings and trust if still true today. ([Technofizi.net][3])
* No evidence of:

  * canonical tags
  * structured data (`schema.org/Film`, `Product`, `Event`)
  * social meta tags (OpenGraph / Twitter)
    in the SEO tools snapshot (they usually list them if found). ([Technofizi.net][3])

**Proposal angle**

> * Implement **HTTPS everywhere** with auto‑redirect from HTTP.
> * Add **structured data** for films, Blu‑rays, and screenings so Google can display richer snippets and knowledge panels.
> * Standardize metadata: consistent `<title>` formats, meta descriptions, and social/link preview tags.
> * Clean up internal linking (from old `prod##.html` style links to human‑readable URLs) and create simple sitemaps.

---

## 7. Security & privacy

**What’s visible**

* Directory listing of `/Vanilla/extensions/PFC/phpfreechat-1.2/src/commands/` shows code files for phpFreeChat 1.2, including `whois.class.php`, etc. ([bitterfilms.com][4])
* The site historically served without SSL. ([Technofizi.net][3])

That implies:

* Exposed directory structures and third‑party PHP code make the site more vulnerable to:

  * info leakage
  * exploiting old vulnerabilities
* Without HTTPS, login forms or any data entry (if present at all) are transmitted in plain text.

**Proposal angle**

> * Turn the public‑facing site into a **static or near‑static surface** with minimal dynamic code.
> * Remove or lock down old Vanilla/forum/chat software; disable directory listings.
> * Enforce HTTPS + HSTS, and add security headers (CSP, X‑Frame‑Options, etc.).
> * Add basic uptime/security monitoring so Don doesn’t have to think about servers at all.

---

## 8. Analytics & tracking

I don’t see any obvious references to analytics in the external tech snapshots I can access – which usually list Google Analytics, Matomo, etc., when present. ([Technofizi.net][3])

So it’s reasonable to assume **little or no modern analytics** is configured.

**Proposal angle**

> * Implement a **privacy‑respecting analytics tool** (GA4, Plausible, Matomo, etc.) to measure:
>
>   * traffic sources
>   * what people actually click (e.g., Blu‑ray pages, Vimeo links)
>   * success of major campaigns (new film announcements).
> * Keep it lightweight and cookieless if possible, in line with the indie, non‑gross vibe.

---

## 9. How you can frame your offer

If you want copy‑paste‑able language, something like:

> **Goal:** Preserve the unique tone and history of Bitter Films online while making the official website fast, secure, and usable for new audiences discovering Don’s work in 2025 and beyond.
>
> **Problems today:**
>
> * The site runs on a single 1990s‑era flat‑file structure with legacy PHP components, hosted on one DigitalOcean VPS. There are signs of reliability issues (502 errors) and no historically visible SSL. ([Technofizi.net][3])
> * Content is rich but buried: interviews, comics, journals, and production archives live under legacy filenames and are hard for new visitors to navigate. ([bitterfilms.com][14])
> * The site likely underperforms on mobile, accessibility, and modern SEO (no structured data, poor previews when shared, no HTTPS). ([Technofizi.net][3])
>
> **What I’d deliver:**
>
> 1. **New responsive front‑end** that still looks like Bitter Films, not a generic template.
> 2. **Safer, simpler backend** – static or headless setup with version control, staging, HTTPS, security headers, and monitoring.
> 3. **Clear user journeys**: “Watch,” “Shop,” “About/Press,” and “Archive,” so casual viewers and hardcore fans both find what they need.
> 4. **SEO and link‑share improvements**: structured data for films, proper metadata, and working previews for when Don posts links on social media.
> 5. **Migration of existing content** so nothing is lost – only reorganized and preserved.

---

[1]: https://www.bitterfilms.com/anesthetics.html?utm_source=chatgpt.com "temporary anesthetics"
[2]: https://en.wikipedia.org/wiki/Don_Hertzfeldt?utm_source=chatgpt.com "Don Hertzfeldt"
[3]: https://technofizi.net/sitelike/bitterfilms.com " Sites like Bitterfilms.com & Alternative - Similar Sites"
[4]: https://bitterfilms.com/Vanilla/extensions/PFC/phpfreechat-1.2/src/commands/?utm_source=chatgpt.com "Index of /Vanilla/extensions/PFC/phpfreechat-1.2/src/ ..."
[5]: https://www.bitterfilms.com/prod01.html?utm_source=chatgpt.com "Welcome to Bitter Films"
[6]: https://www.bitterfilms.com/prod14.html?utm_source=chatgpt.com "Welcome to Bitter Films"
[7]: https://www.bitterfilms.com/articles-f.html?utm_source=chatgpt.com "Welcome to Bitter Films"
[8]: https://www.bitterfilms.com/forum.html?utm_source=chatgpt.com "don hertzfeldt :: alone in a taxicab in a snowing foreign ..."
[9]: https://www.bitterfilms.com/trilogy.html?utm_source=chatgpt.com "animation show cartoons"
[10]: https://open.bu.edu/server/api/core/bitstreams/dca41b40-3d5d-4a8c-baac-048869c1def3/content?utm_source=chatgpt.com "an introduction to Don Hertzfeldt, the animator - OpenBU"
[11]: https://en.wikipedia.org/wiki/Rejected?utm_source=chatgpt.com "Rejected"
[12]: https://twitter.com/search?q=bitterfilms.com&utm_source=chatgpt.com "bitterfilms.com - Search / X"
[13]: https://www.bitterfilms.com/?utm_source=chatgpt.com "Bitter Films"
[14]: https://www.bitterfilms.com/articles-h.html?utm_source=chatgpt.com "Welcome to Bitter Films"
