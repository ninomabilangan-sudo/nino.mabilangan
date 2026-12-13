# Handover Playbook: MSP and M365 Automation Hub

This guide is written for anyone in the family who needs to run the business. You don't need to be an engineer.

## What the business is

A small website that sells three things to IT service providers and their engineers:

1. **Free audit tools.** Two web pages that generate read-only PowerShell commands and ticket notes. They run entirely in the visitor's browser, so the business stores no data.
2. **Pro Vault ($39 one-time).** A set of scripts and ticket templates customers download after purchase. The checkout platform delivers the files.
3. **Agency Pass ($19 per month or $199 per year).** Subscription access to new scripts each month and a license for a team.

A fourth stream, affiliate recommendations, appears only when real affiliate links are added to the settings file. Until then, that section stays hidden.

## Where everything lives

| Item | Where | Notes |
|---|---|---|
| Source code and website files | GitHub repository `nino.mabilangan`, folder `hub` | Private repository |
| Live website | GitHub Pages or Cloudflare Pages, set to publish from `main` | [fill in the address] |
| Payments and downloads | Lemon Squeezy or Gumroad account | Account recovery email: [fill in] |
| Domain name | [registrar name and login location] | Renewal date: [fill in] |
| Passwords | Shared password manager vault: "Hub Business" | Never store passwords in GitHub |

## Monthly costs

| Vendor | What it does | Expected cost |
|---|---|---|
| GitHub | Code storage and automatic checks | $0 |
| Hosting (GitHub Pages or Cloudflare Pages) | Serves the website | $0 |
| Lemon Squeezy or Gumroad | Payments and tax handling | A percentage of each sale (see the platform's pricing page) |
| Domain name | Web address | [fill in] per year |

## How to change prices or links on your phone

You only ever need to edit one file: `hub/config.json`.

1. Open the GitHub app and go to the repository.
2. Tap the `hub` folder, then tap `config.json`.
3. Tap the pencil icon to edit.
4. Change only the text between the quotation marks. For example, replace the checkout link after `checkout_url`.
5. Keep the commas and quotation marks exactly as they are. A missing comma will stop the prices from loading.
6. Tap Commit changes. Choose "Commit directly to main" if the site is live, and the change goes live within a few minutes.

**To pause all sales:** change `"active": true` to `"active": false` and commit. The buttons change to "Sales paused," and the free tools keep working. Change it back to `true` to resume.

**Rule:** any value that contains the word REPLACE is a placeholder. Change every one before you sell.

## Monthly 15-minute checklist

- [ ] Open the live website. Confirm the prices and buttons load.
- [ ] Click each button once. Confirm each goes to the right checkout page.
- [ ] Open the GitHub Actions tab. Confirm the latest `hub-healthcheck` run has a green check.
- [ ] Check the payment platform for failed payments or refund requests.
- [ ] Read any support emails and reply within two business days.
- [ ] Confirm the domain and hosting renewal dates are still correct in this file.
- [ ] Add a note in the password manager if any login changed.

## If the uptime check fails

1. Open the GitHub Actions tab and click the failed run to see the message.
2. If it says a placeholder was found, a value in `config.json` still needs replacing.
3. If it says the site returned an error, open the website in a browser. If it's down, check the hosting dashboard.
4. If a recent edit caused the problem, open the commit history for `config.json`, choose the last working version, and restore it.

## How money moves

- Customers pay through the checkout platform (Lemon Squeezy or Gumroad).
- As the merchant of record, the platform collects and remits sales tax for the sale, and pays the balance to the bank account on file.
- Confirm the payout schedule and bank details in the platform's settings. Keep a monthly record of payouts for the accountant.
- Vault buyers receive their download automatically from the platform. Subscribers receive new scripts through the platform's subscriber access.

## Customer support

- Email: the address in `config.json` under `support_email`.
- Refund requests go through the checkout platform. Follow its refund policy.
- Never share customer payment details in email or in GitHub.

## Legal and quality reminders

- Every script must be reviewed and tested in a lab tenant before it is added to the Vault. Scripts that change settings need a clear warning and a rollback note.
- Keep the disclaimer on the site: the tools are working starting points, and customers are responsible for changes they make.
- If affiliate links are added, the disclosure text in `config.json` must stay on the page.
- Do not add features that collect customer data without a privacy review first.

## Preparing to sell the business

If you decide to sell the business on a marketplace such as Acquire.com or Flippa, prepare these items:

1. A list of all accounts and who owns each one: GitHub, hosting, the checkout platform, the domain, and the email address.
2. Revenue and refund records for at least the last 12 months, exported from the checkout platform.
3. The monthly costs table above, updated with current figures.
4. Transfer instructions for each account. Most platforms require the buyer to verify identity, so plan for that.
5. A short written summary: what the business does, what it earns, what it costs to run, and what work it needs.
6. Confirmation that every script and template is either written by the business or licensed for resale. Remove anything you can't prove you have rights to.

Check each marketplace's seller rules before listing. Talk to an accountant about the tax treatment of the sale.

## Emergency contacts

- Technical questions: [name and contact]
- Accounting and tax: [accountant name and firm]
- Payments: the checkout platform's support, plus the recovery email above
