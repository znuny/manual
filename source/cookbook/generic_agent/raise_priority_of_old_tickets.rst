.. meta::
   :description: Generic Agent ingredient: raise the priority of new, unlocked tickets in a queue after a set time and add a note, with an import file.
   :keywords: znuny generic agent example, escalate old tickets, generic agent import, priority raise

.. _PageNavigation cookbook_generic_agent_raise_priority_of_old_tickets:

Raise the priority of old tickets
#################################

**Situation:** New tickets sometimes sit in a queue without an owner. After a set time you want them to stand out, with a note that tells the team why.

**What you build:** A scheduled Generic Agent job that finds new, unlocked tickets in one queue that are older than a set time, raises their priority and adds an internal note.

**Steps:**

1. Go to Admin > Generic Agent and click *Add Job*. See :doc:`/admin/automation/generic_agent/index`.
2. Name the job ``Raise priority of old tickets``.
3. Open *Automatic Execution (Multiple Tickets)*. Select minute ``0``, the hours ``8`` to ``17`` and all days. The job then runs every hour during the working day. The times are in the system time zone.
4. Open *Select Tickets* and set:

   - Queue: your queue
   - State: ``new``
   - Priority: ``3 normal``
   - Ticket lock: ``unlock``
   - Create times, *Ticket created*: ``more than ... ago``, a number such as ``4``, ``hour(s)``

5. Open *Update/Add Ticket Attributes* and set the new priority to ``4 high``.
6. Open *Add Note* and fill in a sender, a subject and a text, for example ``Support``, ``Not picked up`` and ``Nobody has picked up this ticket yet.``
7. Open *Execute Ticket Commands* and set *Send agent/customer notifications on changes* to ``No``. Otherwise every agent with access gets a message for each ticket.
8. Save the job.

.. important::

   The filter on the priority ``3 normal`` is what stops the job from running on the same ticket again. After the first run the ticket has the priority ``4 high``, so it no longer matches. Without that filter the job would add another note every hour.

To import the job instead, save the following as a YAML file and upload it in the Generic Agent overview under *Import and export of configurations*. Replace the queue ID ``19`` with the ID of your queue, and the ``240`` and ``4`` in the create time values with your time (``240`` is the age in minutes, ``4`` the same in hours). The queue ID is shown in the address of the queue edit screen.

.. code-block:: yaml

   ---
   - LockIDs:
     - '1'
     Name: Raise priority of old tickets
     NewNoteBody: Nobody has picked up this ticket yet.
     NewNoteFrom: Support
     NewNoteSubject: Not picked up
     NewPriorityID: '4'
     NewSendNoNotification: '1'
     PriorityIDs:
     - '3'
     QueueIDs:
     - '19'
     ScheduleDays:
     - '1'
     - '2'
     - '3'
     - '4'
     - '5'
     - '6'
     - '0'
     ScheduleHours:
     - '8'
     - '9'
     - '10'
     - '11'
     - '12'
     - '13'
     - '14'
     - '15'
     - '16'
     - '17'
     ScheduleMinutes:
     - '0'
     StateIDs:
     - '1'
     TicketCreateTimeOlderMinutes: 240
     TicketCreateTimePoint: '4'
     TicketCreateTimePointFormat: hour
     TicketCreateTimePointStart: Before
     TimeSearchType: TimePoint
     Valid: '1'

**Check it:** Create a test ticket in the queue, then change the time to ``1 minute`` and use *Run this task* in the job list. The ticket gets the priority ``4 high`` and one note. A second run changes nothing. Put the time back afterwards.
