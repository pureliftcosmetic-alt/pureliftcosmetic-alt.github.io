# PureLift Cosmetic website: launch plan

For the clinic owner. Prepared 30 November 2026. The technical work is written so your AI can do it; the decisions and the checks stay with you.

## 1. The short version

Your website is built as a finished draft, in English and Simplified Chinese. Five things are left:

1. **Put it under your own GitHub account and publish it.** About an hour; your AI does most of it.
2. **Point your domain at it.** About ten minutes of clicking at your domain registrar, then a wait of a few minutes to a day.
3. **Fill in the 12 facts only you know** (address, opening hours, consultation fee and so on).
4. **Have the sensitive parts checked:** prescription-only content, photos of people, claims, privacy.
5. **Switch it from draft to public.**

Your AI cannot log in to your domain registrar, and it cannot decide whether someone agreed to be photographed. This plan marks who does what.

## 2. What you already have

| Item | Detail |
|---|---|
| The website | A home page (philosophy, seven commitments, team, areas of focus, recent updates, first visit, clinical-teaching and partner notices, WeChat and Instagram, FAQ, clinic details), 17 knowledge articles in English and Chinese, a Language button, a phone-friendly layout, a frosted-glass design, and a design-gallery page. |
| Knowledge articles | 17 in total. **12 are ready to publish; 5 are held back** because they discuss prescription-only products (see step 4). |
| Draft mode | A yellow banner and yellow highlights mark every missing fact. Search engines are told to ignore the site until you launch. |
| Automatic checks | 12 tests run on every change. They catch broken links, missing alt text, an English line with no Chinese partner, and more. |
| Automatic publishing | Every change that passes the tests is published for you. |
| A test copy | An older test copy is online at https://fluffy731.github.io/fluffyLife/purelift/. Use the starter kit, not that copy: the kit has the latest version. |

**Starter kit:** `purelift-starter-kit.zip` (67 files, 2.0 MB). If you don't have it, your AI can fetch the same files from the public repository, as the prompt in Appendix A explains.

## 3. Have these ready

- [ ] **Domain:** its name, and your login at the registrar (where you bought it). Note the renewal date and turn on auto-renew.
- [ ] **GitHub:** your own account, with two-step verification switched on.
- [ ] **Your AI,** connected to your GitHub account.
- [ ] **Booking:** the link to your online booking system, or a decision to take bookings by phone and WeChat only.
- [ ] **The 12 facts** listed in step 3.
- [ ] **Permission to show every person** who appears in a photo (step 4).
- [ ] **Someone to check the sensitive content** (step 4): your professional body, your insurer, or a health-law adviser.

## 4. Step by step

### Step 1. Get your own copy online (about an hour)

| Who | What |
|---|---|
| You | On GitHub, create a new **public**, empty repository (no README), for example `purelift-website`. A free GitHub account can only publish a website from a public repository. |
| You | In that repository: **Settings → Pages → Build and deployment → Source: GitHub Actions.** Do this before the first publish. |
| You | Paste the prompt from Appendix A into your AI, and attach the starter kit zip if you have it. |
| AI | Imports the files, runs the 12 tests, commits and pushes. |
| You | Open the **Actions** tab. A green tick means it published. Open the address GitHub shows (`https://<your-username>.github.io/purelift-website/`). You should see the draft site with a yellow banner. |

If the first run shows a red cross at "Configure Pages", you haven't set the Pages source yet. Set it, then open the run and press **Re-run all jobs**.

### Step 2. Connect your domain (10 minutes, then a wait)

**You do this at your registrar.** The AI can't log in for you, but it can tell you exactly what to type for your registrar.

First delete any existing records for the bare domain and for `www` (often a "parked page"). Leave email records (MX and TXT) alone. Then add:

| Type | Host / Name | Value |
|---|---|---|
| A | `@` (the bare domain) | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA (optional) | `@` | `2606:50c0:8000::153` |
| AAAA (optional) | `@` | `2606:50c0:8001::153` |
| AAAA (optional) | `@` | `2606:50c0:8002::153` |
| AAAA (optional) | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `<your-github-username>.github.io` |

Some registrars want the full domain name instead of `@`, or leave the host blank. These addresses are GitHub's published ones; confirm them against GitHub's page "Managing a custom domain for your GitHub Pages site" before you save, in case they have changed.

Then on GitHub: **Settings → Pages → Custom domain**, type your domain, **Save**, wait for the green "DNS check successful" tick, then tick **Enforce HTTPS**. DNS usually updates within an hour but can take a day; the HTTPS option can stay greyed out until it does. If it stays greyed out for more than a day, look for a CAA record at your registrar that blocks Let's Encrypt (`letsencrypt.org`).

Optional but sensible: in your **GitHub account** settings, open **Pages → Add a domain** and verify your domain with the TXT record GitHub gives you. That stops anyone else claiming it.

### Step 3. Fill in the facts only you know

Send these to your AI in one message. It edits both languages and runs the tests.

| # | Fact | Where it shows |
|---|---|---|
| 1 | Street address and suburb | Clinic card |
| 2 | State and postcode | Clinic card |
| 3 | Name of the medical centre, and where the clinic is inside it | Clinic card |
| 4 | Parking and public transport | Clinic card |
| 5 | Opening hours | Clinic card |
| 6 | Days closed | Clinic card |
| 7 | Consultation length (minutes) | First visit |
| 8 | Consultation fee | First visit |
| 9 | Payment methods | FAQ |
| 10 | Cancellation policy (notice and any fee) | FAQ |
| 11 | Which languages the team speaks (Mandarin, Cantonese) and on which days | FAQ |
| 12 | ABN | Footer |

Plus **two links** (the buttons currently jump down the page instead): your **booking link** and your **map link**. And **three things to check:** the phone number `0452 600 804`, the Instagram handle `@purelift_cosmetic`, and that both QR codes (WeChat and Instagram) scan correctly from a phone screen.

### Step 4. Check before it goes public

This step protects you. Do not skip it. None of this is legal advice; use your professional body, your insurer or a health-law adviser.

| # | Check | Why |
|---|---|---|
| 1 | **The 5 held articles** (botulinum toxin, platelet-rich plasma ×2, injectable hyaluronic acid, polynucleotides). Keep them hidden (the default), delete them, or publish only after an adviser has reviewed them. | Australia's TGA restricts advertising prescription-only medicines to the public, and has acted against clinics over website and social-media content about them. |
| 2 | **Every photo.** Look for syringes, medicine packaging, and other businesses' signs. The building photo shows the neighbouring tenants' signs and phone number (03 8820 6426). | Medicine packaging and injection images raise the same TGA issue. A wrong phone number on your site sends clients elsewhere. |
| 3 | **People in photos.** The council photo (two visitors), the training photo (a colleague), and any client or staff member. Get written permission. | Showing identifiable people without agreement creates privacy and reputation problems. |
| 4 | **The council update.** It says councillors offered "publicity and support". Confirm that is accurate, and that the council is happy to be named. | Naming a public body implies an endorsement. |
| 5 | **Claims.** The site says doctors and registered nurses work together and there are no sales "consultants". Make sure that is exactly how you work, and that any title ("Registered Nurse", "13 years") matches the AHPRA register and your records. | Health advertising must be accurate and not misleading. |
| 6 | **"Care pricing"** for frontline workers, volunteers and charity supporters. Publish only terms you can state clearly. | Offers and discounts for health services are restricted by AHPRA's advertising rules. |
| 7 | **Clinical-teaching recruitment.** Check the wording with your insurer and regulator guidance against what you actually do. | It describes members of the public being treated in a teaching setting. |
| 8 | **Privacy policy page.** Write one and link it from the footer (the footer link was removed until it exists). | Health service providers are covered by the Privacy Act 1988 whatever their size. |
| 9 | **Business registration.** Your ABN and registered business name are in the footer and match your records. | It is a legal requirement and a trust signal. |
| 10 | **Language.** Have a native reader check the Chinese and the English, especially the clinical articles. The English was translated from your Chinese text. | Small wording slips in health content matter. |

### Step 5. Go public

When steps 3 and 4 are done, tell your AI **LAUNCH**. It will:

- remove the yellow banner and highlights (`class="draft"` on the page body) and the `noindex` line from every page;
- delete the design-gallery page, if you decide to;
- run the tests, publish, and check the live site in both languages and on a phone-sized screen.

Then you:

- [ ] Open the site on your own phone (iPhone and Android if possible) in both languages and tap every button.
- [ ] Add the address to your Instagram and WeChat profiles.
- [ ] Create or update your **Google Business Profile** with the same address, hours and phone.
- [ ] Add the site to **Google Search Console** so Google finds it faster.

### Step 6. Keeping it healthy

- **Changing words or photos:** ask your AI in plain language, and ask it to "run the tests and show me what changed before you save". Every text must exist in both languages.
- **Adding a knowledge article:** each one is a small file in `purelift/kb/`. If an article mentions a prescription-only product, it must be marked for review and stay hidden until checked.
- **Your backup** is GitHub. Keep two-step verification on, never paste passwords or tokens into an AI chat, and put the domain renewal date in your calendar.
- **Twice a year:** have your AI check every link, the domain and HTTPS, and read the compliance list in step 4 again.
- **Limits:** GitHub's terms say Pages is not for websites mainly facilitating commercial transactions. A brochure site that links out to a booking system is the usual accepted use. If you later take payments or bookings on the site itself, move to another host (Cloudflare Pages or Netlify, both have free plans); the same files work there.

## 5. Decisions only you can make

| Decision | Options | Default |
|---|---|---|
| Main web address | Bare domain or `www` (the other redirects to it) | Bare domain |
| Design-gallery page (`effects.html`) | Keep as a private reference or delete before launch | Delete |
| The 5 held articles | Keep hidden, delete, or publish after review | Keep hidden |
| Council and training updates | Keep (with permission) or remove | Remove until permission is confirmed |
| Booking | Link to a booking system, or phone and WeChat only | Phone and WeChat only |
| Chinese | Simplified only, or add Traditional for Hong Kong and Taiwan clients | Simplified only |
| "Care pricing" wording | Keep, reword, or remove | Keep only if terms are published |
| Look | Frosted glass as built, or calmer | As built |

## 6. If something goes wrong

| Problem | Likely cause and fix |
|---|---|
| Actions shows a red cross | Open the run, copy the error into your AI. If it says Pages isn't enabled, set **Source: GitHub Actions** and re-run. |
| The address shows a "404" | The Pages source isn't set to **GitHub Actions**, or the first run hasn't finished. |
| "DNS check unsuccessful" | An old record is still there, or the new ones are wrong. Check them against the table in step 2, then wait. A free checker such as dnschecker.org shows what the world sees. |
| **Enforce HTTPS** is greyed out | The DNS check hasn't passed yet. Wait; then check for a CAA record. |
| Yellow highlights still show | The site is still in draft mode. That is correct until you launch. |
| Tests fail after an edit | Usually an English line with no Chinese partner. Ask the AI to fix the pairing; never delete a test. |
| The AI wants your password or a token | Say no. It should never need one. |

## Appendix A. The prompt for your AI

Paste everything inside the box into your AI. Attach `purelift-starter-kit.zip` if you have it.

```text
You are my website assistant. I own PureLift Cosmetic, a small aesthetic clinic in Australia. Your job is to put my website draft under my own GitHub account, publish it with GitHub Pages on my own domain, and then help me finish and launch it. I am not technical. Do the technical work yourself, explain each step in plain Australian English, and when I must do something (click a setting, add DNS records at my domain registrar) tell me exactly where to click and what to type, one step at a time. If a step fails, show me the exact error in plain words and say what you will try. If you are unsure, say so instead of guessing.

WHAT ALREADY EXISTS
A finished draft: a static website (plain HTML, CSS and JavaScript; no framework, no build step) in English and Simplified Chinese. Every piece of text is written twice, side by side, like <span lang="en">Hello</span><span lang="zh-Hans">你好</span>, and a Language button shows one at a time. It has a home page (index.html), a knowledge-base article page (article.html), a design-gallery page (effects.html), 17 bilingual articles in purelift/kb/<id>.json, and 12 automatic tests.

GET THE FILES (try in this order)
1. A zip called purelift-starter-kit.zip, if I have attached it to this chat. It unpacks into a folder called purelift-website; that folder's contents go in the root of my repository. It contains everything (including package.json and the publishing workflow) plus HANDOVER.md, my full launch plan. Read HANDOVER.md first.
2. Otherwise the public repository https://github.com/fluffy731/fluffyLife , branch "purelift", commit 88c56aee4515368e476815bd3739af9b7548c09c . Copy ONLY these three paths into my new repository: purelift/ , scripts/purelift-kb.mjs , test/purelift.test.js . That repository also holds someone else's unrelated personal projects: do not fork it, and do not copy or publish anything else from it. Then create the two small files listed at the bottom of this message.
If you can reach neither, stop and tell me; I will ask for a zip.

GROUND RULES
1. Never invent facts: prices, qualifications, registration numbers, testimonials, results, opening hours, addresses or claims. If something is missing, ask me (one question at a time) and leave the yellow placeholder in place.
2. Keep every text in both languages. Run `npm test` before every commit; it must pass. Never delete, skip or weaken a test to make it pass.
3. Keep the site in DRAFT until I type the word LAUNCH. That means the yellow banner, class="draft" on <body>, and <meta name="robots" content="noindex, nofollow"> all stay, in index.html, article.html and effects.html.
4. Five knowledge articles (botulinum-toxin, prp-hair, prp-skin-hair, injectable-ha, pn-polynucleotides) are marked "review": true in purelift/kb/<id>.json and are hidden from the public site. Do not change that. Australian rules (TGA, AHPRA) restrict advertising prescription-only products to the public; I will decide what to do with a qualified adviser.
5. Do not add photos of people unless I confirm they agreed in writing. Warn me about any photo showing syringes, medicine packaging, or other businesses' signs and phone numbers.
6. Protect my accounts: never ask for or store my passwords, tokens or two-step codes. Never force-push. Never delete a repository or branch. Never change repository visibility or account settings without asking me first. After the first import, tell me in plain words what you are about to change and wait for my OK before every push.
7. Put no secrets, personal phone numbers or private client information in the repository.

DO THIS IN ORDER. Stop after each phase and wait for my OK.
Phase 1 - What you can do. Tell me what you can and can't do here (read and write my GitHub repositories? run commands? read web pages?). Ask for my GitHub username. Suggest a repository name (purelift-website; public, empty). GitHub Pages on a free account needs a public repository.
Phase 2 - Prepare and import. Ask me to create the empty repository, then open Settings > Pages > Build and deployment > Source > "GitHub Actions" (before the first publish). Then put the files in the repository root with this layout: purelift/ (the site), scripts/, test/, package.json, .gitignore, .github/workflows/pages.yml. Run `npm test` (12 tests, all should pass). Commit "Import PureLift starter website" and push to main.
Phase 3 - Publish. Check the Actions run goes green (if "Configure Pages" fails, the Pages source isn't set yet: have me set it, then re-run). Give me the address https://<username>.github.io/<repository>/ and check it loads in both languages, and that article.html?id=retinol&lang=zh works.
Phase 4 - Domain. Ask for my domain name and registrar. Give me the exact DNS records for that registrar from the card below, and tell me to delete old parked-page records first (but leave email records alone). Then walk me through Settings > Pages > Custom domain, the green DNS check, and Enforce HTTPS. Check the live domain.
Phase 5 - Facts. Ask for the 12 missing facts (search the files for class="ph"): street address; state and postcode; name of the medical centre and where the clinic is inside it; parking and public transport; opening hours; days closed; consultation length; consultation fee; payment methods; cancellation policy; which languages the team speaks and on which days; ABN. Also ask for my booking link (replace href="#clinic" on every element with a data-booking attribute), my map link (the element with data-map), and ask me to confirm my phone number (currently 0452 600 804) and Instagram handle (currently @purelift_cosmetic). Show everything in one table for me to confirm, then edit BOTH languages, run the tests, and commit.
Phase 6 - Pre-launch checks. Walk me through the "Check before it goes public" list in HANDOVER.md (or the Launch checklist in purelift/README.md). Draft a privacy-policy page in the same bilingual style for my adviser to review, and link it from the footer. Do not present it as final legal text.
Phase 7 - Launch. Only when I type LAUNCH: remove the draft banner, class="draft" and the noindex lines; delete effects.html (and its entry in test/purelift.test.js) if I say so; push; verify the live site in both languages and at phone width.
After that, help me with updates. Always run the tests and show me what changed before you save.

DNS CARD (GitHub Pages). Confirm against GitHub's current page "Managing a custom domain for your GitHub Pages site" if you can read it.
- Four A records, host "@": 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- Optional four AAAA records, host "@": 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
- One CNAME, host "www": <my-github-username>.github.io
- Some registrars want the full domain instead of "@", or a blank host.

THE TWO SMALL FILES (create them only if you are not using the zip)
package.json:
{
  "name": "purelift-website",
  "private": true,
  "type": "module",
  "scripts": { "test": "node --test" }
}

.github/workflows/pages.yml:
name: Test and publish the website
on:
  push:
    branches: ["**"]
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: false
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22 }
      - run: npm test
  deploy:
    needs: test
    if: github.ref_name == github.event.repository.default_branch
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with: { path: purelift }
      - id: deployment
        uses: actions/deploy-pages@v4

Also create a .gitignore containing: node_modules/ and .DS_Store

Start with Phase 1 now.
```

## Appendix B. Follow-up prompts

Paste these into your AI later, when you need them.

**Fill in the facts**
```text
Here are the facts for the yellow placeholders: [address], [state and postcode], [medical centre and where the clinic is inside it], [parking and transport], [opening hours], [days closed], [consultation minutes], [consultation fee], [payment methods], [cancellation policy], [languages and days], [ABN]. Booking link: [link]. Map link: [link]. Show me a table of what will change in English and in Chinese, wait for my OK, then edit both languages, run the tests and commit.
```

**Change some wording**
```text
Change this wording on the site: "[old]" becomes "[new]". Change it in both English and Chinese (if I haven't given the Chinese, propose it and wait for my OK). Run the tests and show me what changed before you commit.
```

**Add or change a knowledge article**
```text
Add a knowledge article to purelift/kb/. Topic: [topic]. Use the same JSON structure as the existing articles, with matching English ("en") and Chinese ("zh") blocks, then run node scripts/purelift-kb.mjs and npm test. If the article names a prescription-only product, set "review": true so it stays hidden until it has been checked. Show it to me before you commit.
```

**Add a photo safely**
```text
I want to add this photo: [attach]. First ask me: who is in it, and have they agreed in writing for it to appear on the website? Check it for syringes, medicine packaging and other businesses' signs. If it is fine, resize it for the web, add alt text in English and Chinese, place it where I say, run the tests, and show me before you commit.
```

**Check the live site**
```text
Check my live website at [address] as a visitor would: open every page in English and Chinese, click every button and link, check it on a phone-sized screen, and tell me anything broken, slow, or still showing a yellow placeholder. Do not change anything yet.
```

**Twice-yearly health check**
```text
Do a health check on my website: run the tests, check every link and the QR codes, confirm my domain and HTTPS are working and when the domain renews, check that the opening hours, phone and address are still right, and re-read the "Check before it goes public" list in HANDOVER.md against the current site. Report what needs my attention, in plain English.
```

## Appendix C. What is in the starter kit

| Path | What it is |
|---|---|
| `purelift/` | The website (this folder is what gets published) |
| `purelift/index.html`, `article.html`, `effects.html` | Home page, article page, design gallery |
| `purelift/kb/` | The 17 knowledge articles (English and Chinese) |
| `purelift/img/`, `purelift/fonts/` | Photos, logo, QR codes; fonts (open-source licences included) |
| `purelift/README.md` | Technical notes and the launch checklist |
| `scripts/purelift-kb.mjs` | Checks the English and Chinese pairs line up and rebuilds the article list |
| `test/purelift.test.js` | The 12 automatic tests |
| `.github/workflows/pages.yml` | Runs the tests and publishes the site |
| `package.json`, `.gitignore` | Test command; files to ignore |
| `HANDOVER.md` | This plan |
