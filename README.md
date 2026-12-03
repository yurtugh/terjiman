<div align="center">

# Terjiman

**Whole books into Uyghur, on your own computer.**

PDF · DOCX · EPUB in → Uyghur PDF + DOCX out

[Download](#download) · [Engines](#engines) · [Install](#install) · [How to use it](#how-to-use-it) · [Warnings](#before-you-start) · [Problems](#reporting-a-problem)

</div>

---

Terjiman reads a book, translates it chapter by chapter, checks its own work, and lays it out as a
finished Uyghur book with a cover. The translation runs on **your own AI subscription**. There is no
server, no account with us and no API key.

## Download

| File | For |
|---|---|
| `Terjiman-1.0.0-win-x64.exe` | Windows 10 / 11, 64-bit |
| `Terjiman-1.0.0-mac-arm64.dmg` | Mac with Apple Silicon (M1 or newer) |

Already installed? Windows updates itself. On a Mac, the **System** screen tells you when a new version
is out and opens the download.

## Before you start

> [!WARNING]
> **AI translation is a draft, not a final book.** Terjiman checks spelling, terms and meaning by
> itself, but a person who reads Uyghur well should read the book before it is printed or shared.

> [!WARNING]
> **Only translate books you have the right to translate.** Terjiman does not check copyright. That is
> on you.

> [!IMPORTANT]
> **A book uses a lot of your subscription.** A long book can take most of a day's limit. When the
> limit runs out, the book pauses and continues by itself when it resets. Nothing is lost.

> [!CAUTION]
> **The app is not signed with a paid certificate.** Windows and macOS will warn you the first time.
> The steps below show how to open it anyway.

## Engines

Terjiman does not have its own AI. It uses the subscription you already pay for.

| Engine | What you need | Models |
|---|---|---|
| **Claude** | Claude Pro or Max, signed in at claude.ai | Sonnet (most books) · Opus (hard books) |
| **Codex** | ChatGPT Plus, Pro or Business, signed in with ChatGPT | GPT-6.2-Sol (most books) · GPT-6.2-Astra (hard books) |

You choose which one you use on the **Setup** screen: **Claude only**, **Codex only**, or **both**.
Change it any time in **Settings → AI subscription**. With both:

- **Translates**: which one translates new books. Each book can still pick its own in **Options**.
- **Reviews**: the checking steps (proofreading, the reverse test, the visual and cover checks) can run
  on the other one. Two different models catch different mistakes.
- **Review with Claude** / **Review with Codex** on a finished book: every chapter is proofread again by
  the one you pick, then the book is rebuilt. Nothing is translated again.

The model choice in **Options**:

- **Fast model**: right for most books.
- **Strong model**: for dense, technical, classical or poetic text. Slower, and uses more of your limit.

Helper steps (scanning, image text, checks) use the fast model to save your limit. Three steps that need
judgment always use the strong one: the term judge, the cover designer and the Term adviser.

## Install

### Windows

1. Run `Terjiman-1.0.0-win-x64.exe`.
2. A blue box says **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. Follow the installer. It installs for your user only; no administrator password.
4. Start **Terjiman** from the Start menu.

### Mac

1. Open the `.dmg` and drag **Terjiman** into **Applications**.
2. The first time, **don't double-click it**. Right-click Terjiman → **Open** → **Open**.
3. If macOS says the app **"is damaged"**, that is the download quarantine, not real damage. Open
   Terminal, paste this, press Return, then open Terjiman again:

   ```
   xattr -dr com.apple.quarantine /Applications/Terjiman.app
   ```

### First launch

The app opens in Uyghur. The **English / ئۇيغۇرچە** switch is at the bottom of the left-hand bar.

The **Setup** screen checks everything and fixes each line with one click:

1. **Translation engine**: Terjiman downloads its own private Python (about 150 MB, up to 1 GB on
   disk). A few minutes on fast internet, 15–20 minutes on slow internet. It is not stuck. If the
   connection drops, it waits and carries on.
2. **Which subscription**: pick **Claude only**, **Codex only** or **both**. Only those lines follow.
3. **Claude Code** / **Codex**: installed with the official installer (Anthropic's / OpenAI's) if you
   don't have it.
4. **Sign in**: your browser opens the Claude or ChatGPT sign-in page. If a terminal window opens
   instead, finish there.
5. **Fonts**: the Uyghur book fonts come with the app.

All green → **Continue**.

## How to use it

1. **Drop a book** onto the window (PDF, DOCX or EPUB).
2. **Pick a mode.**
   - **Fast**: runs start to finish without stopping.
   - **Review**: stops so you can check the terms and images before the whole book is translated.
3. **Options** (before it starts): model, book design, translation notes ("keep ranks in English",
   "simple words for teenagers").
4. **Let it work.** Keep the app open. On a Mac, closing the window keeps it running in the Dock.
5. **Open the result**: PDF and DOCX, plus **What the app fixed**.

Start with a short book in Fast mode the first time.

### Terms

The book never waits for you. It uses the app's best pick, and **Terms → To choose** shows only the
terms that need a person, most-used first.

- Click the Uyghur word you want, or **type your own**.
- A term can be changed any time. The book is updated without translating again.
- **Term bank** remembers your choices for later books.
- **Import CSV / Export CSV**: two columns, original and Uyghur. Edit the Uyghur column and import it;
  only the rows you changed are applied, after a preview.
- **Term adviser**: a side panel where you ask about a term or give an order in plain words. Nothing
  changes until you confirm.

### Look and cover

- **Book design**: ten ready looks with a real page preview, or describe one in your own words.
- **Restyle**: change the look of a finished book in seconds. No translating, no usage spent.
- **Cover**: three designs per book, with your picture, the original cover, a free picture found
  online, or none.
- **Settings**: themes (Dark, Light, Gray, YURTUGH, Mono) and fonts. For Quran verses and Arabic quotes,
  add an Arabic font file in **Settings → Fonts**. Terjiman never downloads fonts.

## Good to know

- **Internet drops?** The book pauses ("No internet") and continues by itself when it is back.
- **Limit reached?** The book shows when it will continue and does it by itself.
- **Your books stay on your computer.** Only the book itself goes to the engine you chose, nowhere else.
- **Updating to 1.0?** Nothing to do: you keep using Claude as before. To add Codex, open **Settings →
  AI subscription**.
- **Updating from 0.3.0 or older?** Install the new version over the old one once. Books, terms and
  settings stay.

## Reporting a problem

Send three things:

1. What you did and what you saw. A screenshot helps.
2. The book's **logs** folder, zipped. Open the book → folder icon (**Open folder**) → `logs`.
   - Windows: `C:\Users\<you>\AppData\Roaming\Terjiman\books\<book>\logs`
   - Mac: `~/Library/Application Support/Terjiman/books/<book>/logs`
3. For a **Setup** problem, a screenshot of the Setup screen is enough.

> [!NOTE]
> Logs contain the book's text and the AI's replies. They never contain your password.

<details>
<summary><b>What changed in each version</b></summary>

### 0.3.2
- Choosing terms is simpler: big buttons, the app's pick marked, "Or type your own" right under them.
- The page no longer moves when you choose a term.
- Longer terms built on a word get their own Accept button, plus Accept all.
- Arabic text in the app is shown in an Arabic font.

### 0.3.1
- New **Settings** screen: theme, language, fonts.
- Five themes; Arabic passages can have their own font.
- "Or type your own" fixed; the Terms page keeps its place.
- CSV export with two columns; only changed rows are imported.
- Page preview fixed; calmer screens.
- Windows: stopping a book stops all its helpers; sign-in window fixed.

### 0.3.0
- Auto-updates (Windows installs on quit; Mac opens the download).
- Spelling fixer and proofreading after every chapter.
- **Terms** section, **Term bank**, CSV import, **Term adviser**.
- **Cover** tab with three designs per book.

### 0.2.0
- **Book design** with ten looks, or described in your own words.
- **Restyle** a finished book.
- Model choice: Sonnet or Opus.
- Translation notes.

</details>
