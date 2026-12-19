# Bracken Vale Property Care

A fictional starting point for the trades and home services design family. Everything about Bracken Vale Property Care is made up: replace it all before you publish.

<p align="center"><strong><a href="https://sebharmsworth.github.io/unremarkable-04-trades-and-home-services/">View the live demo</a></strong> · <a href="https://github.com/SebHarmsworth/unremarkable-04-trades-and-home-services/generate">Use this template</a></p>

<p align="center">
  <img src="docs/screenshots/desktop.png" alt="Bracken Vale Property Care home page on a laptop" width="72%">
  <img src="docs/screenshots/phone.png" alt="Bracken Vale Property Care home page on a phone" width="22%">
</p>

> **Heating, plumbing, electrics and repairs in Market Harborough.** A ready-made website for small UK businesses, built on the Unremarkable design system and edited in your browser with Unremarkable CMS. No code needed.

## Look and feel

<img src="docs/screenshots/palette.svg" alt="Colours: brand #1a374d, accent #89511b, background #f4f7f9" width="100%">

- **Fonts:** Work Sans for headings, Inter for text. Both are open-licence fonts served from your own site, so no visitor data goes to a font service.
- **Shape:** square corners and compact spacing.
- **Change it any time:** in **Site settings → Theme** you pick the colours, corners and fonts. The editor warns you before text becomes hard to read.

## What you get

- **Accessible:** 0 accessibility errors in automated checks of every page (axe, WCAG 2.2 AA, 15 December 2026), on phone and desktop. Keyboard friendly, with clear focus outlines.
- **Light:** static pages with very little JavaScript, and photos sized for each screen.
- **Works everywhere:** phones to wide screens, and menus that work without JavaScript.
- **UK essentials:** privacy, cookies and terms pages to fill in, business details in the footer, and a check that stops a half-finished site going live.
- **Yours to run:** edit with Unremarkable CMS, host wherever you like, and keep your site and content in your own GitHub account.

### How it's built

Unremarkable design system (colours, type, spacing and components) → a Bulma 1.0.4 theme → this Astro site. Pages are plain Markdown and YAML in your repository, so every edit is a saved, reversible change.


## Make your own copy

1. On this template's page in GitHub, choose **Use this template → Create a new repository**. Pick your own GitHub account or organisation, and choose public or private to suit the host you'll use.
2. Choose where your site will be hosted. [Choosing where your website is hosted](docs/hosting.md) compares the options; we don't recommend one. Check the provider's current terms yourself.
3. Download Unremarkable CMS using the link you were given when you got it. Run `node start.mjs`, follow the setup in your browser, and connect your GitHub App to your new repository only. Each save in the editor is a commit to GitHub; your host decides when the live site updates.
4. Optional, for developers: with Node 22, run `npm ci` and then `npm run build`. The finished site is in `dist`.

## Make it yours

Work through this list in Unremarkable CMS before you publish. Tick each line as you go.

### Your business

- [ ] **Site settings:** replace the business name "Bracken Vale Property Care", home page title, home page search description and footer text (it says the business is fictional).
- [ ] **Site settings → Contact details:** your real phone, email, address and opening hours. These appear on the contact page and in contact sections.
- [ ] **Site settings → Main action:** the button currently says "Ask for a quote" and goes to `/get-a-quote/`. Change it if you want people to do something else first.
- [ ] **Site settings → Menu:** the menu has Explore, Get a quote, About and Contact. Remove any page you don't keep from the menu too.
- [ ] **Site settings → Theme:** the colours, corners and fonts are this family's starting look. Change them if you like; the editor warns you if text would be hard to read.

### This starter's pages

- [ ] **Accreditations page:** the "Information to verify" section is for registrations such as Gas Safe or an electrical scheme. Show only schemes you belong to now, with your registration number and a link to your entry on the scheme's own register. Delete the section if none apply.
- [ ] **Areas we cover:** edit the list in **Site settings → Areas we cover**. Each area can have its own page.
- [ ] **Our work page:** use photos of your own jobs, with the property owner's permission if the address could be recognised.
- [ ] **Get a quote page:** its contact section shows your contact details until you connect a form.
- [ ] **Services:** "Planned property repairs" in **All items** is an example. Replace it with your services.
- [ ] **Mobile call bar:** it is switched on, so add a phone number in **Site settings → Contact details** or switch the bar off.

### Every starter

- [ ] **Placeholders:** the pages have 74 instructions in square brackets: `[fill in: …]`, `[keep one …]` and `[delete …]`. Replace or remove every one. Search each page, and Site settings, for `[` to find them.
- [ ] **Privacy, Terms and Accessibility pages:** complete them for your business. They are templates, not advice; check anything you're unsure of with an adviser.
- [ ] **Sample photo:** `public/images/starter-sample.jpg` (hand tools arranged above a workshop bench) is generated and fictional. Upload your own photos in **Images**, describe each one, and update `public/images/credits.md`.
- [ ] **Forms:** the contact form is off until you add your form address in **Site settings → Form addresses**. Test it once, then check your privacy notice mentions the provider.
- [ ] **Search engines:** every page except the 404 page starts with **Hide from search engines** switched on, so an unfinished site isn't listed. Switch it off on each page when that page is ready. Leave it on for the thank-you and message-not-sent pages.
- [ ] **Website address:** once your site is live, open **Configuration** in the editor's sidebar and replace `[fill in: your website address …]` under `website` with your site's address, such as `https://www.example.co.uk`. The editor then shows **View on your website** on each page it can find.
- [ ] **Unused pages:** besides the home, 404, thank-you and message-not-sent pages, this starter has about, accessibility, accreditations, areas-we-cover, contact, get-a-quote, our-work, privacy, services, terms. Delete any you don't need, and remove their menu and footer links. Keep Privacy, Terms and Accessibility.
- [ ] **This file:** replace this README with a short note about your own site, or delete it.
