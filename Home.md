Welcome to the UC-Davis-Archery wiki!

## TOC

- [[Lesson Coordinator]]
    - [[Email]] (gmail.com, outlook.office.com)
        - [[Mailing List]] (SYMPA)
    - [[Lessons]]
    - [[Google apps script]] (automation)

## Setup (at the beginning of the academic year)

1. Sign in to Google Drive (really Google Apps Script) as ucdaggiearchery@gmail.com
1. Visit the [Script project](https://script.google.com/d/1QOOai1k9goB3mDtgwBpe6m2suv1r34ekVjPsmx3cPQtS-qkBPrMWo4ll/edit)
1. Set `ADMIN_EMAIL` in `Main.gs` to *your* email.
1. Set `N_BALES`, `N_BOWS_LEFT_HANDED`, `N_BOWS_RIGHT_HANDED` in `FordFulkerson.gs` to the numbers matching the amount of equipment which the club actually has working and available.

## Daily Duties

You don't have to do the "Automated" tasks yourself. Cronjobs should be in place to perform these tasks.

- *Sunday*
    - (Automated) Build new signup form for next weekend.
    - Lesson(s)
        - Run check-in
        - Give instruction/demo to first-timers
        - Run the whistle commands or delegate them
- *Monday* (signed in as Facebook group admin)
    - Run `mainComposeFacebookPost()`; open log (`Ctrl+Enter`); copy output and paste as a scheduled post on the Facebook group.
- *Friday* (signed in as ucdaggiearchery@gmail.com)
    1. B2H
        1. Visit [myrecreation](https://myrecreation.ucdavis.edu/Users/Roster.aspx?isi=41390) to get list of B2H completers. Copy this list into column `C` of the [Membership sheet's](https://docs.google.com/spreadsheets/d/1oXwQN1Bf22RCARJ8Uz5RHxSb_-J8g8S86UAhNZLbhaU/edit#gid=645739089) "B2H Completed" tab.
    1. Roster
        1. A cron job should automatically build the new week's roster as a new tab in the [the Attendance spreadsheet](https://docs.google.com/spreadsheets/d/11TvCpEpz-oK0Ag5ErLJ4s8z9SfRu1IGwieTq0eqbLgQ/edit#gid=1449152671).
        1. Print the roster. Review it for errors.
        1. The same job should email you to give you a shell script which will call `mutt` to email attendees of their shooting times. (Therefore, you must have `mutt` installed on some computer.) Check your email. If you use gmail, you can get an easier copy by selecting 'Show Original' from the '...' menu. Save this code to a file for execution. (You may need to fix the line breaks, depending on your email service and client.)
        1. `cd` to a directory where you have `365muttrc` and `secret365muttrc` saved. (I have it at `duck-of-doom.com:$HOME/proj/UC-Davis-Archery/365outlook`.) Execute your saved code file from this directory.

