# Contributing to Kitchen Cupboard

Welcome! This is our house's app, and it's **live**: every housemate uses it daily. This guide is how to experiment, tweak and build new things without breaking the version everyone relies on.

**The short version:** work on a branch, try it on its preview link, open a pull request, and Saheed merges it. Database changes are requests, not pushes.

- [How changes reach the live app](#how-changes-reach-the-live-app)
- [One-time setup](#one-time-setup)
- [Working with Claude Code](#working-with-claude-code)
- [Making a change, step by step](#making-a-change-step-by-step)
- [The live database: what to be careful with](#the-live-database-what-to-be-careful-with)
- [Asking for a database change](#asking-for-a-database-change)
- [What's easy to change yourself](#whats-easy-to-change-yourself)
- [If something breaks](#if-something-breaks)
- [Never do this](#never-do-this)

## How changes reach the live app

```text
your branch  →  push  →  Vercel preview link (test it)  →  pull request  →  Saheed merges  →  live
```

- **`main` is the live app.** Anything merged into it goes to everyone's phones within a minute.
- **Every other branch gets its own preview link** (an exact copy of the app at that branch), so you can try anything without affecting anyone.
- **The database is shared** by the live app *and* every preview. That's the one thing a preview can't isolate; see [the live database](#the-live-database-what-to-be-careful-with).

## One-time setup

1. **Accept the GitHub invite** to `its-sameena/kitchen-cupboard`.
2. **Get the code and the tools:**
   ```bash
   git clone https://github.com/its-sameena/kitchen-cupboard.git
   cd kitchen-cupboard
   npm install
   ```
   You need [Node.js](https://nodejs.org) 22 or newer, and [Claude Code](https://claude.com/claude-code).
3. **Create `.env.local`** in the project folder with the three values Saheed sends you:
   ```
   VITE_SUPABASE_URL=...
   VITE_SUPABASE_ANON_KEY=...
   VITE_VAPID_PUBLIC_KEY=...
   ```
   These are the same "public" values the live app already uses, safe for you to have. **You won't get, and don't need:** the service-role key, the database password, or the Gemini key. `.env.local` is gitignored, so it never gets committed.
4. **Run it:**
   ```bash
   npm run dev
   ```
   Open the **Local** address on your computer. To try it on your phone, open the **Network** address it prints (same Wi-Fi).
5. **Use a test kitchen** for experiments (see below): on the welcome screen, tap **Start a new one**.

## Working with Claude Code

Open Claude Code in the project folder. It automatically reads **`CLAUDE.md`**, which explains how the app is built and the house rules, including that contributors don't push to `main` or change the live database. The guides in **`docs/`** are written so you (or Claude) can point at one instead of the whole project, which saves time and tokens.

Good ways to start a session:
- *"Read CONTRIBUTING.md and docs/customising.md. On a new branch, make the grocery list rows more compact."*
- *"Explain how the Toolbox physics works, no edits."* (Point it at `src/toolbox/stage.ts`.)
- *"I want a new feature: … Plan it first, tell me if it needs a database change, don't write code yet."*

Tips from [docs/working-with-claude.md](docs/working-with-claude.md):
- **One task per session:** start a new one for the next idea.
- **Name the file** if you know it.
- **Attach screenshots** for anything visual.
- **Ask Claude to "run the checks"** before you push.

## Making a change, step by step

1. **Start a branch** from the latest `main`:
   ```bash
   git checkout main && git pull
   git checkout -b yourname/short-description
   ```
2. **Make the change** (with Claude), watching it live with `npm run dev`.
3. **Run the checks.** Claude knows them all from `CLAUDE.md`; the main ones are:
   ```bash
   npx tsc --noEmit -p .   # types
   npm run build           # it builds
   npm run test:db         # only if you touched anything in supabase/
   ```
4. **Commit and push your branch:**
   ```bash
   git add -A && git commit -m "Short description of what changed"
   git push -u origin yourname/short-description
   ```
5. **Test the preview on your phone.** The link appears on GitHub next to your branch's latest commit, and on the pull request.
6. **Open a pull request** into `main`: on GitHub, or `gh pr create`. Say what you changed and why, add before/after screenshots, and mention anything Saheed should check.
7. **Saheed reviews and merges.** Once merged, it's live. If he asks for changes, push more commits to the same branch; the preview updates.

**Version number:** for anything housemates will notice, bump `version` in `package.json` (e.g. 0.16.3 → 0.16.4, or 0.17.0 for a new feature). It's shown in House and attached to feedback.

## The live database: what to be careful with

Your local app and every preview use **the real database**. Rules in the database keep each kitchen's data separate, so:

- **Experiment in your own test kitchen.** Anything you add, delete or break there can't touch the house's kitchen. Switch back to the real kitchen only to use the app normally.
- **In the real kitchen, actions are real:** starting a grocery run notifies everyone, deleting an item deletes it for everyone, and so on.
- **You can't change the database's structure** (new tables, columns, functions). Only Saheed can apply those, which is deliberate: see the next section.

## Asking for a database change

New features sometimes need the database to store something new (e.g. "a table for recipes"). Here's how:

1. Ask Claude to write the change as a **new migration file**: `supabase/migrations/YYYYMMDDHHMMSS_what_it_does.sql`. It should be additive only (new tables/columns/functions, nothing deleted or renamed), and come with checks in `scripts/test-db.mjs`.
2. `npm run test:db` must pass locally (it runs every migration in a throwaway database).
3. Open the pull request with **"Needs a database change"** in the title. The app code in it should cope with the change not being applied yet (Claude knows the pattern used elsewhere in the app).
4. Saheed reviews it, applies it to the live database, then merges.

Never edit an existing migration file: those have already run on the live database.

Server functions (`supabase/functions/`: receipt scanning, notifications) work the same way: changes go in the pull request, and Saheed deploys them.

## What's easy to change yourself

Most of the look and feel is collected in a few files. [docs/customising.md](docs/customising.md) is the map:

| Area | Where |
| --- | --- |
| Colours, fonts, sizes, animation speed | `src/theme.css` |
| All other styles | `src/styles.css` (labelled sections) |
| Tabs, shops, shelf item order, icon sizes | `src/config.ts` |
| Item icons and name → icon guesses | `npm run tune` ([docs/icons-and-keywords.md](docs/icons-and-keywords.md)) |
| Top-bar greetings | `src/greetings.ts` (then `npm run test:greetings`) |
| Toolbox physics feel | `TOOLBOX` in `src/toolbox/stage.ts` |
| Secret playground | `PLAYGROUND` in `src/playground/Playground.tsx` |
| Animations | [docs/animations.md](docs/animations.md) |
| Ideas already discussed | [docs/roadmap.md](docs/roadmap.md) |

## If something breaks

- **On your branch or preview:** no harm done. Fix it, or ask Claude to `git revert` the bad commit.
- **After it's live:** tell Saheed straight away. He can switch the live site back to the previous version in seconds (Vercel → Deployments → Instant Rollback). Then fix it on a branch and open a new pull request.
- **Data:** a rollback restores the app, not the data. If a bug deleted or changed things in the real kitchen, tell Saheed exactly what happened.

## Never do this

- Push or merge into `main` yourself, or force-push anything.
- Run `supabase db push`, `supabase/reset.sql`, or any `supabase ... --remote` command.
- Commit `.env.local`, keys or passwords, or paste them into issues, pull requests or chats.
- Delete or rename existing item icon keys in `src/catalog/item-icons.ts`: they're stored in the database.
- Test risky things (deleting, mass edits, runs) in the real kitchen instead of a test kitchen.
