### mailbox.org

For some strange reason mailbox.org accounts only work, if the server url is changed to _dav.mailbox.org_ (the one received via autodiscover does not work). There is an entry in the [user forum](https://userforum.mailbox.org/topic/thunderbird-activesync-client-anscheinend-von-mailbox-org-geblocked) about this issue.

### Horde

Horde ignores the 2nd and 3rd email. At least the Groupware 5.2.22 edition. Also, per default the SQL backend uses too small fields for telephone numbers and titles, which results in lost data. Horde does not report this, but sends a clean ACK. **I suggest to use 300 chars for all fields.**

### Outlook.com

Outlook.com does not sync contact categories. There is nothing I can do about that.

### Warning - For the case you clone your Thunderbird profiles
People working on several machines tend to clone their profile.

This results in having the same ActiveSync device ID which causes problems for synchronization.

Here is where you can see your [ActiveSync ID](https://user-images.githubusercontent.com/5830621/146350592-1d4a0646-8ba6-4557-9e2c-45a97f98a613.png)


The differences of you calendar, present in your local copy of Thunderbird, with the one present in the server is calculated in the server according to the ActiveSync ID.

When you use the same ID in different instances the server thinks that is talking always with the same instance and will only transmit the last modifications (since the last sync) that could be not enough to put up-to-date you calendar (which was not sync in a while...) breaking the consistency and creating an error.

If you already have a cloned profile 

go the account administration tab of TbSync

delete your Exchange ActiveSync account

create it again

additionally you can verify that you ID is different



Examples of the problem

[issues 147](https://github.com/jobisoft/EAS-4-TbSync/issues/147)

[issues 158](https://github.com/jobisoft/EAS-4-TbSync/issues/158)

