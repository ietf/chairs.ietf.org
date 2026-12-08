---
title: Managing mailing lists
description: >-
  Information, tools, and resources for managing IETF working group mailing
  lists
published: true
date: '2026-12-08T01:00:55.612Z'
tags: []
editor: markdown
dateCreated: '2021-12-14T18:14:00.690Z'
---

# Management interface
IETF mailing lists are operated using Mailman 3.  This provides its own admin interface called **Postorius**, which list admins need to use to manage their lists. 

The IETF organizes list management into three domains:
* https://mailman3.ietf.org/ for IETF lists
* https://mailman3.irtf.org/ for IRTF lists
* https://mailman3.rfc-editor.org/ for RFC Editor lists

To access a specific list, you can go through the main page above, or using a direct URL of the form: `https://mailman3.[DOMAIN]/mailman3/lists/[LISTADDRESS]/`

For example, for the list `admin-discuss@ietf.org`, this is: `https://mailman3.ietf.org/mailman3/lists/admin-discuss@ietf.org/`

General information on using the admin interface can be found on the [IETF Website](https://www.ietf.org/participate/lists/#managing).

## Postorius accounts
To use Postorius you will need an account. You can create an account on any of the front pages (above) using the **Sign up** menu item.  Only one account is needed - it will automatically apply to the other domains above.

Currently, the account name you use for logging in to Postorius is independent of any other IETF system, so please use any account name that you wish. 

## Admin permissions
List admin permissions are linked to email addresses. To active your permissions, you will need to [link your email address(es)](https://www.ietf.org/participate/lists/#managing) to that account

If you have an account linked to your email address and do not have the permissions to a list that you expect, then please contact support@ietf.org.

* To see all the lists for which you are an **owner**: `https://mailman3.[DOMAIN]/mailman3/lists/?role=owner`
* To see all the lists for which you are a **moderator**: `https://mailman3.[DOMAIN]/mailman3/lists/?role=moderator`

# Mail archive
All messages to public lists are available through the [public mail archive](https://mailarchive.ietf.org).

# Global allowlist and members vs non-members
The IETF mailing systems maintains a [global allowlist](/mailing-lists/first-time-subscription#global-allowlist) of addresses that are permitted to send to mailing lists. Any address on that list can send to any mailing list, whether or not it is subscribed to that list.

Each mailing list has
* **members**, those who can post and who receive posts; and 
* **non-members**, those who can post but do not receive.

When a post is sent to a list from an address that it is not a member of the list but is on the global allowlist, the message is accepted and that address is **automatically added** as a **non-member** of the mailing list.  If an address is manually added as a non-member but is not on the global allowlist, then it will still need to go through the [process to be added to that](/mailing-lists/first-time-subscription) before it can post to the list.

If you need to find a specific address to manage on your list then remember to check **both** the list of **members** and **non-members** for your list. 

# Common management tasks
## Keeping the list descriptions up to date
Mailing lists have two descriptions that can be found on the **Settings** menu:

* **Short description**. This is a one-liner, used in a number of automated messages and whenever a list of lists is presented.
* **Long description**. This is a text box and primarily used in the list subscription welcome message.  The contents of this should be a standalone description and not rely on it being shown alongside the short description.

List admins should keep both of these descriptions up to date.  This is particularly important when a WG recharters or is closed with the list kept open.

## List moderation

Messages can be held in moderaton for a number of reasons, not just because a specific senders' email address is set to moderation.

1. The moderation queue for a specific list can be found under **Held messages** on the top menu, or by using this direct URL: `https://mailman3.[DOMAIN]/mailman3/lists/[LISTADDRESS]/held_messages`
2. Select the message and the appropriate action `Accept`, `Reject` (sends a rejection notice) or `Discard` (silently discards).

When implementing any moderation action, a message should be sent to the list immediately after the action is taken informing subscribers what steps have been taken.

### Moderating / unmoderating individual addresses
Before putting a sender's email address into moderation, please make sure you are following the guidance on [disruptive posting](/mailing-lists/disruptive-posting).

To put an address into moderation:
1. Find the address, which may mean checking both the [members and non-members lists](https://chairs.ietf.org/mailing-lists#global-allowlist-and-members-vs-non-members) under the **Users** menu
2. Changing its **Moderation** setting to `Hold for moderation`.

To unmoderate, change the **Moderation** setting to `Default processing`. 

### Moderating messages with specific email headers

The [mailing list management web interface](https://mailman3.ietf.org/mailman3/) (Postorius) can use email header fields and regular expressions to moderate matching messages sent to the list. The example below uses the `subject` field to moderate a specific thread. Other filters are possible, for example to avoid [unwanted cross posting](https://mailarchive.ietf.org/arch/msg/ssh/8Rknz5tVgRxGC5cwLKJPb0yIaTU/).

**In all cases, the list should be informed of the moderation put in place.**

#### Example:

To put a subject (e.g. for a specific thread) into moderation:
0. Login to Postorius and navigate to the list
1. Find the **Header filters** menu
2. Set the Header field to `subject`, set Pattern field to a regex that matches the subject you want to moderate, set Action field to `Hold for moderation`
3. Inform the list that you have placed the thread in moderation, e.g.,

~~~
   Hi! 
   I'm locking this thread subject, which means that people can start
   new threads, but their message will be held if it replies to this one.

   your name
   (for the chairs)
~~~

### Putting the whole list into moderation
From the **Settings** tab for your list, select the **Message Acceptance** sub-tab and on there:
1. Locate the section titled **Default action to take when a _member_ posts to the list** and from the radio button options, select `Hold for moderation`.
2. Additionally, locate the section **Default action to take when a _non-member_ posts to the list** and from the radio button options select `Hold for moderation`.
3. Click the **Save changes** button at the bottom of the page to apply the new moderation settings.

## Spam control
Control of spam is centralised in the IETF mail system and while most spam is blocked, some may occasionally get through to a list. 

If you have a problematic spammer that you want to block and you are certain that they are only a spammer then:
1. (*optional*) Temporarily add them to the ban list (**Ban list** on the list admin menu) or put them into moderation.
2. Contact support@ietf.org to have them blocked at the mail server.
3. (*optional*) If spam messages have made it through to the mail archive and you want those messages not to be visible, then please contact support@ietf.org with links to the messages.

# Other list settings to consider

## Maximum number of recipients
Found under `Settings->Message Acceptance`, the default value for this is "10". This prevents unintentional large CC's or of copying of large numbers of people who are already on the list.

## Maximum message size
Found under `Settings->Message Acceptance`, the default value for this is "0" which disables any maximum size. You should consider setting a maximum of 10,000 (KB, or 10MB) to avoid large messages being sent directly to a large number of recipients via the list.

# Integration with Datatracker
## Working group lists
The Datatracker page for a WG lists the **mailing lists for that WG** and the list archives. The general form of the Datatracker link is as follows, where `[WGNAME]` is the WG abbrevation: `https://datatracker.ietf.org/group/[WGNAME]/about/`

When a change is made in Datatracker, such as a WG Chair changing, there is currently a manual process that updates Mailman.

Additionally, addresses for group chairs, ADs and other expansions are provided at: `https://datatracker.ietf.org/group/[WGNAME]/email/`

## Non-WG lists
There is a single Datatracker page that lists all [non-WG lists](https://datatracker.ietf.org/list/nonwg) but this only links to the Mailman page for that list.

Datatracker does not record any other information about non-WG lists.

# Further information
* Guidance on managing [disruptive posting](/mailing-lists/disruptive-posting)
* Explanation of [First-time subscription](/mailing-lists/first-time-subscription) and the global allowlist
* For information on where action may be required by law see the [IESG Statement on restricting access to IETF IT systems](https://datatracker.ietf.org/doc/statement-iesg-statement-on-restricting-access-to-ietf-it-systems-20221031/)
* For futher support related to Mailman mailing lists or the Postorius administrative interface, send email to: [support@ietf.org](mailto:support@ietf.org)

