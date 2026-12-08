.. meta::
   :description: Work Znuny tickets grouped by queue — drill down the queue hierarchy, focus on My Queues from personal settings and pick the next ticket to process.
   :keywords: znuny queue view, view by queue, my queues, queue hierarchy, ticket queue, queue overview

View by Queue
#############
.. _PageNavigation agentinterface_overviews_agentticketqueueview:

Access this view by clicking on the :fa:`folder` in the navigation toolbar or navigating to *Queue view* under the *Ticket* menu.

.. figure:: images/queue_view.png
    :alt: Image queue_view

    Queue view with the Service Desk queue and its sub-queues selected.

Navigation Layout
*****************
.. _PageNavigation agentinterface_overviews_agentticketqueueview_navlayout:

.. versionadded:: 7.5.1

The queue navigation above the ticket list can be shown in different layouts. The system default is defined by ``Ticket::Frontend::AgentTicketQueue###NavLayout``:

Top
    (Default) Shows one queue level at a time, without hover menus.

    .. figure:: images/queue_view_nav_top.png
        :alt: Image queue_view_nav_top

        Navigation layout Top.

Top + Hover
    Shows the hierarchical navigation bar. Sub-queues open as hover submenus.

    .. figure:: images/queue_view_nav_tophover.png
        :alt: Image queue_view_nav_tophover

        Navigation layout Top + Hover with the sub-queues in a hover menu.

Each agent can override the system default in the settings dialog of the ticket list (cog wheel icon). In addition to *Top* and *Top + Hover*, agents can select *Sidebar*: the queue tree is shown as a filterable sidebar next to the ticket list. The *Position* option places the sidebar on the left or right side. The sidebar remembers expanded and collapsed queues.

.. figure:: images/queue_view_nav_settings.png
    :alt: Image queue_view_nav_settings

    Settings dialog of the ticket list with the navigation layout options.

.. figure:: images/queue_view_nav_sidebar.png
    :alt: Image queue_view_nav_sidebar

    Navigation layout Sidebar with the queue tree next to the ticket list.

By default, this list aggregates all queues selected as *My Queues* under the *Personal Settings* menu.

You may further filter tickets by drilling down the queue structure.

.. note::

    All tickets of the sub-queues are listed when double-clicking the queue name.

Additional filters are

All tickets
    List all tickets even if locked
Available tickets
    (Default) List tickets that are not locked
