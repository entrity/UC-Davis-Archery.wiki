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
    - Run `mainCreateLessonRoster()` in [Google Apps Script](https://script.google.com/d/1QOOai1k9goB3mDtgwBpe6m2suv1r34ekVjPsmx3cPQtS-qkBPrMWo4ll/edit)
    - Review [the roster](https://docs.google.com/spreadsheets/d/11TvCpEpz-oK0Ag5ErLJ4s8z9SfRu1IGwieTq0eqbLgQ/edit#gid=1449152671) for errors
    - Visit [webapp](https://script.google.com/macros/s/AKfycbxhQLVAluFQDwlqH5F_JCgcsSQAP5MXgWwnZLm0ZiyiFhf6ta0/exec?j=rosterMutt) to generate emails. Copy the shell code and execute it to send the emails. (Need `mutt` and `365ucdavisrc`.)