---
title: ProteinCV
---

<!-- Source of the public site at https://ronxbysu.github.io/proteincv-docs/ (repository ronxbysu/proteincv-docs). Copy index.md, releases/ and _config.yml there at each release. -->

# ProteinCV

ProteinCV has two sides. The **writing side** marks a CV PDF so that any AI reading it is told the Owner withholds consent to automated processing, while the document looks and prints exactly as before. The **reading side**, the Guard, tells an ingestion pipeline whether a document carries such a Notice. Since 0.2.0 there is also the **Simulation**: a Profile of what a CV evidences, a Persona that speaks as the Owner and knows nothing else, and a Fit Report that answers a job Posting one Requirement at a time. Since 0.2.1 the Persona can be installed in a person's folder as a Claude Code skill and run in the console on a subscription. Since 0.3.0 there is a **website**: an Owner signs in, reads a skills Profile of what their CV shows, runs their Persona on a job Posting, and protects the CVs they send. Since 0.3.1 nothing needs an API key: the command line and the website run on a Claude subscription, and on the website an Owner pastes a job description, presses **Check fit**, and their Persona runs as a Claude Code skill in their own folder, with every run logged. Since 0.3.2 the website runs in Docker on the Operator's own subscription, and it reads the Notice on every CV it is given. Since 0.3.3 it has a page for each part, works on a phone, keeps Protected CVs for download, and lets a person protect one CV without an account. 0.4.0 records an experiment: hidden requests that AI models refuse did not make every AI reader stop. Since 0.4.1 the Owner chooses which statements the Notice makes, the Consent statement, the GDPR objection or both, or sends a CV that carries only the visible Footer. Since 0.5.0 the website is public at proteincv.com, on Cloudflare: anyone can protect one CV free and keep up to 10 with a yearly Subscription, inspect any PDF for a Notice, and read the evidence from our tests. Since 0.5.2 it has Terms, with 14 days to withdraw from a Subscription for a full refund. Since 0.5.3 it counts its visitors with Cloudflare Web Analytics, without cookies, so scanners and crawlers stay out of the count. Since 0.5.5 the command line protects and inspects Word CVs (.docx) as well, with the Notice as hidden text. Since 0.6.0 the website takes Word CVs too, has an API behind a Prote Key, and offers **CV fit**: a job description and a CV go in, and a classifier (run by a provider in the United States) answers a verdict per requirement and a Fit percentage, paid per run from a prepaid Balance. Since 0.6.6 an Owner keeps CVs, or any other PDF or Word documents, on the website, each with its Versions, in **My CVs**, and protects or checks one without uploading it again. Since 0.6.7 proteincv.com leads with **Fit Check**, a CV checked against a job description, with Protection second, and CV fit has a public page of its own, `/cv-job-match`, for people searching to check a CV against a job description; there is one Fit Check free per email, and each after it is paid by a Promo Code or from the Balance, at prices set in US dollars and shown in CHF or EUR at the European Central Bank's rates. Since 0.6.8 the site names the company that runs the classifier by its kind and country, and says what protects the transfer of a CV's text to it. Since 0.7.0 it serves Organisations too: companies that run CV fit on their candidates' CVs, one at a time through the API or up to 50 at once in a Batch fit, paid from a Balance an Admin credits, keeping nothing, and never scoring a CV that carries a Notice. Since 0.7.1 the Admin pages list Accounts and Organisations in tables, with a page for each, change Subscriptions and Balances with a reason, and make an Organisation's Invoice as a PDF with a Swiss QR-bill. Since 0.7.2 an Admin finds the Admin pages in the menu and emails Promo Codes from them, and signing out works again after the database connection sat idle. Since 0.7.3 the first Fit Check needs no sign-up: someone signed out runs it as a Guest, behind a human check, and keeps the report and the CV by adding an email. Since 0.7.4 a changed secret reaches the running site on the next request. Since 0.8.0 the website looks like a console: a sidebar with the menu on signed-in pages, the Account menu in its bottom left corner, and a plainer look. An Account now gives Promo Codes from an Invite page, by link or by email, and a member of an Organisation invites colleagues into it. Since 0.8.1 a Fit Report also lists Related experience: under a requirement the CV does not plainly meet, the names of skills, tools and technologies in the CV that the classifier reads as related to one asked for, as hints that are never counted in the Fit percentage. Since 0.8.2 a Fit Report marks each requirement core, must-have or nice-to-have, and under a skill or tool the job is built around it shows a name of the CV as related only when it is a close substitute, such as MariaDB for MySQL, not Java for Python; a run can be Strict, every requirement checked so, or made without Related experience, and the Fit Check page says what each option adds to its price. ProteinCV no longer sells Protection: proteincv.com's public pages are about CV fit only.

## Releases

- [0.1.0: the Notice and the Guard](releases/0.1.0) (branch `release-0.1.0`, tag `v0.1.0`)
- [0.2.0: the Simulation](releases/0.2.0) (branch `release-0.2.0`, tag `v0.2.0`)
- [0.2.1: the Installed Persona](releases/0.2.1) (branch `release-0.2.1`, tag `v0.2.1`)
- [0.3.0: the website](releases/0.3.0) (branch `release-0.3.0`, tag `v0.3.0`)
- [0.3.1: on the subscription](releases/0.3.1) (branch `release-0.3.1`, tag `v0.3.1`)
- [0.3.2: the website in Docker](releases/0.3.2) (branch `release-0.3.2`, tag `v0.3.2`)
- [0.3.3: pages, accounts and Guests](releases/0.3.3) (branch `release-0.3.3`, tag `v0.3.3`)
- [0.4.0: the Tripwire spike](releases/0.4.0) (branch `release-0.4.0`, tag `v0.4.0`)
- [0.4.1: the Notice in parts](releases/0.4.1) (branch `release-0.4.1`, tag `v0.4.1`)
- [0.5.0: proteincv.com](releases/0.5.0) (branch `release-0.5.0`, tag `v0.5.0`)
- [0.5.1: Subscriptions in their own module](releases/0.5.1) (branch `release-0.5.1`, tag `v0.5.1`)
- [0.5.2: Terms and a 14-day withdrawal right](releases/0.5.2) (branch `release-0.5.2`, tag `v0.5.2`)
- [0.5.3: visitors counted with Cloudflare Web Analytics](releases/0.5.3) (branch `release-0.5.3`, tag `v0.5.3`)
- [0.5.4: the website is always light](releases/0.5.4) (branch `release-0.5.4`, tag `v0.5.4`)
- [0.5.5: Word documents, on the command line](releases/0.5.5) (branch `release-0.5.5`, tag `v0.5.5`)
- [0.9.0: the ProteinCV extension for Chrome](releases/0.9.0) (branch `release-0.9.0`)
- [0.9.1: a button on the job sites you choose](releases/0.9.1) (branch `release-0.9.1`)
- [0.9.2: the site answers what you do](releases/0.9.2) (branch `release-0.9.2`)
- [0.9.3: a Fit percentage that reads your experience](releases/0.9.3) (branch `release-0.9.3`)
- [0.9.4: score a Past fit again](releases/0.9.4) (from `main`)
- [0.9.5: 0.9.4, starting on the live database](releases/0.9.5) (a hotfix from `main`)
- [0.10.0: fix your CV with an AI chat](releases/0.10.0) (from `main`)
- [0.10.1: clearer chat questions, and options for Score again](releases/0.10.1) (from `main`)
- [0.10.2: percentages for every requirement, new weights, clearer pages](releases/0.10.2) (from `main`)
- [0.8.11: private or company email at sign-up, and fit sessions for Organisations](releases/0.8.11) (branch `release-0.8.11`)
- [0.8.9: part-of experience, sub-verdicts, interview questions and a seeded Skill list](releases/0.8.9) (branch `release-0.8.9`)
- [0.8.8: Protect in the menu, Usage in colour, a shorter home page hero](releases/0.8.8) (branch `release-0.8.8`)
- [0.8.7: the Instrument look](releases/0.8.7) (branch `release-0.8.7`)
- [0.8.6: pages that fit one screen, "not shown", and the same runs in every currency](releases/0.8.6) (branch `release-0.8.6`)
- [0.8.5: a Subscription by the month that pays for Fit Check, an API Subscription, and Usage](releases/0.8.5) (branch `release-0.8.5`)
- [0.8.4: Skill names that are names](releases/0.8.4) (branch `release-0.8.4`)
- [0.8.3: The link preview image under a new address](releases/0.8.3) (a hotfix from `main`)
- [0.8.2: Core Requirements and close substitutes](releases/0.8.2) (branch `release-0.8.2`)
- [0.8.1: Related experience](releases/0.8.1) (branch `release-0.8.1`)
- [0.8.0: a console look, and Invite](releases/0.8.0) (branch `release-0.8.0`)
- [0.7.4: secrets that take effect](releases/0.7.4) (branch `release-0.7.4`)
- [0.7.3: the first Test fit with no sign-up](releases/0.7.3) (branch `release-0.7.3`)
- [0.7.2: the Admin pages in the menu, Promo Codes by email, and Sign out fixed](releases/0.7.2) (branch `release-0.7.2`)
- [0.7.1: Admin pages for Accounts, Organisations and Invoices](releases/0.7.1) (branch `release-0.7.1`)
- [0.7.0: Organisations, CV fit on their candidates' CVs](releases/0.7.0) (branch `release-0.7.0`)
- [0.6.8: the classifier's provider is named by its kind and country](releases/0.6.8) (branch `release-0.6.8`)
- [0.6.7: the home page leads with Test fit, and Test fit is paid for past one free per email](releases/0.6.7) (branch `release-0.6.7`)
- [0.6.6: My CVs, your CVs with their Versions](releases/0.6.6) (branch `release-0.6.6`, tag `v0.6.6`)
- [0.6.5: Promo Codes, a link that gives away uses of Test fit and Protection](releases/0.6.5) (branch `release-0.6.5`, tag `v0.6.5`)
- [0.6.4: new Accounts and Guests for Admins, with a chart; the site and the API no longer say "Jev"](releases/0.6.4) (branch `release-0.6.4`, tag `v0.6.4`)
- [0.6.3: one burger menu, and the pages are called Documents and Fit Check](releases/0.6.3) (branch `release-0.6.3`, tag `v0.6.3`)
- [0.6.2: Test fit on the website is free and takes any CV](releases/0.6.2) (branch `free-test-fit`, tag `v0.6.2`)
- [0.6.1: the home page leads with CV fit, and a CV has limits on its length](releases/0.6.1) (branch `release-0.6.1`, tag `v0.6.1`)
- [0.6.0: the API, CV fit on Jev, and Word CVs on the website](releases/0.6.0) (branch `release-0.6.0`, tag `v0.6.0`)

## Vocabulary

Every term on these pages (Owner, Notice, Protected CV, Guard, Decision, Profile, Persona, Posting, Requirement, Fit Report, Probe) is defined in the repository's `CONTEXT.md`. The design decisions behind them are in `docs/adr`.

## Requirements, every release

- Node 22 or newer; the website (0.3.0) needs 22.13 or newer.
- `corepack enable` once, so the `pnpm` scripts resolve. Without it, replace `pnpm` with `corepack pnpm` and `-r` for the root scripts, as shown on each release page.

```bash
git clone https://github.com/ronxbysu/proteincv.git
cd proteincv
corepack enable
pnpm install
pnpm build
```

Tests build their own synthetic PDFs. Never commit a real CV; `local/` is git-ignored for personal files.
