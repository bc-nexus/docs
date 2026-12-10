---
layout: default
lang: en
alt: /login-messages/de/
title: Login Messages – Help
description: Help for Login Messages, an extension for Microsoft Dynamics 365 Business Central by BC Nexus.
---

# Login Messages

Help for the extension for Microsoft Dynamics 365 Business Central
{: .subtitle}

Login Messages shows a **window with a picture and/or formatted text when users sign in** to Business Central – only
within the period you set up.

- Season's greetings, maintenance windows, period-end deadlines, new procedures, warnings.
- For **all users** or only for selected **users, roles or security groups** – for example only purchasing.
- Pictures in **original quality**, also **animated GIFs**.
- Users can close the window or choose **Do Not Show Again**.
- **Safe:** interfaces, web services, the job queue and background sessions are not affected, and the sign-in is never
  blocked.

<div class="toc" markdown="1">
1. [Set up a message](#set-up-a-message)
2. [Picture and text](#picture-and-text)
3. [Period and how often](#period-and-how-often)
4. [Recipients](#recipients)
5. [What users see](#what-users-see)
6. [Permissions](#permissions)
7. [FAQ](#faq)
</div>

## Set up a message

1. Search (**Alt+Q**) for **Login Messages** and choose **New**.
2. Enter a **Code** (for example `XMAS2026`), a **Description** (only for you) and the **Title** of the window
   (for example *Merry Christmas*).
3. Add a **picture** and/or a **text** (see below).
4. Enter the **Starting Date-Time** and **Ending Date-Time**.
5. Choose **Preview** to see the window exactly as users will see it.
6. Switch on **Active**.

A message can only be activated with a title, a picture or a text, and a period whose end is after its start.
Nothing is hard-coded: for the next occasion simply create a new message.

| Field | Meaning |
|---|---|
| Code | Identifies the message. |
| Description | Internal note, users don't see it. |
| Title | Title of the window. |
| Company Name | Empty = all companies, otherwise only in this company. |
| Audience | **All Users** or **Selected Recipients** (see [Recipients](#recipients)). |
| Show | How often a user sees the message (see [Period and how often](#period-and-how-often)). |
| Active | Only active messages are shown. |

## Picture and text

- **Import Picture**: JPG, PNG or animated GIF, at most 3 MB. A size of about 800 × 450 pixels looks good. An existing
  picture is replaced. **Delete Picture** removes it.
- **Text**: formatted text with bold, lists, colours and links. Links open in a new browser tab.
- The picture is shown in full width above the text.

If you change the picture or the text of an active message, Login Messages asks whether to show it again to all users
who chose *Do Not Show Again*.

## Period and how often

The message is shown from **Starting Date-Time** to **Ending Date-Time**. Enter date and time in your own time zone;
for a whole last day enter 23:59.

**Show** decides how often a user sees it:

| Show | Meaning |
|---|---|
| Every Sign-In (30-Minute Pause) | At every sign-in, but not again within 30 minutes. Switching the company or opening a link to Business Central starts a new session – the pause prevents the window from popping up each time. |
| Once a Day | At the first sign-in of each day. |
| Only Once | One time per user. |

A message counts as seen when the user closes the window.

If several messages are valid at the same time, the one with the **latest start** is shown.

**Show Again for All Users** resets *Do Not Show Again* and the pause for all users.

## Recipients

With **Audience = Selected Recipients**, only the users in the **Recipients** list see the message. A user sees it if
they match **at least one** line:

| Type | Code |
|---|---|
| User | User name |
| Role | Profile ID of the role, for example *ORDER PROCESSOR* – the role the user works with |
| Security Group | Code of a security group (Microsoft Entra ID group) |

## What users see

After signing in, a window with the title, the picture and the text opens:

- **Close** – the window closes; the message comes again according to *Show*.
- **Do Not Show Again** – this user does not see this message any more.

The window only opens in the web client and the Business Central apps (desktop, tablet, phone).

## Permissions

- **Login Messages - Admin** (`BNX LOGIN MSG ADMIN`): set up messages.
- All other users see the messages **without** a permission set.

## FAQ

**Does the window block the sign-in if something goes wrong?**
No. Errors are caught; Business Central opens as usual.

**Do interfaces or the job queue get the window?**
No. Only interactive sign-ins in the web client and the apps.

**Why did a user not see the message again after switching the company?**
With *Every Sign-In*, there is a 30-minute pause after a user has seen the message.

**Can I target a department?**
Use the role (profile) of the department or a security group that contains its users.

Questions or problems? Write to [support@bc-nexus.de](mailto:support@bc-nexus.de).
