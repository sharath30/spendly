# Spec: Registration

## Overview
This feature implements account creation for Spendly. The `GET /register` route and `register.html` template already exist and render a form, but submitting it does nothing — there is no `POST /register` handler. This step wires up that handler: validating input, rejecting duplicate emails, hashing the password with werkzeug, and inserting the new user into the `users` table created in Step 1. It is the first step where a user is actually written to the database outside of seeding, and it unblocks Login (session creation) and Profile (Step 4), both of which need a real user record to work against.

## Depends on
- Step 1 — Database setup (`database/db.py` schema, `get_db()`, `init_db()`) must be complete. The `users` table (id, name, email, password_hash, created_at) already matches the fields collected by `register.html`.

## Routes
- `POST /register` — Validate submitted name/email/password, reject duplicate emails, hash the password, insert the user, then redirect to `/login` — public

`GET /register` stays as-is (already implemented, no change in behavior).

## Database changes
No database changes. The existing `users` table schema (`database/db.py`) already has every column this feature needs. Two new query functions are needed in `database/db.py` (not a schema change):
- `get_user_by_email(email)` — used to check for duplicates before insert
- `create_user(name, email, password_hash)` — inserts the new row and returns the new user's id

## Templates
- **Create:** none
- **Modify:** `templates/register.html` — change the form's hardcoded `action="/register"` to `action="{{ url_for('register') }}"` (CLAUDE.md forbids hardcoded URLs); the existing `{% if error %}` block is reused to surface validation/duplicate-email errors on re-render, no structural change needed there

## Files to change
- `app.py` — add `POST` handling to the existing `register` view (validate form fields, call the new `database/db.py` functions, handle the duplicate-email case by re-rendering `register.html` with `error` set, redirect to `/login` on success)
- `database/db.py` — add `get_user_by_email()` and `create_user()`
- `templates/register.html` — fix hardcoded form action

## Files to create
None.

## New dependencies
No new dependencies. `werkzeug.security.generate_password_hash` is already used in `database/db.py`.

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only — no f-strings or `.format()` in SQL
- Passwords hashed with `werkzeug.security.generate_password_hash` before insert — never store plaintext
- Use CSS variables — never hardcode hex values
- All templates extend `base.html`
- All DB logic (duplicate-check query, insert) lives in `database/db.py`, never inline in `app.py`
- Route function in `app.py` does only: read form data → call db functions → render/redirect — no query building in the route
- Server-side validation is required even though the form has `required`/`type=email` attributes client-side (those are trivially bypassed)
- On duplicate email, re-render `register.html` with the previously entered `name`/`email` and an `error` message — do not lose user input
- Do not implement `POST /login`, `/logout`, or `/profile` — those remain stubs per CLAUDE.md until their own steps

## Definition of done
- [ ] Submitting the register form with a new name/email/password creates a row in `users` with a hashed (not plaintext) password
- [ ] Submitting with an email that already exists re-renders `register.html` with an error message and does not create a duplicate row
- [ ] Submitting with a missing name, email, or password is rejected server-side (not just by browser validation) with an error shown
- [ ] On success, the browser is redirected to `/login`
- [ ] `templates/register.html` form posts via `url_for('register')`, not a hardcoded path
- [ ] `app.py`'s `register` view contains no raw SQL — all queries go through `database/db.py`
- [ ] App starts on port 5001 with no errors and `/register` renders and accepts submissions
