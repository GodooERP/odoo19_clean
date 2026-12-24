# How to remove Help / My Odoo.com Account / Install App from the Odoo user (avatar) menu

Direct core-code fix in `odoo19_clean` — **no addon override**.

> Context: a previous change hid these entries with a workspace addon
> (`addons/dvo_web_tweaks`, JS asset calling `registry.remove(...)`).
> The desired fix now is to delete the entries in the core `web` addon
> itself and remove that addon. Note this overrides the workspace rule
> “Do not edit `./odoo19_clean`” (`AGENTS.md`) for this one file — the
> requester has explicitly approved that. Also note `odoo19_clean/` is
> gitignored in this repo, so the core edit cannot be committed/pushed
> from here; it only lives in this local trimmed tree and must be
> re-applied if that tree is ever regenerated.

## 0. Locate the code

All three entries are defined and registered in one file:

```
odoo19_clean/odoo/addons/web/static/src/webclient/user_menu/user_menu_items.js
```

Find them (line numbers may shift — search by name):

```sh
grep -n "supportItem\|odooAccountItem\|installPWAItem\|add(\"support\"\|add(\"odoo_account\"\|add(\"install_pwa\"" \
  odoo19_clean/odoo/addons/web/static/src/webclient/user_menu/user_menu_items.js
```

| Entry | Function (delete) | Registration (delete) |
|---|---|---|
| Help | `supportItem` | `.add("support", supportItem)` |
| My Odoo.com Account | `odooAccountItem` | `.add("odoo_account", odooAccountItem)` |
| Install App | `installPWAItem` | `.add("install_pwa", installPWAItem)` |

Optional safety first: `cp user_menu_items.js user_menu_items.js.bak`

## 1. Delete the three functions and registrations

In `user_menu_items.js`:

1. Delete the whole `supportItem` function (Help).
2. Delete the whole exported `odooAccountItem` function (My Odoo.com Account).
3. Delete the whole `installPWAItem` function (Install App).
4. Delete their three `.add(...)` registrations. The registry block at the
   bottom of the file must end up as:

   ```js
   registry
       .category("user_menuitems")
       .add("shortcuts", shortCutsItem)
       .add("separator", separator)
       .add("preferences", preferencesItem)
       .add("log_out", logOutItem);
   ```

5. Clean up imports that are now unused (optional but tidy):
   - `import { rpc } from "@web/core/network/rpc";` — only used by `odooAccountItem` → remove.
   - `import { session } from "@web/session";` — only used by `supportItem` → remove.
   - Keep `browser` (still used by Log out), `markup`, `isMacOS`, `_t`, `user`, `registry`, `Component`.

   Leaving the unused imports in place also works; removing them is just cleaner.

## 2. Fix the core test that references the deleted code

File: `odoo19_clean/odoo/addons/web/static/tests/webclient/user_menu.test.js`

- Remove `odooAccountItem` from the import of
  `@web/webclient/user_menu/user_menu_items` (keep `preferencesItem`).
- Remove the test registration `userMenuRegistry.add("odoo_account", odooAccountItem);`
  and the assertion expecting the text “My Odoo.com Account”
  (search for `odoo_account` / `My Odoo.com Account` in that file).

Nothing else in the trimmed tree imports these functions
(`grep -rn "odooAccountItem\|supportItem\|installPWAItem" odoo19_clean/odoo/addons/web` should only hit the test file, which you just fixed).

## 3. Remove the old `dvo_web_tweaks` addon

Do this in this order so the DB doesn’t reference a missing module:

1. **Uninstall the module in the database** — either:
   - Odoo backend UI: *Apps* → search `dvo_web_tweaks` → *Uninstall*; or
   - Shell: stop the server, then
     ```sh
     cd odoo19_clean
     ../venv/odoo-core/bin/python ./odoo/odoo-bin shell -c console.conf -d dvo_app \
       --addons-path=./odoo/addons,./addons,./theme_addons,../addons <<'PYEOF'
     env["ir.module.module"].search([("name", "=", "dvo_web_tweaks")]).button_uninstall()
     env.cr.commit()
     PYEOF
     ```
     then start the server once with `--stop-after-init` (or just restart normally) so the uninstall is processed.
2. **Delete the addon directory**:
   ```sh
   git rm -r addons/dvo_web_tweaks
   ```
   (or plain `rm -rf` if you’d rather stage the deletion yourself).

## 4. Restart and verify

Restart Odoo natively (dev mode, no Docker):

```sh
cd odoo19_clean
../venv/odoo-core/bin/python ./odoo/odoo-bin -c console.conf -d dvo_app \
  --addons-path=./odoo/addons,./addons,./theme_addons,../addons
```

(Including `./theme_addons` matters on this DB — see `TODO.md` caveat about `muk_web_dialog`.)

Verify in the browser:

1. Open http://localhost:8069/web/login, sign in (e.g. `dcb_food` / `dcb_food` in dev).
2. **Hard refresh** the backend page (Ctrl+Shift+R) so the old JS bundle isn’t cached.
3. Click the user avatar (top right). Expected dropdown, nothing else:

   ```
   Shortcuts        Ctrl+K
   ─────────────────────
   My Preferences
   Log out
   ```

   “Help”, “My Odoo.com Account”, and “Install App” must all be gone.

4. Optional bundle sanity check: the served `web.assets_web.min.js` bundle
   must no longer contain the user-menu registrations for `support` /
   `odoo_account` / `install_pwa` (strings may exist elsewhere in unrelated
   code — check specifically for the registrations).

## Troubleshooting

- **Entries still show**: you’re likely looking at a cached bundle
  (hard-refresh / clear site data), or the server wasn’t restarted, or you
  edited a different copy of `web` than the one on the active
  `--addons-path`. Confirm with the `grep` in step 0 against the exact
  file the server loads.
- **JS console errors after editing**: check the import cleanup — don’t
  remove `browser` (Log out needs it), and keep the registry chain syntax
  valid (trailing `.add("log_out", logOutItem);`).
- **“My Preferences”/Log out broke**: you deleted too much — restore from
  the `.bak` copy from step 0 and redo step 1 carefully.

## Aftermath / notes for the repo owner

- The `dvo_web_tweaks` deletion is a normal repo change (commit it with
  the rest of the cleanup).
- The `odoo19_clean` edit is **not committable** (gitignored): record in
  `TODO.md` that the trimmed tree has a local patch, and re-apply this
  doc after any regeneration of `odoo19_clean`.
- Consider amending `AGENTS.md` with a narrow exception for this file if
  more core edits like this are planned.
