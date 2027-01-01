# Muse Research

[繁體中文](README.md) · [简体中文](README.zh-CN.md) · English

A prompt you paste into Meta Muse to build your own research Space. Enter any subject and it reads sources, finds the questions worth asking, then leads you deeper one card at a time.

## How to use it

**Step 1: Build the Space (once)**

1. Open the [English prompt](prompts/en.md) and use the copy button at the top right of the file (Copy raw file). [Traditional Chinese](prompts/zh-TW.md) and [Simplified Chinese](prompts/zh-CN.md) versions say the same thing, so pick one.
2. Open Muse (the phone app or [muse.ai](https://muse.ai)), go to Spaces and tap "Create a space".
3. Paste the whole prompt and send it. You do not need to change anything.
4. Wait for Muse to build it. It does a trial run on Alan Turing, then tells you how much usage that took.

**Step 2: Start researching**

1. Open the "Muse Research" Space and type a subject under "What do you want to research?", such as "Ada Lovelace", "the steam engine" or "why Venice declined".
2. Tap "Start research". It reads many sources, so this takes a while. Each card appears as soon as it is ready.
3. Swipe through the cards, and tap "View details" for the evidence and sources.
4. Tap a follow-up question under a card, or type your own, to add a new card. If a card feels thin, tap "Too shallow".

To go deeper, upload related books or papers to "My bookshelf" before you tap "Start research".

You need a Muse account. The free plan works, but it has a weekly limit and each study uses part of it.

> [!NOTE]
> This is a personal, unofficial project with no connection to Meta or Muse. The repository contains prompts only: no code, and no API key needed.

## What it does

- **No category to pick.** It decides which aspects a subject covers (people, technology, history and so on), makes cards for each, and adds cross-aspect cards that connect them.
- **Research before cards.** Six steps: decide aspects, find sources, list them, find questions, write cards, find errors.
- **A source for every fact.** If it finds nothing, it says so. Cards are marked as fact, interpretation, disputed or inference.
- **Keep asking.** Each card has follow-up questions, and you can ask your own. Each answer becomes a new card.
- **My bookshelf.** Upload your own books and papers. Every study checks them first.
- **A "Too shallow" button.** Say what is shallow, and it redoes the card and remembers.
- **Three languages.** Traditional Chinese, Simplified Chinese and English, set from your phone's language or switched by hand.

## Check these first

AI makes mistakes. The prompt reduces them but cannot remove them.

- Open a few source links and compare them with the cards.
- Close and reopen the Space to confirm your research is still there.
- If you publish the Space as a web link, visitors cannot use your Muse to run research. They only see what is already made ([Meta's help page](https://www.meta.com/help/superintelligence/2074655449783957)).
- Upload only files you have the right to use, and check for private content before publishing a Space.

## Changing it

The prompt is the whole project, so just edit the text. "Research angles" and "Cards" are the sections you are most likely to change. Issues and pull requests are welcome. If you change one language, please update the other two to match.

## Credit

The idea of card-based research was inspired by 得到研究 (Dedao Research). The prompt was written from scratch, uses none of Dedao's content, and has no connection to Dedao.

## License

[MIT](LICENSE)
