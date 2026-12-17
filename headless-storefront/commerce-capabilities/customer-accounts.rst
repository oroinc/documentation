:title: Customer Account Management | OroCommerce Headless Storefront

.. meta::
   :description: Storefront API resources for customers, customer users, customer user roles, and address books, and the customer account pages of the Nuxt reference storefront

.. _dev-doc-headless-storefront-commerce-capabilities-customer-accounts:

Customer Account Management
===========================

This page describes the account features of a signed-in customer user in a headless storefront: the profile, the customer users and roles of the customer, and the address books. The Nuxt reference storefront shows these pages as embedded pages, and the Storefront API has resources for most of them.

OroCommerce Concepts
--------------------

A customer represents a company that buys from the OroCommerce website. Customer users sign in to the storefront and act on behalf of their customer. The roles of a customer user define the permissions of the customer user, for example, the permission to manage other customer users of the customer. Customers and customer users have their own address books. For the details, see :ref:`Customer Management Concept Guide <concept-guide-customers>`, :ref:`Customer Permissions Concept Guide <concept-guide-customers-permissions>`, and :ref:`Manage Customer Users in the Back-Office <user-guide--customers--customer-users>`.

The sign-in and the sign-out of customer users are described in :ref:`Authentication and Sessions <dev-doc-headless-storefront-architecture-authentication-and-sessions>`.

The Storefront API does not have a resource for the registration of new customer users, and the reference storefront does not have a registration page. The ``customerusers`` resource creates customer users only for a signed-in customer user with the permission to create them. Customer users register on the registration page of the OroCommerce storefront (see :ref:`Create Account in the Storefront <frontstore-guide--getting-started-overview-create-account>`). The sign-in page shown during a storefront OAuth 2.0 authorization does not link to the registration page.

API Resources and Permissions
-----------------------------

The Storefront API has the following resources for customer accounts:

.. list-table::
   :header-rows: 1
   :widths: 25 20 55

   * - Resource
     - Operations
     - Data
   * - ``customerusers``
     - Get, list, create, update, delete
     - The customer users of the customer, with their roles, customer, and addresses. The ``password`` field is available only when a customer user is created.
   * - ``customers``
     - Get, list
     - The customer and its parent and child customers, with the customer group, the customer users, and the addresses.
   * - ``customeruserroles``
     - Get, list
     - The roles that can be assigned to customer users.
   * - ``customeraddresses``
     - Get, list, create, update, delete
     - The addresses of the customer. The ``types`` field contains the address types, such as billing and shipping, each with a flag for the default address of this type.
   * - ``customeruseraddresses``
     - Get, list, create, update, delete
     - The addresses of a customer user, with the same ``types`` field.
   * - ``customergroups``
     - Get, list
     - The customer groups.
   * - ``countries``, ``regions``, ``addresstypes``
     - Get, list
     - The values for the address forms.

The ID ``mine`` identifies the current customer user in the ``customerusers`` resource, and the customer of the current customer user in the ``customers`` resource. For example, ``GET /api/customerusers/mine`` returns the signed-in customer user. For the fields and filters of each resource, see the :ref:`API sandbox <web-services-api--sandbox>` at ``https://<hostname>/api/doc``.

OroCommerce checks the permissions of the roles of the customer user for each request. The access level of a permission, such as **User**, **Department**, or **Corporate**, sets the range of records available to the customer user. A customer user can update their own record, for example, through ``mine``, with the **Update User Profile** permission, without the permission to edit customer users. Without the permission to edit customer users, such an update cannot change the roles of the customer user.

The email address of a customer user is also the username. So when an update changes the email address, OroCommerce deletes all OAuth 2.0 access tokens and refresh tokens of the customer user, and the next request with the old access token returns ``401 Unauthorized``. The customer user then signs in again with the new email address.

A guest cannot use these resources, except for ``countries``, ``regions``, and ``addresstypes``. The API returns ``403 Forbidden`` for a request with an access token of a customer visitor, and ``401 Unauthorized`` for a request without an access token, even when the **Enable Guest Storefront API** option is selected.

Reference Storefront Implementation
-----------------------------------

The Nuxt reference storefront shows the customer account pages as embedded pages. OroCommerce renders their forms, datagrids, and actions, so the reference storefront uses the permissions and the validation of the built-in storefront for these pages:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Path
     - Page
   * - ``/customer/user/dashboard``
     - The customer user dashboard.
   * - ``/customer/profile``, ``/customer/profile/update``, ``/customer/profile/update/email``, ``/customer/profile/update/password``
     - The profile of the customer user, and the forms that change the profile, the email address, and the password.
   * - ``/customer/user``, ``/customer/user/create``, ``/customer/user/view/<id>``, ``/customer/user/update/<id>``
     - The customer users of the customer.
   * - ``/customer/roles``, ``/customer/roles/create``, ``/customer/roles/view/<id>``, ``/customer/roles/update/<id>``
     - The customer user roles.
   * - ``/customer/user/address``
     - The address book of the customer and of the customer user.
   * - ``/customer/user/address/customer/<customer ID>/create``, ``/customer/user/address/customer/<customer ID>/update/<id>``
     - The forms of a customer address.
   * - ``/customer/user/address/<customer user ID>/address-create``, ``/customer/user/address/<customer user ID>/address/<id>/update``
     - The forms of a customer user address.

These pages use the ``customer`` layout and the ``auth`` route middleware (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`). The middleware redirects a guest to the home page, and only controls the navigation. OroCommerce checks the access to the data when it renders the fragments and processes the actions of the pages (see :ref:`Access Checks <dev-doc-headless-storefront-architecture-responsibilities--access-checks>`). The page files are in the ``app/pages/customer/`` directory of the layer, and each page shows one embedded fragment, for example, ``embedded_customer_users`` on ``/customer/user``.

The customer account menu comes from a storefront menu of OroCommerce (see :ref:`Navigation <dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation--navigation>` in Product Catalog, Search, and Navigation).

The header shows the name of the signed-in customer user. The ``OroCustomerUser`` component loads it from the ``GET /api/customerusers/mine`` server route, which has the ``protected: true`` route rule. The same component shows the sign-in button to guests.

API-Based Implementation
------------------------

To build a customer account page with the Storefront API, use the ``CustomerusersApi``, ``CustomersApi``, ``CustomeruserrolesApi``, ``CustomeraddressesApi``, and ``CustomeruseraddressesApi`` classes of the SDK with the access token of the customer user (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`). Use a project-specific SDK generated with the ``customers``, ``customeruserroles``, ``customeraddresses``, and ``customeruseraddresses`` resources (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

The following example loads the current customer user with the roles and changes the first name:

.. code-block:: typescript

    import {
        CustomerusersApi,
        type CustomerusersModelNormalized,
    } from '@oroinc-enterprise/storefront-json-api-sdk';

    const customerUsersApi = new CustomerusersApi(config);

    const customerUser = await customerUsersApi.customerusersIdGet({
        id: 'mine' as unknown as number,
        include: 'userRoles',
    }) as CustomerusersModelNormalized;

    await customerUsersApi.customerusersIdPatch({
        id: 'mine' as unknown as number,
        firstName: 'Amanda',
    });

The generated methods type the ``id`` parameter as a number, although the API also accepts ``mine``. So the code passes ``mine`` with a type assertion, as the ``/api/customerusers/<id>`` server route of the reference storefront does. For the flat request objects of the update methods, see :ref:`Create and Update Resources <dev-doc-headless-storefront-sdk-api-client--create-update>`.

The following example loads the customer of the current customer user and its shipping addresses:

.. code-block:: typescript

    import {
        CustomeraddressesApi,
        CustomersApi,
        type CustomeraddressesCollectionModelNormalized,
        type CustomersModelNormalized,
    } from '@oroinc-enterprise/storefront-json-api-sdk';

    const customer = await new CustomersApi(config).customersIdGet({
        id: 'mine' as unknown as number,
    }) as CustomersModelNormalized;

    const addresses = await new CustomeraddressesApi(config).customeraddressesGet({
        filterAddressType: 'shipping',
    }) as CustomeraddressesCollectionModelNormalized;

The ``customeraddresses`` resource returns the addresses of the customer, and ``customeruseraddresses`` the addresses of customer users. The ``types`` field of an address marks the default billing and shipping addresses.

The following table shows the Storefront API support for each account feature:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Feature
     - Storefront API
   * - View and update the profile of the current customer user
     - ``customerusers`` with ``mine``
   * - Create, update, and delete customer users, and assign roles to them
     - ``customerusers``, with the ``userRoles`` relationship
   * - Create and change customer user roles
     - Not supported, ``customeruserroles`` is read-only
   * - Manage the addresses of the customer and of customer users
     - ``customeraddresses`` and ``customeruseraddresses``
   * - Change the password
     - Not supported, the ``password`` field is available only when a customer user is created
   * - Register a new customer user
     - Not supported

For the features not supported by the Storefront API, use the embedded pages of the reference storefront or the built-in storefront.

Embedded or Delegated Pages
---------------------------

All customer account pages of the reference storefront are embedded pages. To show another OroCommerce page of the customer account, such as a page added by an extension, define an embedded fragment for it and add a storefront page at the same path (see :ref:`Add an Embedded Storefront Page <dev-doc-headless-storefront-architecture-embedded-pages--add>`). Also add the page to the customer account menu in OroCommerce, if the menu must show it.

Customization
-------------

The content of the embedded pages comes from OroCommerce. To change their fields, datagrids, and forms, customize the embedded fragments in OroCommerce (see :ref:`Customize Embedded Fragments <bundle-docs-commerce-storefront-embedded-bundle--extend>`). To change the page around a fragment, replace the page file in your application.

To add fields of customers, customer users, or addresses to the Storefront API, configure them in OroCommerce (see :ref:`Storefront REST API <web-api--storefront>`), and generate a project-specific SDK (see :ref:`Connect to a Customized OroCommerce Application <dev-doc-headless-storefront-how-to-connect-to-customized-orocommerce>`).

Limitations
-----------

The Storefront API has the following limitations for customer accounts:

* the ``customers`` and ``customeruserroles`` resources are read-only;
* the ``password`` field of ``customerusers`` is available only when a customer user is created, so a customer user cannot change the password through the API;
* the ``enabled`` and ``confirmed`` fields are read-only, and a new customer user is enabled and confirmed.

Common Errors
-------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Error
     - Cause
   * - ``403 Forbidden``, ``access denied exception``, ``No access to this type of entities.``
     - The roles of the customer user do not allow the operation, for example, an update of a customer user without the permission to edit customer users.
   * - ``403 Forbidden``, ``The delete operation is forbidden. Reason: self delete.``
     - A customer user tried to delete their own record.
   * - ``400 Bad Request``, ``unchangeable field constraint``, ``This field cannot be changed once set.``
     - A customer user with the **Update User Profile** permission, and without the permission to edit customer users, tried to change their own roles.
   * - ``403 Forbidden``
     - A guest with an access token of a customer visitor requested a customer account resource.
   * - ``401 Unauthorized``
     - The ``/api/customerusers/<id>`` server route of the reference storefront received a request without a session of a customer user.

.. include:: /include/include-links-dev.rst
   :start-after: begin
