note: this list is not exhaustive, nor set in stone. this is just an outline of all required functions/features to be added to minianki in future releases.

# future minor releases (now to v2.0.0)
**goal for v2: add as many functions from the original desktop app for it to be able to function like anki, excluding external functions like plugins, importing from other file formats, etc.**

## v1.4.0 (decks update)
- support for subdecks + multiple decks
  - move variable imports into learning sessions / variable editing
  - get cards from json
  - merge sched.mnak, nsched.mnak and config.mnak into deck.mnak
  - config.mnak data goes into minianki.py
  - reformat all commands to fit json
  - init and save go into new json
  - manual impt, add, learn, settings, stats and deck are now deck-specific 
- new deck options
  - parent scheduling prioritised over child?
- changelog

## v1.5.0 (cards update)
- deck options unique to every deck
- new card type
  - basic (and reversed card) card type
- sibling burying

## v1.6.0 (cards update 2)
- other card types
  - basic (optional reversed card)
  - cloze

**any further extension beyond the above will probably be part of v2. if there is no extension, the last planned release here will be the first v2 release.**

# future major releases (v2.0.0 and beyond, possibly within v2 itself)
## v2.0.0
- changelog
- accounts
- directory restructuring

## v2.1.0
- support for .apkg/.colpkg
- turn .userdata / decks into a tarball/zip of sorts and rename it to .mnak file format?

# possible extensions
- tty version (long-term goal for minianki)