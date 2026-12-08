.. meta::
   :description: Configure Znuny queues (teams) - set group permissions, escalation times, follow-up options, system addresses, salutations, signatures and calendars.
   :keywords: znuny queue, team queue, queue settings, escalation times, follow-up, queue permissions, ticket queue, queue signature

.. _PageNavigation admin_queues_index:

Adding a Team (Queue)
#####################

Queues hold the tickets of a team and, together with groups and roles, decide who can access them. See :doc:`/concepts/queues/index`. Create the group and roles first, see :doc:`/admin/usermanagement/groups/index` and :doc:`/admin/usermanagement/roles/index`. Then create the queue:

.. figure:: images/queue_add.png
   :alt: Image queue_add

   The Add Queue screen.

1. Go to Admin > Queues and click *Add Queue*.
2. Set a name. It must not contain ``::``.
3. Assign a parent queue (optional). The queue is then named ``Parent::Child``.
4. Set the group that controls access to the queue, see `Group permissions on a queue`_.
5. Set the follow-up option and whether a reopened ticket is locked, see :doc:`/concepts/queues/index`.
6. Set an unlock time (optional), see :doc:`/concepts/locking/index`.
7. Set the escalation first response, update and solution times and their notify percentages (optional), see :doc:`/concepts/escalation/index`.
8. Choose the calendar for the escalation times (optional), see :ref:`PageNavigation admin_systemconfiguration_workinghours_index`.
9. Choose the system address, see :doc:`/admin/email/system_email`.
10. Choose the default sign key (optional).
11. Choose the salutation and the signature, see :doc:`/admin/communication/salutations/index` and :doc:`/admin/communication/signatures/index`.
12. Set the validity and add a comment (optional), then save.

.. warning::

   The screen preselects the group ``admin``. If you save without changing it, only agents with permissions in ``admin`` can access the queue. Always choose the group that fits the queue.

Afterwards, assign auto responses in :doc:`/admin/communication/autoresponses/index`. For incoming mail, set up a :doc:`PostMaster mail account </admin/email/postmaster_mail_account>` that dispatches to the queue.

Assign templates to the queue
*****************************

Templates are the ready-made texts that agents pick in the reply, new ticket, phone, forward and note screens. A template is only offered for tickets in the queues it is assigned to. A new queue has no templates, so agents find nothing to choose until you assign some.

Go to Admin > Templates <-> Queues, choose the queue and select its templates, see :doc:`/admin/communication/templates/index`. Create the template first if it does not exist yet.

Group permissions on a queue
****************************

An agent gets permissions on a queue through the queue's group, directly or through a role:

+-------------+----------------------------------------------------------------------------------------------------------------+
| Permission  | What the agent can do with the queue                                                                           |
+=============+================================================================================================================+
| ro          | Read its tickets, for example in search and in the ticket zoom. The queue is not shown in the Queue View       |
|             | unless ``Ticket::Frontend::AgentTicketQueue###ViewAllPossibleTickets`` is enabled.                             |
+-------------+----------------------------------------------------------------------------------------------------------------+
| move_into   | Choose the queue as the target when moving tickets.                                                            |
+-------------+----------------------------------------------------------------------------------------------------------------+
| create      | Choose the queue as the target when creating a ticket.                                                         |
+-------------+----------------------------------------------------------------------------------------------------------------+
| rw          | Includes all the permissions above and more. The queue and its tickets are shown in the Queue View.            |
+-------------+----------------------------------------------------------------------------------------------------------------+

See :doc:`/annexes/permissions/index` for all permissions.

.. important::

    If you rename a queue, the screen asks for confirmation to update the System Configuration settings that use it. Check the following areas for hardcoded references to the old name.

    - ACLs
    - Postmaster Filters
    - Processes
    - System Configurations
    - Web services
