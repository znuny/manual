.. meta::
   :description: Copy an article from a Znuny ticket to one or more linked tickets as an internal note with the Transfer notice action, and see which linked tickets you can choose.
   :keywords: znuny transfer notice, note to linked ticket, copy article, linked tickets, internal note, parent ticket

.. _PageNavigation ticketviews_agentticketnotetolinkedticket:

Copy an Article to a Linked Ticket
##################################

.. versionadded:: 6.5

When several tickets belong together, information often arrives in only one of them. A customer reports the exact error message in their own ticket, and the team working on the linked parent ticket needs to see it. *Transfer notice* copies an article into one or more linked tickets as an internal note, so you don't have to copy and paste it by hand.

*Transfer notice* is in the :ref:`article menu <PageNavigation ticketviews_agentticketzoom_articlemenu>` of each article. It only appears when the ticket has at least one linked ticket you are allowed to add notes to. To link tickets first, see :ref:`Link Objects <PageNavigation ticketviews_agentticketlink>`.

.. image:: images/article_menu_transfer_notice.png
   :alt: Image article_menu_transfer_notice

Copy an Article
***************

1. Open the ticket and select the article you want to pass on.
2. Click *Transfer notice* in the article menu. A dialog opens with the subject and text of the article already filled in.
3. In *Note to linked Ticket*, select one or more linked tickets that should receive the note.
4. In *Note to origin Ticket*, select *Yes* if the current ticket should get a copy of the note as well. The default is *No*.
5. Change the subject or text if needed, for example to add a line about why you are passing the article on.
6. Click *Submit*.

.. image:: images/note_to_linked_ticket_dialog.png
   :alt: Image note_to_linked_ticket_dialog

Each selected ticket gets the note as an internal article from you. The note is not visible to the customer unless you set *Is visible for customer*. The ticket history lists it as an added note.

Which Tickets You Can Select
****************************

The list shows linked tickets regardless of the link type or direction, so parent, child and normal links all appear. Each entry shows the ticket number and title.

.. image:: images/note_to_linked_ticket_select.png
   :alt: Image note_to_linked_ticket_select

A linked ticket is only listed if you have read access to it and the same permission that the action needs on the current ticket, which is *note* by default. Linked tickets in queues you can't work in are left out.

If a linked ticket was merged, the list offers the ticket it was merged into instead.

.. versionchanged:: 7.5.1

   *Transfer notice* only writes to tickets that are linked to the current ticket and that you have permission for, and it no longer lists linked tickets you are not allowed to see. Earlier versions did not check this.

Configuration
*************

Administrators can adjust the dialog in :ref:`System Configuration <PageNavigation admin_index_systemconfiguration>` under *Frontend > Agent > View > TicketNoteToLinkedTicket*. Some settings that change how agents use it:

``Ticket::Frontend::AgentTicketNoteToLinkedTicket###NoteToTicketDefault``
   Pre-selects *Yes* for *Note to origin Ticket*.

``Ticket::Frontend::AgentTicketNoteToLinkedTicket###LinkedTicketState`` and ``###LinkedTicketStateDefault``
   Set the state of every selected linked ticket after the note is added, for example to reopen it. The default state is *open*.

``Ticket::Frontend::AgentTicketNoteToLinkedTicket###IsVisibleForCustomerDefault``
   Checks *Is visible for customer* by default.

``Ticket::Frontend::AgentTicketNoteToLinkedTicket###Permission``
   The permission needed on the current ticket and on each linked ticket. The default is *note*.

The dialog can also show fields for state, priority, owner, queue and other ticket data, like the :ref:`note screen <PageNavigation ticketviews_agentticketnote>`. These fields change the current ticket only.
