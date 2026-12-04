.. meta::
   :description: YAML reference for defining Znuny ITSM Configuration Item classes — attribute options like Key, Name, Searchable and Input, plus every available input type with examples.
   :keywords: znuny ci class definition, configuration item yaml, itsm cmdb schema, ci attribute types, znuny configuration management reference

.. _PageNavigation annexes_itsm_configurationitemdefinition_index:

Configuration Item Definitions
##############################

In Znuny's ITSM Configuration Management, defining a **Configuration Item (CI) Class** involves specifying various elements that determine the structure and behavior of the CI. These elements are defined using a YAML-based configuration. Here's a breakdown of the possible definition elements. To create the class itself and open its definition for editing, see :ref:`PageNavigation itsmfeatures_configurationmanagement_add_class`.

Base Options
************

Key
===

- **Description**: A unique identifier for the attribute within the CI class.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Vendor

Name
====

- **Description**: The display name of the attribute, shown in the user interface.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Vendor
    Name: Vendor Name

Searchable
==========

- **Description**: Indicates whether the attribute is searchable.
- **Values**:
  - ``1``: Searchable
  - ``0``: Not searchable
- **Example**:

.. code-block:: yaml

  ---
  - Key: Vendor
    Name: Vendor Name
    Searchable: 1

Input
=====

- **Description**: Defines the input properties for the attribute.
- **Sub-elements**:
  - **Type**: Specifies the input type.
  - **Type Options**: Options specific to the chosen type.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Motivation
    Name: Purchase Motivation
    Searchable: 1
    Input:
      Type: Text
      Size: 50
      MaxLength: 100
      Required: 1

Required
========

- **Description**: Makes the field mandatory. Set it inside ``Input``, next to ``Type``. The edit form asks the agent to fill the field in before saving.
- **Values**:
  - ``1``: Required
  - ``0``: Optional (default)
- **Example**: see the ``Motivation`` attribute above.

Count of Options
================

1. CountMin
2. CountMax
3. CountDefault

- **Description**: Defines the number of instances for an attribute. Useful for attributes that can have multiple entries like hard drives or CPUs.
- **Example**: Requires none, adds one by default, but allows up to 10.

.. code-block:: yaml

  ---
  - Key: Vendor
    Name: Vendor Name
    Searchable: 1
    Input:
      Type: Text
      Size: 50
      MaxLength: 100
      Required: 1
    CountMin: 0
    CountMax: 10
    CountDefault: 1

Sub
===

- **Description**: Allows nesting of sub-attributes under a main attribute.
- **Example**:

.. code-block:: yaml

  ---
  - Key: NIC
    Name: Network Adapter
    Input:
      Type: Text
      Size: 50
      MaxLength: 100
      Required: 1
    CountMin: 0
    CountMax: 10
    CountDefault: 1
    Sub:
    - Key: IPoverDHCP
      Name: IP over DHCP
      Input:
        Type: GeneralCatalog
        Class: ITSM::ConfigItem::YesNo
        Translation: 1
        Required: 1
    - Key: IPAddress
      Name: IP Address
      Searchable: 1
      Input:
        Type: Text
        Size: 40
        MaxLength: 40
        Required: 1
      CountMin: 0
      CountMax: 20
      CountDefault: 0

SuppressVersionAdd
==================

- **Description**: Every change to a CI normally creates a new version. Set ``SuppressVersionAdd`` on an attribute that changes often, such as a "last seen" date written by a script, to keep those changes out of the version history. It is set on the attribute itself, at the same level as ``Key`` and ``Name``, not inside ``Input``.
- **Values**:
  - ``UpdateLastVersion``: the new value is written into the current version and no new version is created.
  - ``Ignore``: the change creates no new version and the new value is not stored.
- **Example**:

.. code-block:: yaml

  ---
  - Key: LastSeen
    Name: Last seen
    SuppressVersionAdd: UpdateLastVersion
    Input:
      Type: DateTime

.. note::

  The option only applies when nothing else changed. If the CI name, the deployment state, the incident state or the definition changes in the same save, or any other attribute without this option changes, a new version is created as usual.

Available Input Types
*********************

CI
==

- **Description**: Search for and add a reference to other configuration items. Also creates a link of the defined type.
- **Example**:

.. code-block:: yaml

  ---
  - Key: CIParent
    Name: CI-Parent
    Searchable: 1
    Input:
      Type: CI
      CIClassName: Location
      CIClassLinkType: ParentChild
      Required: 0

CI Type Options
~~~~~~~~~~~~~~~

**CIClassName**
  Defines the referenced CI class using the name
**CIClassID**
  Defines the referenced CI class using the ID
**CIClassLinkType**
  Determines the link type with which the two CIs are to be linked if a link type exists. Expected values are like ``Normal``, ``ParentChild``, ``RelevantTo``, etc.

CI-Attachment
=============

- **Description**: Add one or more attachments to a configuration item.
- **Example**:

.. code-block:: yaml

  ---
  - Key: CIAttachment
    Name: Additional Attachment
    Searchable: 0
    Input:
      Type: CIAttachment
    CountMin: 0
    CountMax: 10

Customer
========

- **Description**: Add a customer user to the configuration item.
- **Example**:

.. code-block:: yaml

  ---
  - Key: CustomerUser
    Name: Billing Contact
    Searchable: 1
    Input:
      Type: Customer

CustomerCompany
===============

- **Description**: Add a customer company to the configuration item.
- **Example**:

.. code-block:: yaml

  ---
  - Key: ContractingCompany
    Name: Contractor
    Searchable: 1
    Input:
      Type: CustomerCompany

Date
====

- **Description**: Add a date that can be selected.
- **Example**:

.. code-block:: yaml

  ---
  - Key: DoB
    Name: Date of Birth
    Input:
      Type: Date

Date Options
~~~~~~~~~~~~

**YearPeriodPast**
  How many years before the current year can be selected. Default is ``10``.
**YearPeriodFuture**
  How many years after the current year can be selected. Default is ``10``.
**ValueDefault**
  The date that is preselected for a new CI, in the format ``YYYY-MM-DD``.

DateTime
========

- **Description**: Add a field to select a date and time.
- **Example**:

.. code-block:: yaml

  ---
  - Key: DowntimePlanned
    Name: Next planned downtime
    Input:
      Type: DateTime

DateTime Options
~~~~~~~~~~~~~~~~

``DateTime`` supports ``YearPeriodPast`` and ``YearPeriodFuture`` like ``Date``. ``ValueDefault`` uses the format ``YYYY-MM-DD HH:MM``.

GeneralCatalog
==============

- **Description**: A selection of a GeneralCatalog class. The options of the list are the GeneralCatalog class items, and the GeneralCatalog class must be defined first.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Roomtype
    Name: Roomtype
    Input:
      Type: GeneralCatalog
      Class: ITSM::ConfigItem::Roomtypes
      Required: 1

GeneralCatalog Options
~~~~~~~~~~~~~~~~~~~~~~

**Class**
  The name of the General Catalog class that provides the list entries.
**Translation**
  ``1`` translates the entries of the list. Default is ``0``.
**ValueDefault**
  The name of the entry that is preselected for a new CI.

Integer
=======

- **Description**: A list of integer numbers to select from.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Beds
    Name: Beds
    Input:
      Type: Integer
      ValueMin: 1
      ValueMax: 6
      ValueDefault: 2
      Required: 1

Integer Options
~~~~~~~~~~~~~~~

**ValueMin**
  The lowest number in the list.
**ValueMax**
  The highest number in the list.
**ValueDefault**
  The number that is preselected for a new CI. A value outside ``ValueMin`` and ``ValueMax`` is ignored.

Dummy
=====

- **Description**: Adds a structural element that does not hold any data.
- **Example**:

.. code-block:: yaml

  ---
  - Key: SectionOneLabel
    Name: Section One
    Input:
      Type: Dummy

Priority
========

- **Description**: Add a priority to the configuration item. Uses the configured ticket priorities.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Ticketpriority
    Name: Priority (optional)
    Searchable: 1
    Input:
      Type: Priority
      Required: 0

Queue
=====

- **Description**: Add a queue to the configuration item. Uses the configured ticket queues.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Queue
    Name: CI-Queue
    Searchable: 1
    Input:
      Type: Queue
      Required: 0

Service
=======

- **Description**: Add a service to the configuration item. Uses the configured services.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Service
    Name: Service (optional)
    Searchable: 1
    Input:
      Type: Service

SLA
===

- **Description**: Add an SLA to the configuration item. Uses the configured SLAs.
- **Example**:

.. code-block:: yaml

  ---
  - Key: SLA
    Name: Service Level Agreement
    Searchable: 1
    Input:
      Type: SLA
      Required: 0

State
=====

- **Description**: Add a state to the configuration item. Uses the configured ticket states.
- **Example**:

.. code-block:: yaml

  ---
  - Key: State
    Name: TicketState
    Searchable: 1
    Input:
      Type: State
      Required: 0

Text
====

- **Description**: A text field.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Firstname
    Name: Firstname
    Searchable: 1
    Input:
      Type: Text

Text Options
~~~~~~~~~~~~

**MaxLength**
  The maximum number of characters that can be entered.
**ValueDefault**
  The text that is entered when a new CI is created.
**Translation**
  ``1`` translates the stored text when it is shown. Default is ``0``.
**RegEx**
  A regular expression that the entered text must match. The check only runs when the field is not empty. The expression is not anchored, so ``^`` and ``$`` are needed to match the whole text. White space in the expression is ignored, use ``\s`` or ``[ ]`` to match a space.
**RegExErrorMessage**
  The error message shown when the text does not match ``RegEx``. The message can be translated.

.. code-block:: yaml

  ---
  - Key: InventoryNumber
    Name: Inventory number
    Searchable: 1
    Input:
      Type: Text
      MaxLength: 12
      RegEx: ^INV-\d{8}$
      RegExErrorMessage: The inventory number must look like INV-12345678.

.. note::

  The text field has a fixed width, so a ``Size`` option has no effect on ``Text``. The CI type uses it for the width of its search field.

TextArea
========

- **Description**: A textarea field.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Address
    Name: Delivery Address
    Searchable: 0
    Input:
      Type: TextArea

TextArea Options
~~~~~~~~~~~~~~~~

``TextArea`` supports ``ValueDefault``, ``Translation``, ``RegEx`` and ``RegExErrorMessage`` like ``Text``, and these two options for the size of the box:

**Cols**
  The width of the box in characters. Default is ``58``.
**Rows**
  The height of the box in lines. Default is ``10``.

TextLink
========

- **Description**: A text field shown as a clickable link. The placeholder ``<VALUE>`` in the URL parameter will be replaced by the item's text.
- **Example**:

.. code-block:: yaml

  ---
  - Key: SearchTerm
    Name: Search term
    Input:
      Type: TextLink
      URL: https://example.com/?q=<VALUE>

Type
====

- **Description**: Add a type to the configuration item. Uses the existing, valid ticket types.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Type
    Name: Type
    Searchable: 1
    Input:
      Type: Type

User
====

- **Description**: Adds a list of the system's agents to the configuration item, to select from.
- **Example**:

.. code-block:: yaml

  ---
  - Key: Owner
    Name: Owner
    Searchable: 1
    Input:
      Type: User
      Required: 0
