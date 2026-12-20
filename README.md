# Prompt Like a Dev

**Turn "make it work pls" into a prompt your AI builder actually understands.**

▶ **[Try the live demo — no install](https://odeez-dev.github.io/prompt-like-a-dev/)**

Free and open source. No signup, no API key, no coding words required —
we teach you the words as you go.

Built for total beginners and non-native English speakers who vibe code with
Lovable, Bolt, v0, Replit, Base44, Cursor, Claude Code, or Codex.

| ❌ You type | ✅ Your builder needs |
|---|---|
| "save button no work fix pls" | steps + expected + actual + exact error + "fix only the cause" + a check |
| "make app for my shop pls" | interview first, spec, smallest version 1, out-of-scope list |
| "add heart dont break other thing" | goal + screen + leave-alone list + "still red after refresh" |

See all four transformations in [EXAMPLES.md](EXAMPLES.md).

## The problem

AI builders guess whatever you don't say. Vague prompt in, wrong app out —
then you burn credits fixing things you never asked for.

Every good prompt has the same 4 parts:

1. **Goal** — what the user can do when it's done
2. **Context** — the page, file, screenshot, or exact error
3. **Leave alone** — what must not change
4. **Done when** — a check you can see with your own eyes

## Best way: paste once, coach forever (no tab switching)

Don't visit a website every time. Put the coach inside the agent you
already use: [paste-once coach](prompts/paste-once-coach.md) goes into
your project instructions / rules / `AGENTS.md` one time. After that,
type messy in the same chat and your own agent interviews you, builds
one step at a time, and explains the coding words.

## Use it in 30 seconds (no install)

Copy one of these into your AI builder and answer its questions:

- [Start a new app](prompts/start.md) — interview first, build second
- [Add one feature](prompts/add-feature.md) — one change at a time
- [Fix a bug](prompts/fix-bug.md) — report it so it gets fixed first try
- [I'm stuck in a fix loop](prompts/stuck.md) — stop, go back, change one thing
- [Explain this error](prompts/explain-error.md) — plain words, no jargon

## Learn the coding words

[CODING-WORDS.md](CODING-WORDS.md) — auth, CRUD, API, responsive, deploy…
each explained in one plain sentence, with the exact phrase to use in a prompt.

## Use it as an agent skill

```bash
npx skills add ODEEZ-dev/prompt-like-a-dev --skill prompt-like-a-dev
```

Or copy `skills/prompt-like-a-dev/` into your agent's skills folder
(Claude Code, Codex, Cursor, and compatible agents). Then just describe
what you want in your own words — broken English is fine. The skill
interviews you, writes the precise prompt, and explains every coding
word it used. It lives in your agent, so there is no extra app or tab.

## Rules that save your credits

- One feature per prompt. Check it works. Then the next.
- Say what must **not** change, every time.
- Paste the **exact** error message, not "it doesn't work".
- Save a working version before any big change.
- If the same fix fails twice, stop. Go back to the last working version.

## Coming next? Safe to Share?

Before you send your app link to the world: can strangers read your
users' data? Are secret keys sitting in public code?

One study found [24,664 of 34,545 Lovable + Supabase apps readable
with no login at all](https://dev.to/roidayan/is-your-vibe-coded-app-leaking-your-users-data-a-10-minute-check-no-jargon-53jb).
Most beginners never check, because every checklist is written in
dev jargon.

We're testing a plain-English **Safe to Share?** check inside Prompt
Like a Dev: open doors explained in simple words, with the exact
prompt to close each one. It will never tell you your app is
"secure" — no checklist can promise that. It finds the obvious open
doors before strangers do.

**Want a free manual check of your app's public link?**
[Request a check](https://github.com/ODEEZ-dev/prompt-like-a-dev/issues/new?template=safe-to-share-check.md)
— public URL only. **Never post passwords, secret keys, or private
data in an issue.**

## Contributing

Examples beat opinions. Add a before/after prompt that worked for you,
a coding word explained simply, or a translation — see
[CONTRIBUTING.md](CONTRIBUTING.md) and the issue templates.

MIT licensed. Use it, fork it, ship your app.
