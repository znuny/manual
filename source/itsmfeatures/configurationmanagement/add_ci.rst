.. meta::
   :description: Create or edit a Configuration Item in Znuny — pick a CI class, fill in name, description, deployment and incident state, then save it to the CMDB.
   :keywords: znuny create configuration item, add ci, edit ci, cmdb, ci class, deployment state, incident state

.. _PageNavigation itsmfeatures_configurationmanagement_add_ci:

Create a Configuration Item
###########################

To add a **Configuration Item (CI)** in Znuny, follow these steps:

.. figure:: images/ci_add_form.png
   :alt: Image ci_add_form

   The form for a new Configuration Item of the class Hardware.

1. Click **Add Configuration Item**.
2. Choose a **CI Class** from the available options:

  - **Computer:** Workstations, laptops, and servers.
  - **Hardware:** Network devices, printers, and other physical equipment.
  - **Location:** Sites, buildings, and rooms.
  - **Network:** Networks and network segments.
  - **Software:** Applications and installed software.

  Additional classes can be added by an administrator; see :ref:`PageNavigation itsmfeatures_configurationmanagement_add_class`.

3. Fill in the CI details:

  - Name: *(Name of the CI, see* :ref:`Name checks <PageNavigation itsmfeatures_cmdb_name_checks>`\ *)*
  - Deployment State: *(e.g. Planned, Production, Repair, Maintenance, Pilot, Review, Test/QA, Inactive, Retired, or Expired)*
  - Incident State: *(Operational, Warning, or Incident)*
  - The attributes of the class, such as a description, a vendor or a model. They depend on the class definition, see :ref:`PageNavigation annexes_itsm_configurationitemdefinition_index`.

4. Save and Review

 - Click **Save** to store the CI in the CMDB.
 - Review the details to ensure everything is correct.
 - Link the CI to **incidents, problems, or changes** as needed.

.. note::

    Using the ImportExport module, you can also define templates for importing and exporting
    configuration items.

.. _PageNavigation itsmfeatures_cmdb_ci_number:

CI Number
*********

Znuny assigns the CI number when the CI is saved for the first time. With the default number generator ``AutoIncrement`` it has the format ``SystemID.ConfigItemClassID.Counter``, for example ``1205000004``. The generator is set in ``ITSMConfigItem::NumberGenerator``.

.. _PageNavigation itsmfeatures_cmdb_name_checks:

Name checks
***********

By default Znuny accepts any name, including a name that another CI already has. Two settings in the System Configuration under Core > ITSMConfigItem change this:

``UniqueCIName::EnableUniquenessCheck``
    Set it to *Enabled* to reject a name that is already in use. Before you enable it, list existing duplicates with ``bin/znuny.Console.pl Admin::ITSM::Configitem::ListDuplicates``.
``UniqueCIName::UniquenessCheckScope``
    ``global`` (default) compares the name with every CI. ``class`` compares it only with the CIs of the same class.

The setting ``ITSMConfigItem::CINameRegex`` is inactive by default. It sets a regular expression and an error message per class, so that for example all computer names have to start with a fixed prefix.

Edit a Configuration Item
*************************

To edit a CI, see :ref:`PageNavigation itsmfeatures_configurationmanagement_update_ci`.
