:title: Architecture Overview | OroCommerce Headless Storefront

.. meta::
   :description: The architecture of a headless storefront with a storefront server, its components and their responsibilities, the connection to OroCommerce, embedded storefront pages, delegated checkout, and the system boundaries

.. _dev-doc-headless-storefront-overview-architecture-overview:

Architecture Overview
=====================

This page describes the headless storefront architecture used by the Nuxt reference storefront. In this architecture, the browser communicates with the storefront server. The storefront server integrates with OroCommerce through the :ref:`Storefront API <web-services-api--storefront-api>` and other interfaces of OroCommerce.

A storefront application can provide a commerce feature in the following ways:

* implement its own pages with the Storefront API;
* show storefront pages rendered by OroCommerce as :ref:`embedded storefront pages <dev-doc-headless-storefront-overview-architecture-overview--embedded>`;
* delegate the feature to OroCommerce and redirect the browser to the OroCommerce page, for example, for :ref:`checkout <dev-doc-headless-storefront-overview-architecture-overview--checkout>`.

.. image:: /img/headless-storefront/headless-architecture.png
   :alt: The browser communicates with the storefront server over HTTPS. The storefront server sends Storefront API requests, OAuth 2.0 and Session Transfer requests, and embedded page requests to OroCommerce. The browser is redirected to the checkout page in OroCommerce. Optionally, the browser can send API requests directly to the Storefront API, which requires CORS. The Nuxt reference storefront does not use this option. Merchants use the OroCommerce back-office.

Other architectures are also possible. For example, a client-side storefront application can send requests to the Storefront API directly from the browser (see `Requests to the Storefront API`_).

Components and Responsibilities
-------------------------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Component
     - Responsibilities
   * - Browser
     - Displays the storefront pages, executes the client-side code of the storefront application, handles user interactions, and communicates with the storefront server. For delegated pages, such as checkout, the browser opens the OroCommerce pages directly.
   * - Storefront server
     - Handles server-side rendering, routing, and session management. Sends the Storefront API requests and the embedded page requests to OroCommerce.
   * - OroCommerce
     - Provides the Storefront API, executes the business logic, manages the commerce data, issues OAuth 2.0 access tokens, and opens storefront sessions through Session Transfer. Renders the embedded pages and the delegated pages, such as checkout. Provides the back-office, where merchants manage their commerce operations.

The client-side code in the browser and the server-side code on the storefront server belong to one storefront application. The storefront application is a project-specific codebase, developed and deployed separately from OroCommerce.

Connection to OroCommerce
-------------------------

The Nuxt reference storefront connects to OroCommerce as a :ref:`headless application <back-office--integrations--headless-applications>`. An administrator creates the headless application in the back-office. It defines the OAuth 2.0 client credentials of the storefront, its website, its URLs, and its guest access settings.

A custom storefront can also connect as a headless application. Other clients of the Storefront API can use :ref:`OAuth applications created for customer users <customer-user-oauth-app>`, which support the authorization code, client credentials, and password grant types.


.. _dev-doc-headless-storefront-overview-architecture-overview--api-requests:

Requests to the Storefront API
------------------------------

A storefront application can send requests to the Storefront API from its server, from the browser, or both.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Requests sent from
     - Considerations
   * - Storefront server
     - The storefront server keeps the OAuth 2.0 client credentials and the access tokens, so the browser does not receive them, except for the access token of a guest in the sign-in URL.
   * - Browser
     - Authenticated requests require an authentication flow for public clients, such as the authorization code grant type with PKCE. Do not put the client secret of a confidential OAuth application into the client-side code. Cross-origin requests require a :ref:`CORS configuration <api-cors-config>`.
   * - Both
     - Requires a strategy for authentication, for the handling of access tokens, and for the choice of requests sent directly from the browser.

The Nuxt reference storefront sends the API requests from its server, through Nuxt server routes. It keeps the OAuth 2.0 client secret and the access tokens on the server. The storefront server identifies the storefront application session of a browser by a session cookie. The browser does not receive the OAuth 2.0 tokens, except for the access token of a guest in the sign-in URL (see :ref:`Customer User Sign-In <dev-doc-headless-storefront-architecture-authentication-and-sessions--sign-in>`).

.. _dev-doc-headless-storefront-overview-architecture-overview--embedded:

Embedded Storefront Pages
-------------------------

A headless storefront can show storefront pages rendered by OroCommerce, so it does not need to implement these pages with the Storefront API.

For an embedded page, OroCommerce returns an embedded fragment: a JSON response with the HTML markup of the page blocks, the URLs of the theme stylesheets, and the URL of a JavaScript runtime. The storefront application inserts the markup into its own page, without an iframe. The JavaScript runtime starts the page components of the fragment and handles its forms and actions.

Embedded pages need an OroCommerce storefront session, which is separate from the storefront application session. The storefront server opens this session with :ref:`Session Transfer <bundle-docs-platform-oauth2-server-bundle--session-transfer>`: it exchanges the OAuth 2.0 access token of the customer user or the guest for a storefront session in OroCommerce. The storefront server keeps the session cookie of OroCommerce. It uses this cookie to forward the fragment requests, and the AJAX requests sent from the fragments, to OroCommerce.

Embedded pages are customized in OroCommerce, with the OroCommerce theme and layout system. The OroCommerce theme provides their markup, styles, and JavaScript. To make another storefront page available as an embedded page, or to change an existing one, see :ref:`OroStorefrontEmbeddedBundle <bundle-docs-commerce-storefront-embedded-bundle>`.

The Nuxt reference storefront uses embedded pages for shopping lists and for the customer account pages, such as orders, quotes, requests for quote, invoices, recurring orders, customer users, roles, addresses, and the customer user profile. It implements the product listings, product details, and landing pages with the Storefront API, and delegates checkout and invoice payment to OroCommerce. For how the storefront shows embedded pages, see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>` in the Architecture section.

.. _dev-doc-headless-storefront-overview-architecture-overview--checkout:

Checkout in OroCommerce
-----------------------

A headless storefront can delegate checkout to OroCommerce:

#. The storefront creates a checkout through the :ref:`Checkout API <bundle-docs-commerce-checkout-bundle--checkout-api>`.
#. The storefront requests a Session Transfer token from OroCommerce, with the checkout page as the target route, and redirects the browser to the Session Transfer endpoint of OroCommerce.
#. OroCommerce opens a storefront session for the browser and redirects it to the checkout page.

For checkout, the browser keeps the OroCommerce session cookie, not the storefront server as for embedded pages.

In a session opened with :ref:`Session Transfer <bundle-docs-platform-oauth2-server-bundle--session-transfer>`, OroCommerce renders the checkout page without the storefront navigation and menus. The checkout page has a link back to the storefront and uses the logo of the headless application. After the order is placed, the order confirmation page has a link to the storefront and, if the headless application has an order view URL, a link to the order page in the storefront. For details, see :ref:`Checkout in Session Transfer Mode <bundle-docs-commerce-headless-storefront-bundle--checkout>`.


.. _dev-doc-headless-storefront-overview-architecture-overview--boundaries:

System Boundaries
-----------------

The storefront application integrates with OroCommerce through the interfaces of OroCommerce: the Storefront API, the OAuth 2.0 endpoints, Session Transfer, and the embedded fragment endpoints. The storefront application does not access the OroCommerce database or the OroCommerce application code. So the storefront application and OroCommerce can be developed and upgraded separately, as long as the storefront application stays compatible with the OroCommerce interfaces that it uses.

To make custom backend data and operations available to the pages implemented in the storefront application, extend the Storefront API. Embedded and delegated pages are customized in OroCommerce.

For the technical details, such as request flows, authentication, rendering, and deployment, see the :ref:`Architecture <dev-doc-headless-storefront-architecture>` section.
