.. _user-guide--customers--customer-users:
.. _user-guide--customers--create-customer-user:

Manage Customer Users in the Back-Office
========================================

.. hint:: This section is part of the :ref:`Customer Management <concept-guide-customers>` topic that provides a general understanding of accounts, contacts, customers, and customer hierarchy available in Oro applications.

:term:`Customer users <Customer User>` act on behalf of the company (i.e., customers in Oro context) and may have a limited set of permissions in OroCommerce, depending on their function in the customer organization.

In the main menu, navigate to **Customers > Customer Users** for customer management.

In the Customer Users section, you can:

* View, edit, and create new customer users.
* :ref:`Invite people to create their own customer user profiles
  <user-guide--customers--customer-user-invitations>` (available as of OroCommerce version 6.1.12).
* Select their roles in OroCommerce to define their level of permissions and access to the actions and data in the OroCommerce storefront.
* Manage customer user information (name, birthday, billing and shipping address, phone number, etc).
* View requests for quotes, quotes, sales orders, and shopping lists created by the customer user.
* View communication with the customer that happened using email, notes, or scheduled events.
* View additional information attached to customer user.
* Enable and disable the customer user.
* Reset the customer user password.
* Unlock the customer user locked out when the maximum number of login attempts is reached.
* Add OAuth applications

.. note:: You can delegate this function to the customer who will access user and role management in the OroCommerce storefront (see the :ref:`Delegating Users and Role Management to the Customer <user-guide--customers--customer-user-delegate>` section for more information).

Quick action buttons enable you to create a new address, order, and quote directly from the customer user view page. Click the button to open the required form for data input. The form can be displayed in a new browser tab, a popup dialog window, or replace the current page, :ref:`depending on its system configuration <doc-configuration-display-settings-quick-actions>`.

Alternatively, click **More Actions** at the top right and select the entity to be created from the customer user view page.

.. image:: /user/img/customers/customer_users/quick-buttons-customer-user.png
   :alt: Displaying the quick action buttons on the customer user view page


**Customer Account Confirmation**

Upon registration, a customer user receives an email confirmation request. Once they follow up with the requested action, their account is marked as confirmed.

.. image:: /user/img/customers/customer_users/CustomerUsers.png
   :alt: The list of confirmed accounts

Hover over the |IcMore| **More Options** menu to the right of the necessary customer user to perform the following actions:

* |IcBan| **Disable** a customer user.
* |IcView| **View** customer user details. Alternatively, click on the item to open its details page.
* |IcEdit| **Edit** customer user details.
* |Trash-SVG| **Delete** existing customer users.

Create a Customer User
----------------------

To create a new customer user:

#. Navigate to **Customers > Customer Users** in the main menu.

#. Click **Create Customer User**.

   .. image:: /user/img/customers/customer_users/CustomerUsersCreate.png
      :alt: The customer user creation form

#. Select the **Enabled** checkbox to enable the user to log into the system and to do their work within it upon creation.

#. Fill in the customer **Name** and other personal information.

#. Select a customer this user represents.

#. Select a parent customer if you are adding a subsidiary of the existing customer.

#. Assign a sales representative who will be assisting this customer user. By default, the customer sales representative applies to the customer user.

#. Select the **Generate Password** and **Send Welcome Email** checkboxes.

#. Select the website of customer user registration. While the customer user may have access to other websites within the same organization, the email notifications concerning their user account will point to this website. See :ref:`Managing Websites <user-guide--system-websites>` for more information.

#. Select a **Preferred Localization** for the customer user. This field is displayed if more than one :ref:`localization <sys--config--sysconfig--general-setup--localization>` is enabled for any of the websites of the current organization. If you change the website for the customer user, you will need to select a new preferred localization.

#. Add billing and shipping address as described in the :ref:`Address Book <user-guide--getting-started--address-book>` section.

#. In the **Roles** section, select the roles that should apply to the customer user. When several roles are selected, granted permissions are accumulated from all the assigned roles. See :ref:`Managing Customer User Roles <user-guide--customers--customer-user-roles>` for more information.

   .. important:: At least one role must be assigned if the **Enabled** checkbox is selected. Disabled customer users can be saved without roles, but you will need to assign roles to them later before enabling them.

#. Click **Save** at the top right.

.. _user-guide--customers--customer-users--consents:

View Accepted Consents
----------------------

When at least one consent to process personal data has been accepted by a customer user in the storefront, you can view this information in the dedicated **Consents** section on the page of a particular customer user under **Customers > Customer Users**.

 .. image:: /user/img/customers/customer_users/consents_section_customer_user_page.png
    :alt: View the Consents section of a customer user

You can read more information on consent management in the following related topics:

* :ref:`Configure Consents <configuration--guide--commerce--configuration--consents>`
* :ref:`Create Consents <user-guide--consents--create>`
* :ref:`Add a Consent Landing Page to a Web Catalog <user-guide--consents--add>`
* :ref:`View and Accept Consents in the Storefront <frontstore-guide--profile-consents>`
* :ref:`Revoke Consents <user-guide-activities-requests>`

.. _user-guide--customers--customer-user-delegate:

Delegate Account Management to a Customer User
----------------------------------------------

You may want to delegate some of the customer user management capabilities to the customer users with an administrator role by enabling *Account Management* permissions and capabilities. See the :ref:`Customer User Roles <user-guide--customers--customer-user-roles>` section for more information about permissions and capability management.

.. image:: /user/img/customers/customer_user_roles/CustomerUserRolesManageAccounts_cust.png
   :alt: The list of account management capabilities

.. _user-guide--customers--customer-user-impersonate:

Impersonate a Customer User
---------------------------

.. hint:: This feature is available in the Enterprise edition.

For troubleshooting purposes or to place orders on behalf of a customer user, you can use user impersonation to allow back-office users with the **Login as Customer User** :ref:`role capability <admin-capabilities>` to access and operate the OroCommerce storefront as if they were logged in as a specific customer user. Such back-office user is redirected to the website assigned to the customer user they are impersonating (i.e., the website where the customer user registered).

.. hint:: Before proceeding, make sure this feature is enabled in the system configuration :ref:`globally <system-configuration-user-impersonation>` or :ref:`per organization <organization-user-impersonation>`.

You can perform impersonation from the customer user grid or the selected customer's view page.

To impersonate a customer user from the customer user grid, hover over the |IcMore| **More Options** menu to the right of the selected customer user and click |IcImpersonation|.

.. image:: /user/img/customers/customer_user_roles/impersonate-customer-user-grid-icon.png
   :alt: Impersonating a customer user from the customer user grid

Click |IcImpersonation| **Log in as a User** at the top right to impersonate a customer user from the customer user view page.

.. image:: /user/img/system/user_management/user-impersonation-button.png
   :alt: Impersonating a customer user from the customer user view page

The storefront session in impersonation mode opens in a new browser tab.

The name of the back-office user who impersonates the customer user is displayed in :ref:`Data Audit <user-guide-data-audit>` and in :ref:`Customer User Login Attempts <user-guide--customers--customer-login-attempts>` (available as of OroCommerce version 6.1.12).

.. image:: /user/img/customers/customer_user_roles/impersonation-mode.png
   :alt: Impersonation mode in the storefront

To exit impersonation mode, click **Log out** in the blue banner.

.. note:: If a back-office user placed an order on behalf of the customer user, this will be reflected on the order view page in the storefront with the following note: *This order was created on your behalf by a member of our staff.*

          .. image:: /user/img/storefront/orders/order-impersonated.png
             :alt: An order view page with a note saying "This order was created on your behalf by a member of our staff".

          In the back-office you can view who created the order on the order view page and in the grid.

          .. image:: /user/img/customers/customer_users/created-by.png

.. _user-guide--customers--customer-user-reset-password:

Reset User Passwords
--------------------

An administrator can request the customer user to change their password by clicking the |IcPassReset| **Reset Password** button on the customer user's profile page:

.. image:: /user/img/customers/customer_users/customer-user-reset-password-button.png

A customer user will receive an email with the link to update their password.

.. image:: /user/img/customers/customer_users/customer_user_reset_password.png

When resetting their password, users can only log into the application once their password is changed, in which case their password status changes to **Reset** in the back-office. The status switches to **Active** as soon as the customer user changes the password.

.. image:: /user/img/customers/customer_users/customer_user_password_reset.png

Alternatively, you can reset the password for a specific customer user from the grid of all customer users. For this, hover over the ellipsis menu at the end of the row of the selected customer user, and click **Reset Password**.

.. image:: /user/img/customers/customer_users/customer_user_reset_password_from_grid.png

The same functionality is available for the storefront administrators.

You can change the contents of the password change email by updating the **customer_user_force_reset_password** :ref:`email template <user-guide-using-emails-create-template>` of the Customer User entity.

The link in the email will have a refresh token to enable password change for a customer user. By default, this token and the reset password link in the email are valid for 24 hours from the moment the reset request is thrown.

An administrator can change this ttl in the :ref:`configuration of the Customer bundle <yaml-bundles-configuration-reset-password>`.

.. _user-guide--customers--customer-users--oauth:

Add OAuth Applications from a Customer User's Page
--------------------------------------------------

Oro applications support OAuth 2.0 credentials authorization grant type to enable connection of third-party applications to the web API. To connect a third-party application, you need to add it and configure its pre-generated credentials in the back-office of your Oro application. These credentials are managed on user level which enables generation of different credentials for various applications across multiple organizations (the multi-org functionality is only available in the Enterprise edition).

Starting Conditions
^^^^^^^^^^^^^^^^^^^

To be able to create an OAuth application, make sure that you generate private and public encryption keys and add them to the /var directory of the installed Oro application. Although the path to the keys is predefined, you can change it by providing your custom location in the *config.yml* file.

.. note:: If no keys are found, the following warning message will be displayed in the back-office:

          *OAuth authorization is not available as encryption keys configuration was not complete. Please contact your administrator.*

Add an Application
^^^^^^^^^^^^^^^^^^

To add a new OAuth application for a customer user in the back-office:

1. Navigate to **Customers > Customer Users** in the main menu.
2. Click on the name of your selected customer user to open their details page.
3. In the **OAuth Applications** section, click **Add Application** and provide the following details in the pop-up dialog:

   * **Organization** --- If you are adding an application within the organization with *global* access, you can select which other available organization to add the application to.
   * **Application Name** --- Provide a meaningful name for the application you are adding.
   * **Active** --- Select the **Active** checkbox to activate the new application.
   * **Support all APIs** --- Select whether the client should support all available API types. If disabled, the *Supported APIs* filed appears with a list of API types for the user to select the required one.
   * **Supported APIs** --- The field appears when the *Support all APIs* field is disabled. Select the API type that the client should support, for example JSON:API, Email Addon, SCIM, etc.

.. image:: /user/img/customers/customer_users/customer-user-oauth-details-page.png

4. Click **Create**.

A corresponding notification is sent to the user's primary email address, the owner of the OAuth application. You can change the default recipient, localization, or email content if needed by updating the :ref:`OAuth email templates <user-guide-using-emails-create-template>` and the related :ref:`notification rule <user-guide-using-emails-notifications>` set out of the box in the system configuration.

Once the application is created, you are provided with a Client ID and a Client Secret. Click on the |IcCopy| icon to copy the credentials to the clipboard.

.. image:: /user/img/getting_started/user_menu/oauth/oauth_credentials.png
   :alt: OAuth credentials

.. important:: For security reasons, the Client Secret is displayed only once, immediately after you have created a new application. You cannot view the Client Secret anywhere in the application once you close this dialog, so make sure you save it somewhere safe to access it later.

You can add as many applications as you need for any of your existing organizations. All added applications are displayed in the grid; you can filter them by name, organization, and status.

.. hint:: Use the |IcMore| **More Options** menu to edit, deactivate or delete an application.

          .. image:: /user/img/getting_started/user_menu/oauth/manage_oauth_application.png
             :alt: Manage auth applications

Use the generated Client ID and Client Secret to retrieve an access token to connect to your Oro application.

.. note::

    * To create an OAuth application under **Customers > Customer Users** in the back-office, see :ref:`Add a Customer User oAuth application <user-guide-add-oauth-to-user>`.
    * To add an oAuth application to a user via **My User Menu** in the back-office, see :ref:`Add OAuth applications to your profile <user-guide-my-profile-oauth>`.
    * To add an OAuth application to a back-office user under **System > User Management > Users**, see :ref:`Add OAuth Applications to a Back-Office User <user-guide-add-oauth-to-user>`.
    * To add an oAuth application under **System > User Management > OAuth Applications**, see :ref:`Configure OAuth Applications for Users in the Back-Office <oauth-applications>`.


**Related Articles**

* :ref:`Password Change Policy <user-guide--customers--customer-user-password-change-policy>`
* :ref:`Password History Policy <configuration--guide--commerce--configuration--customer-user-password-change-policy>`


.. include:: /include/include-images.rst
   :start-after: begin

.. include:: /include/include-svg.rst
   :start-after: begin


.. include:: /include/include-links-user.rst
   :start-after: begin

.. toctree::

   Customer User Invitations <invitations>
   export
   import
