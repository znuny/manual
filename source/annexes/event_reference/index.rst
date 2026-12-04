.. meta::
   :description: Complete Znuny event reference — every ticket, article, queue, process and dynamic field event the system emits, with where each event can be used in triggers.
   :keywords: znuny event reference, ticket events, article events, event triggers, generic agent events, event table

.. _PageNavigation annexes_event_reference_index_event_reference:

Event Reference
################

In this annex, you find a list of all events recorded by the system. These events appear as a selection field in several areas, including ticket notifications, appointment notifications and Generic Agent jobs. Not every event is available in every area, so the table lists where each one can be used.

Table of Events
***************

The table of events is for a default installation. Other events may be included by extensions (Packages) added to the system such as ITSM Configuration Management.

+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| Event Name                          | Event Description                                                                                         | Usable in                                                       |
+=====================================+===========================================================================================================+=================================================================+
|| ArticleBounce                      || When an article is bounced.                                                                              || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleCreate                      || Every time an article is created.                                                                        || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| ArticleCustomerNotification         | Every time a customer notification is sent.                                                               | :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>`  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleUpdate                      || Not usable by an administrator.                                                                          || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleSend                        || Every time an article send event is triggered, regardless of the recipient.                              || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleAutoResponse                || Every time an auto response is sent.                                                                     || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleFlagSet                     || Every time an flag is set.                                                                               || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Should only be used with extreme caution, as this can cause a loopback and/or mail flood.                ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleFlagDelete                  || Every time an article flag is unset.                                                                     || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Should only be used with extreme caution, as this can cause a loopback and/or mail flood.                ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleEmailSendingQueued          || Every time an email is queued for sending.                                                               || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Should only be used with extreme caution, as this can cause a loopback and/or mail flood.                ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleEmailSendingSent            || Every time a queued mail is sent successfully.                                                           || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Should only be used with extreme caution, as this can cause a loopback and/or mail flood.                ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleEmailSendingError           || Every time sending a mail fails.                                                                         || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Should only be used with extreme caution, as this can cause a loopback and/or mail flood.                ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| ArticleCreateTransmissionError      | Whan email transmission fails during an article create.                                                   | :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>`  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| ArticleUpdateTransmissionError      | When email transmission fails during an article update.                                                   | :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>`  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| ArticleDynamicFieldUpdate          || When a dynamic field of type article is set to a new value.                                              || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| ArticleAgentNotification            | When an agent notification is triggered.                                                                  | :ref:`b <EventIndex FrontEnd>`                                  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketCreate                       || Every time a ticket is created.                                                                          || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketDelete                       || When a ticket is deleted. Ticket deletion can only be performed via CLI or using the Generic Agent.      || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketTitleUpdate                  || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketUnlockTimeoutUpdate          || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketQueueUpdate                  || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketTypeUpdate                   || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketServiceUpdate                || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketSLAUpdate                    || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketCustomerUpdate               || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketPendingTimeUpdate            || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketLockUpdate                   || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketArchiveFlagUpdate            || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketStateUpdate                  || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketOwnerUpdate                  || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketResponsibleUpdate            || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketPriorityUpdate               || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| HistoryAdd                         || Every time a history entry is made. Never use this, as a history entry is always made.                   || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| HistoryDelete                      || Every time a history entry is deleted.                                                                   || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Not usable by an administrator.                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketAccountTime                  || Every time an agent enters a time unit.                                                                  || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketMerge                        || Every time a ticket is merged.                                                                           || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketSubscribe                    || Every time a user subscribes to a ticket.                                                                || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketUnsubscribe                  || Every time a user un-subscribes to a ticket.                                                             || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketFlagSet                      || Ever time a ticket flag is set.                                                                          || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Should only be used with extreme caution, as this can cause a loopback and/or mail flood.                ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketFlagDelete                   || Every time a ticket flag is unset.                                                                       || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Should only be used with extreme caution, as this can cause a loopback and/or mail flood.                ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationResponseTimeNotifyBefore || Every time a ticket has reached its first response warning time.                                         || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationUpdateTimeNotifyBefore   || Every time a ticket has reached its update warning time.                                                 || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationSolutionTimeNotifyBefore || Every time a ticket has reached its solution warning time.                                               || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationResponseTimeStart        || Every time a ticket has breached its first response time.                                                || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationUpdateTimeStart          || Every time a ticket has breached its update time.                                                        || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationSolutionTimeStart        || Every time a ticket has breached its solution time.                                                      || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationResponseTimeStop         || Every time the escalation has stopped.                                                                   || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationUpdateTimeStop           || Every time the escalation has stopped.                                                                   || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| EscalationSolutionTimeStop         || Every time the escalation has stopped.                                                                   || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Set on a queue or service level basis accounting for working hours.                                      ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationNewTicket              || Every time a new ticket notification is triggered.                                                       || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationFollowUp               || Every time a ticket receives a follow-up.                                                                || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationLockTimeout            || Every time a ticket is unlocked because of overdue.                                                      || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || This time is in minutes per queue setting.                                                               ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationOwnerUpdate            || Every time an owner is updated.                                                                          || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationResponsibleUpdate      || Every time a responsible is updated.                                                                     || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Activate ``Ticket::Responsible``                                                                         ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationAddNote                || Every time a note is added.                                                                              || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Collides with ArticleCreate.                                                                             ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationMove                   || Every time the queue is changed.                                                                         || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationPendingReminder        || Every time a ticket reaches it's pending time.                                                           || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationEscalation             || Every time an escalation notification is triggered.                                                      || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationEscalationNotifyBefore || Every time a escalation warning is triggered.                                                            || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| NotificationServiceUpdate          || When the ticket attribute is updated.                                                                    || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    ||                                                                                                          ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketAllChildrenClosed            || When all children of a ticket are marked as closed.                                                      || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || Configurable in the system configuration.                                                                ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
|| TicketDynamicFieldUpdate_*         || Every time a specific dynamic field is updated.                                                          || :ref:`a <EventIndex FrontEnd>`, :ref:`b <EventIndex FrontEnd>` |
||                                    || All dynamic fields will automatically be listed in the event list.                                       ||                                                                |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| AppointmentCreate                   | When an appointment is created.                                                                           | :ref:`c <EventIndex FrontEnd>`                                  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| AppointmentUpdate                   | When an calendar appointment is updated.                                                                  | :ref:`c <EventIndex FrontEnd>`                                  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| AppointmentDelete                   | When an appointment is deleted.                                                                           | :ref:`c <EventIndex FrontEnd>`                                  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| AppointmentNotification             | When an appointment notifications is sent.                                                                | :ref:`c <EventIndex FrontEnd>`                                  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| CalendarCreate                      | When a calendar is created.                                                                               | :ref:`c <EventIndex FrontEnd>`                                  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+
| CalendarUpdate                      | When a calendar is updated. An update is not creating an appointment, but changing the calendar settings. | :ref:`c <EventIndex FrontEnd>`                                  |
+-------------------------------------+-----------------------------------------------------------------------------------------------------------+-----------------------------------------------------------------+


.. _PageNavigation annexes_event_reference_index_event_modules:

Event Modules
*************

An event is only a signal that something happened to a ticket, an article or another object. Event modules are the parts that react to it. Each module is registered in System Configuration with an event pattern (for example ``\ATicketQueueUpdate\z``), so it runs only when a matching event is emitted. Notifications, Generic Agent jobs and the escalation index are all handled this way.

Modules that change a ticket do so as the system user (UserID 1). In the ticket history their changes appear as made by ``root@localhost``, not by the agent who caused the event.

All modules are found in System Configuration under :menuselection:`Core > Event > Ticket` and its sibling groups. The settings are named ``Ticket::EventModulePost###<number>-<Name>``. The number is the run order, lower numbers run first.

.. image:: images/core_event.png
   :alt: Image core_event

Modules that are active by default
==================================

You normally leave these alone. They explain things you may notice in the history of a ticket.

``2300-ArchiveRestore``
   Takes a ticket out of the archive when its state changes to an open state.

``3000-ResponsibleAutoSet``
   Sets the responsible to the new owner when the owner changes and the ticket has no responsible yet.

``3300-TicketPendingTimeReset``
   Clears the pending time when the state changes to a state that is not a pending state.

``3600-ForceUnlockOnMove``
   Unlocks a ticket when it is moved to another queue, so that the agents of the new queue can pick it up.

``2000-TicketAllChildrenClosed``
   Emits the ``TicketAllChildrenClosed`` event once the last child ticket of a parent is closed.

``7000-NotificationEvent``
   Sends the notifications configured under Admin > Ticket Notifications. Its event field is empty on purpose, because each notification chooses its own events.

``9700-GenericAgent``
   Runs Generic Agent jobs that are set to start on an event.

Other default modules update internal data (ticket index accelerator, escalation index, the "seen" flag of articles) or serve process tickets and web services. They need no attention.

Optional modules
================

Optional modules are inactive after installation. Activate one by enabling its setting.

``2700-ForceOwnerResetOnMove``
   When a ticket is moved to another queue, the owner is set back to ``root@localhost`` and the ticket is unlocked. The previous owner does not keep the ticket in their "My locked tickets" list.

``2750-ForceResponsibleResetOnMove``
   When a ticket is moved to another queue, the responsible is set back to ``root@localhost``. Use it when the responsible person belongs to the old queue and should not stay attached to the ticket after the move. No notification is sent for the reset.

   .. versionadded:: 7.5.1

``2800-ForceStateChangeOnLock``
   Changes the state when a ticket is locked. In the setting, each key is a current state and its value is the state to change to. The default entry turns ``new`` into ``open``. It only acts on tickets that are actually locked.

``3100-LockAfterCreate``
   Locks a ticket to the agent who created it. It applies only to tickets created in the Phone Ticket and Email Ticket screens (the ``Action`` option of the setting), not to tickets created by email, the customer interface or web services, and it leaves closed tickets alone.

``4100-DynamicFieldFromCustomerUser``
   Copies data of the customer user into ticket dynamic fields when the ticket is created or its customer changes. Which data goes into which field is defined in ``DynamicFieldFromCustomerUser::Mapping``.

``4100-DynamicFieldFromCustomerCompany``
   Does the same with data of the customer company, mapped in ``DynamicFieldFromCustomerCompany::Mapping``.

``9600-TicketDynamicFieldDefault``
   Writes a default value into a ticket dynamic field when its event happens. The fields, values and events are defined in the ``Ticket::TicketDynamicFieldDefault###Element`` settings, and each of them has to be enabled as well.

For the two customer modules, the dynamic fields in the mapping should not be shown in the Phone Ticket, Email Ticket or Customer screens. If they are, the value an agent enters there takes precedence over the copied value.

Using event modules with care
=============================

* The owner and responsible resets run on every queue change, whoever makes it, including Generic Agent jobs and process activities. If a Generic Agent job moves many tickets, all of them lose their owner or responsible.
* A reset to ``root@localhost`` means the ticket has no real owner or responsible any more. Agents have to pick the ticket up again.
* With the owner reset and the responsible reset both active, a moved ticket ends up with ``root@localhost`` as owner and as responsible. This was checked on Znuny 7.5.1.
* Keep the default event pattern of a module unless you know what the module does with it. The resets are meant for ``TicketQueueUpdate`` only.

Graphical User interface Reference
**********************************
.. _EventIndex FrontEnd:

List of where the event is an available trigger:

a. :ref:`pagenavigation admin_automation_ticket-notification_index` 
b. Generic agents
c. Appointment Notifications
