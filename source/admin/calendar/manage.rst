.. meta::
   :description: Create and manage Znuny calendars — configure names, colours, permission groups, validity, and ticket appointment rules that automatically link appointments to tickets.
   :keywords: znuny calendar, add calendar, calendar colour, permission group, ticket appointments, calendar import, calendar export, yaml

.. _PageNavigation admin_calendar_manage:

Managing Calendars
##################

The Calendar Management screen lists all configured calendars with their
name, colour, permission group, validity, and available row actions. Use
the **Add Calendar** button in the sidebar to create a new calendar, or
the **Import Calendar** button to upload a previously exported YAML file.

.. image:: images/calendar_overview.jpg
   :alt: Calendar Management overview

Creating and Editing a Calendar
*********************************

The calendar edit form contains two sections: general settings and ticket
appointment rules.

General Settings
================

+--------------------+---------------------------------------------------------------------+
| Field              | Description                                                         |
+====================+=====================================================================+
| Calendar name      | Required. Display name shown in all calendar views and agent        |
|                    | screens.                                                            |
+--------------------+---------------------------------------------------------------------+
| Color              | Required. Pick from the colour palette. Used to visually            |
|                    | distinguish this calendar from others in the agent interface.       |
+--------------------+---------------------------------------------------------------------+
| Permission group   | Required. Only members of this group can view and create            |
|                    | appointments in this calendar.                                      |
+--------------------+---------------------------------------------------------------------+
| Validity           | Controls whether the calendar is available in the agent interface.  |
+--------------------+---------------------------------------------------------------------+

Buttons: **Save and finish** saves and returns to the overview. **Save**
saves without navigating away. **Cancel** discards all unsaved changes.

.. image:: images/calendar_edit.jpg
   :alt: Calendar edit form — general settings

Ticket Appointments
===================

Ticket appointment rules automatically synchronise appointment data with
tickets. When an appointment in this calendar matches a rule, the rule
writes the appointment start and end dates back to the linked ticket (or
creates a new appointment when the ticket is updated).

Each rule is independent. A calendar can have multiple rules targeting
different queues or date field combinations.

+--------------------+---------------------------------------------------------------------+
| Field              | Description                                                         |
+====================+=====================================================================+
| Queues             | Required. The rule applies only to tickets in these queues.         |
+--------------------+---------------------------------------------------------------------+
| Start date         | Required. Which ticket field provides the appointment start time.   |
+--------------------+---------------------------------------------------------------------+
| End date           | Required. Which ticket field provides the appointment end time, or  |
|                    | a relative duration from the start.                                 |
+--------------------+---------------------------------------------------------------------+
| Search attributes  | Optional. Additional ticket attribute filters (such as ticket type, |
|                    | owner, or a dynamic field value) that further narrow which tickets  |
|                    | this rule applies to.                                               |
+--------------------+---------------------------------------------------------------------+

Click **Add Rule** to add a new rule row. Click **Remove** on a rule row
to delete it. Rules take effect after saving the calendar.

.. image:: images/calendar_ticket_appointments.jpg
   :alt: Calendar edit form — Ticket Appointments rule

Public Calendar URL
*******************

Every calendar can be subscribed to from an external calendar application
such as Thunderbird, Outlook or a phone calendar. Znuny provides the
calendar as an iCal (``.ics``) feed on a public URL that works without
logging in to Znuny.

The overview lists two icons for each calendar:

- **Download** (cloud icon) downloads the calendar as an ``.ics`` file once.
- **URL** (clipboard icon) copies the public URL to the clipboard. Paste
  it into the subscription dialog of the calendar application to keep it
  up to date.

.. image:: images/calendar_public_url.png
   :alt: Image calendar_public_url

The URL has this form:

.. code-block:: text

   https://znuny.example.com/znuny/public.pl?Action=PublicCalendar&CalendarID=1&User=jdoe&Token=04102f3a73e2d52dc9b2ef467180f743

It contains the calendar, the login of the agent who copied it and a token
that Znuny calculates from that login and a secret stored with the
calendar. The token is the only protection: anyone who has the complete
URL can read all appointments of the calendar, no matter which permission
group the calendar has. The same icon is available to every agent in the
Calendar Overview, see :doc:`/agentinterface/calendarscreens/overview/index`.

The URL stops working when the calendar is set to invalid, when the agent
whose login is in the URL is set to invalid, or when the token does not
match. Znuny then shows an error page instead of the calendar.

Importing and Exporting Calendar Configurations
*************************************************

Calendar configurations can be transferred between Znuny instances using
YAML files.

- **Export calendar** (row icon in the overview) — downloads a YAML file
  containing the calendar configuration. This file captures the name,
  colour, group, validity, and ticket appointment rules.
- **Import Calendar** (sidebar button) — uploads a YAML file produced by
  an export. When the **Overwrite existing entities?** checkbox is
  checked, an imported calendar with the same name replaces the existing
  one. When unchecked, the existing calendar is left unchanged and the
  import is skipped for that entry.

.. note::

   Export and import operate on calendar *configuration*, not on
   appointment data. To import appointments from an iCal file, use the
   :doc:`import` screen.
