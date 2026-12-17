:title: Implement Core Commerce Flows | OroCommerce Headless Storefront

.. meta::
   :description: The flow of a customer user or a guest through a storefront of your own, from the product search to the shopping list, the checkout delegated to OroCommerce through Session Transfer, and the order page

.. _dev-doc-headless-storefront-build-your-own-implement-commerce-flows:

Implement Core Commerce Flows
=============================

A purchase in the storefront uses several features in a row: the product search, the shopping list, the sign-in, the checkout, and the order page. This page describes how to connect these features into one purchase flow in a storefront of your own, the same as in the Nuxt reference storefront, with the checkout delegated to OroCommerce. For the API resources and the implementation of each feature, see the pages of the :ref:`Commerce Capabilities <dev-doc-headless-storefront-commerce-capabilities>` section.

Prerequisites
-------------

The purchase flow on this page needs the following:

* the sign-in and the guest sessions on the storefront server (see :ref:`Implement Authentication <dev-doc-headless-storefront-build-your-own-implement-authentication>`);
* the **Session Transfer Allowed** option of the headless application, for the delegated checkout;
* the **Enable Guest Shopping List** option of the headless application, if guests add products to a shopping list, and the **Enable Guest Checkout** option, if guests place orders;
* the **Order View URL** of the headless application, if the order confirmation page links to the order page of your storefront.

For the options of the headless application, see :ref:`Configure Headless Applications in the Back-Office <back-office--integrations--headless-applications--create>`.

From the Product Search to the Order
------------------------------------

.. list-table::
   :header-rows: 1
   :widths: 5 25 45 25

   * - #
     - Step
     - Description
     - Feature
   * - 1
     - Find a product
     - Requests the product search results and the product details from the Storefront API (``productsearch`` and ``products`` resources). For a guest, the requests do not need an access token if the **Enable Guest Storefront API** option is selected.
     - :ref:`Product Catalog, Search, and Navigation <dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation>`, :ref:`Pricing and Inventory <dev-doc-headless-storefront-commerce-capabilities-pricing-and-inventory>`
   * - 2
     - Add the product to a shopping list
     - Adds a shopping list item with the access token of the customer user or the guest (``shoppinglistitems`` resource). A guest needs a guest session with an access token of a customer visitor.
     - :ref:`Shopping Lists <dev-doc-headless-storefront-commerce-capabilities-shopping-lists>`
   * - 3
     - Sign in, optionally
     - Passes the access token of the guest in the sign-in URL, so that OroCommerce transfers the shopping list of the guest to the customer user.
     - :ref:`Implement Authentication <dev-doc-headless-storefront-build-your-own-implement-authentication>`
   * - 4
     - Start the checkout
     - Creates a checkout from the shopping list with ``POST /api/shoppinglists/{id}/checkout``. If a checkout already exists for the shopping list, OroCommerce returns this checkout instead. The response is the checkout resource with its ID.
     - :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>`
   * - 5
     - Open the checkout in OroCommerce
     - Requests a Session Transfer consume URL on the storefront server, with the ``oro_checkout_frontend_checkout`` target route and the checkout ID as the ``id`` route parameter, and opens the consume URL in the browser. The customer user or the guest then goes through the checkout pages of OroCommerce and places the order.
     - :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>`
   * - 6
     - Show the order
     - Shows the order on the page set in the **Order View URL** of the headless application. The order confirmation page of OroCommerce links to this page.
     - :ref:`Orders <dev-doc-headless-storefront-commerce-capabilities-orders>`

.. image:: /img/headless-storefront/byo-commerce-flow.png
   :alt: The browser requests the search page from the storefront server, which gets the products from the productsearch and products resources of the Storefront API. The storefront server adds a shopping list item with the access token of the customer user or of a guest session. Optionally, the browser opens the OroCommerce sign-in page with the guest access token in the sign-in URL, returns to the storefront callback with an authorization code, and the storefront server requests the tokens, and OroCommerce transfers the shopping list of the guest to the customer user. The storefront server creates a checkout with POST /api/shoppinglists/<id>/checkout, requests a Session Transfer token for the oro_checkout_frontend_checkout route, and returns the consume URL. The browser opens the consume URL and goes through the checkout pages of OroCommerce. The order confirmation page links to the Order View URL, where the storefront server shows the order from the orders resource.

The steps differ in the following cases:

* a signed-in customer user uses the session of the customer user in all steps and skips step 3;
* a guest uses a guest session in steps 2, 4, and 5, skips step 3, and needs the **Enable Guest Checkout** option for the checkout;
* a guest who signs in at step 3 continues from step 4 as a customer user, with the shopping list transferred from the guest.

Guest Shopping Lists and Sign-In
--------------------------------

A guest can search products and open product pages without a session. The storefront server opens a guest session before the first shopping list request of a guest, because OroCommerce stores the guest shopping list for the customer visitor of an access token (see :ref:`Guest Sessions <dev-doc-headless-storefront-build-your-own-implement-authentication--guest-sessions>`). The Nuxt reference storefront opens a guest session on the shopping list endpoints, on the endpoints of embedded pages, and on the Session Transfer endpoint.

The headless application saves its guest options as the system configuration settings of its website (see "System Configuration Settings" in :ref:`OroHeadlessStorefrontBundle <bundle-docs-commerce-headless-storefront-bundle>`). So these options also apply to the built-in storefront of the same website.

To keep the shopping list of a guest after the sign-in, pass the access token of the guest session to ``getAuthLoginLink()`` (see :ref:`Authorization and Logout URLs <dev-doc-headless-storefront-sdk-authentication--urls>`). OroCommerce then transfers the first shopping list of the guest to the customer user.

After the sign-in, load the shopping lists and the prices again with the session of the customer user, because the customer user can have other shopping lists and other prices than the guest. The reference storefront clears its shopping list state and loads it again when the signed-in state changes (see :ref:`Shared Client-Side State <dev-doc-headless-storefront-architecture-data-fetching--state>`).

Delegated Checkout
------------------

The storefront creates the checkout through the Storefront API and lets OroCommerce render the checkout pages. For a guest, OroCommerce supports a checkout only from a shopping list (see :ref:`Storefront Checkout API Guide <bundle-docs-commerce-checkout-bundle--checkout-api>`).

To open the checkout for a shopping list, the storefront does the following:

#. Creates the checkout with the ``checkout`` subresource of the shopping list. OroCommerce creates the checkout from the shopping list stored in OroCommerce. If a checkout already exists for the shopping list, OroCommerce returns it, and the ``actualize`` option of the request updates it with the latest changes of the shopping list.
#. Requests a Session Transfer consume URL from the storefront server, with the ``oro_checkout_frontend_checkout`` target route and the checkout ID as the ``id`` route parameter.
#. Opens the consume URL in the browser. OroCommerce opens the OroCommerce storefront session of the browser and shows the checkout page.

The Nuxt reference storefront implements these steps with a server route, a storefront page, and a route middleware. The shopping list widget in the header, shown only to guests, sends ``POST /api/shoppinglists/<shopping list ID>/checkout`` to the storefront server. The server route creates the checkout with the ``actualize`` option set to ``true`` by default. The widget then opens the ``/customer/checkout/<checkout ID>`` page of the storefront, and the route middleware of this page requests the consume URL and opens it. This intermediate page is a choice of the reference storefront, not a requirement. Signed-in customer users start the checkout on the embedded shopping list page.

For the requests, see :ref:`Delegated Checkout <dev-doc-headless-storefront-architecture-request-flow--delegated>` in Request Flows. For the Session Transfer endpoint, see :ref:`Session Transfer <dev-doc-headless-storefront-build-your-own-implement-authentication--session-transfer>` on Implement Authentication.

In a session opened with Session Transfer, the checkout pages do not have the storefront navigation and menus. The **Back to shopping** link and the logo open the **Checkout Return URL** of the headless application, or its **Application URL** when the return URL is empty (see :ref:`Checkout in Session Transfer Mode <bundle-docs-commerce-headless-storefront-bundle--checkout>`). The checkout steps, the payment methods, and the shipping methods are configured and customized in OroCommerce.

A customer user or a guest can return to the storefront with these links without placing the order, so the return does not mean that an order was placed. When the browser returns to the storefront, load the shopping lists from the Storefront API again instead of using the state from before the checkout.

A storefront that implements its own checkout pages uses the Checkout API instead of Session Transfer (see :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>`).

The invoice payment of the Nuxt reference storefront uses the same delegated page pattern, with the ``oro_invoice_payment_frontend_invoice_payment`` target route and the invoice ID as the ``id`` route parameter.

Order Page
----------

After the order is placed, the order confirmation page of OroCommerce links to the **Order View URL** of the headless application, with the ID of the order in place of the ``{id}`` placeholder. OroCommerce shows this link only when the **Order View URL** is set and the current user has the permission to view the order. The link does not redirect the browser automatically. For example, the Nuxt reference storefront uses ``https://storefront.example.com/customer/order/view/{id}`` (see :ref:`URLs of the Headless Application <dev-doc-headless-storefront-architecture-deployment--headless-app-urls>`).

The storefront page at this URL can show the order in one of the following ways:

* as an embedded page, as the Nuxt reference storefront does with the ``embedded_order_view`` fragment and the ``id`` parameter (see :ref:`Integrate Embedded Pages <dev-doc-headless-storefront-build-your-own-integrate-sdk-and-components--embedded>`);
* as an API-based page, with the order from ``GET /api/orders/{id}``, the ``ordersIdGet()`` method of the ``OrdersApi`` class of a project-specific SDK generated with the ``orders`` resource (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

The order ID in the URL does not give access to the order. OroCommerce checks the access of the customer user for the fragment request or the Storefront API request. The order page of the reference storefront uses the ``auth`` route middleware, so it is available only to signed-in customer users. A guest cannot read orders through the Storefront API, because the API returns ``403 Forbidden`` for the ``orders`` requests of a guest.

For the order resources and the order history, see :ref:`Orders <dev-doc-headless-storefront-commerce-capabilities-orders>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
