.. meta::
   :description: Split a Znuny article into a new phone, email or process ticket with the Split dialog — the new ticket is pre-filled from the article and linked to the source ticket.
   :keywords: znuny split ticket, split article, split selection, new ticket from article, process ticket split, SplitLinkType

Split an Article into a New Ticket
##################################
.. _PageNavigation ticketviews_agentsplitselection:

Splitting creates a new ticket from one article of an existing ticket. Use it when a single message raises more than one issue, or when a conversation has to continue in another team's queue. The original article stays in the source ticket.

Split an article
****************

1. Open the ticket in the :ref:`ticket zoom <PageNavigation ticketviews_agentticketzoom_index>`.
2. Select the article you want to split from. Split from a customer article where possible, otherwise the agent is pre-filled as the customer of the new ticket.
3. Click *Split* in the article menu.

.. image:: images/article_menu_split.png
    :alt: Image article_menu_split

4. In the *Split* dialog, select the *Target* of the new ticket and click *Split*.

.. image:: images/split_dialog.png
    :alt: Image split_dialog

The dialog offers up to three targets:

Phone ticket
    Opens :doc:`/agentinterface/ticketviews/agentticketphone/index` with subject, customer and text taken from the article. This is the default.

Email ticket
    Opens :doc:`/agentinterface/ticketviews/agentticketemail/index` with the same pre-filled data.

Process ticket
    Selecting this target shows a second selection, *Process*. It lists the active processes that are available in the agent interface and not hidden by an ACL. Clicking *Split* opens the start dialog of the selected process.

.. image:: images/split_dialog_process.png
    :alt: Image split_dialog_process

Complete the dialog of the new ticket as usual. The new ticket is only created when you submit it. Closing the dialog without selecting a target returns you to the ticket zoom.

Which targets are offered
*************************

A target only appears if the matching agent screen is registered and no ACL removes it for the source ticket. The Phone and Email entries depend on the actions ``AgentTicketPhone`` and ``AgentTicketEmail``. The Process entry appears only while at least one process is active for the agent interface. An ACL that limits the ``Process`` list (see :doc:`/admin/acl/index`) also limits the processes shown in the dialog.

The *Split* entry itself is hidden from the article menu when the ``AgentSplitSelection`` frontend module is not registered, when an ACL removes the action, and for chat articles.

Link between the tickets
************************

The new ticket is linked to the source ticket when it is created. By default the source ticket becomes the parent and the new ticket the child. Each target has its own setting:

- ``Ticket::Frontend::AgentTicketPhone###SplitLinkType``
- ``Ticket::Frontend::AgentTicketEmail###SplitLinkType``
- ``Ticket::Frontend::AgentTicketProcess###SplitLinkType``

``LinkType`` is the link type (default ``ParentChild``). ``Direction`` is ``Target`` by default, which makes the source ticket the source of the link. Set it to ``Source`` to reverse the roles.

Viewing the linked ticket
=========================

After the split, both tickets show the link in the ticket zoom. How it looks depends on ``LinkObject::ViewMode``, see the Link Object section of :doc:`/agentinterface/ticketviews/agentticketzoom/index`.

In *Simple* mode the link appears in the *Linked Objects* widget in the sidebar. It lists the object number and the role of the linked ticket: *Child* on the source ticket, *Parent* on the new one.

.. image:: images/linked_tickets_simple.png
    :alt: Image linked_tickets_simple

In *Complex* mode the link appears in the *Linked: Ticket* table below the articles, with ticket number, title, state, queue, creation time and a *Linked as* column. The table also has a delete icon to remove the link and column filters for state and queue.

.. image:: images/linked_tickets_complex.png
    :alt: Image linked_tickets_complex

Permissions
***********

Since Znuny 7.5.1, splitting into a process ticket requires read permission (``ro``) on the source ticket. An agent without it gets the message *You need ro permission!* and no data of the source ticket is used or shown. Article and ticket must also belong together: a split request for an article that is not part of the source ticket is rejected.
