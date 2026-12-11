---
title: "One collection, one journal entry"
description: "Why I stopped keeping a side ledger in my micro credit module, and what changed when every taka went through Odoo Accounting instead."
tags: [Odoo 20, Accounting, Python]
---

The first version of my micro credit module worked. Collectors went out every week, members paid their installments and savings, and the office entered it all into Odoo. Loans got paid off. Reports came out.

But the accountants never fully trusted the numbers.

That's because the module kept its **own little ledger** next to Odoo Accounting. Every payment was stored twice: once in our tables, and once (sometimes, eventually) in the books. When the two disagreed, someone had to spend an afternoon finding out why.

When I started rebuilding the module on Odoo 20, I made one rule: **no side ledger**. Every operational document (a collection, a withdrawal, a cash handover) posts a real journal entry, and every balance is read from the books.

## What one collection looks like

Say a member pays 500 taka on collection day. 420 goes to the loan, and 80 is extra, which goes to their savings. 55 taka of interest also becomes earned at that moment. In Odoo, that's one entry:

| Account | Debit | Credit |
|---|---:|---:|
| Cash | 500.00 | |
| Loan receivable | | 420.00 |
| Member savings | | 80.00 |
| Unearned interest | 55.00 | |
| Interest income | | 55.00 |

It balances, it sits in a normal journal, and the accountant can open it like any other entry. There's nothing special to learn.

## Letting collectors post without making them accountants

Collectors shouldn't have access to the accounting app. But their collection sheets need to create journal entries. The trick is to check access on *the collector's own document* first, and only then do the accounting write with `sudo()`:

```python
def _mc_post_move(self, move_vals):
    """Create and post the journal entry of this document with sudo."""
    self.ensure_one()
    self.check_access('write')
    # sudo: explicit access check done above on the mc document
    move = self.env['account.move'].sudo().create(move_vals)
    move._post(soft=False)
    self.sudo().posted_by_id = self.env.user
    return move
```

If the user isn't allowed to touch this collection sheet, `check_access` stops them before anything happens. If they are, the entry gets created, and we record who posted it. Every document type uses this same method through a shared mixin, so there's exactly one place to get this right.

## History that doesn't move

The other thing that bit us in the old version: when a territory got a new manager, all the old collections suddenly showed up under the new person's name.

Now every document stores its collector, territory and region **once, at creation**, based on who was assigned on that date. Manager changes have an effective date. Old entries stay with whoever was actually responsible at the time, and the territory reports filter on analytic accounts, the same way the rest of Odoo does.

## What I learned

- If two places store the same number, they will eventually disagree. Pick one, and make it the books.
- `sudo()` is fine when you check access first and write a comment saying why.
- Store "who was responsible" at the moment it happened. Don't recompute history.

The module is still in progress, and I'll write more as I go: the nightly collection planning is next.
