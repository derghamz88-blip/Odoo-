# CLAUDE.md — Odoo- (phone page of the IAT WhatsApp -> Odoo app)

> **Read first:** the private repo `derghamz88-blip/iat-hub` (CLAUDE.md there) is the entry point and full map of all IAT apps; then come back here.

Single `index.html`, GitHub Pages: derghamz88-blip.github.io/Odoo-/ (`#inventory` opens the Inventory tab). Live on merge. It is the phone twin of `wa_app/web/index.html` in iat-laptop: same JS, keep both in step (change one -> change the other in iat-laptop).

## How it works
- It does NOT talk to Odoo directly. Commands go through Firebase (project `iat-wa-orders`) to the laptop: `wa_cloud.py` forwards only paths in its `ALLOWED` list to `wa_app_server.py` (port 8766). A new `/api/...` path must be added in iat-laptop `wa_cloud.py` too. Paths in use: state, live, search, map/unmap, edit, remake, paste, newcust, setcust, notname, ignore, msg, report, history, date, clear, settings, names, locations, drivers_list, driver, driver_rename, trucks, truck_load, truck_cancel, truck_locs, inventory, inventory/preview, inventory/apply.
- A second Firebase app `inventory` signs in to project `iat-inventory-cbbd5` and reads `published/odoo_count` (count xlsx base64 from the IAT-Inventory- app) and feeds it to `/api/inventory/preview` then `/apply`; server warns when unit differs from Odoo UoM.
- Features: quotations list/edit, Match (official name as main label + Ref under it; offers to save order name as Ref), New customer, drivers (Excel DAta O4:O14 via server), Truck Sales, date tool, Inventory upload.
- No keys or passwords in the page except the public Firebase web config; never add Odoo credentials.

## Rules (قواعد ثابتة)
- Before any change read `IAT_APPS_MAP.md` (OneDrive `IAT_backup\`) and open the latest real file; never rely on an old chat or memory. After a change, update its change log (سجل التعديلات) and tell Dergham where the new file goes.
- Never move or rename files in the map section 3 "الملفات اللي الشغل معتمد عليها" (production.xlsm, print stickers.xlsx, iat_learn.json, iat_learn_drop.json, names_book.json, products_book.json, signal files, IAT_archive/, IAT_tender_days/, Desktop date/print folders).
- Never commit, print or show `odoo_key.txt` or any key, password, PIN, token, `config.json`, WhatsApp link folder. Settings, state, books and logs stay out of git.
- Odoo: show Dergham any change before doing it. The Odoo MCP connector is read-only.
- Dubai time (UTC+4). Next Day orders/quotations arriving after ~10:00 Dubai belong to the NEXT production day; Tender goes to a later day too. Only Fresh can be same-day.
- Breast stays kg (never turn "kg breast" into trays/Breast 500).
- Cancelling in the quotations app (wa_app) removes it from quotations ONLY, never from IAT Orders. Cancels from WhatsApp X / reply / deleted message still sync.
- WhatsApp message formats (orders, date message, alerts, replies like "S05340 HABIB") must not change: bots and parsers depend on them.
- Driver names have one source: production.xlsm sheet DAta O4:O14.
- Reply to Dergham in Levantine Arabic; code and files in English.

## Workflow
Change = branch + pull request. Dergham approves the merge. Never push to main. PR body starts with the attribution lines required by the project.

## Keep this file current
Any PR that changes how this app works, a rule, a file location or a definition must update this file in the same PR, and add a one-line dated entry to "Recent changes" below. Keep it short: no keys, passwords, PINs or tokens, and no details that are already clear from the code.

## Recent changes
- 2026-12-20: Cleaned the text (stray escape marks, spacing); added "Keep this file current" and this log.
- 2026-12-20: Added the "Read first" pointer to the private iat-hub repo (map of all apps).
