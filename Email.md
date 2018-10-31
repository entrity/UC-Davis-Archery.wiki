## Mailing list

For management and use of the mailing list, see [[Mailing List]].

## UCD 3rd-party email vendors

"What third party email vendors are included in UC Davis' SPF record?"

https://ucdavisit.service-now.com/servicehub/?id=ucd_kb_article&sysparm_article=KB0003088

## gmail.com

We have an ordinary gmail account for manually sending emails. This is our primary account and the one where we expect to receive emails.

## 365.ucdavis.edu

We have an outlook365 account, which we can use to send emails to arbitrary recipients. (We don't use the gmail account to do this in large numbers because gmail caps the number of outgoing emails at 100 per day.) Login at https://365.ucdavis.edu

This account should be configured to forward mail to the gmail account.

[Mutt](http://www.mutt.org/) is a good command-line email client for sending a lot of emails automatically. See the muttrc file further down. (For MacOS, `brew install mutt`. For .deb Linux, `apt install mutt`. For Windows, there are unofficial releases, but it's safer to compile from source.)

### Sending emails (BCC) to arbitrary recipients

`REPLYTO=ucdaggiearchery@gmail.com mutt -F 365muttrc -s "$subj" -b "$recipient" [-b "$recipient" ...] < body.html`


### Sending emails (TO) to arbitrary recipients

`REPLYTO=ucdaggiearchery@gmail.com mutt -F 365muttrc -s "$subj" -- "$recipient" < body.html`

### Muttrc archeryclub@ou.ad3.ucdavis.edu

```
# Usage (BCC):
#	echo 'Here is the email body' | \
#	REPLYTO="ucdaggiearchery@gmail.com" mutt \
#		-F 365ucdavisrc \
#		-s 'This is the subject' \
#		-b "recipient1@domain.tld" \
#		-b "recipient2@domain.tld" \
#		-b ...

# Usage (To):
#	echo 'Here is the email body' | \
#	REPLYTO="ucdaggiearchery@gmail.com" mutt \
#		-F 365ucdavisrc \
#		-s 'This is the subject' \
#		-- "recipient@domain.tld"

# References:
#	https://github.com/ork/mutt-office365/blob/master/muttrc
#	https://gitlab.com/muttmua/mutt/wikis/MuttGuide/UseIMAP
#	https://unix.stackexchange.com/questions/296810/syntax-of-smtp-url-in-muttrc

source "secret365muttrc" # Should define my_pass (and must escape dollar signs, if any)

# Global auth
set my_user="archeryclub@ou.ad3.ucdavis.edu"

# Global conf
set ssl_starttls = yes
set content_type = "text/html"

# SMTP
set smtp_pass="$my_pass"
set smtp_url="smtp://$my_user@smtp.office365.com:587/"
set from="archeryclub@ucdavis.edu"
set realname="UC Davis Archery"
set hostname = "ou.ad3.ucdavis.edu"
set smtp_authenticators = "login"

# IMAP
set imap_user="$my_user"
set imap_pass="$my_pass"
set folder="imaps://outlook.office365.com/"
set spoolfile=+INBOX
# Define the = shortcut, and the entry point for the folder browser (c?)
set folder="imaps://outlook.office365.com/INBOX"
set record="=Sent"
set postponed="=Drafts"
```