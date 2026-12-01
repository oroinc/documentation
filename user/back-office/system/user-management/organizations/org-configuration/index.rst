.. _doc-organization-configuration:

Configure Organization System Settings
======================================

.. important:: Multi-organization management is only available in the Enterprise edition.

Configuration Settings at Organization Level
--------------------------------------------

You can configure available system settings on four configuration levels: system (global), organization, website and user.

On organization level, there are a number of options that you can configure specifically for the organization, but which will not affect system-wide configuration or configuration for a particular user.

.. note:: Organization-level configuration settings can fall back to system settings. For this, select the **Use System** checkbox next to the selected option. To go back to the default organization-level settings, click **Reset** at the top right.

The following categories of settings are available for system configuration at organization level (follow the links for more information):

**System Configuration**

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Group
     - Settings
   * - General Setup
     - * :ref:`Application Settings <admin-configuration-application-org>`
       * :ref:`Localization <config_guide--localization--organization-localization>`
       * :ref:`Display Settings <configuration--general-setup--display-settings--organization>`
       * :ref:`Email Configuration <admin-configuration-email-configuration-organization>`
       * :ref:`Currency <admin-configuration-currency-org>`
       * :ref:`User Settings <admin-configuration-user-settings-org>`
       * :ref:`Upload Settings <configuration-guide--system-configuration--general-setup-sysconfig--upload-settings-organization>`
   * - Websites
     - * :ref:`Routing Settings <organization-config-website-routing>`
       * :ref:`Sitemap Settings <organization-config-website-sitemap>`
   * - Integrations
     - * :ref:`Google Settings <organization-google-settings>`
       * :ref:`Microsoft Settings <organization-configuration-microsoft>`
       * :ref:`CAPTCHA Settings <organization-configuration-captcha>`
       * :ref:`AI Content Generation <organization-ai-settings>`
       * :ref:`AI Smart Agent <organization-ai-agent-settings>`
       * :ref:`AI Smart Order <organization-ai-smart-order-settings>`
       * :ref:`OroIQ <organization-oroiq-settings>`
       * :ref:`Integration Flow Designer <organization-integration-flow-designer-settings>`

**Commerce**

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Group
     - Settings
   * - Guests
     - * :ref:`Website Access <guest-access-org>`
       * :ref:`SEO <sys--conf--commerce--guest-seo--org>`
   * - Customer
     - * :ref:`Customer Users <system--user-mngm--organization--configuration--commerce--customers--customer-users>`
       * :ref:`Customer User Login <system--user-mngm--organization--configuration--commerce--customers--customer-user-login>`
       * :ref:`Interactions <sys--conf--commerce--customer--interactions-organization>`
   * - Design
     - * :ref:`Theme <configuration--commerce--design--theme--theme-settings--organization>`
   * - Product
     - * :ref:`Product Images <sys--commerce--product--product-images--image-preview--organization>`
       * :ref:`Product Search <sys--users--organization--commerce--products--search>`
       * :ref:`Featured Products <sys--users--organization--commerce--products--featured-products>`
       * :ref:`Promotions <sys--users--organization--commerce--products--new-arrivals>`
       * :ref:`Configurable Products <config-guide--landing-commerce--products--configurable-products--organization>`
       * :ref:`Customer Settings <sys--users--organization--commerce--products--customer-settings>`
   * - Sales
     - * :ref:`Quick Order Form <user-guide--system-configuration--commerce-sales--quick-order-form--organization>`
       * :ref:`Shopping List <user-guide--system-configuration--commerce-sales-shopping-list-per-organization>`
       * :ref:`Contacts <sys--conf--commerce--sales--contacts-organization>`
       * :ref:`Checkout <user-guide--system-configuration--commerce-sales-organization>`
       * :ref:`Request for Quote <user-guide--system-configuration--commerce-sales--rfq--organization>`
       * :ref:`Orders History <organization-commerce--configuration--sales-order-history>`
       * :ref:`Multi Shipping Options <user-guide--system-configuration--commerce-sales-multi-shipping-org>`
       * :ref:`Quotes <sys--organization-quotes>`
       * :ref:`Promotions <sys--conf--commerce--sales--promotions-organization>`
   * - Orders
     - * :ref:`Order Automation <configuration--commerce--orders--order-automation--organization>`
       * :ref:`Order Creation <configuration--commerce--orders--order-creation--organization>`
       * :ref:`Purchase History <sys--commerce--orders--previously-purchased--org>`
       * :ref:`Order Status Management <sys--commerce--orders--status-management--org>`
       * :ref:`External Order Import <configuration--commerce--orders--external-order-import--org>`
   * - Search
     - * :ref:`Saved Search <organization-commerce--configuration--saved-search>`
       * :ref:`Search Terms <organization-commerce--configuration--search-history>`
   * - Taxation
     - * :ref:`Tax Calculation (Promotions) <user-guide--taxes--org--promotions>`
   * - Catalog
     - * :ref:`Pricing <configuration--guide--commerce--configuration--catalog--pricing--organization>`
       * :ref:`Related Items <sys--users--organization--commerce--catalog--related-products>`
       * :ref:`Filters and Sorters <configuration--guide--commerce--configuration--catalog--filters-sorters--organization>`
   * - Inventory
     - * :ref:`Warehouses <warehouses-organization>`
       * :ref:`Product Options <sys--conf--commerce--inventory--product-options--organization>`
       * :ref:`Limitations <inventory-limitations-org>`
       * :ref:`Allowed Statuses <inventory-allowed-statuses-org>`
   * - Shipping
     - * :ref:`Address Validation <organization-commerce--configuration--shipping--address-validation>`
   * - Contacts
     - * :ref:`Seller Info <org--commerce--configuration--contacts--seller-info>`
   * - Marketplace
     - * :ref:`General Marketplace Settings <configuration--commerce--marketplace--seller-organization>`

**CRM**

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Group
     - Settings
   * - Sales Pipeline
     - * :ref:`Sales Territories <sys--configuration--crm--sales-pipeline--sales-territories-organization>`
       * :ref:`Lead <leads-organization>`
       * :ref:`Opportunities <opportunities-organization>`

.. _user-guide--organization-configuration--import-export:

Import and Export of Organization Configuration Settings
--------------------------------------------------------

Configuration import and export enables you to transfer configuration settings from one Oro application to another. For example, you can configure and test the settings in a staging environment and then apply the same settings in the production environment (and vice versa). This way, you do not have to repeat the changes on every configuration page.

To import or export organization configuration settings, navigate to **System > User Management > Organizations** in the main menu. Hover over the |IcMore| **More Options** menu to the right of the necessary organization and click |IcConfig|. Then click **Import/Export** at the top right.

.. image:: /user/img/system/configuration/import-export/org_import_export_button.png
   :alt: The Import/Export button on the organization configuration page

.. note:: To transfer global configuration settings, see :ref:`Global Configuration Settings <user-guide--system-configuration--import-export>`.

.. _user-guide--organization-configuration--import-export--transfer:

Transfer Settings to Another Application
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The following steps show how to transfer organization configuration settings from a staging environment to a production environment.

**In the staging environment:**

1. Navigate to **System > User Management > Organizations** in the main menu.
2. Hover over the |IcMore| **More Options** menu to the right of the necessary organization, click |IcConfig|, and then click **Import/Export** at the top right.
3. In the panel to the left, select the configuration sections you want to transfer. To select all sections, click **Select All**.

   The panel to the right shows which settings of the selected sections are exported and which are not.

4. Click **Export** at the top right.

   .. image:: /user/img/system/configuration/import-export/import_export_page.png
      :alt: The Import/Export page with a selected configuration section and the Export button

5. When the export is complete, you receive an email. Click **Download** in the email to save the CSV file.

**In the production environment:**

6. Navigate to **System > User Management > Organizations** in the main menu.
7. Hover over the |IcMore| **More Options** menu to the right of the necessary organization, click |IcConfig|, and then click **Import/Export** at the top right.
8. Click **Import file**.
9. In the **Import** dialog, click **Choose File** and select the downloaded file.

   .. image:: /user/img/system/configuration/import-export/import_dialog.png
      :alt: The Import dialog with the selected configuration file

10. Click **Validate** to check the file without applying it. You receive an email with the validation results.
11. If the validation is successful, click **Import file**. You receive an email when the import is complete.
12. On the configuration page, set the values of the settings that are not transferred. For the list of these settings, see :ref:`What Is Not Transferred <user-guide--organization-configuration--import-export--not-transferred>`.

.. _user-guide--organization-configuration--import-export--not-transferred:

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

To import or export organization configuration settings, you need the following permissions:

* The permission to edit organizations.
* For export --- The **Export Entity Records** :ref:`capability <admin-capabilities>`.
* For import --- The **Import Entity Records** :ref:`capability <admin-capabilities>`.

**Related Topics**

* :ref:`Global Configuration Settings <mc-system-configuration>`
* :ref:`Import and Export of Global Configuration Settings <user-guide--system-configuration--import-export>`
* :ref:`Data Import Concept Guide <concept-guide-data-import>`

.. toctree::
   :maxdepth: 1

   System Configuration <general-setup-org/index>
   Commerce <commerce/index>
   CRM <crm/index>

.. include:: /include/include-images.rst
   :start-after: begin