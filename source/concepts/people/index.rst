.. meta::
   :description: Who is who in Znuny: agents, administrators, customer users, customers, and the people tied to a single ticket such as owner, responsible, watcher and mentioned users.
   :keywords: znuny agent, customer user, customer, administrator, owner, responsible, watcher, mention, external sender, who is who

.. _PageNavigation concepts_people_index:

People in Znuny
###############

Znuny has no feature called "persona". This chapter names the people who appear in the system, so that the terms in the rest of the manual are clear. Each entry points to the chapter that covers it in detail.

People who log in
*****************

Agent
    An agent works on tickets for your organization, for example on the service desk. Agents log in to the agent interface. What an agent may see and do depends on the groups and roles they are given, see :doc:`/concepts/groups/index`. How agents are created is described in :doc:`/admin/usermanagement/users/index`, and the interface in :doc:`/agentinterface/index`.

Administrator
    An administrator is an agent in the group ``admin``. There is no separate interface for administrators. The admin screens are part of the agent interface and show up for agents who have access to them, see :doc:`/admin/index`.

Customer user
    A customer user is a person who asks for help, for example an employee of a company that you support. Customer users log in to the customer interface to create and follow their own tickets, see :doc:`/customerinterface/index`. In the default configuration, customer users get access through their customer and not through groups. Groups can be given to customer users if ``CustomerGroupSupport`` is enabled.

Customer
    A customer is the organization that customer users belong to, such as a company. A customer is not a person and cannot log in. Znuny uses it to decide which tickets a customer user can see, and agents use it to search, filter and report, see :doc:`/concepts/customers/index`.

People on a ticket
******************

Besides the customer user who owns the request, agents can have a role on one ticket. These roles belong to the ticket, not to the person.

Owner
    The agent who works on the ticket. A locked ticket belongs to its owner, and the owner can always open it, even without queue permissions. See :doc:`/concepts/owner/index`.

Responsible
    A second agent who is accountable for the ticket and can open it like the owner. The feature is off by default and is turned on with the setting ``Ticket::Responsible``. See :doc:`/concepts/owner/index`.

Watcher
    An agent who follows a ticket without owning it. A watcher has read access to the ticket. The feature is off by default and is turned on with the setting ``Ticket::Watcher``. See :doc:`/concepts/participants/index`.

Mentioned agent
    An agent who was mentioned in an article. A mention gives read access to the ticket and notifies the agent. See :doc:`/concepts/participants/index`.

People outside the system
*************************

External sender
    Someone who has no login and writes to the system by email, for example a supplier. Their replies join the ticket by its ticket number. Agents reach them through the outbound email screen, see :doc:`/agentinterface/ticketviews/agentticketemailoutbound/index`.

System user
    Znuny uses a system user with the ID 1 when no agent acts, for example as the owner of a new ticket that nobody has locked yet. It is not a person, does not log in and receives no notifications.

At a glance
***********

+----------------------+-----------+-------------------------------+--------------------------------------------+
| Who                  | Logs in   | Interface                     | Access comes from                          |
+======================+===========+===============================+============================================+
| Agent                | yes       | Agent interface               | Groups and roles                           |
+----------------------+-----------+-------------------------------+--------------------------------------------+
| Administrator        | yes       | Agent interface, admin screens| Group ``admin``                            |
+----------------------+-----------+-------------------------------+--------------------------------------------+
| Customer user        | yes       | Customer interface            | Their customer, optionally groups          |
+----------------------+-----------+-------------------------------+--------------------------------------------+
| Customer             | no        | none                          | Used to decide what customer users can see |
+----------------------+-----------+-------------------------------+--------------------------------------------+
| Owner, responsible   | yes       | Agent interface               | The relation to the ticket                 |
+----------------------+-----------+-------------------------------+--------------------------------------------+
| Watcher, mentioned   | yes       | Agent interface               | The relation to the ticket (read access)   |
+----------------------+-----------+-------------------------------+--------------------------------------------+
| External sender      | no        | none, email only              | None                                       |
+----------------------+-----------+-------------------------------+--------------------------------------------+

Chapters on these topics
************************

.. toctree::
   :maxdepth: 1

   ../customers/index
   ../groups/index
   ../owner/index
   ../participants/index
