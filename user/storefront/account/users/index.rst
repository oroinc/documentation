.. _frontstore-guide--users-roles:

Manage Users in the Storefront
==============================

This section provides information on how you can manage your organization users and roles, so they have the necessary level of access to the OroCommerce storefront capabilities.

The storefront user, role and permissions provide users with access to data and the ability to perform tasks based on their business responsibilities and the company guidelines. The ability to do this is crucial for both the buyer and the seller, as it helps support the various operations of their businesses. OroCommerce comes out of the box with the capabilities to allow buyers and sellers to specify the exact roles and permissions each user requires in order to do their job as efficiently as possible, eliminate mistakes and save money.

You can access the list of storefront users in the menu under your profile name on the top navigation bar.

.. image:: /user/img/storefront/users_roles/Users.png
   :alt: Navigation path to the Users section

You can view and edit existing users, or create new ones.

.. note:: Please note that the ability to edit your account information depends on the permissions that correspond to your role. These are defined by the administrator.

The Users grid shows the following data:

* First Name
* Last Name
* Email Address
* Enabled
* Confirmed
* Reset Password
* User Actions (View, Edit, Enable/Disable, Delete).

.. image:: /user/img/storefront/users_roles/users-actions.png
   :alt: Display the actions that a user can perform from the Users section

You also have the ability to:

1. Refresh |Refresh-SVG| the view table.
2. Reset |Reset-SVG| the view table to clear view table customization and return to default settings. Reset applies to all filters, records per page and sorting changes that you have made.
3. Manage |Columns-SVG| table settings to define which columns to show in the table.
4. Manage :ref:`filters <frontstore-guide--navigation-filters>` |Settings-SVG|.

Customer User View Page
-----------------------

The :ref:`Customer User <user-guide--customers--customer-users>` page has the name of the selected user in the page header.

.. image:: /user/img/storefront/users_roles/CustomerUser.png

The page has two sections:

* :ref:`Account Info <frontstore-guide--profile-account>`
* :ref:`Default Addresses <frontstore-guide--profile-default-addresses>`

Create a New User
-----------------

To create a new user, click **+Create User** at the top right of the page, next to the view table name.

If you want the new user to complete their own profile and choose their password, send them an invitation instead (available as of OroCommerce version 6.1.12).
See :ref:`Invite Customer Users <user-guide--customers--customer-user-invitations>` for instructions.

A form will emerge with the following data to provide:

* Customer
* Enabled checkbox
* Email Address
* Name Prefix
* First Name
* Middle Name
* Last Name
* Name Suffix
* Send Welcome Email checkbox
* Birthday
* Password
* Confirm Password
* Generate Password checkbox
* Roles: administrator/buyer checkboxes

.. image:: /user/img/storefront/users_roles/create-user.png


Manage Invitations
------------------

.. note:: Customer user invitations are available as of OroCommerce version 6.1.12.

The **Users** page lists the pending invitations that have not expired yet. An invitation link is valid for 24 hours by default.

Depending on your permissions, you can perform the following actions with an invitation:

* **Resend** --- Sends a new invitation email and extends the expiration date. The link in the previous email stops working.
* **Revoke** --- Cancels the invitation. The invitation link stops working.

When the invited user accepts the invitation, their customer user account is enabled and confirmed automatically. The account belongs to the customer account selected in the invitation and receives the selected roles.

.. image:: /user/img/storefront/sign_in/manage-invitations.png

.. include:: /include/include-svg.rst
   :start-after: begin
