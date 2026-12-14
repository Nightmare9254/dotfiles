---
name: show-changes
description: "Click through every user-visible change on a branch with Playwright and screenshot it at mobile and desktop sizes, before and after, so the user can see how it looks. Use after implementing client/UI work, as the last step of /implement-spec or /implement, or when the user asks to see what changed in the app."
---

Show the user what a branch changed in the client, as screenshots they can scan in a minute. This is for looking, not testing: it proves nothing about behaviour, and it fixes nothing.

Inputs: the branch to show (default `HEAD`) and a **base** to compare against (the branch it forks from, or what the user names). The spec and tickets, if there are any.

## 1. Build the shot list

Run `git diff --name-only <base>...<branch>` and keep the client files: routes, pages, components, styles, translations. If nothing the user can see changed, say so and stop.

Turn the diff into a **shot list**. Each shot is one screen in one state:

- a short name (`horse-profile-diet-tab`);
- how to reach it: a URL, or the clicks from a URL (open a modal, fill a form, trigger a validation error);
- which account or data it needs.

Map changed components to the routes that render them. Read the spec's user stories and the tickets: they name the flows, including states a URL alone does not reach (empty, error, long content, a modal open). One shot per changed state, not one per file. Shared components used on many pages get one or two representative pages, not all of them.

## 2. Learn how this project runs

Read the project's own docs before touching the app: `AGENTS.md` and whatever it points at for the local stack. Find out:

- how to start the client and API, and their URLs;
- **which checkout the running stack serves**: a worktree's code is often not what is on screen;
- how to sign in: seed or fixture accounts, where passwords live, where OTPs and magic links land;
- rate limits that a fast click-through will hit.

Read passwords inside the script from the file or env var that holds them. Never write them into chat, the shot list or the output.

If the project already has a Playwright package (look for `playwright.config.*`), reuse its config, base URL and helpers (sign-in, seeding, mail). Do not add specs to its test suite.

## 3. Get the branch on screen

Pick the least intrusive option that shows the branch:

1. The stack already serves the branch: use it.
2. Only client code changed: start a second client dev server from the branch's worktree on a free port, pointed at the running API.
3. The backend changed too and the stack only serves the user's main checkout: **ask the user** before switching or merging anything there. It is their working tree.

A fresh worktree lacks the gitignored files the app needs. Copy the untracked `.env*` files of the client from the main checkout (never print them), and install dependencies.

Auth often trusts only the main client's origin, so a sign-in on a second port fails. Cookies for `localhost` are shared across ports: sign in on the trusted origin and reuse that session on the other port.

Stop any server you started, and remove any worktree you created, when you are done. Undo any config you touched to start them.

## 4. Write and run the script

Write one Playwright script that walks the shot list. Keep it next to the output (step 6) so it can be rerun after fixes.

To use the project's Playwright from the output folder, symlink its `node_modules` there and run `playwright test -c <output folder>` with a config of your own.

- Two projects: **mobile** (`devices["iPhone 13"]` with `browserName: "chromium"`) and **desktop** (1440×900).
- `fullPage: true` for pages. For an open modal or drawer, take a viewport shot: it is fixed to the screen, and a full-page shot misplaces it.
- `animations: "disabled"` on every shot, and wait for the last element of a dialog (its footer button) before shooting, or you capture it mid-fade.
- Before each shot, wait for an element the screen shows when ready (a heading, a test id), never a fixed sleep.
- A full-page shot does not show what a wide table hides behind horizontal scroll, and on mobile that is often exactly the changed columns. When a scroll container is wider than its box, add a shot scrolled to its right edge.
- Sign in once per account and reuse the storage state, so the run stays under any rate limit.
- Freeze the clock with `page.clock.setFixedTime()` and mask other content that changes between runs (random ids), so before and after differ only where the code does.
- Hide dev-only overlays (devtools buttons, debug widgets) with an injected style before each shot.
- Set the Playwright `outputDir` inside the output folder. On failure its error context records every typed value, passwords included. Delete it, and any saved storage state, when the run is done.

A shot whose steps fail is a finding, not a reason to give up the run: record the failure and the last screenshot, and go on.

**Before shots:** if the base can run cheaply (a worktree of `<base>` with a client server of its own), run the same script against it. If it can't, take after shots only and say so. A screen that is new on the branch has no before.

## 5. Look at every screenshot yourself

Open each image. Note what looks wrong, especially on mobile: horizontal overflow, cut-off or overlapping text, untranslated keys, broken images, layout that differs from the desktop for no reason, missing empty or error states. Compare before with after: flag changes the diff did not intend.

For each difference, check it against the diff (renamed labels live in translation files) and the tickets. Say whether it is a regression or was already there in before.

List what the run could not show and why, for example states that need a real send, a payment or data the seed lacks. Do not trigger side effects (sending messages, charging credits) to reach a state unless the user asked for it.

Report problems. Do not fix them here: fixing is the caller's next step.

## 6. Present it

Write everything to `.scratch/<feature>/screenshots/` (or `screenshots/<branch>/` in the scratch dir when there is no feature folder). Put a `.gitignore` containing `*` in that folder first, so nothing in it is ever committed.

- PNGs named `<NN>-<shot>-<mobile|desktop>-<before|after>.png`;
- the script;
- `index.md`: one section per shot with its name, how it was reached, and a table with mobile and desktop as columns and before and after as rows, images embedded with relative paths. Problems from step 5 go at the top, each linked to its shot.

Give the user the `index.md` (send it as a file when a tool for that exists), with the problem list in your message. When a PR body is written afterwards, `/pr` can take its Evidence from these shots.
