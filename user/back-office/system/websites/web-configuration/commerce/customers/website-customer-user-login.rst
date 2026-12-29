:title: Configure Customer User Login Settings per Website in the OroCommerce Back-Office

.. meta::
   :description: Learn how to show single sign-on (SSO) buttons on the storefront OAuth2 login page of a website in the OroCommerce back-office.

.. _system--website--configuration--commerce--customers--customer-user-login:

Configure Customer User Login Settings per Website
==================================================

.. note:: The **Show SSO Sign-In on OAuth Login Page** option is available in the Enterprise edition as of OroCommerce version 7.0.6.

You can configure whether the storefront OAuth2 login page shows single sign-on (SSO) buttons :ref:`globally <sys-config--configuration--commerce--customers--customer-user-login>`, :ref:`per organization <system--user-mngm--organization--configuration--commerce--customers--customer-user-login>`, and per website. The website-level setting overrides the settings configured at the higher levels.

To change the default customer user login settings for a website:

1. Navigate to **System > Websites** in the main menu.
2. For the necessary website, hover over the |IcMore| **More Options** menu to the right of the necessary website and click |IcConfig| to start editing the configuration.
3. Select **Commerce > Customer > Customer User Login** in the menu to the left.

   .. note:: For faster navigation between the configuration menu sections, use :ref:`Quick Search <user-guide--system-configuration--quick-search>`.

4. In the **Customer User Login Form** section, clear the **Use Organization** checkbox and configure the following option:

   * **Show SSO Sign-In on OAuth Login Page** --- When this option is enabled, the storefront OAuth2 login page shows the same SSO buttons as the regular storefront login page. The option is disabled by default.

     .. note:: Starting with OroCommerce version 7.1, the storefront OAuth2 login page will always show the SSO buttons, and the **Show SSO Sign-In on OAuth Login Page** option will be removed.

5. Click **Save Settings**.

**Related Articles**

* :ref:`Configure Global Customer User Login Settings <sys-config--configuration--commerce--customers--customer-user-login>`
* :ref:`Configure Customer User Login Settings per Organization <system--user-mngm--organization--configuration--commerce--customers--customer-user-login>`

.. include:: /include/include-images.rst
   :start-after: begin
