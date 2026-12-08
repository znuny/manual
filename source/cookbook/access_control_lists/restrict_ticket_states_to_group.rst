.. meta::
   :description: ACL ingredient: hide the closed states from everyone who is not in a chosen group, with an import file.
   :keywords: znuny acl example, restrict ticket states, group_rw acl, hide ticket state

.. _PageNavigation cookbook_acl_restrict_ticket_states_to_group:

Restrict ticket states to a group
#################################

**Situation:** Only the members of one group may set certain ticket states, for example only they may close tickets. Everyone else should not find those states in the state lists.

**What you build:** An ACL that hides the closed states from everyone who is not in a group of your choice. See :doc:`/admin/acl/index`.

**Steps:**

1. Go to Admin > Access Control Lists and click *Create New ACL*.
2. Name it ``Restrict closed states to a group``.
3. In the *Match* tree, add *Properties*, then *User*, then ``Group_rw``, and enter the value ``[Not]`` followed by the group name, for example ``[Not]example-group``. The ACL then applies to every agent who does not have ``rw`` in that group.
4. In the *Change* tree, add *PossibleNot*, then *Ticket*, then *State*, and enter the values ``closed successful`` and ``closed unsuccessful``.
5. Save the ACL and deploy all ACLs.

Or import this file in the ACL overview, replace ``example-group`` with your group name, then deploy:

.. code-block:: yaml

   ---
   - Comment: Hide the closed states from everyone who is not in the chosen group.
     ConfigChange:
       PossibleNot:
         Ticket:
           State:
           - closed successful
           - closed unsuccessful
     ConfigMatch:
       Properties:
         User:
           Group_rw:
           - '[Not]example-group'
     Description: Restrict closed states to a group
     Name: Restrict closed states to a group
     StopAfterMatch: 0
     ValidID: 1

**What the agents see:** Agents who are not in the group no longer find the closed states in the state lists of the ticket screens. Members of the group still do.

.. note::

   The ACL only changes the agent screens. It does not stop a Generic Agent job or a process from closing a ticket.
