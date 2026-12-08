.. meta::
   :description: Learn the common Znuny article features — rich-text CKEditor, attachments, inline images, time accounting, state changes and dynamic fields available across ticket actions.
   :keywords: znuny article options, ckeditor, ticket attachments, time accounting, inline images, common ticket actions

.. _PageNavigation ticketviews_agentticketactioncommon:

Common Features
###############

Article Options
***************

.. figure:: images/ck_editor.png
    :alt: Article Common Image

    CKEditor

An article may be attached to a ticket. Any time this is an option you must enter a subject and a body. You may add images in-line and other attachments via the upload feature. These may be dragged and dropped or you may select the attachments by browsing (Just click on the attachment icon :fa:`download`.)

.. _PageNavigation ticketviews_agentticketactioncommon_reuseattachments:

Reuse Attachments of Other Articles
===================================

.. versionadded:: 7.5.1

    This feature is part of the integrated former package Znuny-AdvancedAttachments.

Attachments that already exist in the ticket can be added to a new article without downloading and uploading them again. Below the upload field, the section *Add attachments of other articles* lists the attachments of all articles of the ticket. Select the attachments you want to add, or click *Select all attachments*. Click the :fa:`search` icon to preview an attachment before you select it. The selected files are attached to the new article when you submit the dialog.

.. image:: images/attachments_reuse.png
    :alt: Image attachments_reuse

The section is available in the dialogs enabled in the system configuration setting ``Attachment###SelectionActions``. By default these are:

- Close (``AgentTicketClose``)
- Reply (``AgentTicketCompose``)
- Outbound email (``AgentTicketEmailOutbound``)
- Forward (``AgentTicketForward``)
- Note (``AgentTicketNote``)
- Owner (``AgentTicketOwner``)
- Pending (``AgentTicketPending``)
- Inbound phone call (``AgentTicketPhoneInbound``)
- Outbound phone call (``AgentTicketPhoneOutbound``)

If ``Attachment###ShowDuplicateFiles`` is deactivated, files that exist more than once in the ticket are listed only once.

Editor Options
==============

.. figure:: images/ck_editor_comparison.png
    :alt: CKEditor Comparison Image

    CKEditor Comparison
  

Using the CKEditor is mostly self-explanatory. Your administrator can add additional options by activating the *EnhancedMode*. This enables among other options such as:

* tables
* find and replace
* subscript
* superscript
* paste from word

Formatting with Markdown
========================

It is possible to format text with Markdown. This is done by using the following syntax:

* **Bold**: `**text**`
* *Italic*: `*text*`
* Strikethrough: `~~text~~`
* `Inline Code`: \`text`\
* `Open a Code Block`: \`\`\`
* Headings: `# )Heading 1)`, `## Heading 2)`, `### Heading 3), ..., `###### Heading 6)`


Full Screen Mode
================

.. figure:: images/full_screen_editor.PNG
    :alt: Full Screen Editor Image

    Full Screen Editor

To access the full screen editor, click on the full screen icon in the toolbar. This will expand the editor to fill the entire browser window, allowing for easier text entry and formatting. Or use the keyboard shortcut `Ctrl + Shift + F` to toggle full screen mode.

.. _PageNavigation_agentinterface_ticketviews_agentticketactioncommon_mentions:

Mention Someone
---------------

In the CKEditor, it's now possible to mention a single or group of users. Unlike notifying a user via a note or putting yourself on a watch list, a user or group can be mentioned inline.

A user mention is done by prefixing with a single '@'. A group mention is prefixed by two  '@@'.

**Example: Single User**

Please talk to @sbeasley about this issue.

**Example: User Group**

This is important for the @@developers team.

This will result in the user *sbeasley*, or in the second example all users of the developers group, getting a notification. The user then has read permissions on the ticket, just as with the watcher module. Additionally, any mentioned user will see a mention toolbar icon, and see the tickets in the agent dashboard.

All those receiving a text body with a mention will have a ``mailto:`` link to directly contact the mentioned person via e-mail.

.. figure:: images/mentions_animation.gif
    :alt: Image mentions_animation

    Mentioning a user and a group in the text editor.

.. _PageNavigation ticketviews_agentticketactioncommon_snippet:

Use a Snippet
-------------

In order to trigger a text snippet, just prefix your text with `##` and type at least three characters. If a match is found in the text, name, or comment of a configured snippet, you can select if from the list. This applies the snippet in-line. You can add as many snippets as desired. They are also combinable with text templates.

Snippets are available on a queue-by-queue basis. You may therefore not have a snippet available for use.

.. figure:: images/snippet_animation.gif
    :alt: Image snippet_animation

    Inserting a snippet with ## in the text editor.

State Options
*************

State options may be attached to the article, as seen above, or be detached. Available state options can be affected by system configuration options. These include:

* if a state is available
* which state, if any, is preselected

In some cases, the selected state is optional. Removing it keeps the last state unchanged. In cases where the last state is not an available option, set a new state from the available options.


Pending State
=============

If a pending or pending auto type state is selected a date-time selector appears.

.. image:: images/state_pending_component.gif
    :alt: Pending State Time Selection Image


Ticket Locking
**************

Communication screens lock the ticket temporarily to a user writing a response to or conducting a phone call with a customer. Canceling the action then returns ownership of the ticket to the original owner, and other users can work on the ticket.

A lock requirement is configurable on all screens. The system configuration option is always. ``Ticket::Frontend::<ScreenName>###RequiredLock`` The screen name can be found in the address bar as the **Action** parameter.

Example:

You would see ``https://znuny.example.com/otrs/index.pl?Action=AgentTicketPriority;TicketID=1`` in the status bar, or by right-clicking the link and copying the URL.

The name of the screen seen in the **Action** parameter is AgentTicketPriority.

If you want to make setting the priority a locking event, then the configuration item would be: ``Ticket::Frontend::AgentTicketPriority###RequiredLock``.

.. note::

    Searching for the **Action** in the system configuration is the quickest way to find available options.

Accounting Time
***************

**Time Accounting**

It's possible to enter time units in all screens where composing an article. These time units can be a positive or negative number, which will increase or decrease the total time accounted
on the ticket respectively.

.. figure:: images/ArticleAdvancedTimeUnit.png
    :alt: Image ArticleAdvancedTimeUnit

    Article form with the time units selected from dropdown lists for hours, minutes and seconds.

Instead of the default text field, you can now select units from a configurable dropdown list of options.
Selectable units are defined system-wide by the system administrator.

This feature can be activated with ``Ticket::Frontend::AccountTimeType`` in the system configuration.

Adding A Customer User At Creation
**********************************

.. image:: images/agent_ticket_add_customer.png
    :alt: Customer User Add At Create

Everywhere you create a ticket it's possible to search for a customer from all data sources. Additionally, if you look at the options link, directly above the editor, you can choose to select a customer user from the database, or add a customer user to a writeable back-end when creating a ticket. When you have added a or selected the customer user, the user will automatically be added to the ticket and the popup will disappear.

.. _PageNavigation ticketviews_agentcustomeruseraddressbook:

Customer User Address Book
**************************

The address book searches all customer user backends and adds the customer users you pick to the *To*, *Cc* or *Bcc* field of the screen you came from. Use it when you do not remember the exact name or address, or when a message goes to several customer users at once.

Open the address book
=====================

The address book is not a screen of its own. It opens in a dialog from the address book icon at the right edge of a recipient field. The icon appears on these screens:

- :doc:`/agentinterface/ticketviews/agentticketemail/index`
- :doc:`/agentinterface/ticketviews/agentticketcompose/index`
- :doc:`/agentinterface/ticketviews/agentticketforward/index`
- :doc:`/agentinterface/ticketviews/agentticketemailoutbound/index`
- :doc:`/agentinterface/ticketviews/agentticketemailresend/index`

Each recipient field has its own icon, so the dialog knows where to put the result. The dialog text names the field, for example *Search for recipients and add the results as 'To'*.

.. image:: images/address_book_button.png
    :alt: Image address_book_button

The new phone ticket screen has no address book icon.

Search for customer users
=========================

1. Click the address book icon next to *To*, *Cc* or *Bcc*.
2. Enter a value in one or more of the filters under *Filters in use*. The default filters are *Firstname*, *Lastname*, *Username*, *Email* and *CustomerID*. Use ``*`` as a wildcard, for example ``*e*`` for every value that contains an e.
3. To search by another attribute, select it under *Additional filters*. It is added to *Filters in use*. Attributes marked *(Customer)* belong to the customer company of the customer user, such as the company name or city. Click the cross next to a filter to remove it.
4. Click *Search*.

.. image:: images/address_book_search.png
    :alt: Image address_book_search

A search without any value shows the message *Please enter at least one search value or * to find anything.* The search covers every configured customer user backend, so users from a database and from LDAP appear in the same list.

Search templates
================

Filter combinations that you use often can be saved as a template.

1. Enter the filters.
2. Click *Create New* under *Templates*, type a name and click *Add*.

The template appears in the *Search template* list. Selecting it fills in the saved filters, and *Delete* removes it. Templates belong to the agent who created them.

Select recipients
=================

The result list shows one customer user per row. Click a column title to sort by it, and click *Change search options* to return to the filters.

1. Select the customer users with the checkboxes. The checkbox in the table header selects all rows. The selection is kept when you move between result pages.
2. Click the button at the bottom, which reads *Insert selected customer user(s) into the "To:" field* and shows the number of selected users.

.. image:: images/address_book_results.png
    :alt: Image address_book_results

The dialog closes and the customer users are added to the field.

.. image:: images/address_book_inserted.png
    :alt: Image address_book_inserted

If the *To* field was empty, the first customer user becomes the customer of the ticket, and the customer information in the sidebar shows this person.

Customer users that are already in a recipient field of the screen are greyed out in the result list and cannot be selected again.

.. image:: images/address_book_already_selected.png
    :alt: Image address_book_already_selected

Configuration
=============

Access
------

The screen is registered in ``Frontend::Module###AgentCustomerUserAddressBook``. Its ``Group`` and ``GroupRo`` lists are empty by default, so every agent can use it. Invalidate the setting to remove the address book icon from all screens.

Search, filters and columns
---------------------------

Three settings control the dialog. Each has one entry per recipient type, and ``Email`` is the type used by the screens listed above.

``CustomerUser::Frontend::AgentCustomerUserAddressBook###SearchParameters``
    ``SearchLimit`` is the maximum number of customer users a search returns (default 10000). ``SortBy::Default`` and ``Order::Default`` set the first sort order, by default ``UserLogin`` and ``Up``. ``CustomerTicketTextField`` names the customer user attribute that is written into the recipient field. The default ``UserMailString`` inserts name and email address.

``CustomerUser::Frontend::AgentCustomerUserAddressBook###DefaultFields``
    The filters shown under *Filters in use* when the dialog opens. Use the attribute names of the customer user backend, and add the prefix ``CustomerCompany_`` for customer company attributes.

``CustomerUser::Frontend::AgentCustomerUserAddressBook###ShowColumns``
    The columns of the result list, in order. The default is ``UserFirstname``, ``UserLastname``, ``UserLogin``, ``UserEmail`` and ``UserCustomerID``.

If one of the three settings has no entry for the recipient type, the dialog shows an error and asks you to contact the administrator.

Since Znuny 7.5.1, customer users who are already selected in the ticket screen no longer show up as selectable in the address book.

Pop-up Windows
**************

Most all ticket menu options, i.e. Reply, Note, Owner will open a pop-up window. This pop-up window has a predefined position and size. This can be modified by each user individually.

Save size
=========

Pull the handle at the bottom right of the pop-up.

Save position
=============

To save the position, reposition the window and then resize the window. If you move the window, and do not resize, or resize before you reposition the window. The position will not be saved.

.. note:: 
    
    ``Frontend::RichText::Settings###Width`` is an important setting, to set the percentage of the width of the pop-up which is to be filled by the richtext editor.

Operation, Shortcuts and Key Bindings
Bold text,Ctrl+B
Copy selected content,Ctrl+C
Create link,Ctrl+K