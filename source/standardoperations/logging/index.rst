.. meta::
   :description: Debug Znuny issues using application, communication, daemon, web server and web service logs, and know which log to check for which class of problem.
   :keywords: znuny logging, application log, communication log, daemon log, web service log, znuny debugging, log reference

.. _PageNavigation standardoperations_logging:

Debugging and Logs
###################

When investigating an issue, the first question is always which log to look at. Znuny writes to several separate logs depending on the subsystem involved.

- `Application Log`_: errors and events from the application layer
- `ACL and Process Management Debugging`_: ACL evaluation, transition conditions and transition action errors
- `Communication Log`_: incoming and outgoing email connections
- `Daemon Log`_: background task and scheduler errors
- `Web Server Log`_: HTTP-level access and error records
- `Web Service Log`_: request and response traces for Generic Interface integrations

Application Log
***************

The application log records errors, notices, and debug output from the Znuny application itself. By default it writes to the operating system's syslog service (``Kernel::System::Log::SysLog``). Alternatively, it can write to a plain file (``Kernel::System::Log::File``).

To change the log backend:

1. Navigate to **Admin → System Configuration**
2. Search for ``LogModule``
3. Select the setting and click **Edit this setting**
4. Choose ``Kernel::System::Log::SysLog`` or ``Kernel::System::Log::File``
5. Save and deploy

Application Log Options
=======================

SysLog
~~~~~~

``LogModule::SysLog::Facility``
   The syslog facility to write to (e.g. ``user``, ``daemon``).

``LogModule::SysLog::Charset``
   Character set used when writing to syslog.

File
~~~~

``LogModule::LogFile``
   Absolute path to the log file. The Znuny process and web server user must both have write access to that directory.

``LogModule::LogFile::Date``
   When enabled, appends a year-month suffix to the filename (e.g. ``znuny.log.2026-06``) and starts a new file each month.

General
~~~~~~~

``CGILogPrefix``
   Text prepended to log entries originating from CGI requests, to distinguish them from daemon entries in a shared log.

``MinimumLogLevel``
   Controls which entries are written. From most verbose to least: ``debug``, ``info``, ``notice``, ``error``. Setting ``error`` suppresses all informational output; ``debug`` logs everything.

Viewing Log Entries in the Administration Interface
====================================================

Navigate to **Admin → System Log** to view the most recent application log entries directly in the browser without accessing the server.

.. image:: images/admin_log_overview.png
   :alt: System Log showing recent error entries with Time, Priority, Facility, Source, Line, and Message columns

The table shows up to 400 of the most recent entries with the following columns:

Time
   Timestamp of the entry, converted to the viewing agent's configured time zone.
Priority
   Log level: ``error``, ``notice``, ``info``, or ``debug``. Error rows are highlighted in red.
Facility
   The process or subsystem that generated the entry (e.g. ``Znuny-CGI-71``).
Source
   The Perl module that logged the message (e.g. ``Kernel::System::Package::DeployCheck``).
Line
   Line number in the source file.
Message
   The log message text.

Use the **Filter for Log Entries** search box in the sidebar to narrow results by any column. Click **Clear log entries** to flush the in-memory log buffer. This does not delete entries already written to syslog or a log file. It only clears what is held in memory for browser display.

.. note::

   Entries with the priority ``debug`` are only written to syslog or the log file. They are never shown in **Admin → System Log**.

ACL and Process Management Debugging
************************************

ACLs and process transitions can write a trace of how they were evaluated to the application log. This shows which ACL matched and which values it removed, or why a transition did or did not fire. Transition actions have no debug mode, but they always log their errors.

How the Log Level Works
=======================

Two settings decide whether an entry reaches the log:

- Every entry has a priority. It is only written if that priority is equal to or higher than ``MinimumLogLevel``. The order is ``debug``, ``info``, ``notice``, ``error``. The default value of ``MinimumLogLevel`` is ``error``.
- ACL and transition debug entries get their priority from ``TicketACL::Debug::LogPriority`` and ``ProcessManagement::Transition::Debug::LogPriority``. Both settings are disabled by default. A disabled setting means the priority ``debug`` is used.

With the default values, enabling ACL or transition debugging therefore writes nothing, because ``debug`` is lower than ``error``. There are two ways to get the output:

.. list-table::
   :header-rows: 1
   :widths: 22 22 56

   * - ``MinimumLogLevel``
     - ``...::Debug::LogPriority``
     - Result
   * - ``error`` (default)
     - disabled, so ``debug`` (default)
     - Nothing is written.
   * - ``error`` (default)
     - enabled and set to ``error``
     - Only the debug entries are added, with the priority ``error``. They are visible in **Admin → System Log**. Recommended on production systems.
   * - ``debug``
     - disabled, so ``debug`` (default)
     - The debug entries are written with the priority ``debug``, but only to syslog or the log file. Every other module also writes its debug and info entries, so the log grows quickly.

Setting the priority to ``info`` or ``notice`` works the same way, as long as ``MinimumLogLevel`` is not higher.

Transition action errors always use the priority ``error``. They are written with any value of ``MinimumLogLevel`` and need no setup.

Debugging ACLs
==============

.. important::

   ACLs are never evaluated for the user with the ID 1 (``root@localhost``). Test with a regular agent account, otherwise no ACL applies and nothing is logged.

1. Navigate to **Admin → System Configuration**
2. Search for ``TicketACL::Debug::Enabled``, enable it and save
3. Search for ``TicketACL::Debug::LogPriority``, enable the setting, select ``Error`` and save
4. Optionally search for ``TicketACL::Debug::Filter###00-Default``, enable the setting and fill in a filter (see below)
5. Deploy the changes
6. Open the ticket screen in question as a regular agent and select the values that should trigger the ACL

Each evaluated ACL writes entries like these:

.. code-block:: text

   TicketACL 'Raw-OnlyOpen' Properties:'Queue->Name' Matched (Raw eq Raw)
   TicketACL 'Raw-OnlyOpen' Matched for return data:'Ticket:State'
   TicketACL 'Raw-OnlyOpen' Used with Possible:'Ticket:State'
   TicketACL 'Raw-OnlyOpen' Possible param 'open' added to return data:'Ticket:State'
   TicketACL 'Raw-OnlyOpen' Possible param 'new' skipped from return data:'Ticket:State'

ACLs are evaluated every time a ticket screen loads or a field changes, so the output is large. Use the filter to limit it:

``ACLName``
   Only log the ACL with this name.

``<OTRS_TICKET_TicketNumber>``
   Only log ACL checks for the ticket with this number. More ticket attributes can be added as keys in the same format, for example ``<OTRS_TICKET_Queue>``.

Empty filter values are ignored. If several values are filled in, all of them must match.

Debugging Process Transitions
=============================

Transitions are checked every time a process ticket changes, for example when a dynamic field is updated.

1. Navigate to **Admin → System Configuration**
2. Search for ``ProcessManagement::Transition::Debug::Enabled``, enable it and save
3. Search for ``ProcessManagement::Transition::Debug::LogPriority``, enable the setting, select ``Error`` and save
4. Optionally search for ``ProcessManagement::Transition::Debug::Filter###00-Default``, enable the setting and fill in a filter (see below)
5. Deploy the changes
6. Update the process ticket so that the transition is checked

Each checked transition writes entries like these:

.. code-block:: text

   Transition:'RequestSubmitted' No Condition Linking as Condition->Type or Condition->ConditionLinking was found, using 'and' as default!
    Condition:'1' Matched Field:'DynamicField_PreProcProcessStatus' as Regexp (Values filled matches Values filled)
    Condition:'1': Success on condition linking: 'or'  and condition type: 'or'

A condition that does not match is logged as ``Not matched``, which shows the field and value that stopped the transition.

The filter accepts these keys:

``TransitionEntityID``
   Only log the transition with this entity ID, for example ``Transition-cfef609c67c32c11e48c560536ba6b51``. Entity IDs are listed in the process export file (**Admin → Process Management**, export the process).

``<OTRS_TICKET_TicketNumber>``
   Only log transitions for the ticket with this number. More ticket attributes can be added as keys in the same format.

Transition Action Errors
========================

Transition actions do not have a debug setting. When a transition action fails, it writes an entry with the priority ``error``, which always reaches the log and **Admin → System Log**. The message starts with the entity IDs of the process, activity, transition and transition action, followed by the reason:

.. code-block:: text

   Process: Process-9690ae9ae455d8614d570149b8ab1199 Activity: Activity-a08ed90f8af907db4f6949637607274c Transition: Transition-cfef609c67c32c11e48c560536ba6b51 TransitionAction: TransitionAction-ee84f872fc6ef5bd8b199b69918d65ed - No Title configured!

Look up the ``TransitionAction`` entity ID in the process export file to identify the transition action, then correct its configuration in **Admin → Process Management**. Filter **Admin → System Log** for ``TransitionAction`` to list all transition action errors.

.. important::

   ACL and transition debugging produce a lot of output. Disable ``TicketACL::Debug::Enabled`` and ``ProcessManagement::Transition::Debug::Enabled`` again when you are done, and set ``MinimumLogLevel`` back to ``error`` if you changed it.

Communication Log
*****************

The communication log records every incoming and outgoing email connection: IMAP/POP3 fetches, SMTP deliveries, and STDIN processing. It is the first place to check when email is not arriving or not sending.

Navigate to **Admin → Communication Log** to open the module.

.. figure:: images/communication_log_overview.png
   :alt: Image communication_log_overview

   Communication Log overview showing account status and communication summary cards

The sidebar **Time Range** dropdown filters entries by age: last 1 hour through last month, or all communications. Use the **Filter for Communications** search box to narrow by account name or transport type.

The four summary cards at the top of the page show:

No account problems / Failing accounts
   Whether any configured mail accounts are in an error state.
No communication problems / Failing communications
   Whether any individual send or receive operations reported a failure.
No active communications
   Whether any connections are currently in progress.
Average processing time
   Mean duration across all communications in the selected time range.

Clicking an entry in the list opens the detail view for that communication:

.. figure:: images/communication_log_detail.png
   :alt: Image communication_log_detail

   Communication Log detail view showing connection and message entries with log trace

The detail view has two sections:

Communication Log Overview
   A row for each phase of the communication (e.g. **Connection**, **Message**), showing type, transport direction, account, start time, end time, and duration.

Communication Log Details
   The full trace log for the communication. Each entry shows its priority level, the Perl module that generated it, the log message, and the timestamp.

Use the **Priority** filter in the sidebar to suppress trace-level entries and focus on warnings and errors.

.. note::

   Each article created from an inbound email includes a **Message Log** link in its action bar. Clicking it opens the communication log entry for that specific delivery directly.

   .. figure:: images/link_to_comm_log.png
      :alt: Image link_to_comm_log

      Message Log link in the article action bar

Daemon Log
**********

The Znuny daemon runs background tasks: scheduled jobs, generic agent rules, future task management, and system configuration synchronization. Each task type writes its errors to a separate file under ``var/log/Daemon/`` in the Znuny installation directory.

.. list-table::
   :header-rows: 1
   :widths: 55 45

   * - File
     - What it covers
   * - ``SchedulerTaskWorkerERR.log``
     - Errors from asynchronous background tasks
   * - ``SchedulerCronTaskManagerERR.log``
     - Errors from regularly scheduled (cron-style) tasks
   * - ``SchedulerFutureTaskManagerERR.log``
     - Errors from tasks planned to run at a specific future time
   * - ``SchedulerGenericAgentTaskManagerERR.log``
     - Errors from Generic Agent job runs
   * - ``SystemConfigurationSyncManagerERR.log``
     - Errors during system configuration synchronization (relevant in multi-frontend setups)

Each file is created on demand and only contains error output. If a file is absent, no errors have occurred for that task type.

See :doc:`/standardoperations/daemoncrontask/index` for information on starting, stopping, and monitoring the daemon process.

Web Server Log
**************

The web server (Apache or nginx) writes its own access and error logs independently of Znuny. The location and rotation policy depend on your server configuration. Contact your system administrator or check the web server's configuration for the log paths.

Common locations on Debian/Ubuntu systems:

- ``/var/log/apache2/error.log``
- ``/var/log/apache2/access.log``

Web Service Log
***************

The Generic Interface debugger records the full request and response trace for each web service call. It is the primary tool for troubleshooting integration issues.

To access the debugger:

1. Navigate to **Admin → Web Services**
2. Select your web service
3. Click **Debugger** in the left sidebar

.. figure:: images/webservice_debug_overview.PNG
   :alt: Image webservice_debug_overview

   Web Service Debugger showing the list of logged communications

Log levels follow the same order as the application log: ``debug``, ``info``, ``notice``, ``error``. Selecting an entry shows the full trace for that request, which may include:

- Communication start time and direction (provider or requester)
- Received or outgoing data
- Pre- and post-mapping data for both request and response
- Detected operation (provider) or used invoker (requester)
- URI after parameter interpolation (requester)
- Error messages from operations, mappings, or transport layers

.. important::

   Running a web service at ``debug`` level on a busy system generates large volumes of data. Use ``debug`` only during development or active troubleshooting, then raise the level to ``error`` for production operation.
