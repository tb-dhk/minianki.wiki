# version 0
- development versions of minianki.
- 3 phases of development:
  - phase 1: essential features of anki, rapid development
  - phase 2: extra features of anki, slightly slower development but more features per release
  - phase 3: most features of anki, mainly focusing on supporting decks and card types
- all releases within the same phase should be backwards compatible (especially phase 2-3)

## version 0.9+ (phase 3)
- not compatible with previous phase
- major database revamp
  - json used instead of csv for deck support
  - deck options moved into card database

### version 0.10 (card update)
new deck options:
- parent scheduling overrides child

new card types:
- basic and reversed

new features:
- sibling burying

main bug fixes:
- leech count did not work properly and saving decks might change deck options

### version 0.9 (timer + subdeck update)
new deck options:
- timer limit (number, in seconds)
- show timer (true/false)

new features:
- timer
    - prints time spent at end of every learning session
    - optional show timer after every card (see deck options)
- support for subdecks + multiple decks (no subdecks of subdecks yet)
- changelog

other changes:
- csv replaced with json (complete database revamp)
- move variable imports into learning sessions / variable editing
- merge sched.mnak, nsched.mnak and config.mnak into deck.mnak
- manual impt, add, learn, settings and deck are now deck-specific

json file structure:
```
{
    "deck" : {
        "subdeck" : {
            "options" : [],
            "misc" : {
                "card1" : []
            }
        },
        "misc" : {
            "options" : [],
            "misc" : {
                "card2" : []
            }
        }
    }
}
```
- every deck must have a "misc" subdeck, which does not function as a subdeck but is rather for all cards that are not in any of the other subdecks.
- the "misc" dictionaries within each subdeck are to allow for further expansion of the subdeck functionalities.
- "options" is a list which stores values for deck options. if the main deck is in a learning session, the deck options in the "misc" dictionary wil be used.

## version 0.6 - 0.8 (previously 1.0 - 1.3, phase 2)
- developed versions of minianki with all essential parts of anki + some extra features.
- not compatible with previous phase.

### version 0.8 (stats + search update)
new features:
- stats command + page (plotext)
  - future due, review intervals, card ease (bars)
  - calendar for review count (heatmap)
  - reviews per day, added cards (past 30 days)
  - hourly breakdown (split into 2 graphs)
  - answer buttons (split into 3 graphs)
  - all cards (originally pie chart but now in table format)
  - warning message to zoom out
- new color options (card options during learning/review sessions)
- search function (deck)

other changes:
- makefile contains new library
- config.csv and prefs.csv converted to .mnak
- faq updated (media is now planned for future versions)
- README updated (faq and stats command)
- deck prompt updated (search function)

main bug fixes:
- extra (incorrect) delay text shown after each card removed
- backups not properly dealt with (usually wiped out)
- extra newlines in deck removed

### version 0.7 (preferences + colors update)
new features:
- preferences menu
  - backup location (in ~/.config by default)
  - cardcount colors (blue, red and green by default based on anki)
 
other changes:
- periods placed after index numbers in deck viewing to set them apart from the main terms
- .userdata renamed to .mnakdata
- learnvars.csv renamed to config.csv (this file was initially accidentally left in v1.1 and not touched or used)

main bug fixes:
- fixed update and version number compatibility (3dig to 2+1dig)
- v1.1 had a very big problem where backup dirs would not actually load and just duplicate within each other

### version 0.6 (backup update)
new features:
- update confirmation
- sorting of deck
- tags and flags
- automatic backups
- load command (load backups)
- newlines between commands and output
- indentation/alignment of printed text
- new warnings for outdated users

main bug fixes:
- fixed update command (did not work properly when local version of minianki and github version conflicted)
- userdata is no longer overwritten on update

other changes:
- more readable prompts (less lengthy, point form)

## version 0.1 - 0.5 (phase 1)
- development versions of minianki with the most essential parts of anki.

### version 0.5 (timer update)
new commands:
- update: updates minianki (git fetch)

new deck options:
- timer limit (number, in seconds)
- show timer (true/false)
- funky typing animation on intro text (true/false)

new features:
- timer
- prints time spent at end of every learning session

new card actions:
  - forget cards

### version 0.4 (cardcount update)
new deck options:
  - review limit caps new card limit?

new features:
- display untouched cards + ls 0 cards (still learning, on first learning step) + ls 1 cards (still learning, on second learning step) + reviewed cards
- display version number and support email in startup/help message
- warning for outdated users

main bug fixes
- updated README.md with new commands
- fixed handling of boolean card attributes
- fixed datetime values

### version 0.3 (leech + separator update)
new features:
- added leech threshold and again count
- added "add" and "bury" card actions
- support for different delimiters/separators

changes made:
- .guides/faq.txt and README.md updated to reflect current plans
- browse command renamed to deck, import renamed to impt (standardisation across methods, files and commands)

bugs fixed:
- boolean variables properly formatted

### version 0.2.1
main bug fixes:
  - queue cards previously did not save to deck properly - new duedates not saved
  - removed test data
  - save function now automatically removes all duplicate cards in deck
  - README.md command list updated
  - renamed import.txt to impt.txt (reflected in README.md)

### version 0.2.0 
new features:
- added browse deck function where user can:
  - suspend cards
  - delete cards
- added insertion order deck option

changes made:
- reformatted learnvars.py + functions for proper formatting of deck options
- init and save command removed (all take place automatically)

bugs fixed:
- saving issues
- txt exportation lacked line breaks
- impt no longer accepts blank cards

### version 0.1.1
main bug fixes:
- duplicate cards now properly handled
- learning/review sessions no longer have duplicate cards in the queue at times
- no more erroneous references in README.md
- rephrased descriptions of mnak command categories for more clarity
- validation of scheduling choice input in learning/reviewing sessions
- fixed README.md (added requirements)

### version 0.1.0
features:
- one deck, no subdecks
- only 10 deck options
- import/export of user data (cards, scheduling, deck option customisation)
- importing of new cards