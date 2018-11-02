Welcome to the UC-Davis-Archery wiki!

## TOC

- [[Lesson Coordinator]]
    - [[Email]] (gmail.com, outlook.office.com)
        - [[Mailing List]] (SYMPA)
    - [[Lessons]]
    - [[Google apps script]] (automation)

## Daily Duties

You don't have to do the "Automated" tasks yourself. Cronjobs should be in place to perform these tasks.

- Sunday
    - (Automated) Build new signup form for next weekend.
    - Lesson(s)
        - Run check-in
        - Give instruction/demo to first-timers
        - Run the whistle commands or delegate them
- Monday (signed in as Facebook group admin)
    - Run `mainComposeFacebookPost()`; open log (`Ctrl+Enter`); copy output and paste as a scheduled post on the Facebook group.
- Friday (signed in as ucdaggiearchery@gmail.com)
    1. Visit [myrecreation](https://myrecreation.ucdavis.edu/Users/Roster.aspx?isi=41390) to get list of B2H completers. Copy this list into the [Membership sheet's](https://docs.google.com/spreadsheets/d/1oXwQN1Bf22RCARJ8Uz5RHxSb_-J8g8S86UAhNZLbhaU/edit#gid=645739089) "B2H Completed" tab.
    1. Run `mainCreateLessonRoster()` in [Google Apps Script](https://script.google.com/d/1QOOai1k9goB3mDtgwBpe6m2suv1r34ekVjPsmx3cPQtS-qkBPrMWo4ll/edit)
    1. Review [the roster](https://docs.google.com/spreadsheets/d/11TvCpEpz-oK0Ag5ErLJ4s8z9SfRu1IGwieTq0eqbLgQ/edit#gid=1449152671) for errors
    1. Visit [webapp](https://script.google.com/macros/s/AKfycbxyl5Tj5IjWJrJeZa0pSUzTcDCU2V3hV-5ogoxtb_0/dev?j=rosterMutt) to generate roster emails. Copy the shell code and execute it to send the emails. (Need `mutt` and `365ucdavisrc`.)
    1. Visit [webapp](https://script.google.com/macros/s/AKfycbxyl5Tj5IjWJrJeZa0pSUzTcDCU2V3hV-5ogoxtb_0/dev?j=b2h) to generate B2H emails. Copy the shell code and execute it to send the emails. (Need `mutt` and `365ucdavisrc`.)
    1. Print roster
