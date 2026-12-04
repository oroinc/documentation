:title: Import and Export Roles in the OroCommerce Back-Office

.. meta::
   :description: Learn how OroCommerce back-office administrators can export user roles and their permissions to a JSON file and import roles in bulk.

.. _user-guide-user-management-permissions-roles--import-export:

Import and Export Roles in the Back-Office
==========================================

Role import and export enables you to transfer back-office user roles together with their permissions in a JSON file. Use import and export to:

* Edit many roles at once outside the application and apply the changes in a single operation.
* Copy roles and their permissions between environments, for example, from a staging environment to a production environment.
* Keep a backup of your role configuration.

Roles are exported and imported in the JSON format only. Other file formats are not supported.

.. note:: Import and export apply to roles and their permissions only. The file does not contain the users assigned to a role, and the import does not change the role assignments of users.

.. _user-guide-user-management-permissions-roles--export:

Export Roles
------------

To export roles:

1. Navigate to **System > User Management > Roles** in the main menu.
2. At the top right, click **Export All**, or click the arrow next to it and select one of the following options:

   * **Export All** --- Exports all roles.
   * **Export Filtered** --- Exports the roles that match the filters currently applied to the roles grid.
   * **Export Selected** --- Exports the roles selected in the grid. If no role is selected, the export does not start, and a message asks you to select at least one role.

   .. image:: /user/img/system/user_management/roles/export_system_roles.png
      :alt: The Export All button with the expanded list of the Export All, Export Filtered, and Export Selected options on the roles page

3. When the export is complete, you receive an email. Use the link in the email to download the JSON file.

.. _user-guide-user-management-permissions-roles--import:

Import Roles
------------

To import roles:

1. Navigate to **System > User Management > Roles** in the main menu.
2. Click **Import file** at the top right.
3. In the **Import** dialog, click **Choose File** and select the JSON file to import.
4. Click **Validate** to check the file without applying it. You receive an email with the validation results. If the file contains errors, fix them before you import the file.
5. Click **Import file** to run the import.

   .. image:: /user/img/system/user_management/roles/import_system_roles.png
      :alt: The Import dialog with the file selector and the Validate and Import file buttons on the roles page

When the import is complete, you receive an email with the import results. The email includes a link to the error log if any rows have errors or warnings. Warnings start with *Warning in row* and mean that the row was applied with the described exception. The number of errors in the email includes warnings. The changes appear in the roles grid after you refresh the page.

.. _user-guide-user-management-permissions-roles--import-export-permissions:

Required Permissions
--------------------

To import or export roles, you need the following permissions:

* For export --- The **Export Entity Records** :ref:`capability <admin-capabilities>`.
* For import --- The **Import Entity Records** :ref:`capability <admin-capabilities>` and the permission to create or edit roles.

.. _user-guide-user-management-permissions-roles--import-export-format:

File Format
-----------

An import or export file is a JSON array of role objects. Each object supports the following fields:

.. csv-table::
   :header: "Field", "Description"
   :widths: 20, 80

   "``role``", "The unique role code, for example, ``ROLE_MANAGER``. The import uses this value to find an existing role. The application converts the code to uppercase, replaces special characters with underscores, and adds the ``ROLE_`` prefix if it is missing. If the code is empty or missing and the row creates a new role, the application generates a unique code, as it does when you create a role in the back-office. If the code is empty or missing and a role with the same label exists, the import updates this role."
   "``label``", "The role name displayed in the interface. This field is required."
   "``organization``", "The organization that the role belongs to, in the ``{""name"": ""<organization name>""}`` format, where ``<organization name>`` is the name of an existing organization. Available in the Enterprise edition only. For details, see `Organization of Imported Roles`_."
   "``extendedData``", "The values of the custom fields added to the role entity, if any, for example, the organization types of a role in the Enterprise edition (``organization_types``). Text, number, boolean, and list values are supported. Relations to other entities are not exported."
   "``permissions``", "The permissions granted to the role. An exported role does not contain this field if it has no permissions."

The ``permissions`` field groups permissions by type:

* ``entity`` --- Entity permissions, keyed by the fully qualified entity class name.
* ``action`` --- System capabilities, keyed by the capability identifier.
* ``workflow`` --- Workflow permissions, keyed by the workflow name.

Field-level permissions of an entity and transition permissions of a workflow appear under the ``_fields`` key inside the corresponding entity or workflow.

Each permission value is a number that represents an access level:

.. csv-table::
   :header: "Value", "Access Level"
   :widths: 20, 80

   "``0``", "None"
   "``1``", "User"
   "``2``", "Business Unit"
   "``3``", "Division"
   "``4``", "Organization (Global in the Community edition)"
   "``5``", "Global"

For a system capability, ``0`` means that the capability is disabled, and ``5`` means that it is enabled.

For details on access levels and how they depend on the entity ownership type, see :ref:`Permissions, Access Levels and Ownership Type <user-guide-user-management-permissions-ownership-type>`.

The following example shows the structure of an exported role with entity, capability, and workflow permissions:

.. code-block:: json

   [
       {
           "role": "ROLE_MANAGER",
           "label": "Manager",
           "extendedData": {},
           "permissions": {
               "entity": {
                   "Oro\\Bundle\\UserBundle\\Entity\\Role": { "VIEW": 5, "CREATE": 0 }
               },
               "action": {
                   "oro_importexport_export": { "EXECUTE": 5 }
               },
               "workflow": {
                   "b2b_flow_alternative_checkout": {
                       "VIEW_WORKFLOW": 0,
                       "PERFORM_TRANSITIONS": 0,
                       "_fields": {
                           "b2b_flow_alternative_checkout::__start__||enter_billing_address": {
                               "PERFORM_TRANSITION": 5
                           }
                       }
                   }
               }
           }
       }
   ]

.. tip:: To get a valid file structure with the exact entity class names, capability identifiers, and permission names used in your application, export the existing roles first. Then edit the exported file and import it.

.. _user-guide-user-management-permissions-roles--import-rules:

How Roles Are Matched and Updated on Import
-------------------------------------------

The import matches each row with the existing roles as follows:

#. The application looks for a role with the same ``role`` code. If such a role exists, the import updates it instead of creating a duplicate.
#. If no role has the same code, the application looks for a role with the same ``label``.
#. If neither is found, the import creates a new role.

The import updates only the permissions listed in the file. Permissions that are not in the file remain unchanged, including the permissions of an entity or capability that the file lists only partially. To remove a permission, set its value to ``0``.

Keep the following rules in mind:

* **The role code cannot be changed.** If a row is matched by label but contains a different ``role`` code, the import keeps the existing code, applies the rest of the row to the matched role, and reports a warning. This is expected when you move roles between systems where the same role has different codes.
* **Ambiguous labels are rejected.** If a row is matched by label and several existing roles have this label, the import skips the row and reports an error. The application cannot determine which role to update.
* **Unknown permissions are skipped.** If a row contains a permission, entity, field, or capability that does not exist or does not apply, the import skips this permission and reports a warning. The role and its other permissions are saved.
* **Invalid permissions data is reported.** If the ``permissions`` value is a text string that is not valid JSON, the import reports an error. The role is saved, but its permissions are not changed.
* **Duplicate rows are skipped.** If several rows in a file have the same role code or label, the import applies only the first row and reports errors for the others. The application validates and imports a file in parts of 10 rows, and this check applies within each part. A duplicate row in a later part is processed as an update of the role that the earlier row created or updated.

.. _user-guide-user-management-permissions-roles--import-organization:

Organization of Imported Roles
------------------------------

.. important:: Roles belong to organizations in the Enterprise edition only. In the Community edition, the file does not contain the ``organization`` field, and the import ignores it.

An exported role contains the ``organization`` field only when the role belongs to a specific organization. System-wide roles do not contain this field.

On import, the ``organization`` field works as follows:

* **The field contains an organization name** --- The import assigns the role to this organization. The organization must exist, and it must be your current organization. If you are logged in to the global organization, you can name any organization that you are a member of. Otherwise, the import skips the row and reports an error.
* **The field is set to** ``null`` --- The import makes the role system-wide if you run the import in the global organization. In any other organization, the import assigns the role to your current organization and reports this in the import results.
* **The field is missing** --- The import keeps the organization of an existing role. A new role is assigned to your current organization, or becomes system-wide if your current organization is the global organization.

If a row matches an existing role that you cannot edit from your current organization, the import skips the row and reports an error. The same rules apply as when you edit the role in the back-office.

When the import skips a row because of these organization rules, it reports the following error: "You do not have access to the organization of this record." The import reports the same error for an organization name that does not exist.

**Related Articles**

* :ref:`Introduction to Role Management <user-guide-user-management-permissions-roles>`
* :ref:`Configure User Roles in the Back-Office <user-guide-user-management-permissions-roles--actions>`
* :ref:`Field Level Permissions <user-guide-user-management-permissions-roles--field-level-acl>`
* :ref:`Entity and System Capabilities <admin-capabilities>`
* :ref:`Data Import Concept Guide <concept-guide-data-import>`

.. include:: /include/include-images.rst
   :start-after: begin

.. include:: /include/include-svg.rst
   :start-after: begin

.. include:: /include/include-links-user.rst
   :start-after: begin
