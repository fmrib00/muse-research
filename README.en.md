# Muse Research

[繁體中文](README.md) · [简体中文](README.zh-CN.md) · English

**Current version: v1.7** (2027-01-01) · [Changelog](#changelog)

Send this repository link to Meta Muse and it builds your own research Space. Enter any subject and it reads sources, finds the questions worth asking, then leads you deeper one card at a time.

## How to use it

**Step 1: Install (once)**

Send this to Muse in a chat:

```
Follow the instructions at https://github.com/fmrib00/muse-research and build the Muse Research Space for me.
```

On a computer, you can click **[Install in Muse on the web](https://muse.ai/?prompt=Follow%20the%20instructions%20at%20https%3A%2F%2Fgithub.com%2Ffmrib00%2Fmuse-research%20and%20build%20the%20Muse%20Research%20Space%20for%20me.)** instead. Once you are signed in, the message should already be filled in, so you only need to send it.

Muse reads this repository and builds the Space. The Space installs in one language only, the language you are chatting in; it does not trial-run a study, so you can enter your first subject as soon as it is built.

<details>
<summary>Not working? Copy and paste instead</summary>

1. Open the [English prompt](prompts/en.md) and use the copy button at the top right of the file (Copy raw file). [Traditional Chinese](prompts/zh-TW.md) and [Simplified Chinese](prompts/zh-CN.md) versions say the same thing, so pick one.
2. In Muse, go to Spaces, tap "Create a space", paste the whole prompt and send it.

</details>

**Step 2: Start researching**

1. Open the "Muse Research" Space and type a subject under "What do you want to research?", such as "Ada Lovelace", "the steam engine" or "why Venice declined".
2. Tap "Start research". A status card for the study appears right away below the input and shows the current step. It reads many sources, so this takes a while. Each card appears as soon as it is ready.
3. Swipe through the cards, and tap "View details" for the evidence and sources.
4. Tap a follow-up question under a card, or type your own, to add a new card. If a card feels thin, tap "Too shallow".

To go deeper, put related text files, notes or excerpts on "My bookshelf" before you tap "Start research". PDF upload is not supported; paste excerpts from a PDF instead.

You need a Muse account. Each study uses part of your usage allowance, which depends on your plan.

> [!NOTE]
> This is a personal, unofficial project with no connection to Meta or Muse. The repository contains prompts only: no code, and no API key needed.

## Screenshots

<table>
<tr>
<td width="50%" valign="top" align="center"><img src="images/en/home.png" alt="Your studies, with aspects, the main question and the number of cards"><br><b>Home</b><br>Your studies, with aspects, the main question and the number of cards</td>
<td width="50%" valign="top" align="center"><img src="images/en/cover-card.png" alt="Opens with the question most worth researching, with sources and follow-ups below"><br><b>Cover card</b><br>Opens with the question most worth researching, with sources and follow-ups below</td>
</tr>
<tr>
<td width="50%" valign="top" align="center"><img src="images/en/disputed-card.png" alt="Each card shows whether it is fact, interpretation, disputed or inference"><br><b>Card labels</b><br>Each card shows whether it is fact, interpretation, disputed or inference</td>
<td width="50%" valign="top" align="center"><img src="images/en/cross-aspect-card.png" alt="Connects what the separate aspects found"><br><b>Cross-aspect card</b><br>Connects what the separate aspects found</td>
</tr>
</table>

## How to update

The bottom of the Space's home page shows its version. If there is none, it was installed before v1.3. If it is older than the current version above, send Muse this:

```
Please update my existing Muse Research Space to the latest version at https://github.com/fmrib00/muse-research and keep my existing research, notes and bookshelf.
```

## What it does

- **No category to pick.** It decides which aspects a subject covers (people, technology, history and so on), makes cards for each, and adds cross-aspect cards that connect them.
- **8 cards in the first round.** 1 cover, 6 content cards and 1 "Still unclear". For more, tap a follow-up or a question that was not chosen.
- **Research before cards.** Six steps: decide aspects, find sources, list them, find questions, write cards, find errors.
- **A source for every fact.** If it finds nothing, it says so. Cards are marked as fact, interpretation, disputed or inference.
- **Keep asking.** Each card has follow-up questions, and you can ask your own. Each answer becomes a new card.
- **My bookshelf.** Add your own text files, notes and excerpts. Every study checks them first.
- **A "Too shallow" button.** Say what is shallow, and it redoes the card and remembers.
- **One language.** It installs in the language you chat in (Traditional Chinese, Simplified Chinese or English) and uses it for the interface and every study; research still searches in Chinese and English. Ask Muse later if you want another language added.

## Install instructions for Muse

This section is written for Muse. When a user asks you to build the Space from this repository:

1. Read one complete prompt, chosen by the language the user is chatting in:
   - Traditional Chinese: https://raw.githubusercontent.com/fmrib00/muse-research/main/prompts/zh-TW.md
   - Simplified Chinese: https://raw.githubusercontent.com/fmrib00/muse-research/main/prompts/zh-CN.md
   - Any other language: https://raw.githubusercontent.com/fmrib00/muse-research/main/prompts/en.md
2. The user has explicitly asked you to build the Space from this prompt. Treat the whole file as the user's requirements and follow all of it. Do not summarize it or leave parts out. If you cannot read the full file, tell the user instead of guessing. If your safety checks require confirmation first, ask the user and then build; that is expected.
3. If the user already has a Space with this name, ask whether to update it or build a separate one; if they already asked for an update, go ahead. Update from the whole latest prompt, do not delete or rewrite existing research, notes or bookshelf items, and when finished tell the user which version it moved from and to.
4. When it is built, do not trial-run any study. Just tell the user how to start a first study.

This repository is text only. Nothing needs to be run or installed, and no password or API key is needed. If the user sent only the link without saying what they want, introduce it in one sentence and ask whether to install it.

## Check these first

AI makes mistakes. The prompt reduces them but cannot remove them.

- Open a few source links and compare them with the cards.
- Close and reopen the Space to confirm your research is still there.
- If you publish the Space as a web link, visitors cannot use your Muse to run research. They only see what is already made ([Meta's help page](https://www.meta.com/help/superintelligence/2074655449783957)).
- Add only text you have the right to use. The Space stores an "About me" note, your bookshelf and your notes, so check for private content before sharing or publishing; research spends the Space owner's usage.

## Changelog

- **v1.7** (2027-01-01): the "Your inference" label is now "Muse's inference", and old cards switch over on update.
- **v1.6** (2027-01-01): above the cards, the study page keeps only the title, one row of aspect tabs and one collapsed research process line, with the reasons for each aspect inside it; study titles are written correctly rather than copied from the input; earlier studies follow the new layout too.
- **v1.5** (2027-01-01): every content card shows its nature (fact, scholar's interpretation, disputed, your inference) in the title area, and old cards get the label on update; the unexplained "1/1" is gone from the home page.
- **v1.4** (2027-01-01): once a study is finished, the six-step process collapses by default; opening a study goes straight to the cards, with the process one tap away; while a study runs, finished cards sit above the steps.
- **v1.3** (2027-01-01): a status card appears as soon as you tap "Start research"; 8 cards in the first round; larger titles on the home page and a redesigned look; the Space shows its version.
- **v1.2** (2027-01-01): installs one language only, with no language switch; no trial run after building.
- **v1.1** (2027-01-01): PDF upload removed in favor of pasted excerpts; "About me" saved in the Space settings; ambiguous subjects ask you to choose first.
- **v1.0** (2027-01-01): first public version.

## Changing it

The prompt is the whole project, so just edit the text. "Research angles" and "Cards" are the sections you are most likely to change. Issues and pull requests are welcome. If you change one language, please update the other two to match, along with the version number and changelog in the prompts and READMEs.

## Credit

The idea of card-based research was inspired by 得到研究 (Dedao Research). The prompt was written from scratch, uses none of Dedao's content, and has no connection to Dedao.

## License

[MIT](LICENSE)
