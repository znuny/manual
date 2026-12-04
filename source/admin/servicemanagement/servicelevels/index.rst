.. meta::
   :description: Configure Znuny service level agreements — set first response, update and solution escalation times, warning thresholds, working calendars and service links.
   :keywords: znuny sla, service level agreement, escalation first response, escalation update, escalation solution, sla calendar, sla warning

Managing Service Level Agreements
#################################
.. _PageNavigation admin_servicemanagement_servicelevels_index:

Service level agreements (SLA) give your services meaning by alarming users about thresholds for request processing and informing users and customers about the timely processing of requests.

Configure an SLA
****************

An SLA can be configured or edited under Admin > Service Level Agreements. Once a ticket has a service, an SLA can be applied where configured here. A service can be assigned to multiple SLAs. This makes escalations based on queue times obsolete. The SLA is applied to the ticket regardless of the queue. An SLA consists of:

Name
    The name of the SLA.
Service
    The SLAs assigned services.
Escalation First Response Time
    The time in minutes before the first response time is required. Additionally ,you can trigger a notification warning event at a certain percentage of the remaining escalation time.
Escalation Update Time
    The time in minutes before an update to the customer is needed. Additionally, you can trigger a notification warning event at a certain percentage of the remaining escalation time.
Escalation Solution Time
    The time in minutes before the solution is required (this can only be fullfilled by closing . Additionally, you can trigger a notification warning event at a certain percentage of the remaining escalation time.
Calendar
    The working calendar which is used for time calculations. Without a selection the default calendar is used.
Comments
    Comments for the administrator.

.. note::

    SLA validation can delete an SLA when just the service is updated via a web service TicketUpdate operation, if the current SLA of the ticket does not contain the service updated by the web service.

.. important::

    If no calendar is selected, the escalation times are counted in the default calendar (``TimeWorkingHours``), even if the ticket's queue has its own calendar. See :ref:`PageNavigation admin_systemconfiguration_workinghours_index`.
