- lesson sign ups
- member sign ups

## Lesson sign ups

### Automation: mailing lists, scheduled posts, google scripts

#### Google apps scripts

On the official UC Davis google account (ucdaggiearchery@gmail.com), add some google-app scripts (from this repository).

1. Go to [[http://script.google.com]] and copy the scripts from this repo into a project on google scripts.
1. Create a spreadsheet in Google Sheets. This will hold your saved logs. Get the id of this sheet and copy it into the `LOGFILE_ID` variable in the Google scripts.
1. Create time-based triggers for each of the functions that have "cronjob" in the function name.
    1. On Monday morning, the scripts should create a new sign up form for all scheduled lessons in the next seven days. 
    1. On Wednesday morning, the scripts should send an email to our mailing list, notifying them of the sign-up form. 
    1. On Friday evening, the scripts should close the sign-up form. 

The scripts look at the list of dates in `Scheduled Lessons.gs` to see what lessons will occur in the next week. Make sure you manually update this list by adding entries for new scheduled lessons. You can remove entries that have fallen into the past. 

When the script creates a new form, it also creates a trigger so that each time the form is submitted, the form gets updated. (It also removes triggers for all past forms.) The form gets updated by showing how many openings remain available for each of the lessons that are represented on the current sign-up form. If any lesson runs down to zero openings, it is removed from the form. If the form runs out of lessons because all openings for all lessons are claimed, the script closes the form. 

#### Facebook post

On Monday, schedule a Facebook post in the UC Davis Archery Club group to give people a link to the sign up form. The body of the post can be obtained my manually running the pertinent function in the google app scripts. View the log of the script to get the text for the post. 

#### Mailing list

We are using the mailing list service ("sympa") provide by UC Davis. Go to [[http://lists.ucdavis.edu]] to find it. Our list is named `archery-club`.

Prospective subscribers can subscribe to this list by going to [[http://lists.ucdavis.edu]], searching for "archery," clicking on the only search result, the clicking "Subscribe."

Use of this service allows recipients to unsubscribe themselves. 

To send an email to the list recipients, use ucdaggiearchery@gmail.com (or any email account listed as an owner of the sympa list) to send an email to the sympa list (archery-club@ucdavis.edu). It will be routed to all of the email list subscribers. 

If you sign in with the official google account (or any owner credentials), you can administer the list. 

## Member sign ups