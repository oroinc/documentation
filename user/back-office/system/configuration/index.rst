:title: Global Configuration Settings and Import and Export Configuration Settings in the OroCommerce Back-Office

.. meta::
   :description: Learn how back-office administrators can configure the application and export configuration settings from one Oro application to another.

.. _mc-system-configuration:

Global Configuration Settings
=============================

Fallback of Configuration Settings
----------------------------------

Settings under the **System > Configuration** menu enable you set up your Oro application specifically to your business needs. Settings located here are :ref:`system-wide (or global) <doc-system-configuration>`. Configuring these settings globally means that they are by default applied throughout all organizations, websites and users in your system. This is the base configuration level and you can customize some of its options :ref:`per organization <doc-organization-configuration>`, :ref:`website <doc-website-configuration>`, or :ref:`user <doc-my-user-configuration>` later on. Selected settings are also available on :ref:`customer group <user-guide--customer-groups--customer-settings>` and :ref:`customer <user-guide--customers--customer-settings>` levels.

Based on the level where configuration has taken place, settings can fall back to other levels following the pattern below:

* :ref:`User settings <doc-my-user-configuration>` fall back to the :ref:`organization settings <doc-organization-configuration>`.
* :ref:`Website settings <doc-website-configuration>` fall back to the :ref:`organization settings <doc-organization-configuration>`.
* :ref:`Organization settings <doc-organization-configuration>` fall back to the :ref:`system settings <configuration--guide--system--configuration>`.
* :ref:`Customer Group settings <user-guide--customer-groups--customer-settings>` fall back to the :ref:`website settings <doc-website-configuration>`.
* :ref:`Customer <user-guide--customers--customer-settings>` settings fall back to the :ref:`customer group settings <user-guide--customer-groups--customer-settings>`.

.. image:: /user/img/system/configuration/ConfigLevels.png
   :alt: A fallback pattern of the configuration levels

Be aware that:

* When **Use System** checkbox is enabled on the configuration page of the required option, system settings override website or organization. Clearing this checkbox next to the required option and changing its value means that you are configuring this particular option specifically for the selected organization.

  .. image:: /user/img/system/configuration/system_checkbox.png
     :alt: Organization configuration settings

* When **Use Organization** checkbox is enabled on the configuration page of the required option, organization settings override system. Clearing this checkbox next to the required option and changing the default value means that your are introducing changes for a specific user.

  .. image:: /user/img/system/configuration/org_checkbox.png
     :alt: User configuration settings

* When **Use Website** checkbox is enabled on the configuration page of the required option, website settings prevail. Clearing this checkbox next to the required option and changing the default value means that you are introducing changes for a specific customer group.

  .. image:: /user/img/system/configuration/website-check-box.png
     :alt: Customer group configuration settings

* When **Use Customer Group** checkbox is enabled on the configuration page of the required option, customer group settings prevail. Clearing this checkbox box next to the required option and changing the default value means you are introducing changes at customer level.

  .. image:: /user/img/system/configuration/customer-group-checkbox.png
     :alt: Customer configuration settings

.. hint:: To help you find the specific configuration option faster, use :ref:`Quick Search <user-guide--system-configuration--quick-search>` located in the configuration panel on the left (on all configuration levels).

            .. image:: /user/img/system/configuration/quick_search.png
               :class: with-border
               :alt: Quick search under System Configuration

.. _user-guide--system-configuration--import-export:

Import and Export of Configuration Settings
-------------------------------------------

Configuration import and export enables you to transfer configuration settings from one Oro application to another. For example, you can configure and test the settings in a staging environment and then apply the same settings in the production environment (and vice versa). This way, you do not have to repeat the changes on every configuration page.

Configuration import and export applies to the following configuration levels:

* :ref:`Global configuration settings <mc-system-configuration>` --- Navigate to **System > Configuration** in the main menu and click **Import/Export** at the top right.

  .. image:: /user/img/system/configuration/import-export/import_export_button.png
     :alt: The Import/Export button on the global configuration page

* :ref:`Organization configuration settings <doc-organization-configuration>` (available in the Enterprise edition only) --- Navigate to **System > User Management > Organizations** in the main menu. Hover over the |IcMore| **More Options** menu to the right of the necessary organization and click |IcConfig|. Then click **Import/Export** at the top right.

  .. image:: /user/img/system/configuration/import-export/org_import_export_button.png
     :alt: The Import/Export button on the organization configuration page

.. _user-guide--system-configuration--import-export--transfer:

Transfer Settings to Another Application
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The following steps show how to transfer global configuration settings from a staging environment to a production environment. To transfer organization configuration settings, see :ref:`Import and Export of Organization Configuration Settings <user-guide--organization-configuration--import-export>`.

**In the staging environment:**

1. Navigate to **System > Configuration** in the main menu.
2. Click **Import/Export** at the top right.
3. In the panel to the left, select the configuration sections you want to transfer. To select all sections, click **Select All**.

   The panel to the right shows which settings of the selected sections are exported and which are not.

4. Click **Export** at the top right.

   .. image:: /user/img/system/configuration/import-export/import_export_page.png
      :alt: The Import/Export page with a selected configuration section and the Export button

5. When the export is complete, you receive an email. Click **Download** in the email to save the CSV file.

**In the production environment:**

6. Navigate to **System > Configuration** in the main menu.
7. Click **Import/Export** at the top right.
8. Click **Import file**.
9. In the **Import** dialog, click **Choose File** and select the downloaded file.

   .. image:: /user/img/system/configuration/import-export/import_dialog.png
      :alt: The Import dialog with the selected configuration file

10. Click **Validate** to check the file without applying it. You receive an email with the validation results.
11. If the validation is successful, click **Import file**. You receive an email when the import is complete.
12. On the configuration page, set the values of the settings that are not transferred. For the list of these settings, see :ref:`What Is Not Transferred <user-guide--system-configuration--import-export--not-transferred>`.

.. _user-guide--system-configuration--import-export--not-transferred:

What Is Not Transferred
^^^^^^^^^^^^^^^^^^^^^^^

The following settings are not exported or imported:

* Passwords, keys, and other sensitive data
* Settings specific to an environment, such as the application URL and SMTP connection settings
* Settings of disabled features

The **Import/Export** page lists the sensitive and environment-specific settings of the selected sections, so you know what to configure manually.

How the Import Works
^^^^^^^^^^^^^^^^^^^^

* The import updates only the settings in the file. All other settings remain unchanged.
* Settings that refer to records, such as the default email owner or a price list, are matched by the record name. These records must exist in the target application.
* If a setting cannot be applied, for example, because the record it refers to is missing, the import skips this setting and applies the rest. The email includes a link to the error log that explains each skipped setting.

Required Permissions
^^^^^^^^^^^^^^^^^^^^

To import or export configuration settings, you need the following permissions:

* For global settings --- The **Access system configuration** capability.
* For organization settings --- The permission to edit organizations.
* For export --- The **Export Entity Records** :ref:`capability <admin-capabilities>`.
* For import --- The **Import Entity Records** :ref:`capability <admin-capabilities>`.

**Related Topics**

* :ref:`Configure Organization System Settings <doc-organization-configuration>`
* :ref:`Data Import Concept Guide <concept-guide-data-import>`


.. include:: /include/include-images.rst
   :start-after: begin




.. toctree::
   :hidden:
   :maxdepth: 5
   :titlesonly:

   System Configuration <system/index>
   CRM Configuration <crm/index>
   Commerce Configuration <commerce/index>
   Marketing Configuration <marketing/index>
   quick-search
