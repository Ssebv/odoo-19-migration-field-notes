# Odoo 14 → 19 migration: field notes

*🇪🇸 [Versión en español](README.es.md)*

Notes from a production upgrade of an Odoo installation running four companies across three countries —
around 228 installed modules, of which 41 were custom.

Most migration guides tell you to test on staging and check your dependencies. That advice is correct
and it is not what hurts you. **What hurts you is the code that keeps running, reports success, and
quietly does nothing.**

These are the failures that raised no exception. Each entry is written as symptom → cause → fix,
because that is the order in which you will meet them.

> Scope: Odoo 19 Community + Enterprise, upgraded from 14.0. Most entries are framework behaviour and
> apply regardless of hosting; the few that are Odoo.sh-specific are marked.

---

## Contents

**Silent failures — no error, wrong behaviour**
1. [A default value changed and every inherited filter returns zero rows](#1-a-default-value-changed-and-every-inherited-filter-returns-zero-rows)
2. [A new list view hijacked the default view for a model, in every company](#2-a-new-list-view-hijacked-the-default-view-for-a-model-in-every-company)
3. [The module you are editing is not the module that runs](#3-the-module-you-are-editing-is-not-the-module-that-runs)
4. [Stored related fields silently desynchronise](#4-stored-related-fields-silently-desynchronise)
5. [Scheduled jobs that outlived their code](#5-scheduled-jobs-that-outlived-their-code)

**Reports and QWeb**

6. [Reports render with the permissions of the user who prints them](#6-reports-render-with-the-permissions-of-the-user-who-prints-them)
7. [Patching a live view has no effect until you invalidate the template cache](#7-patching-a-live-view-has-no-effect-until-you-invalidate-the-template-cache)
8. [Verifying a template change from the shell gives a false green](#8-verifying-a-template-change-from-the-shell-gives-a-false-green)
9. [The document layout adds a grid to every table in every report](#9-the-document-layout-adds-a-grid-to-every-table-in-every-report)

**Schema and API changes**

10. [`account_account.code` is no longer a column](#10-account_accountcode-is-no-longer-a-column)
11. [`ir_sequence.number_next` is a lie](#11-ir_sequencenumber_next-is-a-lie)
12. [Smaller renames and removals](#12-smaller-renames-and-removals)

**Nightly jobs**

13. [New steps in standard cron jobs collide with old assumptions](#13-new-steps-in-standard-cron-jobs-collide-with-old-assumptions)

[How to hunt for the ones not on this list](#how-to-hunt-for-the-ones-not-on-this-list)

---

## Silent failures

### 1. A default value changed and every inherited filter returns zero rows

**Symptom.** Code that has worked for years keeps running, keeps reporting success, and processes
nothing. No traceback, no warning, no failed job. You find out weeks later because a document is
missing content nobody looked at.

**Cause.** In Odoo 14, a line representing an actual product had an empty `display_type`; section
headers and notes carried a value. So the idiomatic way to select product lines was:

```python
lines = record.line_ids.filtered(lambda l: not l.display_type)
```

In Odoo 19, product lines carry an explicit `display_type` of `'product'`. The filter above is still
valid Python, still runs, and now matches **nothing**.

**Fix.** Accept both shapes:

```python
lines = record.line_ids.filtered(
    lambda l: not l.display_type or l.display_type == 'product'
)
```

**Why it matters more than it looks.** This single change produced three unrelated bugs in different
areas before the pattern became visible: a PDF that stopped compacting its lines, a routine that
consolidates documents over a regulator's line limit and stopped consolidating, and a ticket format
that lost its body. Same cause, three symptoms, zero exceptions.

**How to find them all.** Grep the entire codebase for `display_type` and audit every filter inherited
from v14. Then generalise the question: *which other fields changed their default, and what did I
filter on?*

---

### 2. A new list view hijacked the default view for a model, in every company

**Symptom.** Users in countries and companies unrelated to your feature start seeing columns that make
no sense for them. If the list is `editable`, a stray click writes to a field they have never heard of.

**Cause.** `ir.ui.view._order` is `"priority,name,id"`. Between two **primary** views of the same model
with the same priority, the winner is decided by **alphabetical name**. A new primary list view called
`stock.picking.gd.libro.list` sorts before `stock.picking.list` — `g` before `l` — and silently becomes
the default list for that model system-wide.

**Fix.** Every new primary view that is not meant to become the default gets an explicit low priority:

```xml
<record id="my_special_picking_list" model="ir.ui.view">
    <field name="name">stock.picking.special.list</field>
    <field name="model">stock.picking</field>
    <field name="priority">99</field>   <!-- never win the default -->
    <field name="arch" type="xml">
        <list editable="bottom" open_form_view="1">
            ...
        </list>
    </field>
</record>
```

Also note `open_form_view="1"`: in an `editable` list, clicking a row edits it inline instead of opening
the form. Users read that as the record being broken.

---

### 3. The module you are editing is not the module that runs

*(Odoo.sh, or any deployment where enterprise and custom addons share an addons-path.)*

**Symptom.** You fix a bug, deploy, and nothing changes. You add logging and it never appears. You start
doubting the deployment.

**Cause.** When two modules share a technical name, the one earlier in the addons-path wins. On Odoo.sh,
`src/enterprise` is resolved **before** `src/user`. If your custom module has the same name as one
shipped by Enterprise in this version, your entire module is dead code.

**Fix.** Before debugging anything, confirm which file the registry actually loaded:

```python
env['ir.module.module'].search([('name', '=', 'your_module')]).read(['state'])
import odoo.modules.module as m
print(m.get_module_path('your_module'))   # the path that really loaded
```

**The general lesson.** After a major upgrade, any custom module whose name collides with a newly
shipped standard or enterprise module becomes invisible. Check name collisions as part of the upgrade,
not as part of debugging.

---

### 4. Stored related fields silently desynchronise

**Symptom.** Two reports disagree about the same records, and each is internally consistent.

**Cause.** A stored related field caches a value copied from somewhere else. The upgrade can change the
source without recomputing the copies. Example: a stored `company_id` related to a location's company —
the upgrade assigned companies to locations, and the dependent records kept `NULL`.

**Fix.** After the upgrade, and after any change to base configuration, actively look for divergence
instead of waiting for it:

```sql
SELECT count(*)
FROM   stock_quant q
JOIN   stock_location l ON l.id = q.location_id
WHERE  q.company_id IS DISTINCT FROM l.company_id;
```

Write the equivalent check for every stored related field you rely on. `IS DISTINCT FROM` rather than
`!=`, so `NULL` mismatches are caught.

---

### 5. Scheduled jobs that outlived their code

**Symptom.** Nothing. A job runs on schedule, fails on an `AttributeError` because the method no longer
exists, and swallows it. You may also find duplicate jobs where the upgrade re-created one from XML data
while the old record survived.

**Fix.** Right after the upgrade, list the jobs that are failing and the ones that are duplicated:

```sql
SELECT id, cron_name, active, failure_count
FROM   ir_cron
WHERE  failure_count > 0
ORDER  BY failure_count DESC;

SELECT cron_name, count(*), array_agg(id)
FROM   ir_cron
GROUP  BY cron_name HAVING count(*) > 1;
```

Then verify that each remaining job's method still exists. Nothing surfaces these on its own.

---

## Reports and QWeb

### 6. Reports render with the permissions of the user who prints them

**Symptom.** An entire group of users cannot print a document. You, as administrator, can print it
perfectly. The traceback is an `AccessError` on a model that has nothing obviously to do with the report.

**Cause.** A QWeb template is rendered with the rights of the user requesting it. Any `t-if` or `t-out`
that traverses a many2one into a restricted model raises for users without that group — and the
developer, who is usually an administrator, never sees it.

A real case: `doc.company_id.external_report_layout_id.key`. That field is a many2one to **`ir.ui.view`**,
readable only by Settings and Website Editor groups. Every salesperson lost the ability to print quotes
for a day.

**Fix.** Any hop from a template into system configuration goes through `sudo()`:

```xml
<t t-if="doc.company_id.sudo().external_report_layout_id.sudo().key == 'web.external_layout_boxed'">
```

The standard `web.external_layout` does exactly this — it is the pattern to copy, not to invent.

**Dangerous models to traverse from a template:** `ir.ui.view`, `ir.actions.report`,
`ir.config_parameter`, `ir.sequence`, `certificate.certificate`.

**How to test it properly.** Render your reports while impersonating real non-administrator users from
each company, in a script, as a regression check:

```python
for user in env['res.users'].search([('share', '=', False)]):
    try:
        env['ir.actions.report'].with_user(user)._render_qweb_html(report_ref, [doc_id])
    except AccessError as e:
        print(f'{user.login}: {e}')
```

> Before "restoring" a permission you think is missing: `access_ir_ui_view_group_user,...,,0,0,0,0` is
> the **standard** v19 ACL. Check `base/security/ir.model.access.csv` in the server source before
> concluding the ACL is broken.

---

### 7. Patching a live view has no effect until you invalidate the template cache

**Symptom.** You update `arch_db` from `odoo-bin shell`, commit, and the server keeps serving the old
template — same traceback, same line — for as long as you are willing to stare at it.

**Cause.** Odoo serves compiled QWeb from memory. Writing the record does not recompile it.

**Fix.**

```python
env.registry.clear_cache('templates')
env.cr.commit()
env.registry.signal_changes()
```

Confirm it worked in the server log:

```
Invalidating caches after database signaling: [… 'templates' …]
```

A deploy also fixes it — but because of the restart, not because of your code.

---

### 8. Verifying a template change from the shell gives a false green

**Symptom.** You test your fix in `odoo-bin shell`, it renders perfectly, you declare victory, and the
user reports the same error.

**Cause.** The shell recompiles QWeb on every run, so it never reproduces what a long-running server
process is serving. It cannot fail the way production fails.

**Fix.** Verify from the server log or from a real user retrying. A successful report download looks
like `POST /report/download` returning **200 with a few hundred queries and seconds of work**; the
failure dies in ~14 queries and ~0.01 s. The shape of the log line tells you which one you got.

---

### 9. The document layout adds a grid to every table in every report

**Symptom.** Custom report tables suddenly have borders you never asked for, plus hairline artefacts.

**Cause.** The layout's table styles (`o_table_boxed`, `o_table_striped`) apply to every table in a
report. Separately, the Bootstrap reboot leaves `border-style: solid` with width 0 on
`thead/tbody/tr/td`, and wkhtmltopdf renders those degenerate rectangles as thin phantom lines.

**Fix.** Opt out with the official escape hatch:

```xml
<table class="table o_ignore_layout_styling">
```

**Two related wkhtmltopdf traps:**

- It may render a `<thead>` **without its text** — you get an empty band where the header should be. If
  a header comes out mute, make it the first normal row of the `tbody` instead (bold, thick
  `border-bottom`).
- The enterprise totals block carries a negative margin (`mt-n3`) that glues totals to the last row.
  Override `#total { margin-top: … }`.

---

## Schema and API changes

### 10. `account_account.code` is no longer a column

Account codes became company-dependent and now live in a `jsonb` column keyed by company id.

```sql
-- v14
SELECT code FROM account_account WHERE id = 42;

-- v19
SELECT code_store->>'1' AS code FROM account_account WHERE id = 42;
```

The same shape applies to any company-dependent field (properties), e.g.
`property_account_expense_id->>'1'`.

While you are writing accounting SQL: filter posted entries with `aml.parent_state = 'posted'`.

---

### 11. `ir_sequence.number_next` is a lie

**Symptom.** You diagnose a numbering problem by reading `number_next`, reach a confident conclusion, and
the conclusion is wrong.

**Cause.** When `implementation = 'standard'`, the real value lives in a PostgreSQL sequence.
`number_next` is a stale view of it; `number_next_actual` is the truth.

**Fix.** Read `number_next_actual`, and **never write through SQL** — a direct `UPDATE` does not touch
the PostgreSQL sequence, so the two drift apart. Always go through the ORM:

```python
seq.write({'number_next': 1234})
```

---

### 12. Smaller renames and removals

| v14 | v19 |
|---|---|
| `ir.ui.view._render(...)` | `env['ir.qweb']._render(ref, vals)` — returns `str`, not `bytes` |
| `invalidate_cache()` | `invalidate_model(fnames)` |
| `_recompute_dynamic_lines()` | removed |
| `stock_move.name` (column) | gone — use `reference` / `origin` |
| `stock_location.scrap_location` (column) | gone — scrap and adjustment locations share `usage = 'inventory'` |
| `mail_mail.subject` | lives on `mail_message` |

Also: `certificate_certificate.is_valid` is computed — including it in a `SELECT` breaks the query.

---

## Nightly jobs

### 13. New steps in standard cron jobs collide with old assumptions

**Symptom.** Something breaks more than twenty-four hours after the change that caused it, which is
long enough that you have stopped suspecting the change.

**Cause.** Standard scheduled routines gain new steps between versions. In v19, `_quant_tasks` gained
`_clean_reservations`, which resynchronises quant reservations against move lines. If your design
deliberately violates that invariant — for example warehouses where `reserved_quantity` equals
`quantity` on purpose — the new step fights your model every night.

**Fix.** Skip the new step for the records that legitimately break the invariant, via context, rather
than disabling the whole job:

```python
def _quant_tasks(self):
    return super(StockQuant, self.with_context(skip_reservation_sync=True))._quant_tasks()
```

**The general lesson.** After an upgrade, read the **next morning's** logs, not just the first hour.
Anything on a nightly schedule reports a day late: procurement scheduler, quant tasks, mail queue,
recurring invoices.

---

## How to hunt for the ones not on this list

The entries above are instances of five questions worth asking about your own codebase:

1. **What did I filter on that might have changed its default?**
   Silent empty result sets are the most expensive failure mode in an upgrade.

2. **What did I write that competes for a default?**
   Views, sequences, ACLs, layouts. Priority ties are resolved by rules you did not choose.

3. **What runs with someone else's permissions?**
   Reports, portal pages, anything reached by a non-administrator. Test as them, in a script.

4. **What is cached, and by whom?**
   Templates, the registry, stored computed fields, PostgreSQL sequences. Writing the source is not the
   same as invalidating the copy.

5. **What only runs at night?**
   Its first symptom arrives a day late, by which time nobody connects it to the deploy.

And the rule underneath all of them:

> **Treat silence as unverified, not as success.** If a routine reports that it processed records, check
> the count. A job that says "done" having done nothing is the most expensive state a system can be in.

---

## Contributing

If you hit an Odoo 19 failure that raised no error, a PR adding it in the same
symptom → cause → fix shape is welcome. Framework behaviour only — no employer data, no customer
names, no configuration specific to one installation.

## License

[MIT](LICENSE) — use these however you like.

---

Written by [Sebastián Allende](https://ssebv.github.io) after upgrading an ERP that four companies
depend on, in three countries, without losing a record. More at
[ssebv.github.io/writing](https://ssebv.github.io/writing/).
