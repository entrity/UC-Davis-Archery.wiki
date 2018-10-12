## Google apps-script

Using the official UC Davis google account (ucdaggiearchery@gmail.com), we have created a project named "Weekly Lessons" at https://script.google.com. The purpose of this project is to handle the following weekly tasks:

1. At the start of the week:
    - Create a Google Form for signups for all of the coming week's lessons.
1. At the middle of the week:
    - Send an email to the mailing list, providing a link to the current week's signup form.
1. At the end of the week:
    - Close the signup form on Friday.
    - Assign archers to shooting sessions, based on their form answers.
    - Send emails to archers to notify them of their session assignments.

These tasks infer the existence of 2 sessions (9:15 and 11:15) for each date listed in the `Schedule.gs`. This file needs to be updated by a human (manually).

### How to set up a new Google Script Project

You should not need to redo this after it is set up once.

Go to http://script.google.com. Click to create a new project. Copy the `.js` files from the [GoogleAppScript directory of this repository](https://github.com/entrity/UC-Davis-Archery/tree/master/GoogleAppScript) into the Google Project. (Copy and paste may be the easiest way for you to do this. [`clasp`](https://github.com/google/clasp) is easier if you're a programmer, though.)

The functions in `Main.js` whose names begin with `cronJob` should have time-based triggers set up for them to 
automatically trigger the 3 sets of tasks which are listed above. To create a trigger, use the menu: Edit > Current project's triggers.

You *also* must run each of these functions manually once because the Google Script platform needs to ask you for permission to access several G Suite service scopes (such as Mail and Sheets). To run a function manually, use the toolbar in the Google Script editor (in your browser).

### Assigning archers to shooting sessions, based on their form answers

1. Archers are sorted based on the time at which they submitted the signup form.
1. They are all assigned to the session which they marked as MOST desirable for them, provided that resources (space and bows) are available to accommodate them. If resources are insufficient for a given archer to get his preferred session, he is skipped, but he will get priority later in this algorithm.
1. All remaining resources are apportioned to archers using the Ford Fulkerson algorithm. For the pathfinding step of the algorithm, each node's outbound edges are kept in a priority queue which is sorted based on the following attributes in order:
    1. number of sessions already assigned to the archer for this week
    1. how early the archer signed up for the lesson (nothing after this criterion is likely to actually come into play)
    1. whether the archer is a paid member

We make use of the UC Davis `SYMPA` server. See [SYMPA](#SYMPA).

## SYMPA

We are using the mailing list service ("sympa") provide by UC Davis. Go to [[http://lists.ucdavis.edu]] to find it. Our list is named `archery-club`.

Prospective subscribers can subscribe to this list by going to [[http://lists.ucdavis.edu]], searching for "archery," clicking on the only search result, the clicking "Subscribe."

Use of this service allows recipients to unsubscribe themselves. 

To send an email to the list recipients, use ucdaggiearchery@gmail.com (or any email account listed as an owner of the sympa list) to send an email to the sympa list (archery-club@ucdavis.edu). It will be routed to all of the email list subscribers. 

If you sign in with the official google account (or any owner credentials), you can administer the list. 
