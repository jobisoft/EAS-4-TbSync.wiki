### mailbox.org

For some strange reason mailbox.org accounts only work, if the server url is changed to _dav.mailbox.org_ (the one received via autodiscover does not work). There is an entry in the [user forum](https://userforum.mailbox.org/topic/thunderbird-activesync-client-anscheinend-von-mailbox-org-geblocked) about this issue.

### Horde

Horde ignores the 2nd and 3rd email. At least the Groupware 5.2.22 edition. Also, per default the SQL backend uses too small fields for telephone numbers and titles, which results in lost data. Horde does not report this, but sends a clean ACK. **I suggest to use 300 chars for all fields.**

### Outlook.com

Outlook.com does not sync contact categories. There is nothing I can do about that.