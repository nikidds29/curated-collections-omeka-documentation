---
layout: default
title: "2.3 Users and roles"
nav_order: 203
---

# Users and roles

*Give your team access to Omeka-S, and remove it when they leave.*

Everyone who works on your collection should have their own account. Shared logins make it impossible to tell who changed what, and hard to remove access safely.

Official documentation: [Omeka-S user manual: Users](https://omeka.org/s/docs/user-manual/admin/users/)

## Installation roles

Each user has one role for the whole Omeka-S installation. Give people the lowest role that lets them do their work.

| Role | What they can do |
| --- | --- |
| **Global Administrator** | Everything, including settings and modules. Keep this to one or two people. |
| **Supervisor** | Manage sites, content and most user accounts. |
| **Editor** | Create and edit all content, and create sites. No access to settings or modules. |
| **Reviewer** | Create and edit all items, item sets and media, but delete only their own. |
| **Author** | Create content, and edit or delete only their own. |
| **Researcher** | Search and view content only. |

## Adding a user

> **Curated Collections:** All users are enrolled by the SIH team through CILogon, and need an account from an Australian Access Federation (AAF) institution (see [Getting started](2-02-getting-started.md#logging-in)). Ask the SIH team to enrol new team members. Once someone is enrolled, you can check and change their role under **Users**.

> ✏️ **Content needed (Curated Collections):** How to request enrolment for a team member, and who sets their first role.

## Giving a user access to a site

Installation roles and site roles are separate. To let someone work on your public site, open the site, go to **User permissions**, click their name in the right-hand drawer, and choose a role:

- **Viewer:** can see the site, even when it's private, but can't change it.
- **Creator:** can edit the site's pages, navigation and settings.
- **Manager:** full control, including adding users to the site and deleting it.

## Removing access

When someone leaves the project, open their account and untick **Is active**. They are logged out straight away and can no longer log in. Let the SIH team know as well, so their enrolment can be removed. Deactivating rather than deleting keeps a record of the content they created.

Record who has access, and when it was removed, in your [RDM plan](1-04-rdm-plan-template.md) (question 3.3).
