.. meta::
   :description: Debug Znuny issues using application, communication, daemon, web server and web service logs. Know which log to check for which class of problem.
   :keywords: znuny logging, application log, communication log, daemon log, web service log, znuny debugging, log reference

.. _PageNavigation standardoperations_logging:

Debugging and Logs
###################

When searching for errors, you will need to know where to search. Here are the different Logging mechanisms in Znuny.

- Application Log
- Communication Log
- Daemon Log
- Web server Log
- Web service Log

Application Log
***************

**Where to find it?**

The default setting is for the ``LogModule`` is ``Kernel::System::Log::SysLog``. This will log to your operating system's logging service, if available.

**How to configure it?**

1. Navigate to Admin -> System configuration
2. Search for ``LogModule`` 
3. Select the configuration settin
4. Click *Edit this setting*

You can modify the option to use ``Kernel::System::Log::File`` 

Application Log options
=======================

File
~~~~

Increase logging efficiency with ``LogModule::LogFile::Date``. This extends the log file name with a date, and creates a new log for each month.
Use the setting ``LogModule::LogFile`` to determine where you log file should be located.

.. important::

    The Znuny and web server user must have write access to the directory.

SysLog
~~~~~~

If logging to the syslog, you can:

- Set the ``LogModule::SysLog::Facility``
- Choose the ``LogModule::SysLog::Charset`` 

General
~~~~~~~

General options for both logging methods:

``CGILogPrefix``
    Specifies the text that should appear in the log file to denote a CGI script entry
``MinimumLogLevel``
    Set the minimum log level. If you select 'error', just errors are logged. With 'debug' 
    you get all logging messages. The order of log levels is: 'debug', 'info', 'notice' and 'error'.

Communication Log
*****************

The communication log records every email that Znuny receives or sends: mail fetched from a mail account, mail piped into the PostMaster, and mail sent out through the configured outgoing mail module. Use it to find out why a message never arrived, never left, or did not turn into a ticket.

**How to access?**

By default only agents in the ``admin`` group can open the Communication Log. Access follows the groups set in the System Configuration setting ``Frontend::Module###AdminCommunicationLog``, so you can allow another group there.

1. Navigate to Admin > Communication > Communication Log.

.. figure:: images/admin_badge_communication_log.png

    Administration Module

Additionally, an email article shows a *Message Log* link in the article actions that opens the associated entry in the communication log. Only agents who may open the Communication Log see this link, and only for articles that have a log entry.


.. figure:: images/link_to_comm_log.png
    :alt: Image link_to_comm_log

    Link in Article to Communication Log

Overview
========

.. figure:: images/communication_log_overview.png
   :alt: Image communication_log_overview

   Communication Log Overview

The overview opens with the last 24 hours. Pick another period in the Time Range box on the left: the last 1, 3, 6 or 12 hours, the last week, the last month, or all communications.

The four tiles at the top give the state of the chosen period at a glance:

Accounts
  Shows *No account problems*, *Some account problems* or *Failing accounts*. An account is a mail account, the PostMaster console (shown as STDIN) or the outgoing mail module. It counts as failing when it has only failed communications in the period, and as having problems when it has both failed and successful ones. Click the tile to open the Account Status view.

Communications
  Shows *No communication problems* or, when something went wrong, the number of failed communications. Click it to list the failed ones.

Open communications
  The number of communications that are still being processed. Click it to list them.

Average processing time
  How long a communication took on average in the chosen period.

The list below the tiles is collapsed when you open the screen. Click a tile, or the arrow in the list header, to open it. The tabs *All*, *Successful*, *Processing* and *Failed* show how many communications are in each state and filter the list when you click them.

Each row shows the status, the transport (Email), the direction (an arrow pointing left for incoming mail and right for outgoing mail), the account, the start and end time, and the duration. Click a column header to sort, and type in the *Filter for Communications* box to narrow the list down. The newest communications come first. The gear icon in the list header sets how many rows are shown per page, from 10 to 50. The default is 25.

Click a row to open the detail view of that communication.

Detail view
===========

.. figure:: images/communication_log_detail.png

   Detail view of an incoming communication

The upper table lists the parts of the communication. Incoming mail has a *Connection* entry and a *Message* entry, outgoing mail has a *Message* entry. Click a part to show its log entries in the lower table.

Each log entry has a priority, the module that wrote it, a text, and a time. The text is where you find the cause of a problem, for example that a sender address is invalid or that a mail server refused the connection. The Priority box on the left hides the less important entries. It shows entries of the chosen priority and everything above it, in the order Trace, Debug, Info, Notice, Warn, Error. To see only the problems, choose *Warn*.

A failed communication is marked red in the list. A typical case is a customer who says they never got an answer: set the time range, open the *Failed* tab, open the communication that fits the time and read its entries.

A mail that a PostMaster filter marks with the header ``X-Znuny-Ignore: yes`` is logged here too, but never becomes a ticket. If an incoming mail seems to have vanished, look for it in the list first.

Account Status
==============

.. figure:: images/communication_log_accounts.png

   Account Status

The Account Status view has one row per account with its status and the average processing time. If an account is failing, the red cross links to a failed communication of that account. For accounts that have a configuration screen, such as a mail account, the pencil icon opens it. Click a row to list the communications of that account below the table.

Keeping the log small
=====================

The daemon task ``CommunicationLogDelete`` runs every day at 03:00 and removes old entries. Two settings under Core > CommunicationLog decide what counts as old:

``CommunicationLog::PurgeAfterHours::SuccessfulCommunications``
    Successful communications are kept for this many hours. The default is 168 hours, which is one week.

``CommunicationLog::PurgeAfterHours::AllCommunications``
    Every communication, whatever its status, is kept for this many hours. The default is 744 hours, which is 31 days.

Failed communications therefore stay for 31 days, which gives you time to look at them.

You can also delete entries by hand with the console command ``Maint::Log::CommunicationLog``. Give it exactly one of ``--purge``, ``--delete-by-id``, ``--delete-by-date`` or ``--delete-by-hours-old``, or use ``--delete-by-status`` on its own.

.. code-block:: bash

   # same as the daily task
   su - znuny -c 'bin/znuny.Console.pl Maint::Log::CommunicationLog --purge'

   # delete everything older than 48 hours
   su - znuny -c 'bin/znuny.Console.pl Maint::Log::CommunicationLog --delete-by-hours-old=48'

   # delete all failed communications, for example after you fixed the cause
   su - znuny -c 'bin/znuny.Console.pl Maint::Log::CommunicationLog --delete-by-status=Failed'

Communications that are still being processed are not deleted. Add ``--force-delete`` to delete them as well. ``--force-delete`` cannot be combined with ``--delete-by-status``. Add ``--verbose`` to see what a run does.

Daemon Log
**********

This log is located under ``var/log/Daemon/`` and every time a task logs an error it save it to an individual log.
The logs are associated with the type of Daemon Task.

- **SystemConfigurationSyncManagerERR.log** -Errors which occurred during synchronization of the system configuration when using multiple front-end nodes.
- **SchedulerFutureTaskManagerERR.log** -Errors which occurred during planned future tasks.
- **SchedulerCronTaskManagerERR.log** -Errors which occurred during regularly run tasks.
- **SchedulerTaskWorkerERR.log** -Errors which occurred during asynchronous tasks.
- **SchedulerGenericAgentTaskManagerERR.log** -Errors which occurred during tasks run as a generic agent.

Web Server Log
**************

For configuration and access to the webserver log, contact you system administrator.

Web service Log
***************

The web service log aids in identifying issues during configuration and normal operations. As with the normal
system log, the order of log levels is: 'debug', 'info', 'notice' and 'error'. To access the error log:

1. Navigate to Admin -> Web Services
2. Select you web service i. e. GenericTicketConnectorREST
3. Select **Debugger** from the Actions block in the left sidebar.

.. figure:: images/webservice_debug_overview.PNG
   :alt: Image webservice_debug_overview

   Web Service Debugger Overview

**Features**

* Filter for web service request and provider log entries
* Analyze connection issues
* Review mapping results
* Verify data sent or received

Selecting an entry will allow you to see the following details (depending upon log level and request type).

- Communication sequence start Date and Data.
- Received data by provider (Type Provider)
- Detected operation (Type Provider)
- Used Invoker (Type Requester)
- Outgoing and Incoming Data:
  - Pre-Mapping
  - Post-Mapping
- URI after interpolating URI params from outgoing data (Type Requester)
- Remaining outgoing or incoming data (helps with xml conversion by non-conventional tags)
- Request parameters (Type Requester)
- JSON Data received
- Error Data
- Error Handling Information
- Returning provider data to remote system (Type Provider)
- Error Messages generated by Operations prior to mapping.

.. important:: 
    
    Taking size and frequency into account, it's best practice not to run an active webserivce on log level *debug*.
