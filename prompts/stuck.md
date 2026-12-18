# Stuck in a fix loop?

Same fix failed twice? Every fix breaks something else? Stop. More prompts
make it worse, not better.

1. Go back to the last version that worked (version history / undo /
   last saved copy). This is not losing — it is the fastest way forward.
2. Save that working version.
3. Send this prompt:

```text
Stop. Do not fix anything yet.
The last working version was [when/what]. Since then we changed
[list what you remember].
Explain in simple words what you think is wrong and why.
Then propose ONE small change only, what it might break, and how
I can check it worked. Wait for my OK before changing anything.
```

4. Make that one change. Check it. Only then continue.
