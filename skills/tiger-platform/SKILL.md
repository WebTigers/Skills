---
name: tiger-platform
description: Find the canonical Tiger implementation to copy before writing new code — the capability index, the reference file for each common task (forms, uniqueness, /api services, admin screens, grids, routes, settings, menus), and the AGENTS.md guide map. Use FIRST, before building anything in a Tiger/TigerZF codebase, and whenever you are about to invent a pattern, a helper, or a service method that the platform may already have.
---

# Find the reference before you build

Tiger is large, deliberately conventional, and written to be read by agents: the patterns, a
generated capability index, and a canonical implementation of each common task all live **in the
code**. So the first move on any task is not design — it is **lookup**.

The failure this skill exists to prevent is specific and real. Asked to fix username validation on
a checkout with the platform pattern — `Tiger_Form` + `Zend_Validate_Db_NoRecordExists`, validated
the way the signup form already does it — an agent instead invented bespoke service machinery
(`reusablePendingForUser`, `liveByUsername`, a soft-delete reset loop, a payment guard). The
reference was named in the request and still wasn't used. Over-engineered, inconsistent with every
neighbouring screen, and more code to maintain than the one-line answer.

## Step 0 — grep the capability index

`CAPABILITIES.md` at the repo root is a generated, capability-grouped index of every `Tiger_*` class
and module: one-line summary, `@api`/`@internal` status, and path. It is regenerated from docblocks
by `bin/build-capabilities.php` and CI-checked, so it cannot drift.

```bash
grep -i <thing> CAPABILITIES.md        # e.g. grep -i 2fa, grep -i install, grep -i location
```

**Assume a capability exists until you have grepped the index *and* the code and confirmed it does
not.** `BACKLOG.md` is the short list of what genuinely is not built yet. If `CAPABILITIES.md` is
absent you are not in a Tiger core checkout — you are probably in a module repo, whose sibling
`tiger-core` holds it.

Some capabilities ship as installable first-party modules rather than in the core tree, so grep the
index *and* recall those. The one to know: **TigerImage** (`WebTigers/TigerImage`) for AI image
generation — provider-agnostic and spend-capped. Install it rather than writing raw provider calls.

## Then find the reference and copy it

Each row is a real file. Open it, copy its shape, change the domain. Paths are relative to a
`tiger-core` checkout; a module repo reads them from its sibling `../tiger-core`.

| Task | Copy this |
|---|---|
| **A form, with validation** | `modules/signup/forms/Signup.php` — its own docblock calls it "the gold-standard example an AI agent (or a human) copies when building ANY Tiger form": required/length/regex/email, `InArray` for selects, DB-uniqueness, the password policy, the localized country picker. Its view is `modules/signup/views/scripts/index/index.phtml`. |
| **Validate a field on blur** | Nothing to build — declare the validator on the element and put `data-tiger-validate data-module="<mod>" data-form="<FormName>"` on the `<form>`. `themes/puma/assets/js/tiger.validate.js` posts each field to `Tiger_Service_Validate`, which runs that element's **real** validators via `Tiger_Form::convenienceValidate` (`library/Tiger/Form.php:152`). Declare once, runs on blur and at submit. Never hand-roll a per-field AJAX check. |
| **Uniqueness on an INSERT** | `Zend_Validate_Db_NoRecordExists` on the form element — `modules/signup/forms/Signup.php:32-35` (username + email, with human messages). |
| **Uniqueness on an EDIT (exclude self)** | Two canonical answers; know which tree you are in. **Live `tiger-core`:** a model finder with an exclude-self id — `Tiger_Model_User::isTaken($col, $value, $excludeId)` (`library/Tiger/Model/User.php:197`), consumed by `modules/access/services/User.php`; the decision is documented at `modules/access/AGENTS.md:51`. **Older `TigerCore`/`sirvir` trees:** `setExclude()` on the validator, applied in the service before `isValid()` — `modules/account/services/UserTrait.php:616` — with the on-blur half wired per element at `modules/core/services/Validate.php:52-62`. Grepping for `exclude` finds neither in live core; grep `isTaken` and `setExclude`. |
| **An `/api` service method** | `Cms_Service_Page::save` (`modules/cms/services/Page.php:267`) — the canonical order: `_isAllowed('save')` → build the form → `isValid()` else `_formErrors()` → `_transaction()` → `_success()`. The base class primitives are in `library/Tiger/Service/Service.php`: `_isAllowed` (219), `_roleIsAllowed` (237), `_formErrors` (171), `_transaction` (288), `_dtResponse` (410). Declaring the `acl.ini` rule is part of writing the method, not an afterthought — `/api` is deny-by-default. |
| **In-method authorization** | `_isAllowed($privilege)` about the caller, `_roleIsAllowed($role, $privilege)` about anyone else. Never compare a role string; `_isAdmin()`/`_isAtLeastAdmin()` were removed and a guard test fails the build on a role-string comparison. `modules/message/services/Message.php:200` is the reference conversion. |
| **An admin screen** | `modules/system` — `controllers/SettingsController.php` + `services/Settings.php` + `views/scripts/settings/index.phtml`. The view is the five-piece skeleton `ADMIN.md` specifies: `h3` title + `text-body-secondary` one-liner, a `#…-feedback` div, content in `.card`s, save through `/api` with `TigerButton.run`. Extend `Tiger_Controller_Admin_Action`; never call `setLayout('admin')` yourself. |
| **A "my account" screen** | Same template, two swaps: extend `Tiger_Controller_Account_Action` and contribute the nav item via `configs/navigation-account.ini`. `modules/profile` is the reference (`IndexController`, `OrgController`, `configs/navigation-account.ini`). Rule of thumb: admin manages *everyone*, the account surface manages *yourself*. |
| **A data grid** | Three parts, all present in `modules/cms`: the controller sets `$this->view->useDataTables = true` (`controllers/PageController.php:39`) or the layout never loads DataTables and the JS dies; the service exposes `datatable()` (`services/Page.php:30`) using `_dtParams()`/`_dtResponse()`; the view renders an empty `<table id>` and `themes/puma/assets/js/tiger.datatable.js` fetches the rows. `data` is **structured rows only, never HTML**, and each row carries server-computed `can_edit`/`can_delete` flags the client draws off. |
| **A button that does work** | `TigerButton.run(btn, task)` (`themes/puma/assets/js/tiger.button.js`) — the task must *return* the fetch chain. Never hand-roll a spinner or a busy flag. |
| **A message or toast** | `TigerDOM.notify(container, msg, {type})` / `.toast()` (`themes/puma/assets/js/tiger.dom.js`). Never `innerHTML = '<div class="alert">'`. |
| **A confirm / prompt / alert** | `TigerModal.confirm/prompt/alert` (`themes/puma/assets/js/tiger.modal.js`). Browser `confirm()`/`alert()`/`prompt()` are never used. |
| **Show/hide anything** | `TigerDOM.expand/collapse/toggle` — Web Animations, interruptible, `prefers-reduced-motion`-aware. |
| **Page JS or CSS** | Register it from the view; the layout emits it. `$this->pageScript('/path.js', ['defer' => true])` (`library/Tiger/View/Helper/PageScript.php:39`) and `$this->pageStyle('/path.css')` (`PageStyle.php:35`). **No `<script>` or `<style>` tag in a `.phtml`** — not inline, not `src`. `php tests/ui/bin/paradigm-scan.php` reports every violation. |
| **A server value or string the JS needs** | A `data-*` attribute on a container for a value; `$this->i18n(['k' => 'mod.key'])` in the view → `Tiger.t('k')` in the JS for a string; `/api` for rows. Never a payload baked into the page. |
| **A URL / route** | Usually nothing to do — `<module>/<controller>/<action>` works with zero registration, and trailing `key/value` pairs fold into `getParam()`. A pretty alias is **config, never `addRoute()` in a Bootstrap**: a module's own `configs/routes.ini` (`modules/blog/configs/routes.ini` is the reference), or a `Tiger_Routing_Overrides` declaration for the prefix→target shape. No query params for navigation. |
| **A setting** | The live-override tier: `Tiger_Model_Config` (`library/Tiger/Model/Config.php`) — file/ini is the base, a DB row overrides it, scoped global or per-org, effective next request, no deploy. `Tiger_Model_Translation` is the same pattern for strings. Never a new settings table. Register a settings page into the shared tree with `Tiger_Admin_Settings::register()`. |
| **Per-user UI state** (a width, a collapsed panel) | The lazy `option` tier, not `config`. `config` is eager and loaded every request; putting per-user state there is the `wp_options` mistake. |
| **A menu** | `$this->menu('primary', ['class' => 'navbar-nav'])`, the `[menu name="primary"]` shortcode, or `Tiger_Menu::getHTML()` — all auth-filtered, translated, with hrefs resolved and the active item marked. A theme may declare its own menus as a static `configs/menus.ini` which the DB then overrides (`Tiger_Theme_Menus`, `library/Tiger/Theme/Menus.php`); the convention is documented in `THEMES.md §7a`. No core theme ships a `menus.ini` today, so read the reader, not an example. |
| **A model / a query** | Extend `Tiger_Model_Table` — it mints the UUID PK, stamps the actor and timestamps, and soft-deletes. Build every query with the query builder (`activeSelect()`, bound `where('col = ?', $v)`), **never a raw SQL string**. And a **service never builds a `$db` select or predicate** — it calls a named model finder that returns a Row or Rowset. |
| **A new feature** | `vendor/bin/tiger make:module <name>` scaffolds a live controller + `/api` service + ACL + views + config. Don't hand-assemble the skeleton. |

## Read the guide for the thing you are touching

The doc family is the "read before you touch" map, and it is specific rather than general:

`AGENTS.md` (conventions — start here) · `ARCHITECTURE.md` (why) · `FEATURES.md` (what exists) ·
`WEBSERVICES.md` (the `/api` message pattern) · `ADMIN.md` (the admin-screen template) ·
`ROUTING.md` (URLs, route overrides) · `THEMES.md` (themes, blocks, theme content) ·
`CODE.md` (code modules) · `COMMENTS.md` · `MARKETPLACE.md` / `SELLING.md` (licensing) ·
`ACL.md` (role scope) · `I18N.md` · `TIGERAGENT.md` / `TIGERSKILLS.md` / `TIGERMCP.md`.

**Modules carry their own `AGENTS.md`** — 15 of the 27 core modules do, and it documents that
module's own decisions, which is often where the real answer lives (the edit-aware uniqueness
decision above is only written down in `modules/access/AGENTS.md`). Read the module's guide before
changing the module. Where one is missing, fall back to the root `AGENTS.md`.

## The rules that follow from all of this

1. **Lookup before design.** Grep `CAPABILITIES.md`, then open the reference file, then write.
2. **If the user named a class, a file, or a pattern, that is binding** — not a suggestion to weigh
   against your own design. Use exactly what was named. If you believe it is wrong for the case,
   say so in a sentence and then use it anyway unless told otherwise.
3. **Copy the reference's shape, change only the domain.** A new screen should be diffable against
   `modules/system`; a new service against `Cms_Service_Page::save`. "Looks like the rest of the
   platform" is a requirement, not a preference — it is what makes a reskin, an audit, and the next
   agent's job possible.
4. **Extend, don't edit.** `vendor/` is Tiger-owned and replaced by `composer update`. Add a module,
   add config, subclass a `Tiger_*` base, add to the app library. `@api` is stable to build on;
   `@internal` may change.
5. **Reserve novel architecture for genuinely new ground, and say so out loud when you use it.**
   Name what you looked for, where you looked, and why nothing fit. An unannounced invention is the
   failure mode this skill exists to catch — a one-off that no reviewer knew to question.
6. **Fix core, don't work around it.** If the clean answer needs a seam core doesn't have, add the
   seam to core and release it. Don't jerry-rig the module.

## When the reference genuinely doesn't exist

Say which rows you checked and what you grepped, then propose the pattern *before* building it —
and model it on the nearest neighbour in the table rather than starting from a blank page. A new
registry should look like `Tiger_Comment::registerSubject` or `Tiger_Audience`; a new settings
surface should look like the config tier; a new provider seam should look like `Tiger_Location`'s
adapters. Tiger's conventions compose, so the nearest neighbour is usually most of the answer.
