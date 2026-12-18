# Coding words in plain English

Each word: what it means, and the exact phrase to use in a prompt.

| Word | Plain meaning | Say this in your prompt |
|---|---|---|
| Auth / authentication | Login and signup | "Add email login. Only logged-in users can see their own data." |
| CRUD | Create, read, update, delete — the 4 basic data actions | "Users can add, view, edit, and delete their notes." |
| Database | Where the app saves data | "Save each user's data so it is still there after refresh." |
| Schema / data model | The shape of saved data: what fields exist | "A note has: title, text, created date, and which user owns it." |
| API | How two programs talk to each other | "Get the weather from a free weather API." |
| API key | A secret password for an API | Never paste keys in chat. Say: "Tell me where to put the API key safely." |
| Frontend | The part users see and click | "Change only the frontend. Do not touch the database." |
| Backend | The hidden part: server, database, rules | "This needs a backend because data must be shared between users." |
| Responsive | Looks right on phone and computer | "Make it responsive: test at phone width, no sideways scrolling." |
| Component | One reusable piece of screen, like a card or button | "Make the product card a reusable component." |
| State | What the screen currently shows/remembers | "When I click the heart, it stays red after refresh." |
| Route / page | One screen with its own address | "Add a /settings page. Link it from the top menu." |
| Deploy | Put the app live on the internet | "Deploy it and give me the live link." |
| Environment variable | A secret setting stored outside the code | "Store the key as an environment variable, not in the code." |
| Validation | Checking input before saving | "If the email is not valid, show an error under the box." |
| Edge case | The unusual situation that breaks things | "What happens if the list is empty? Show a friendly message." |
| Refactor | Clean up code without changing behaviour | "Refactor this file only. Behaviour must stay exactly the same." |
| Regression | Something that worked before is now broken | "This worked before your last change. Find what broke it." |
| Mock / placeholder data | Fake example data for testing the look | "Use placeholder data for now. No real database yet." |
| MVP | Smallest version that is actually useful | "Version 1 only: [one thing]. Everything else is out of scope." |
| Out of scope | Deliberately NOT building it yet | "Out of scope for now: payments, chat, notifications." |
| Acceptance criteria | The checklist that proves it works | "Done when: I can add a note, refresh, and the note is still there." |
