# Bus-Factor Zero: Operations and Handover Playbook

Product: M365 & Endpoint Quick-Audit Toolkit
Repository: ninomabilangan-sudo/nino.mabilangan (folder: /toolkit)

This document is written for a family member with no engineering background. You should be able to change prices, pause sales, check that the site works, or hand the whole thing to someone else by following the steps here.

---

## 1. What this is

The product is a small website with two parts:

1. A free tool that generates audit checklists and PowerShell commands for IT service providers. It runs entirely in the visitor's browser.
2. A paid vault of scripts and runbooks. Buyers pay through a payment platform, which then gives them a download or access link.

The website is made of plain files: index.html (the page), config.json (prices and payment links), and this document. There is no database and no server to maintain.

## 2. Architecture and monthly cost

| Piece | What it does | Monthly cost |
|---|---|---|
| GitHub repository | Stores the files and their history | $0 on a free plan for a public repository |
| GitHub Pages | Publishes the files as a website | $0 for a public repository (private repositories need a paid GitHub plan for Pages) |
| GitHub Actions | Runs the automatic health check | $0 within the free public-repository allowance |
| Domain name (optional) | Gives the site a custom address | Usually about $10 to $20 per year, paid to the registrar |
| Payment platform (Lemon Squeezy or Gumroad) | Takes payment, collects sales tax and VAT, delivers the product | No monthly fee. A per-transaction fee is taken from each sale. |

Hosting and maintenance cost $0 per month. The only cost that scales with sales is the payment platform's per-transaction fee. Check the current fee schedule on the platform's own pricing page, because it changes over time.

Nothing here runs on a schedule that can break while the owner is offline, except the health check, which only reports problems. It does not fix anything.

## 3. How revenue flows

1. A visitor uses the free tool on the site.
2. The visitor clicks Buy now or Subscribe. This opens the checkout page of the payment platform.
3. The payment platform charges the visitor, calculates and pays the sales tax or VAT, and emails the buyer the download or access link.
4. The payment platform pays the net amount to the bank account set up in its payout settings. It is not paid into the GitHub account.

The owner does not need to issue invoices to buyers for tax, because the payment platform acts as the seller of record. Confirm your own tax filing obligations with a qualified accountant.

## 4. Everyday tasks (no coding required)

All of these are done in the GitHub mobile app or at github.com, on the file toolkit/config.json.

### 4a. Change a price

1. Open the repository, then the toolkit folder, then config.json.
2. Tap the pencil icon (edit).
3. Change only the number after price_usd. For example, change 29 to 39.
4. Scroll down, enter a short message such as "Update one-time price", and choose Commit changes.
5. Wait about one minute, then reload the site to confirm.

### 4b. Change a checkout link

Same steps as 4a. Replace the text inside the quotation marks after pro_vault_onetime or pro_vault_monthly. The link must start with https://.

### 4c. Pause sales

In config.json, change "active": true to "active": false, then commit. The site shows a banner that sales are paused, and both buy buttons are disabled. The free tool keeps working. To reopen sales, change it back to true.

### 4d. Check that the site is healthy

1. Open the repository and tap the Actions tab.
2. Look at the most recent site-healthcheck run.
3. A green check mark means the files are valid. A red X means something is broken. Do not edit anything to fix it yet. Contact the owner or use the rollback steps in section 6.

### 4e. Rules to follow when editing

- Edit only the text inside quotation marks in config.json.
- Keep every comma, colon, and brace as it is. A missing comma stops the site from loading prices.
- Do not paste images, code, or long text into config.json.
- Make one change per commit so that it is easy to undo.

## 5. Transferring ownership

### 5a. Moving the code to another GitHub account or organization

1. In the repository, open Settings, then scroll to Danger Zone, then choose Transfer ownership.
2. Enter the new owner's GitHub username. The new owner must accept the transfer.
3. After the transfer, check that GitHub Pages is still enabled under Settings, then Pages.

### 5b. Moving the payment accounts

- Lemon Squeezy and Gumroad accounts belong to a person, not to the repository. Transferring the store usually needs the platform's own process. Read its help center for "transfer store" or "change account owner" before starting.
- Update the payout bank account on the payment platform, not in GitHub.
- After any change, place a test purchase (use the platform's test mode if it has one) and confirm the buyer receives the delivery email.

## 6. Emergency procedures

### 6a. The site is broken after an edit

1. Open the repository, then Commits (on the main branch or the branch the site is published from).
2. Find the last commit that worked.
3. Open the commit and choose the three-dot menu, then Revert, to undo the change. Or restore the file's earlier version by copying its previous contents into a new commit.

### 6b. Sales are going wrong

Set "active" to false in config.json. This stops new purchases from the site without deleting anything.

### 6c. Losing access to the GitHub account

This is the single biggest risk. Before a problem occurs, do these things once and keep the results somewhere safe:

- Turn on two-factor authentication for GitHub and save the recovery codes.
- Add a second owner or a trusted family member as an owner of the organization or repository.
- Keep a copy of the toolkit folder on a second device or a private cloud drive.
- Keep the payment platform's login details and recovery codes in a password manager that a trusted person can access.

### 6d. Vault download links

The vault files are delivered by the payment platform, not hosted on the site. If a buyer loses their link, they should use the email they bought with and contact support. Support contact: the address in config.json under support_email.

## 7. Placeholder checklist (complete before launch)

These items are not done yet. Tick each one only after you have verified it yourself.

- [ ] Domain registrar: choose a registrar, register the domain, and record the login in the password manager.
- [ ] Domain DNS: point the domain to GitHub Pages as documented in the repository's Pages settings. Enable HTTPS.
- [ ] Repository variable SITE_URL: set it under Settings, then Secrets and variables, then Actions, then Variables, to the live address (for example https://yourdomain.com) so the uptime check runs.
- [ ] GitHub Pages: enable it under Settings, then Pages, from the main branch, folder /toolkit or the root, as required by the chosen structure.
- [ ] Payment platform account: create a Lemon Squeezy or Gumroad account and complete identity verification.
- [ ] Payout settings: add the bank account for payouts and confirm the payout schedule.
- [ ] Tax settings: confirm the platform is set to collect sales tax and VAT as a Merchant of Record.
- [ ] Products: create one-time and monthly products, copy their checkout links, and paste them into config.json.
- [ ] Test purchase: complete one purchase in test mode and confirm the delivery email arrives.
- [ ] Support email: replace support@example.com in config.json with a real mailbox that a family member can read.
- [ ] Legal pages: add terms of sale and a refund policy on the payment platform. Have a qualified professional review the wording.
- [ ] Two-factor authentication: enabled on GitHub, the domain registrar, and the payment platform.
- [ ] Recovery kit: recovery codes stored in the password manager, and a named backup contact.

## 8. Selling the asset (Acquire.com, Flippa, or similar)

Buyers pay for something that keeps working without its owner. To make that easy to verify:

- Keep this document current. A buyer should be able to follow it without you.
- Provide the monthly revenue and fee history exported from the payment platform, not from memory.
- Transfer the repository and the payment store as described in section 5, or agree on the transfer method in the sale contract.
- Note clearly which accounts, domains, and payouts move with the sale. Do not hand over the password manager itself, only the vault entries the buyer needs.
- Consult a lawyer or accountant before signing any sale agreement.

## 9. Who to contact

- Technical questions about the site: the owner (Omega)
- Customer questions about purchases: the support email in config.json
- Payment or payout questions: the payment platform's support center
- Domain problems: the domain registrar

## 10. Last reviewed

Written at the time of the first release. Update this date whenever you change a price, a link, or a platform.
