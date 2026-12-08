.. meta::
   :description: Service desk recipe for Znuny: set up first and second line support with groups, queues and roles, with links to matching Generic Agent and ACL ingredients.
   :keywords: znuny service desk, first line second line, tier 1 tier 2, generic agent escalation, acl close ticket, team lead, queue permissions

.. _PageNavigation cookbook_service_desk_index:

Service Desk Recipe
###################

This chapter sets up a service desk with a first line, a second line and a team lead. It ends with ingredients from the other chapters that build on it.

Organize first and second line support
**************************************

**Situation:** The first line takes new tickets and solves what it can. The rest goes to the second line. Each line should work on its own tickets and be able to see and hand over to the other. The team lead works on both.

**What you build:**

+--------------------------+----------------------------------------------------------------------------+
| Entity                   | Names                                                                      |
+==========================+============================================================================+
| Groups                   | ``service-desk-tier1``, ``service-desk-tier2``, ``service-desk-leads``     |
+--------------------------+----------------------------------------------------------------------------+
| Queues                   | ``Tier 1`` (group ``service-desk-tier1``), ``Tier 2`` (group               |
|                          | ``service-desk-tier2``)                                                    |
+--------------------------+----------------------------------------------------------------------------+
| Roles                    | ``Service Desk Analyst``, ``Service Desk Specialist``,                     |
|                          | ``Service Desk Team Lead``                                                 |
+--------------------------+----------------------------------------------------------------------------+

The groups protect the queues, the roles give people their access. The group ``service-desk-leads`` has no queue. It only marks who is a team lead, and the ACL ingredient linked below, which is optional, uses it.

**Steps:**

1. Create the three groups in Admin > Groups, see :doc:`/admin/usermanagement/groups/index`.
2. Create the queues in Admin > Queues and choose the matching group for each, see :doc:`/admin/queues/index`.
3. Create the three roles in Admin > Roles.
4. Link each role to the groups in Admin > Roles <-> Groups with these permissions, see :doc:`/admin/usermanagement/roles/index`:

   +------------------------------+----------------------------+----------------------------+--------------------------+
   | Role                         | ``service-desk-tier1``     | ``service-desk-tier2``     | ``service-desk-leads``   |
   +==============================+============================+============================+==========================+
   | Service Desk Analyst         | rw                         | ro, move_into              |                          |
   +------------------------------+----------------------------+----------------------------+--------------------------+
   | Service Desk Specialist      | ro, move_into              | rw                         |                          |
   +------------------------------+----------------------------+----------------------------+--------------------------+
   | Service Desk Team Lead       | rw                         | rw                         | rw                       |
   +------------------------------+----------------------------+----------------------------+--------------------------+

5. Assign each agent to one role in Admin > Agents <-> Roles.

The same setup from the command line, for example on a test system:

.. code-block:: bash

   bin/znuny.Console.pl Admin::Group::Add --name service-desk-tier1
   bin/znuny.Console.pl Admin::Group::Add --name service-desk-tier2
   bin/znuny.Console.pl Admin::Group::Add --name service-desk-leads
   bin/znuny.Console.pl Admin::Queue::Add --name "Tier 1" --group service-desk-tier1
   bin/znuny.Console.pl Admin::Queue::Add --name "Tier 2" --group service-desk-tier2
   bin/znuny.Console.pl Admin::Role::Add --name "Service Desk Analyst"
   bin/znuny.Console.pl Admin::Role::Add --name "Service Desk Specialist"
   bin/znuny.Console.pl Admin::Role::Add --name "Service Desk Team Lead"
   bin/znuny.Console.pl Admin::Group::RoleLink --role-name "Service Desk Analyst" --group-name service-desk-tier1 --permission rw
   bin/znuny.Console.pl Admin::Group::RoleLink --role-name "Service Desk Analyst" --group-name service-desk-tier2 --permission ro --permission move_into
   bin/znuny.Console.pl Admin::Group::RoleLink --role-name "Service Desk Specialist" --group-name service-desk-tier2 --permission rw
   bin/znuny.Console.pl Admin::Group::RoleLink --role-name "Service Desk Specialist" --group-name service-desk-tier1 --permission ro --permission move_into
   bin/znuny.Console.pl Admin::Group::RoleLink --role-name "Service Desk Team Lead" --group-name service-desk-tier1 --permission rw
   bin/znuny.Console.pl Admin::Group::RoleLink --role-name "Service Desk Team Lead" --group-name service-desk-tier2 --permission rw
   bin/znuny.Console.pl Admin::Group::RoleLink --role-name "Service Desk Team Lead" --group-name service-desk-leads --permission rw

**What the agents see:**

- An analyst works on tickets in ``Tier 1`` and can read the tickets in ``Tier 2``, but cannot change them. To hand a ticket over, the analyst moves it to ``Tier 2``. That is what ``move_into`` allows. After the move the ticket is no longer in the analyst's queue.
- A specialist does the same the other way round, and can send a ticket back to ``Tier 1``.
- The Queue View lists only the queues where an agent has ``rw``. An analyst therefore does not see ``Tier 2`` there, but can still find its tickets by search and open them. To show queues with ``ro`` as well, enable ``Ticket::Frontend::AgentTicketQueue###ViewAllPossibleTickets``.
- A team lead works in both queues.

**The path of a standard request:**

.. mermaid::

    flowchart TD
        mail(Customer sends an email) --> account(PostMaster mail account dispatches it)
        account --> t1(Ticket arrives in Tier 1, state new)
        t1 --> take(Analyst takes the ticket)
        take --> solved1{Can the analyst solve it?}
        solved1 -- Yes --> close(Ticket is closed)
        solved1 -- No --> move(Analyst moves the ticket to Tier 2)
        move --> t2(Ticket is in Tier 2)
        t2 --> work(Specialist works on it)
        work --> solved2{Solved?}
        solved2 -- Yes --> close
        solved2 -- No, needs more information --> back(Specialist moves it back to Tier 1)
        back --> t1
        t1 -. nobody takes it for four hours .-> raise(Priority is raised and a note is added)
        raise -.-> take
        close -. optional ACL .-> lead(Only a team lead may set the closed states)

The dotted lines show the optional ingredients at the end of this recipe. The mail steps need a system email address and a PostMaster mail account, see the note on the :doc:`Cookbook page </cookbook/index>`.

.. note::

   ``rw`` includes all the other permissions, so the table does not list them separately. See :doc:`/annexes/permissions/index` for what each permission allows.

Optional ingredients
********************

The recipe above is complete without these. Once the queues and roles exist, you can add these optional ingredients from the other cookbook chapters:

- :doc:`/cookbook/generic_agent/raise_priority_of_old_tickets`: raise tickets in ``Tier 1`` that nobody has picked up after four hours. Use the queue ``Tier 1`` and a time of four hours, and name the sender ``Service Desk``.
- :doc:`/cookbook/access_control_lists/restrict_ticket_states_to_group`: let only team leads close tickets. Use the group ``service-desk-leads`` and hide the closed states.
- :doc:`/cookbook/system_configuration/watch_tickets`: let team leads keep track of selected tickets. Enable ``Ticket::Watcher`` and, to offer watching only to team leads, list ``service-desk-leads`` in ``Ticket::WatcherGroup``. Team leads qualify because their role has ``rw`` in that group.
