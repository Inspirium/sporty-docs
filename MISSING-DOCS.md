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

### Medium

| Topic | Admin route | Suggested place |
| --- | --- | --- |
| Correction requests and FIDE IDs | `/admin/app/members/corrections`, `/admin/app/members/fide` | `interface/members` |
| Permissions for permission slips: the pages stay administrator-only by design (adr/0082) | | note only |

## Thin: a page exists but says little

| Page | Words (en) | What's missing |
| --- | --- | --- |
| `interface/courts/integrations/weblock` | 27 | a stub: setup steps, what it controls |

## Not for the help centre

Super Admin (leads, referrals, outreach, platform invoices, clubs, users, OAuth
applications, suppliers, video servers, tax classes) is internal and stays out
of the public docs.
