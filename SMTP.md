Question
How do I set the default SMTP address for an account?

Answer
Modifying the SMTP addresses for a mailbox in Office 365 has to be completed on-premise through the ECP (http://owa.ucdavis.edu/ecp/). This is true even for Office 365 mailboxes, as the SMTP addresses for a mailbox are synced from on-premise.

----

If you have a third party application or piece of equipment that you would like to send mail with over SMTP you can use the following settings, as indicated by the various services available at UC Davis.

For users who have email clients configured with SMTP servers for email sending, these are the settings:

Office 365:

    server: smtp.office365.com [1]
    port: 587 or 25
    TLS/StartTLS: enabled
    authentication: required

DavisMail:

    server: smtp.gmail.com [2]
    port: 587 or 465
    TLS/StartTLS: enabled
    authentication: required

For applications or devices which can use authenticated sending, use these settings:

    server: smtp.office365.com [1]
    port: 587 or 25
    TLS/StartTLS: enabled
    authentication: required

note: to send messages in Office 365, the account needs to have a mailbox


For applications or devices needing unauthenticated sending, these are the steps:

1. Register the server or device IP address with IT Express (ithelp@ucdavis.edu)
2. The "From" email suffix must be an Accepted Domain in Exchange (ucdavis.edu etc.) The user part of the email address can be anything.
3. Use these settings:

    server: ucdavis-edu.mail.protection.outlook.com [1]
    port: 25
    TLS/StartTLS: enabled
    authentication: none


[1] https://support.office.com/en-us/article/How-to-set-up-a-multifunction-device-or-application-to-send-email-using-Office-365-69f58e99-c550-4274-ad18-c805d654b4c4
[2] https://support.google.com/a/answer/176600?hl=en/