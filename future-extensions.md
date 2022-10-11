note: this list is not exhaustive, nor set in stone. this is just an outline of all required functions/features to be added to minianki in future releases.

# future minor releases (now to v1.0.0)
**goal for v1: add as many functions from the original desktop app for it to be able to function like anki, excluding external functions like plugins, importing from other file formats, etc.**

## v0.3.0 (leech update)
- new deck options
  - leech threshold (number)
- new card attributes
  - leech count (number)
- card actions
  - add card (without import.txt)
  - bury card

## v0.4.0 (cardcount update)
- new deck options
  - max consecutive new cards (number)
  - review limit caps new count?
- new card attributes
  - new interval (number)
- display untouched cards + ls 0 cards + ls 1 cards + ls 2 cards + reviewed cards

## v0.5.0 (timer update)
- new deck options
  - timer limit (number, in seconds)
  - show timer (true/false)
- card actions
  - forget cards
- timer

## v0.6.0 (browse update)
- filtering/sorting of decks
- tags + flags

## v0.7.0 (preference update)
- backups
- new preference menu
- preferences
  - backups

## v0.8.0 (stats + decks update)
- stats page
- support for subdecks + multiple decks
- new deck options
  - parent scheduling prioritised over child?

## v0.9.0 (cards update)
- deck options unique to every deck
- new card type
  - basic (and reversed card) card type
- sibling burying

**any further extension beyond the above will probably be part of v1. if there is no extension, the last planned release here (v0.9.0) will be the first v1 release.**

# future major releases (v1.0.0 and beyond, possibly within v1 itself)
- support for .apkg/.colpkg
- other card types
  - basic (optional reversed card)
  - cloze
- accounts
- turn .userdata / decks into a tarball/zip of sorts and rename it to .mnak file format?

# possible extensions
- tty version (long-term goal for minianki)
- gui version (possible fork)