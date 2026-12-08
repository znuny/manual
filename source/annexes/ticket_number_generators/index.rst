.. meta::
   :description: Ticket number generators in Znuny: the four formats AutoIncrement, Date, DateChecksum and Random, how SystemID and the counter size shape the number, and what changes when you switch generators.
   :keywords: znuny ticket number, ticket number generator, AutoIncrement, DateChecksum, SystemID, ticket hook, follow-up recognition

.. _PageNavigation annexes_ticket_number_generators:

Ticket Number Generators
########################

Every ticket gets a unique ticket number when it is created. The number generator decides how that number looks. Select it in *Admin > System Configuration* with ``Ticket::NumberGenerator``. The default is ``DateChecksum``.

The generators
**************

The examples were created on a system with ``SystemID`` 21.

+-----------------+------------------------------------------------+------------------+-----------------------------------+
| Generator       | Format                                         | Example          | Counter                           |
+=================+================================================+==================+===================================+
| AutoIncrement   | SystemID, counter                              | 2100023          | Never resets                      |
+-----------------+------------------------------------------------+------------------+-----------------------------------+
| Date            | Year, month, day, SystemID, counter            | 202612072126     | Starts at 1 every day             |
+-----------------+------------------------------------------------+------------------+-----------------------------------+
| DateChecksum    | Year, month, day, SystemID, counter, checksum  | 2026120721000298 | Starts at 1 every day             |
+-----------------+------------------------------------------------+------------------+-----------------------------------+
| Random          | SystemID, ten random digits                    | 214232520191     | None, a random number each time   |
+-----------------+------------------------------------------------+------------------+-----------------------------------+

In ``DateChecksum`` the counter is always five digits, and the last digit is a checksum over the rest of the number. The counter format of ``Date`` is described below. If a generated number already exists, the generator builds the next one.

Date counter format
===================

``Ticket::NumberGenerator::Date::UseFormattedCounter`` only affects the ``Date`` generator. Without it the counter is plain, with no leading zeros, so numbers change length as the day goes on. With it the counter is padded to ``Ticket::NumberGenerator::MinCounterSize`` digits. With ``SystemID`` 21 and counter 33 the generator creates these numbers:

+-------------------------+-----------------------+
| Setting                 | Example number        |
+=========================+=======================+
| Off                     | 202612072133          |
+-------------------------+-----------------------+
| On, size 5              | 202612072100033       |
+-------------------------+-----------------------+
| On, size 7              | 20261207210000033     |
+-------------------------+-----------------------+

Settings
********

SystemID
    The digits that every ticket number contains. Set it with ``SystemID``. Use a different value for each Znuny system, so that an email about a ticket of another system is not taken as a follow-up.

Ticket::NumberGenerator::CheckSystemID
    On by default. Only numbers that start with the own SystemID are recognized as follow-ups. If you switch it off, a changed SystemID does not cut off the old tickets.

Ticket::NumberGenerator::MinCounterSize
    The minimum number of digits of the counter in ``AutoIncrement`` (default 5, so the counter is padded with zeros to five digits). It also applies to ``Date`` when ``UseFormattedCounter`` is on.

Ticket::Hook and Ticket::HookDivider
    The text in front of the number in subjects, for example ``Ticket#``. ``Ticket::SubjectFormat`` puts it on the left, on the right or leaves the number out of the subject.

All generators use the same counter table. A background task, ``TicketNumberCounterCleanup``, removes old entries every ten minutes.

Gaps in the numbering
*********************

A series of ticket numbers can have gaps. The counter only moves forward: deleting a ticket does not free its number, and a counter value that was handed out but never became a ticket is not used again. No two tickets can have the same number, because the ticket table has a unique index on it.

Switching the generator
***********************

Existing tickets keep their numbers. Only the selected generator recognizes ticket numbers in incoming mail, so after a switch the subject of a reply that quotes a number in the old format no longer matches its ticket.

Replies from a mail program still find their ticket if ``PostMaster::CheckFollowUpModule###0200-References`` is active, which it is by default. It matches the ``In-Reply-To`` and ``References`` headers against mails already stored in the ticket and does not look at the number. A mail without these headers, for example a new message in which the customer types the old number, creates a new ticket.
