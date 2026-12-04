.. meta::
   :description: Set a Znuny pending state with a future reminder date — choose between auto close+, auto close- or pending reminder to trigger automated actions when the time arrives.
   :keywords: znuny pending state, ticket reminder, pending auto close, pending reminder, reminder date, pending ticket

.. _PageNavigation ticketviews_agentticketreminder:

Set a Reminder
##############

Access this screen by selecting *Pending* the :ref:`ticket menu <PageNavigation ticketviews_agentticketzoom_ticketmenu>`.

.. image:: images/agent_ticket_pending.png
    :alt: Agent Ticket Pending Image

Choose from one of the pending state types configured in your system, select the future date for the action, add a note and submit.

.. note:: Pending State Types

    Pending states may have automatic actions applied to them. By default, *pending auto close+* and *pending auto close-* close your ticket as successful or unsuccessful accordingly. The *pending reminder*-state just sends a reminder message. Contact your system administrator for more information.

Default Pending Date
********************

The pending date is pre-filled with the current time plus ``Ticket::Frontend::PendingDiffTime``.

.. versionadded:: 7.5.1

    If ``TimePendingSkipUnavailableDays`` is enabled, the default pending date skips holidays and days without working hours. The settings ``TimePendingSkipUnavailableDays::Calendar1`` to ``TimePendingSkipUnavailableDays::Calendar9`` do the same for tickets that use one of the system calendars, e.g. through their queue. These settings are disabled by default. See :ref:`PageNavigation admin_systemconfiguration_workinghours_pending`.
