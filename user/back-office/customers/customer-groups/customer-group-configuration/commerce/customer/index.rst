.. _user-guide--customer-groups--customer-users--settings:

Configure Customer User Settings per Customer Group
===================================================

You can configure customer user invitations :ref:`globally <sys-config--configuration--commerce--customers--customer-users>` and per :ref:`organization <system--user-mngm--organization--configuration--commerce--customers--customer-users>`, :ref:`website <system--website--configuration--commerce--customers--customer-users>`, customer group, and :ref:`customer <user-guide--customers--customer-users--settings>`. The customer group setting overrides the global, organization, and website settings and applies to all customers in the group unless it is overridden per customer.

To configure customer user settings per customer group:

1. Navigate to **Customers > Customer Groups** in the main menu.
2. For the necessary customer group, hover over the |IcMore| **More Options** menu to the right of the necessary customer group and click the |IcConfig| **Configuration** icon to start editing the configuration.
3. Select **Commerce > Customer > Customer Users** in the menu to the left.

   .. note::
       For faster navigation between the configuration menu sections, use :ref:`Quick Search <user-guide--system-configuration--quick-search>`.

4. In the **Customer User Invitations** section, clear the **Use Website** checkbox and configure the following option:

   * **Enable Customer User Invitations** (available as of OroCommerce version 6.1.12) --- Enables/disables :ref:`customer user invitations <user-guide--customers--customer-user-invitations>` for the customers in the group in the back-office and the storefront. When invitations are disabled, the invitation pages and actions are hidden. Disabled by default.

5. Click **Save Settings**.

**Related Topics**

* :ref:`Manage Customer User Invitations in the Back-Office <user-guide--customers--customer-user-invitations>`
* :ref:`Invite a User in the Storefront <frontstore-guide--users-roles--invite-user>`

.. include:: /include/include-images.rst
   :start-after: begin

.. include:: /include/include-svg.rst
   :start-after: begin