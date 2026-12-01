# Lens

**An AI study helper that lives in a bookmark.** Highlight a question on any web page (or just type one) and Lens answers it right there, with no copy-pasting and no switching tabs.

> ⚠️ **Lens is a paid service.** This repository holds the **bookmark loader** and the guide for using it. You need a Lens account to use it. Sign-up is built into the bookmark.

> ⚠️ **Read the [Terms and Conditions](terms-and-conditions.txt) before you sign up.** By signing up or using Lens you agree to them.

> ⚠️ **Do not edit the loader.** Copy it exactly as it is. If it is changed or cut off, it refuses to start. See [Please read: do not edit the loader](#please-read-do-not-edit-the-loader).

*Last updated: November 30, 2026 · Support: [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com)*

---

## Contents

1. [What Lens can do](#what-lens-can-do)
2. [Before you start](#before-you-start)
3. [Read the Terms](#read-the-terms)
4. [Install](#install)
5. [First sign-in and signing up](#first-sign-in-and-signing-up)
6. [Ask about text on a page](#ask-about-text-on-a-page)
7. [Type a question](#type-a-question)
8. [Follow-up questions](#follow-up-questions)
9. [Spotlight mode](#spotlight-mode)
10. [The Lens panel](#the-lens-panel)
11. [Pictures and graphs](#pictures-and-graphs)
12. [Keyboard shortcuts](#keyboard-shortcuts)
13. [Commands](#commands)
14. [Choosing a model](#choosing-a-model)
15. [Compact (Incognito) mode](#compact-incognito-mode)
16. [Plans, limits and account status](#plans-limits-and-account-status)
17. [Tips for better answers](#tips-for-better-answers)
18. [Troubleshooting](#troubleshooting)
19. [Please read: do not edit the loader](#please-read-do-not-edit-the-loader)
20. [Privacy and security](#privacy-and-security)
21. [Support](#support)
22. [Files in this repository](#files-in-this-repository)

---

## What Lens can do

- **Answers where you are.** Drag a box over text and Lens reads it and answers in a small card on the same page.
- **Ask anything.** Type your own question, add notes about what you want, and keep asking follow-ups.
- **Spotlight mode (Premium).** Instead of a long explanation, Lens marks the page: it outlines the option it thinks is right, or puts a small tag above a box saying what to type.
- **A full chat panel.** A side panel with chat, history, your account and settings.
- **Reads math properly.** Fractions, exponents, roots and equations are read in the right order, and answers show clean math.
- **Reads pictures when it helps.** Graphs, figures and graph-based answer choices can be sent with the question, and you control this.
- **Works on most websites,** including ones with strict security settings.
- **Compact (Incognito) mode.** A smaller, fainter bookmark. It only changes how Lens looks.
- **Updates itself.** Each time you use the bookmark it loads the newest version, so you never need to swap it out.

---

## Before you start

You need:

- A computer with **Chrome** or **Edge** (recommended). Firefox and Safari work too, but the steps differ slightly (see [Install](#install)).
- The **bookmarks bar** showing, so you can click the bookmark.
- A **Lens account**. If you don't have one, you can sign up from inside the bookmark.
- Age **13 or older**. Under 18 needs a parent or guardian's permission to sign up and pay.

Phones and tablets: bookmarks that run code are awkward on mobile browsers, and Lens is built and tested for computers. It may not work on a phone.

---

## Read the Terms

The full [Terms and Conditions](terms-and-conditions.txt) are in this repository. They are long, so here is what is in them and the points people most often miss.

| Section | What it covers |
| --- | --- |
| Accounts | One account per person, and you are responsible for it. |
| Plans and payment | Plans, prices, how access is turned on, and what happens if payment stops. |
| Limits | Daily and monthly requests, tokens and message length for your plan. |
| Acceptable use | What you may and may not do with Lens. |
| Privacy | What is sent to the AI provider and what Lens stores. |
| Ending service | How accounts end, are removed, or can be blocked. |

**Points people miss:**

- **Answers can be wrong.** Lens uses AI. Check anything important.
- **Your text goes to an AI provider.** Don't send passwords or private information.
- **One account, one person.** Don't share your login or sell or give away access.
- **Don't tamper** with the bookmark or the service behind it, and don't try to get around limits or blocks.
- **You are responsible** for following your school's or workplace's rules.
- **Plans, prices and limits can change,** with at least 7 days' notice.

If the summary here and the Terms ever differ, the Terms are the final word.

---

## Install

You do this once. It takes about a minute.

### Chrome and Edge (recommended)

1. **Show your bookmarks bar.** Press **Ctrl+Shift+B** (**Cmd+Shift+B** on Mac).
2. **Make a new bookmark.** Right-click the bookmarks bar and choose **Add page** (Chrome) or **Add favorite** (Edge). Name it `Lens`.
3. **Paste the loader.** Open [`user-loader-v10.txt`](user-loader-v10.txt), copy **everything** in it, and paste it into the bookmark's **URL** box (the address field), replacing whatever is there. Save.

### Firefox

1. Show the bookmarks toolbar: **Ctrl+Shift+B** (**Cmd+Shift+B** on Mac).
2. Right-click the toolbar, choose **Add Bookmark…**, and name it `Lens`.
3. Paste the whole loader into the **URL** field and save.

### Safari

1. Bookmark any page (**Cmd+D**), then open **Bookmarks → Edit Bookmarks**.
2. Rename the bookmark to `Lens`, then edit its address and paste the whole loader in place of the address.

### Check that it pasted correctly

The pasted text should **begin with `javascript:`** and be one long line. Some browsers remove `javascript:` when you paste into the address bar, so paste into the bookmark's URL box, as above, and don't type it into the main address bar.

Then open any normal web page and click the `Lens` bookmark.

> **Copy it exactly.** The loader checks itself. If even one character is changed, cut off or re-typed, it refuses to start and shows *"This Lens bookmark was changed or cut off"*. Use the Copy button in GitHub's file view (or Select all, then Copy) and paste it as-is.

---

## First sign-in and signing up

Click the **Lens** bookmark. The first time, you'll see a sign-in card:

- **Log in** if you already have an account.
- **Sign up** to request one. After you sign up you'll get an email with your account info and how to pay. Access is turned on once the payment is confirmed.

Good to know:

- Your sign-in is remembered in your browser, so you only do this once per browser.
- Too many wrong passwords locks sign-in for a while (*"Try again in 15 minutes"*).
- Use `/signout` to sign out. This signs you out everywhere.

---

## Ask about text on a page

1. Click the **Lens** bookmark.
2. **Drag a box** around the question or text. Lens shows the text it read (you can edit it) and a box to type your own question.
3. Press **Enter**, or tap **Explain**, **Summarize** or **Answer**.

**The faster way:** hold **Alt** while you drag. Lens asks immediately, with no extra step.

Tips for the box: include the whole question and its answer choices, and keep to one question at a time.

---

## Type a question

You don't have to select anything. Click the bookmark, then type `/ask` and your question:

```
/ask what is a prime number
```

You can also type a question straight into the Lens box with no command.

---

## Follow-up questions

After an answer, keep going in the same card. Ask "why?", "explain it simpler" or "show the steps". The card stays open while you read or copy, and you can select and copy the answer. Press **Esc** to close it.

Every answer has a **Report** button. Use it if something looks wrong, so the Lens team can fix it.

---

## Spotlight mode

*Premium plan.* Turn it on with `/spotlight` or **Ctrl+Shift+Alt+H**. Instead of a card with an explanation, Lens answers by marking the page:

- **Multiple choice:** the option it thinks is correct is outlined.
- **Boxes and dropdowns:** a small tag above each one says exactly what to type or choose.
- A tiny panel shows the tokens used. The **?** opens the normal card so you can ask how or why.
- Lens **only shows** the answer. It never clicks, types or fills in anything for you.
- It can guess the wrong option or box. Always check the page yourself.

---

## The Lens panel

Press **Ctrl+Shift+Alt+P** or type `/panel`. Inside you can:

- **Chat** like any AI chat: attach pictures (up to 3 per report), stop an answer, ask again, edit a message.
- Use **History**: search, rename, pin and delete chats. Up to 25 are kept, and they follow you from site to site.
- Open **Account**: your plan, model, status and what you've used. Edit your display name, color and profile picture.
- Open **Settings**:
  - **Look:** theme, text size, which side the panel sits on, animations.
  - **Answers:** Incognito, Spotlight, Instant, Send pictures, Picture quality.
  - **AI model**, **Shortcuts** and **Chats** options.
- **Report a problem** to the Lens team, with optional details. You'll see replies and the status of your report in the panel.

Make Lens fit you:

- **Story** (`/story`): background text used with every answer, for example your grade or subject.
- **Answer style** (`/answer`): for example "short" or "one sentence".
- **Rules** (`/request`): standing instructions for every answer.
- **Light / dark:** Lens matches each page by default. Force one with `/dark` or `/light`.
- **Instant** (`/instant`): ask the moment you finish dragging, with no card in between.

---

## Pictures and graphs

Some questions depend on a picture: a graph, a figure, or answer choices that are graphs. Lens can send those pictures to the AI along with the text.

Pictures use **many more tokens than text**, so you choose how Lens handles them. In the panel, go to **Settings → Answers → Send pictures** (or type `/pictures` for quality):

| Choice | What happens |
| --- | --- |
| **Smart** (default) | Sends a picture only when the question needs one, for example graph choices or a figure the question points at. |
| **Always** | Sends every real picture in the area you selected. |
| **Ask** | Sends none unless you tick the box on the card. With **Instant** on there is no card, so Ask works like Never. |
| **Never** | Never sends pictures. |

Good to know:

- Logos, icons, avatars, banners, ads, link thumbnails, and math symbols that the page draws as pictures are **not** counted as pictures.
- If the page already describes a graph in hidden text (many learning sites do), Lens reads that text instead of sending the picture.
- **Picture quality** is separate: low is cheaper (default), high is sharper and costs much more.
- Picture reading is best effort and doesn't always work.

---

## Keyboard shortcuts

| Shortcut | What it does |
| --- | --- |
| **Alt + drag** | Drag a box and ask immediately |
| **Enter** | Send your question |
| **Esc** | Close the card |
| **Ctrl+Shift+Alt+P** | Open or close the panel |
| **Ctrl+Shift+Alt+E** | Command box |
| **Ctrl+Shift+Alt+Q** | Ask a quick question |
| **Ctrl+Shift+Alt+S** | Incognito on or off |
| **Ctrl+Shift+Alt+H** | Spotlight on or off |

On Mac, use **Control+Shift+Option** in place of Ctrl+Shift+Alt. You can change any shortcut in the panel under **Settings → Shortcuts**.

---

## Commands

Click the Lens box and type `/` to see the commands. Tap one to fill it in.

| Command | What it does |
| --- | --- |
| `/ask your question` | Ask without selecting anything. |
| `/model` | Show or switch your AI model. |
| `/account` | Your plan, model, status, month and usage in one place. |
| `/usage` | What you have left today and this month. |
| `/list` | Your model and plan, plus everything you've saved. |
| `/spotlight` | Spotlight on or off. |
| `/incognito` | Compact look on or off. |
| `/instant` | Ask at once after dragging, on or off. |
| `/pictures` | Picture quality: low (cheaper, default) or high (sharper, costs much more). |
| `/story`, `/clearstory` | Set or remove your background text. |
| `/answer` | Choose how answers should look. |
| `/request` | Rules for every answer. |
| `/dark`, `/light`, `/auto` | Force dark, force light, or match each page. |
| `/panel` | Open or close the Lens panel. |
| `/norm` | Reset rules, style and mode (keeps your story). |
| `/reset` | Clear everything you saved. |
| `/signout` | Sign out everywhere. |

---

## Choosing a model

You pick a model when you sign up, and your plan decides which ones you can choose. Run `/model` to see yours and what each is good for. Each model has a colored dot showing how quickly it uses your limits:

- 🟢 **Green:** light on your limits. Good for everyday questions.
- 🟡 **Yellow:** a middle ground for homework and detailed questions.
- 🔴 **Red:** strongest, and uses your limits fastest. Save it for hard problems.

The list of models changes over time. If a model is retired, Lens moves your account to a replacement automatically. The current list is in the [Terms](terms-and-conditions.txt).

---

## Compact (Incognito) mode

Type `/incognito` or press **Ctrl+Shift+Alt+S** for a smaller, fainter bookmark that blends in. **It only changes how Lens looks.** It does not hide your use, and it does not make anything private.

---

## Plans, limits and account status

Prices are per month. Plans, prices and limits can change, with at least 7 days' notice. The [Terms](terms-and-conditions.txt) have the full details and are always the final word.

| | Basic | Plus | Premium |
| --- | --- | --- | --- |
| Price | $5 | $8 | $12 |
| Requests per day | 200 | 600 | 2,000 |
| Tokens per day | 20,000 | 60,000 | 200,000 |
| Requests per month | 4,000 | 8,000 | 20,000 |
| Tokens per month | 400,000 | 1,200,000 | 4,000,000 |
| Characters per message | 5,000 | 15,000 | 30,000 |
| Spotlight | No | No | Yes |

- Daily limits reset at midnight UTC. Monthly limits reset on the 1st (UTC).
- Your paid month starts the first time you use the AI after your account is turned on, and lasts 30 days.
- Some accounts get free trial tokens first.
- When you hit a limit, Lens tells you which one and when it resets. `/usage` shows what you have left.

**Account status.** If your account is unpaid, timed out or blocked, the bookmark only lets you sign out and tells you why. Email [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com) to sort it out.

---

## Tips for better answers

- **Drag over the whole question,** including the answer choices or the box you need to fill.
- **One question at a time.** If a page has several, drag over just the one you want.
- **Add a hint.** Type something like "show the steps" or "short answer only" before you press Enter.
- **Use the right model.** Quick models for simple questions, a stronger one for hard multi-step problems.
- **Graph questions:** leave **Send pictures** on Smart (or Always) so Lens can see the graph.
- **Check the edited text.** If the page layout is unusual, glance at the text Lens shows and fix anything that looks off before asking.
- **Watch your tokens.** Long selections, big pictures and strong models use more.

---

## Troubleshooting

**"This Lens bookmark was changed or cut off."**
The loader text was altered or only partly copied. Delete the bookmark and redo [Install](#install), copying the whole file again.

**Nothing happens when I click the bookmark.**
Some pages don't allow bookmarks to run: browser settings pages, the new-tab page, some PDF viewers, and pages that block every outside connection. Try a normal web page. Lens shows a short note when a page won't let it run.

**The bookmark's address doesn't start with `javascript:`.**
Your browser stripped it while pasting. Paste into the bookmark's URL box (not the main address bar), or re-copy the whole loader.

**It says my account is unpaid, timed out or blocked.**
In those states the bookmark only lets you sign out. Email [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com).

**I hit a limit.**
Lens says which limit and when it resets. `/usage` shows what is left.

**The text it read looks scrambled or incomplete.**
Edit the text in the card before you ask, then press Enter. Please also use **Report** on the answer.

**Spotlight marked the wrong thing, or nothing.**
Spotlight only works on pages where it can find the question and answer boxes, and it can guess wrong. Tap the **?** for the normal card, and check the page yourself.

**Lens keeps sending pictures (or never sends them).**
Check **Settings → Answers → Send pictures**. Set it to Never to stop all pictures, or Always to include them.

**I can't sign in after several tries.**
Sign-in is paused for a while after too many wrong passwords. Wait 15 minutes and try again.

**The answer is wrong.**
Answers can be wrong or incomplete. Check anything important, and use **Report** if something looks off.

**I forgot my password, or I want to change my model or plan.**
Email [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com) from the address you signed up with.

---

## Please read: do not edit the loader

The loader is checked every time it runs. Please don't edit it, shorten it, re-type it, rename its parts, or build anything on top of it. Edited copies simply won't start, and tampering with the bookmark or the service behind it breaks the [Terms](terms-and-conditions.txt) and can get an account blocked.

If the loader stops working, delete the bookmark and install a fresh copy from [`user-loader-v10.txt`](user-loader-v10.txt).

---

## Privacy and security

The full version is in the [Terms](terms-and-conditions.txt). The short version:

- Your highlighted text, any pictures you send and your questions are sent to an AI provider (OpenAI) to make the answer. **Don't send passwords or anything private.**
- Lens stores your username, email, plan, status, usage counts, sign-in times and IP addresses, and the chats and reports you save in the panel. Pictures you attach to a question are not saved in the chat.
- Lens does **not** sell your data.
- When your subscription ends, your account and usage data are deleted within 30 days.
- Your sign-in is saved in your browser. Sign out on any computer that isn't yours.
- Lens only reads the part of the page you select (or the question area Spotlight needs). It never clicks, types or submits anything on a page for you.

---

## Support

Email **[lenssupportls@gmail.com](mailto:lenssupportls@gmail.com)** and include:

- Your **username** (never your password).
- What you did, what you expected, and what happened instead.
- The **website** you were on, your **browser**, and any message Lens showed.
- A **screenshot** if you can.

You can also use **Report** in the answer card or the panel. It goes straight to the Lens team.

---

## Files in this repository

| File | What it is |
| --- | --- |
| `user-loader-v10.txt` | The bookmark loader. Paste all of it into a bookmark's URL box. |
| `terms-and-conditions.txt` | The Terms and Conditions. |
| `README.md` | This guide. |

---

© Lens. All rights reserved. The bookmark and the service behind it are private property.
