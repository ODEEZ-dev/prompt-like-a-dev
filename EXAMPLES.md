# Before / after: messy in, precise out

Real shape of the problem. Left is what beginners type. Right is what
the coach turns it into — same person, same English level, better result.

## 1. Starting an app

❌ **Before**
> make app for my barber shop, customer book haircut, nice design pls

The AI guesses everything: accounts? payments? which screens? You burn
credits deleting features you never asked for.

✅ **After** (coach interviews first, builds second)
```text
I want to build a booking app for customers of my barber shop.
Do not write any code yet.

First interview me, one question at a time, about:
1. who uses it,
2. the one main thing they do: book a haircut (pick barber, date, time),
3. what data it saves: bookings must stay saved after refresh,
   no accounts in version 1,
4. what is NOT in version 1: payments, chat, reviews.

Then write a short spec: screens, saved data, smallest first version.
Wait for my OK before building. Use simple words and explain any
coding word in one short sentence.

Done when: I approve the spec, then we build only the booking screen
with placeholder data first.
```

Words you just learned: **spec** (the plan, written down), **placeholder
data** (fake examples to test the look), **version 1 / out of scope**
(the smallest useful thing; everything else waits).

## 2. Adding a feature

❌ **Before**
> add heart button so user save favourite, dont break other thing

✅ **After**
```text
Goal: On the product list screen, the user can tap a heart, it turns
red, and the item appears in Favourites.
Context: Existing app. My rough request was: "add heart button so user
save favourite, dont break other thing".
Leave alone: login, prices, current design. Only change what this
feature needs.
Done when: I tap the heart, refresh the page, and the heart is still
red — on phone width too, with no errors.
Before coding, tell me your plan in 3 short bullet points and wait
for my OK.
```

Words you just learned: **state** (what the screen remembers — the red
heart must survive a refresh), **responsive** (works at phone width).

## 3. Fixing a bug

❌ **Before**
> save button no work, click already nothing happen, fix pls

The AI has no idea which save button, on which screen, or what "work"
means. It rewrites half the app and breaks something else.

✅ **After**
```text
Bug report:
1. What I did: clicked Save on the Settings screen
2. What I expected: a "Saved" message
3. What happened instead: nothing, and my name went back to the old one
4. Exact error message: none shown

Find the cause first and explain it in simple words.
Fix only the cause. Do not rewrite other parts.
Leave alone: everything that currently works.
Done when: I repeat the same steps and get the expected result,
and related screens still work.
```

Words you just learned: **regression** (something that worked before is
now broken), **cause vs symptom** (fix why it broke, not just the error).

## 4. Stuck in a fix loop

❌ **Before**
> ai fix one thing break another thing, 2 hours already help

More prompts make this worse. Every fix is built on the last broken fix.

✅ **After** (stop first, then one small change)
```text
Stop. Do not fix anything yet.
The last working version was yesterday, before adding payments.
Since then we changed: added payments, then 6 fix prompts.
Now broken: login works, checkout shows a white screen.

Explain in simple words what you think is wrong and why.
Then propose ONE small change only, what it might break, and how
I can check it worked.
Leave alone: login and saved bookings.
Wait for my OK before changing anything.
```

Words you just learned: **rollback** (go back to the last working
version — it is not losing, it is the fastest way forward).

---

Got a before/after of your own? [Add it](CONTRIBUTING.md) — examples are
the most useful thing you can contribute.
