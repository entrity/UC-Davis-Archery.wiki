- lesson sign ups
- member sign ups

## Lesson sign ups

### Automation: mailing lists, scheduled posts, google scripts

#### Google apps scripts

On the official UC Davis google account (ucdaggiearchery@gmail.com), add some google-app scripts (from this repository).

1. Go to scripts.google.com and copy the scripts from this repo into a project on google scripts.
2. Create time-based triggers for each of the functions that have "cronjob" in the function name.
    1. On Monday morning, the scripts should create a new sign up form for all scheduled lessons in the next seven days. 
    1. On Wednesday morning, the scripts should send an email to our mailing list, notifying them of the sign-up form. 
    1. On Friday evening, the scripts should close the sign-up form. 

The scripts look at the list of dates in Scheduled Lessons.gs to see what lessons will occur in the next week. Make sure you manually update this list by adding entries for new scheduled lessons. You can remove entries that have fallen into the past. 

When the script creates a new form, it also creates a trigger so that each time the form is submitted, the form gets updated. (It also removes triggers for all past forms.) The form gets updated by showing how many openings remain available for each of the lessons that are represented on the current sign-up form. If any lesson runs down to zero openings, it is removed from the form. If the form runs out of lessons because all openings for all lessons are claimed, the script closes the form. 

## Member sign ups