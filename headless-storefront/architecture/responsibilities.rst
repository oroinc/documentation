:title: Application Responsibilities | OroCommerce Headless Storefront

.. meta::
   :description: The place of each kind of change in a headless storefront solution, in OroCommerce or in the storefront application, the data kept by the storefront application, and the access checks

.. _dev-doc-headless-storefront-architecture-responsibilities:

Application Responsibilities
============================

This page explains how the responsibilities are divided between OroCommerce and the storefront application, and uses the Nuxt reference storefront as the example. For the separation of the two applications, see :ref:`System Boundaries <dev-doc-headless-storefront-overview-architecture-overview--boundaries>`.

The storefront application does not implement the commerce business logic. Prices, inventory, order processing, validation, and access control stay in OroCommerce, and the storefront application uses them through the Storefront API, embedded pages, and delegated pages.

Where to Make a Change
----------------------

.. list-table::
   :header-rows: 1
   :widths: 35 20 45

   * - Change
     - Where to make it
     - Details
   * - The layout, components, styles, routing, and user interactions of API-based pages
     - Storefront application
     - For the Nuxt reference storefront, see :ref:`Customization <dev-doc-headless-storefront-nuxt-storefront-customization>`.
   * - The commerce business logic, such as prices, inventory, order processing, and validation
     - OroCommerce
     - Configure or extend the OroCommerce feature. The storefront application gets the result through the Storefront API, embedded pages, and delegated pages.
   * - The data and operations provided by the Storefront API
     - OroCommerce
     - Extend the Storefront API, as described in :ref:`Storefront REST API <web-api--storefront>`. To use the new resources with typed methods, generate the SDK from the OpenAPI specification of your OroCommerce application (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`). The requests for this data and its display in the storefront are changed in the storefront application.
   * - The markup, styles, and scripts inside an embedded fragment
     - OroCommerce
     - Change the OroCommerce theme and the layout updates of the page. A layout update with the ``context["is_embedded_fragment"]`` condition applies only to fragment requests, so the built-in storefront page does not change. See :ref:`Customize Embedded Fragments <bundle-docs-commerce-storefront-embedded-bundle--extend>`.
   * - The page around an embedded fragment, the position of the fragment, and the handling of its links
     - Storefront application
     - See :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`.
   * - A new embedded page
     - Both
     - In OroCommerce, define a fragment for the page, unless one already exists (see :ref:`Create an Embedded Fragment <bundle-docs-commerce-storefront-embedded-bundle--embedded-fragment>`). In the storefront application, add a page that shows the fragment, at the same path as the OroCommerce page or with a ``navigate`` function that handles the links to it (see :ref:`Navigation <dev-doc-headless-storefront-architecture-embedded-pages--navigation>`).
   * - The checkout steps, the payment methods, and the shipping methods of delegated checkout
     - OroCommerce
     - The Nuxt reference storefront delegates checkout to OroCommerce. In a session opened with Session Transfer, the checkout uses an additional layout update (see :ref:`Checkout in Session Transfer Mode <bundle-docs-commerce-headless-storefront-bundle--checkout>`). The button that starts the checkout is part of the storefront application. A storefront with its own checkout pages uses the Checkout API instead.
   * - The return links and the logos on the checkout pages
     - OroCommerce back-office
     - Set the URLs and logos of the :ref:`headless application <back-office--integrations--headless-applications--create>`.
   * - Guest access to the Storefront API, guest shopping lists, and guest checkout
     - OroCommerce back-office
     - Select the options in the **System Configuration** section of the :ref:`headless application <back-office--integrations--headless-applications--create>`. The guest shopping list and guest checkout options also apply to the built-in storefront of the same website.
   * - The sign-in page
     - OroCommerce
     - The customer user signs in on the OroCommerce page ``/oauth2-token/authorize`` (see :ref:`Customer User Sign-In <dev-doc-headless-storefront-architecture-authentication-and-sessions--sign-in>`).
   * - The start of the sign-in, the OAuth 2.0 callback, and the storefront application sessions
     - Storefront application
     - See :ref:`Authentication and Sessions <dev-doc-headless-storefront-architecture-authentication-and-sessions>`.
   * - The server routes, the rendering of the storefront pages, and the caching of the storefront server
     - Storefront application
     - See :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>` and :ref:`Rendering and Caching <dev-doc-headless-storefront-architecture-rendering-and-caching>`.
   * - The translations of the user interface
     - Both
     - The storefront application translates the texts of its own pages. In the Nuxt reference storefront, they are in the ``i18n/locales`` directory. Embedded and delegated pages use the OroCommerce translations.
   * - Localized commerce data, such as product names and descriptions
     - OroCommerce
     - The Storefront API returns the values for the localization of the request.

Data Ownership and Storage
--------------------------

OroCommerce stores the commerce data, such as products, prices, inventory, customers, shopping lists, and orders. The storefront application reads and changes this data through the Storefront API, and embedded and delegated pages work with it in OroCommerce.

The Nuxt reference storefront does not have a commerce database. Its server stores the storefront application sessions with the OAuth 2.0 tokens, the state of sign-ins in progress, and the OroCommerce session cookies of embedded pages. For the storage locations, their lifetimes, and the storage driver, see :ref:`Session Storage and Cookies <dev-doc-headless-storefront-architecture-authentication-and-sessions--storage>`.

.. _dev-doc-headless-storefront-architecture-responsibilities--access-checks:

Access Checks
-------------

OroCommerce checks access to the commerce data and operations. It processes each Storefront API request, fragment request, and request of a delegated page for its customer user or guest, and applies their permissions, the visibility rules, and the configuration of the website. OroCommerce also checks the following:

* the access token or the OroCommerce storefront session of each request;
* the submitted data, with its business rules;
* the CSRF token of the forms and actions of embedded and delegated pages.

The storefront application is responsible for the security of its own server and data. The storefront server of the Nuxt reference storefront does the following:

* signs the session cookie, and keeps the OAuth 2.0 tokens and the OroCommerce session cookies on the server (see :ref:`Session Storage and Cookies <dev-doc-headless-storefront-architecture-authentication-and-sessions--storage>`);
* returns ``401 Unauthorized`` from the server routes with the ``protected: true`` route rule for a request without a session of a customer user (see :ref:`Route Rules <dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules>`);
* checks the CSRF token of ``POST``, ``PUT``, ``PATCH``, and ``DELETE`` requests from other sites (see :ref:`CSRF Protection <dev-doc-headless-storefront-architecture-authentication-and-sessions--csrf>`);
* forwards proxied requests only to the configured OroCommerce URL, and refuses cross-site requests to the proxy (see :ref:`Security <dev-doc-headless-storefront-architecture-embedded-pages--security>` on Embedded Storefront Pages).

Route Middleware
^^^^^^^^^^^^^^^^

The ``auth`` route middleware of the Nuxt reference storefront reads the ``oro_authenticated`` cookie and redirects a guest from a customer account page to the home page. The browser can change this cookie, so the middleware only controls the navigation and does not protect any data.

A changed ``oro_authenticated`` cookie does not give access to protected data. Without a session of a customer user, the protected server routes return ``401 Unauthorized``, OroCommerce rejects the Storefront API requests for protected resources, and embedded and delegated pages get the access checks of the OroCommerce storefront session.

.. include:: /include/include-links-dev.rst
   :start-after: begin
