.. meta::
   :description: Practical recipes for Znuny: complete setups for common situations such as a service desk, built from ingredients such as ACLs and scheduled jobs.
   :keywords: znuny cookbook, recipes, ingredients, service desk setup, generic agent examples, acl examples, how to configure znuny

.. _PageNavigation cookbook_index:

Cookbook
########

The other chapters of this manual describe one screen or one feature at a time. The cookbook starts from a situation instead: "we run a first and a second line support" or "nobody picks up new tickets". Each page says what you build, where to click, and how to check that it works. Where something can be imported, the import file is included.

The cookbook has two kinds of pages:

- **Recipes** describe a kind of team, for example a service desk. A recipe sets up the groups, queues and roles the team needs and then recommends the ingredients that go with it.
- **Ingredients** are the single building blocks, one chapter for each part of Znuny, such as Generic Agent jobs or ACLs. Each ingredient is written to stand alone, so you can also use it without the recipe that recommends it.

Start with the recipe that fits you, or go straight to an ingredient if you know what you need.

The examples use made-up names. Change the queue, group and role names to fit your organization, and replace the IDs in import files with the IDs of your own entities.

.. note::

   The recipes and ingredients do not set up email. For new mail to land in a queue, such as ``Tier 1`` in the service desk recipe, you also need a system email address and a PostMaster mail account:

   - Add the address customers write to as a system email address and assign it to the queue, see :doc:`/admin/email/system_email`.
   - Add a PostMaster mail account for the mailbox. Under *Dispatching*, choose 'Dispatched by selected Queue.' and select the queue, or choose 'Dispatched by To: field' to let the system email address decide the queue. See :doc:`/admin/email/postmaster_mail_account`.

Recipes
*******

A recipe builds the groups, queues and roles for one kind of team and recommends ingredients from the chapters below.

.. toctree::
   :maxdepth: 2

   service_desk/index

Ingredients
***********

Single building blocks, sorted by the part of Znuny they use. The recipes above point to the ones that fit.

.. toctree::
   :maxdepth: 2

   generic_agent/index
   access_control_lists/index
   system_configuration/index

Processes
*********

Complete processes are not part of the cookbook. The ready-to-adopt processes in :doc:`/admin/processmanagement/readytoadopt/index` can be imported and changed.
