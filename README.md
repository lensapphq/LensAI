# Lens

**An AI study helper that lives in a bookmark.** Highlight a question on any web page (or just type one) and Lens answers it right there, with no copy-pasting and no switching tabs.

> Lens is a paid, invite-style service. This repository holds the **bookmark loader** and the guide for using it. You need a Lens account to use it. Sign-up is built into the bookmark.

*Last updated: November 30, 2026 · Questions: [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com)*

---

## Contents

1. [What Lens does](#what-lens-does)
2. [Install in 3 steps](#install-in-3-steps)
3. [Your first question](#your-first-question)
4. [Everything you can do](#everything-you-can-do)
5. [Commands and shortcuts](#commands-and-shortcuts)
6. [Pictures and graphs](#pictures-and-graphs)
7. [Models](#models)
8. [Plans](#plans)
9. [Tips for better answers](#tips-for-better-answers)
10. [Troubleshooting](#troubleshooting)
11. [Privacy in plain words](#privacy-in-plain-words)
12. [Please read](#please-read)

---

## What Lens does

- **Answers where you are.** Drag a box over text, and Lens reads it and answers in a small card on the same page.
- **Ask anything.** Type your own question, add notes about what you want, and keep asking follow-ups.
- **Spotlight mode (Premium).** Instead of a long explanation, Lens shows just the answer on top of the page: it highlights the option it thinks is right, or shows a small tag above a box saying what to type. Tap the **?** to ask how or why.
- **A full chat panel.** Press **Ctrl+Shift+Alt+P** for a side panel with chat, history, your account and settings.
- **Reads math properly.** Fractions, exponents, roots and equations are read in the right order and answers show clean math.
- **Reads pictures when it helps.** Graphs, figures and graph-based answer choices can be sent along with the question (you control this).
- **Works on most websites,** including ones with strict security settings.
- **Quiet look (Incognito Mode).** A smaller, fainter bookmark. It only changes how Lens looks. It does not make your use private or invisible.
- **Updates itself.** Each time you use the bookmark it loads the newest version, so you never need to swap it out.

---

## Install in 3 steps

You do this once. It takes about a minute.

1. **Show your bookmarks bar.** In Chrome or Edge, press **Ctrl+Shift+B** (Cmd+Shift+B on Mac).
2. **Make a new bookmark.** Right-click the bookmarks bar, choose **Add page** (Chrome) or **Add favorite** (Edge), and name it `Lens`.
3. **Paste the loader.** Open [`user-loader-v10.txt`](user-loader-v10.txt), copy **everything** in it, and paste it into the bookmark's **URL** box (the address field), replacing whatever is there. Save.

That's it. Go to any web page and click the `Lens` bookmark.

> **Copy it exactly.** The loader checks itself. If even one character is changed, cut off or re-typed, it refuses to start and shows *"This Lens bookmark was changed or cut off"*. Use the Copy button on GitHub's file view (or Select all, then Copy) and paste it as-is. Please don't edit it.

Chrome and Edge are recommended. Other browsers haven't been tested.

---

## Your first question

1. Click the **Lens** bookmark. The first time, you'll see a sign-in card:
   - **Log in** if you already have an account, or
   - **Sign up** to request one (see [Plans](#plans)). After you sign up you'll get an email with your account info and how to pay. Access is turned on once the payment is confirmed.
2. On any page, **drag a box** around a question. Lens shows the text it read (you can edit it) and a box to type your own question.
3. Press **Enter** to answer, or tap **Explain**, **Summarize** or **Answer**.
4. Ask follow-ups in the same card. Press **Esc** to close it.

Don't want to select anything? Type `/ask` and your question, for example `/ask what is a prime number`.

---

## Everything you can do

### The answer card
- See exactly what Lens read from the page, and **edit it** before asking.
- Add your own question, notes or instructions on top of the highlighted text.
- Ask follow-ups. The card stays open while you read or copy, and you can select and copy the answer.
- See how many tokens an answer used, and how many you have left.
- Every answer has a **Report** button, so you can tell the Lens team when something looks wrong.

### Spotlight (Premium)
Turn it on with `/spotlight` or **Ctrl+Shift+Alt+H**. Lens answers by marking the page:
- Multiple choice: the option it thinks is correct is outlined.
- Boxes and dropdowns: a small tag above each one says exactly what to type or choose.
- A tiny panel shows the tokens used. The **?** opens the normal card so you can ask how or why.
- Lens **only shows** the answer. It never clicks, types or fills in anything for you.
- It can be wrong, and it can guess the wrong option or box. Always check the page yourself.

### The Lens panel
Press **Ctrl+Shift+Alt+P** (or type `/panel`). Inside you can:
- **Chat** like any AI chat: attach pictures, stop an answer, ask again, edit a message.
- Use **History**: search, rename, pin and delete chats (up to 25 are kept, and they follow you from site to site).
- Open **Account**: your plan, model, status and what you've used. Edit your display name, colour and profile picture.
- Open **Settings**: look (light or dark, text size, which side the panel sits on, animations), answers (Incognito, Spotlight, Instant, how pictures are sent), your AI model, shortcuts, and chat options. Answer style and rules for every answer are set with the `/answer` and `/request` commands.
- **Report a problem** to the Lens team, with optional details. You'll see replies and the status of your report in the panel.

### Make Lens fit you
- **Story**: background text used with every answer, for example your grade or subject.
- **Answer style** (`/answer`): for example "short" or "one sentence".
- **Rules** (`/request`): standing instructions for every answer.
- **Light / dark**: Lens matches each page by default. Force one with `/dark` or `/light`.
- **Instant** (`/instant`): ask the moment you finish dragging, with no card in between.

---

## Commands and shortcuts

Click the Lens box and type `/` to see the commands. Tap one to fill it in.

| Command | What it does |
| --- | --- |
| `/ask your question` | Ask without selecting anything. |
| `/model` | Show or switch your AI model, with what each one is good for. |
| `/account` | Your plan, model, status, month and usage in one place. |
| `/usage` | What you have left today and this month. |
| `/list` | Your model and plan, plus everything you've saved. |
| `/spotlight` | Spotlight on or off. |
| `/incognito` | Quiet look on or off. |
| `/instant` | Ask at once after dragging, on or off. |
| `/pictures` | Picture quality: low (cheaper, default) or high (sharper, costs much more). |
| `/story`, `/clearstory` | Set or remove your background text. |
| `/answer` | Choose how answers should look. |
| `/request` | Rules for every answer. |
| `/dark`, `/light`, `/auto` | Force dark, force light, or match each page. |
| `/panel` | Open or close the Lens panel. |
| `/norm` | Reset rules, style and mode (keeps your story). |
| `/reset` | Clear everything you saved. |
| `/signout` | Sign out (this signs you out everywhere). |

| Shortcut | What it does |
| --- | --- |
| **Ctrl+Shift+Alt+P** | Open or close the panel |
| **Ctrl+Shift+Alt+E** | Command box |
| **Ctrl+Shift+Alt+Q** | Ask a quick question |
| **Ctrl+Shift+Alt+S** | Incognito on or off |
| **Ctrl+Shift+Alt+H** | Spotlight on or off |
| **Esc** | Close the card |

You can change any shortcut in the panel under **Settings → Shortcuts**.

---

## Pictures and graphs

Some questions depend on a picture: a graph, a figure, or answer choices that are graphs. Lens can send those pictures to the AI along with the text.

Pictures use **many more tokens than text**, so you choose how Lens handles them. In the panel, go to **Settings → Answers → Send pictures**:

| Choice | What happens |
| --- | --- |
| **Smart** (default) | Sends a picture only when the question needs one, for example graph choices or a figure the question points at. |
| **Always** | Sends every real picture in the area you selected. |
| **Ask** | Sends none unless you tick the box on the card. (With **Instant** on there is no card, so Ask works like Never.) |
| **Never** | Never sends pictures. |

Good to know:
- Logos, icons, avatars, banners, ads, link thumbnails, and math symbols that the page draws as pictures are **not** counted as pictures.
- If the page already describes a graph in hidden text (many learning sites do), Lens reads that text instead of sending the picture.
- **Picture quality** (`/pictures` or Settings) is separate: low is cheaper, high is sharper and costs much more.
- Picture reading is best effort. It doesn't always work.

---

## Models

You pick a model when you sign up, and your plan decides which ones you can choose. Run `/model` to see yours and what each is good for. Each model shows a **tank indicator** (green to red) so you can see how quickly it uses your limits, without any prices.

A rough guide:
- **Quick and light:** everyday questions, definitions, short answers.
- **All-round:** homework, writing and detailed questions.
- **Strongest:** hard problems, careful reasoning, long explanations. These use your limits fastest.

The list of models changes over time. If a model is retired, Lens moves your account to a replacement automatically. The current list is in the [Terms](terms-and-conditions.txt).

---

## Plans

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

---

## Tips for better answers

- **Drag over the whole question,** including the answer choices or the box you need to fill. Lens answers best when it can see all of it.
- **Keep it to one question at a time.** If a page has several, drag over just the one you want.
- **Add a hint.** Type something like "show the steps" or "short answer only" before you press Enter.
- **Use the right model.** Quick models are great for simple questions. Switch to a stronger one for hard, multi-step problems.
- **Graph questions:** leave **Send pictures** on Smart (or Always) so Lens can see the graph.
- **Check the edited text.** If the page layout is unusual, glance at the text Lens shows and fix anything that looks off before asking.
- **Watch your tokens.** Long selections, big pictures and strong models use more. `/usage` shows what you have left.

---

## Troubleshooting

**"This Lens bookmark was changed or cut off."**
The loader text was altered or only partly copied. Delete the bookmark and redo [Install](#install-in-3-steps), copying the whole file again.

**Nothing happens when I click the bookmark.**
Some pages don't allow bookmarks to run: browser settings pages, the new-tab page, some PDF viewers, and pages that block every outside connection. Try a normal web page. Lens shows a short note when a page won't let it run.

**It says my account is unpaid, timed out or blocked.**
In those states the bookmark only lets you sign out, and it tells you why. Email [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com).

**I hit a limit.**
Lens tells you which limit you reached and when it resets (daily limits at midnight UTC, monthly on the 1st). Use `/usage` to check.

**The text it read looks scrambled or incomplete.**
Edit the text in the card before you ask, then press Enter. Please also use **Report** on the answer, so the Lens team can fix the page type.

**The answer is wrong.**
Answers can be wrong or incomplete. Check anything important. If something looks off, use the **Report** button.

**I forgot my password.**
Email [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com) from the address you signed up with.

**I want to change my model or plan.**
Email [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com).

---

## Privacy in plain words

The full version is in the [Terms](terms-and-conditions.txt). The short version:

- Your highlighted text, any pictures you send and your questions are sent to an AI provider (OpenAI) to make the answer. **Don't send passwords or anything private.**
- Lens stores your username, email, plan, status, usage counts, sign-in times and IP addresses, and the chats and reports you save in the panel (pictures you attach to a question are not saved in the chat).
- Lens does **not** sell your data.
- When your subscription ends, your account and usage data are deleted within 30 days.
- Your sign-in is saved in your browser. Sign out on any computer that isn't yours.

---

## Please read

- **Answers can be wrong.** Lens uses AI. Check anything important. Nothing it says is guaranteed to be correct.
- **Follow your rules.** You are responsible for how you use Lens, including your school's or workplace's rules.
- **Personal use only.** One account is for one person. Don't share your login or let anyone else use it, and don't sell or give away access.
- **Don't tamper.** Don't edit, copy, share, take apart or build tools on top of the bookmark or the service behind it. Don't try to get around limits or blocks.
- **Age.** You must be 13 or older. Under 18 needs a parent or guardian's permission to sign up and pay.
- **Incognito Mode** only changes how Lens looks. It doesn't hide your use.

By signing up you agree to the [Terms and Conditions](terms-and-conditions.txt).

---

## Files in this repository

| File | What it is |
| --- | --- |
| `user-loader-v10.txt` | The bookmark loader. Paste all of it into a bookmark's URL box. |
| `terms-and-conditions.txt` | The Terms and Conditions. |
| `README.md` | This guide. |

---

© Lens. All rights reserved. The bookmark and the service behind it are private property. Support: [lenssupportls@gmail.com](mailto:lenssupportls@gmail.com)
