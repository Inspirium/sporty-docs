# Missing and thin docs

A checklist of what the help centre doesn't cover yet, from comparing the docs
with the Club Admin menu (`frontend/app/stores/admin.ts` in `Inspirium/sporty`) on
2026-12-11. It isn't published: it lives outside `content/`.

When you write one of these, add it in `content/en`, `content/hr` and `content/fr`,
link it from the [Club Admin overview](content/en/1.interface/0.index.md), map its
admin route in `frontend/app/utils/docsLinks.ts` in `Inspirium/sporty`, and
remove it from this list.

## Missing: features with no page

### High: used every day, or asked about at onboarding

| Topic | Admin route | Suggested place |
| --- | --- | --- |
| **The front desk:** booking for members, check-in and no-shows, taking payment at the desk, the cash register report | `/courts` schedule in the app, `mark_arrival` | `interface/courts/front-desk` |
| **Member wallets and credits (admin side):** topping up, refunds to the wallet, credit balances | member page, payments | `interface/payments/wallets` |
| **Point of sale:** till devices, the Sporty POS app, Tap to Pay | `/admin/app/settings/pos-devices` | `interface/shop/point-of-sale` |
| **Work orders and problem reports:** raising, assigning and closing them; employees' "My work" | `/admin/app/work-orders`, `/admin/app/problem-reports` | new section `interface/operations` |
| **Your SportyPlus subscription and organisation:** SportyPlus invoices, organisation users and clubs, the audit log and change log | `/admin/organisation/*`, `/admin/app/change-log` | new page `interface/settings/organisation` |

### Medium

| Topic | Admin route | Suggested place |
| --- | --- | --- |
| League applications, league venues and partnerships with other clubs | `/admin/app/league-applications`, `/admin/app/venues`, `/admin/app/partnerships` | `interface/leagues` |
| Correction requests and FIDE IDs | `/admin/app/members/corrections`, `/admin/app/members/fide` | `interface/members` |
| TVs (SportyPlus TV) | `/admin/app/settings/tvs` | `interface/settings/tvs` |
| Shop orders, new order at the desk, refunds and invoices | `/admin/cms/shop/orders`, `/admin/cms/shop/refunds`, `/admin/invoices` | `interface/shop/orders` |
| Card transactions and Stripe payouts | `/admin/app/business/gateway/stripe/payments` | `interface/payments` |
| Email templates, transactional emails and the sending address (one paragraph each today) | `/admin/app/emails/templates`, `/transactionals`, `/sending` | `interface/emails/templates-and-sending` |
| Permissions for permission slips: the pages stay administrator-only by design (adr/0082) | | note only |

### Website builder

| Topic | Admin route |
| --- | --- |
| Styles, modules and navigation | `/admin/cms/styles`, `/modules`, `/navigation` |
| Contact page, pages settings and CTA | `/admin/cms/pages/contact`, `/admin/cms/info`, `/admin/cms/cta` |
| Courts and features modules on the website | `/admin/cms/courts`, `/admin/cms/features` |
| Media library | `/admin/cms/media` |

## Thin: a page exists but says little

| Page | Words (en) | What's missing |
| --- | --- | --- |
| `interface/courts/integrations/weblock` | 27 | a stub: setup steps, what it controls |
| `interface/shop` | 162 | product types, stock, variants, orders |
| `interface/reports` | 167 | each report: what it shows, filters, exports |
| `interface/settings` (Invoices) | – | fiscalisation covers Croatia only; Slovenia (FURS, adr/0067) is live |
| `interface/emails` | 200 | templates, transactional emails, sending address |
| `website/*` (5 pages) | 127–257 each | screenshots and steps for each module |

## Not for the help centre

Super Admin (leads, referrals, outreach, platform invoices, clubs, users, OAuth
applications, suppliers, video servers, tax classes) is internal and stays out
of the public docs.
