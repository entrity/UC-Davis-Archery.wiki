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

For each step in assigning archers to the shooting line, we prioritize archers based on how few reservations they have been given so far (in the event that the program is being run to assign multiple sessions), then on the time at which their signup sheet was submitted.

We constrain our procedure based on the resources we have:

1. right-handed club bows
1. left-handed club bows
1. spaces on the shooting line

...however, if you have other resources to apportion, such as compound bows or recurve sights, the program can be extended to accommodate these. (Please reach out for help on doing so.)

*Don't bother reading the rest of this subsection unless you care about the algorithm we use.*

To assign resources for lessons optimally, we model the task as a maximum flow problem on a flow network. We use the Ford Fulkerson algorithm.

After each flow update, we sort the users based on the criteria mentioned above in order to re-prioritize them for the next pathfinding step.

We are actually running through the network backward because I favoured a semantically correct path from source to sink, but the resulting structure did not allow me to respect the aforementioned prioritization easily. Therefore, the structure is as follows:

- The source node connects to `Session` nodes (one for each session) with edges whose capacity is the number of openings on the shooting line.
- Each `Session` node connects to:
    - an `RBow` node (signifying that downstream archers need to borrow a right-handed bow). The connecting edge's capacity is the number of right-handed bows which the club has to lend.
    - an `LBow` node (signifying that downstream archers need to borrow a left-handed bow). The connecting edge's capacity is the number of left-handed bows which the club has to lend.
    - a `HasBow` node (signifying that downstream archers do not need to borrow a bow). The connecting edge's capacity can be infinite, but for simplicity, I set it to the same as the capacity of the edge between the source and the peritinent `Session`. It is critical that this node exists (instead of allowing edges to run directly from the `Session` node to archers who don't need to borrow a bow) so that the depth that one travels from source to sink is the same for every user. (Otherwise, the pathfinding step would favour archers with shorter paths regardless of the fact that we sorted the edges between the sink and the archers).
- The `RBow`, `LBow`, and `HasBow` nodes connect to `Archer` nodes for archers who meet the following criteria. The connecting edge capacities are all 1. Edges between `Archer` nodes and `*Bow` nodes are sorted (on an archer-by-archer basis) in a way that ensures that the session which the archer marked as "preferred" is foremost. (On our Google Form, I let the archer indicate which session he/she most wants to attend, but they must also mark *all* sessions which they can attend, in case their preferred session cannot accommodate them.)
    - have the corresponding bow needs
    - are interested in attending the session which is represented by the upstream `Session` node.
- The `Archer` nodes connect to the sink with edges whose capacity matches the number of sessions which they hope to attend. (This is an item on the Google Form because an archer may mark an availability for two sessions but in fact wish to attend no more than one because of other obligations.)

## SYMPA

We are using the mailing list service ("sympa") provide by UC Davis. Go to [[http://lists.ucdavis.edu]] to find it. Our list is named `archery-club`.

(The automated mailer tasks provided in our Google Script do not require the use of a mailing list service; but the G Suite Mail service does limit the number of auotomated emails that it will send per day, so this is a good fit for us.)

Prospective subscribers can subscribe to this list by going to [[http://lists.ucdavis.edu]], searching for "archery," clicking on the only search result, the clicking "Subscribe."

Use of this service allows recipients to unsubscribe themselves. 

To send an email to the list recipients, use ucdaggiearchery@gmail.com (or any email account listed as an owner of the sympa list) to send an email to the sympa list (archery-club@ucdavis.edu). It will be routed to all of the email list subscribers. 

If you sign in with the official google account (or any owner credentials), you can administer the list. 
