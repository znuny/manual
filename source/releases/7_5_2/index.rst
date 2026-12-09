.. meta::
   :description: Znuny LTS 7.5.2 release notes — missing Znuny 7.3 migrations added, fixed queue and service navigation layouts after the update, installer fixes and developer information, released 9 December 2026.
   :keywords: znuny 7.5.2, znuny lts 7.5, znuny release notes, znuny changelog, 7.5.2 fixes, znuny lts release, znuny update 7.5.2, znuny migration

.. _PageNavigation releases_7_5_2_index:

Znuny LTS 7.5.2
###############

**Release Information:**

+---------------------+--------------------------------------------------------------+
| Release Date        | 09-DEC-2026                                                  |
+---------------------+--------------------------------------------------------------+
| Release Type        | Long Term Support (LTS) release                              |
+---------------------+--------------------------------------------------------------+
| Download            | `<https://download.znuny.org/releases/znuny-7.5.2.tar.gz>`_  |
+---------------------+--------------------------------------------------------------+
| GitHub              | `<https://github.com/znuny/Znuny/tree/rel-7_5_2>`_           |
+---------------------+--------------------------------------------------------------+

The notes below list what is new compared to Znuny LTS 7.5.1. See :doc:`/releases/7_5_1/index` for the changes of Znuny LTS 7.5 compared to Znuny 7.3. To update from Znuny 7.5.1, see :doc:`/updating/patchlevel`. To update from Znuny 7.3, see :doc:`/updating/update-7.5`.

.. note::

   If you updated from Znuny 7.3 to Znuny 7.5.1, some database and system configuration migrations of Znuny 7.3 were not applied. The patch level update to Znuny 7.5.2 runs ``scripts/MigrateToZnuny7_5.pl``, which applies them.

Features
********
- Added the migrations of Znuny 7.3 that were missing in the migration to Znuny 7.5. The migration script ``scripts/MigrateToZnuny7_5.pl`` now creates missing primary keys (table ``pm_process_preferences``), adds the owner columns ``user_id`` and ``user_type`` to the table ``web_upload_cache``, and migrates the toolbar search settings ``Frontend::ToolBarModule###210-Ticket::TicketSearchProfile``, ``###220-Ticket::TicketSearchFulltext``, ``###230-CICSearchCustomerID`` and ``###240-CICSearchCustomerUser``. Thanks to `@cm-schl <https://github.com/cm-schl>`_ for reporting. (`#907 <https://github.com/znuny/Znuny/issues/907>`_)
- ``bin/znuny.SetPermissions.pl`` now ignores ``.postgresql`` files. Thanks to Marius Timmer (`@MariusTimmer <https://github.com/MariusTimmer>`_). (`PR#884 <https://github.com/znuny/Znuny/pull/884>`_)

Bug Fixes
*********
- Fixed the queue and service navigation layouts not working after the update if the system configuration settings ``Loader::Module::AgentTicketQueue###002-Ticket``, ``Loader::Module::AgentTicketService###002-Ticket`` or ``AgentPreferences::AJAXUpdate::AllowedKeys###Framework`` had been modified (e.g. by the package NoteToLinkedTicket). The migration now adds ``Core.UI.Nav.js``, ``Module.Nav.css`` and the ``UserNavLayout`` preference keys to these settings.
- Fixed the installer crashing when trying to access a non-existing database.

Developer Information
*********************
- Reworked the installer test and the test database handling.

Read about all changes in the `CHANGES.md <https://raw.githubusercontent.com/znuny/Znuny/rel-7_5_2/CHANGES.md>`_. See the commits on `GitHub <https://github.com/znuny/Znuny/commits/rel-7_5_2>`_ for a list of all changes.
