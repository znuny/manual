.. meta::
   :description: System Configuration ingredient: turn on the ticket watcher so agents can keep track of tickets without owning them, with the settings, limits and notifications.
   :keywords: znuny ticket watcher, Ticket::Watcher, watch tickets, WatcherGroup, WatcherLimit

.. _PageNavigation cookbook_system_configuration_watch_tickets:

Watch tickets
#############

**Situation:** Agents want to follow selected tickets without becoming their owner or responsible. They see which of them have new messages and which have reached a reminder time.

**Settings to change:**

+-------------------------+-----------------------------------------------------------------------------------------------+
| Setting                 | Value                                                                                         |
+=========================+===============================================================================================+
| ``Ticket::Watcher``     | Enabled. This switches the feature on. It is off by default.                                  |
+-------------------------+-----------------------------------------------------------------------------------------------+
| ``Ticket::WatcherGroup``| Optional. Enable it and list the groups that may watch.                                       |
|                         | The setting is disabled by default and then everyone can watch.                               |
+-------------------------+-----------------------------------------------------------------------------------------------+
| ``Ticket::WatcherLimit``| Optional. The most tickets one agent can watch. When the limit is reached, the oldest         |
|                         | entries drop off the list. ``0`` means no limit and is the default.                           |
+-------------------------+-----------------------------------------------------------------------------------------------+

**Steps:**

1. Go to Admin > System Configuration and search for ``Ticket::Watcher``. See :doc:`/admin/systemconfiguration/index`.
2. Enable ``Ticket::Watcher`` and save the setting.
3. To restrict the feature to one group, open ``Ticket::WatcherGroup``, enable it, replace the listed groups with your group and save.
4. Deploy the changes.

.. note::

   ``Ticket::WatcherGroup`` requires the ``rw`` permission in one of the listed groups, not only ``ro``.

**What the agents see:**

- In the ticket menu, agents who may watch get a *Watch* action and can stop watching again with *Unwatch*. See :doc:`/agentinterface/ticketviews/agentticketwatcher/index`.
- The toolbar shows the eye icon with the number of watched tickets, how many have new messages and how many have reached a reminder time. The watched tickets are listed in the :doc:`/agentinterface/overviews/agentticketwatchview/index`.
- A watched ticket stays readable for the watcher, whatever queue it is in.

**Notify watchers:** In Admin > Ticket Notification, the recipient option *All agents watching the ticket* sends a notification to the watchers. Add it to a notification of your choice, for example on a new article. See :doc:`/admin/automation/ticket_notification/index`.

**Check it:** Log in as an agent who may watch, open a ticket and choose *Watch*. The toolbar count goes up by one and the ticket appears in the watched tickets list. *Unwatch* removes it again.
