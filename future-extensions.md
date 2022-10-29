note: this list is not exhaustive, nor set in stone. this is just an outline of all required functions/features to be added to minianki in future releases.

# future minor releases (now to v1.0.0)
**goal for v1: add as many functions from the original desktop app for it to be able to function like anki, excluding external functions like plugins, importing from other file formats, etc.**

## v0.9.0 (decks update)
- support for subdecks + multiple decks
  - move variable imports into learning sessions / variable editing
  - get cards from json
  - merge sched.mnak, nsched.mnak and config.mnak into deck.mnak
  - config.mnak data goes into minianki.py
  - reformat all commands to fit json
  - init and save go into new json
  - manual impt, add, learn, settings, stats and deck are now deck-specific 
- changelog
- timer

## v0.10.0 (cards update)
- deck options unique to every deck
- new card type
  - basic (and reversed card) card type
- sibling burying
- new deck options
  - parent scheduling prioritised over child?

## v0.11.0 (cards update 2)
- other card types
  - basic (optional reversed card)
  - cloze

## v0.12.0 (media update)
- media support

**any further extension beyond the above will probably be part of v1.**

# future major releases (v1.0.0 and beyond, possibly within v1 itself)
## v1.0.0
- changelog
- accounts
- directory restructuring

## v1.1.0
- support for .apkg/.colpkg
- turn .userdata / decks into a tarball/zip of sorts and rename it to .mnak file format?

# possible extensions
- tty version (long-term goal for minianki)
- discord bot