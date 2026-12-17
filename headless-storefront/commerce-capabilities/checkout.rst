:title: Checkout | OroCommerce Headless Storefront

.. meta::
   :description: Delegated checkout with the Checkout API and Session Transfer, a custom checkout built with the Storefront API, and the customization of the OroCommerce checkout pages for a headless storefront

.. _dev-doc-headless-storefront-commerce-capabilities-checkout:

Checkout
========

A headless storefront can delegate the checkout to OroCommerce, as the Nuxt reference storefront does, or render its own checkout pages with the Storefront API. A delegated checkout uses the checkout pages of OroCommerce with their workflow and customizations, so the storefront does not implement any checkout pages. This page describes both options and the customization of the checkout pages rendered by OroCommerce.

OroCommerce Concepts
--------------------

In OroCommerce, a checkout creates a new order from the line items of a shopping list or of another source, such as an order. During the checkout, the customer user or the guest enters the billing and shipping addresses, selects the shipping and payment methods, and places the order. OroCommerce validates the checkout data, calculates the prices and the totals, and creates the order, whichever option the storefront uses. In the built-in storefront, a checkout workflow defines the steps of the checkout pages. For the checkout settings and workflows, see :ref:`Checkout Configuration Concept Guide <checkout-management-concept-guide>`.

.. _dev-doc-headless-storefront-commerce-capabilities-checkout--options:

Checkout Options
----------------

The following table compares the two checkout options:

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * -
     - Delegated checkout
     - Custom checkout
   * - Renders the checkout pages
     - OroCommerce, in an OroCommerce storefront session opened through Session Transfer
     - The storefront application
   * - Uses the Checkout API for
     - Creating the checkout
     - All checkout steps, from the creation of the checkout to the payment
   * - Customize the checkout pages with
     - OroCommerce layouts and themes
     - The components and styles of the storefront application
   * - Used by the Nuxt reference storefront
     - Yes
     - No

A change of the OroCommerce checkout pages, such as a layout update, changes the delegated checkout. It does not change the pages of a custom checkout, because the storefront application renders them.

.. image:: /img/headless-storefront/checkout-options.png
   :alt: Both checkout options start with a checkout created from a shopping list or an order with the Checkout API. In the delegated checkout, used by the Nuxt reference storefront, the storefront server requests a Session Transfer token for the oro_checkout_frontend_checkout route, the browser opens the consume URL, and OroCommerce renders the checkout pages; its order confirmation page links to the Order View URL of the storefront. In a custom checkout, the storefront application sets the billing and shipping addresses and the shipping and payment methods, checks the readiness with GET /api/checkouts/<id>/payment, and sends the payment request of the selected payment method; the response contains the order.

.. _dev-doc-headless-storefront-commerce-capabilities-checkout--api:

API Resources and Permissions
-----------------------------

The Checkout API is a part of the Storefront API. It has the following resources:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Resource
     - Operations
   * - ``checkouts``
     - Get, list, create, update, and delete checkouts. The list can be filtered by ``poNumber``, ``createdAt``, and ``updatedAt``. The ``availableBillingAddresses``, ``availableShippingAddresses``, ``availableShippingMethods``, and ``availablePaymentMethods`` subresources return the options of a checkout. The ``payment`` subresource checks whether the checkout is ready for payment.
   * - ``checkoutlineitems``, ``checkoutproductkititemlineitems``
     - Get, list, create, update, and delete the line items of a checkout and the kit item line items of a product kit.
   * - ``checkoutlineitemgroups``
     - Get and update a group of line items, for example, to set the shipping method of the group when the shipping type of the checkout is ``line_item_group``.
   * - ``checkoutaddresses``
     - Get, create, and update the billing and shipping addresses of a checkout.
   * - ``checkout`` subresource of ``shoppinglists`` and ``orders``
     - Create a checkout from a shopping list or from an order (see `Create a Checkout`_).

For the requests of each step, see the :ref:`Storefront Checkout API Guide <bundle-docs-commerce-checkout-bundle--checkout-api>`. For the fields and filters of each resource in your OroCommerce application, open the :ref:`API sandbox <web-services-api--sandbox>`.

Checkouts are protected by ACL. For a customer user, OroCommerce checks the checkout permissions of the customer user roles (see :ref:`Manage Customer User Roles in the Back-Office <user-guide--customers--customer-user-roles>`). A guest uses the Checkout API with the access token of a customer visitor. OroCommerce allows the checkout requests of a guest only when guest checkout is enabled with the **Enable Guest Checkout** option of the :ref:`headless application <back-office--integrations--headless-applications--create>`. A guest starts a checkout from a shopping list.

.. _dev-doc-headless-storefront-commerce-capabilities-checkout--create:

Create a Checkout
^^^^^^^^^^^^^^^^^

Both checkout options start with a checkout created through the ``checkout`` subresource of a shopping list or an order:

.. code-block:: http

   POST /api/shoppinglists/1/checkout HTTP/1.1
   Content-Type: application/vnd.api+json

   {"meta": {"actualize": true}}

The API returns ``201 Created`` with a new checkout. If a checkout already exists for the shopping list or the order, the API returns this checkout with ``200 OK``. The ``actualize`` option replaces the line items of the existing checkout with the current items of the shopping list or the order, so the line items get new IDs. OroCommerce then calculates the subtotals and the shipping cost again. The addresses, the shipping method, the payment method, and the PO number of the checkout stay the same. If the shopping list has notes, they replace the customer notes of the checkout. Without this option, or with ``actualize`` set to ``false``, the API returns the existing checkout unchanged, even when the shopping list has changed.

The Storefront API cannot create a checkout from a quote, because only shopping lists and orders have the ``checkout`` subresource. A checkout created from a quote in the built-in storefront can be read and continued through the Checkout API. Its ``source`` relationship has the ``quotedemands`` type, which is not a resource of the Storefront API.

.. _dev-doc-headless-storefront-commerce-capabilities-checkout--reference:

Reference Storefront Implementation
-----------------------------------

The Nuxt reference storefront delegates the checkout to OroCommerce. It starts the checkout in the following ways:

* For a guest, the shopping list widget in the header has a checkout button. The widget shows this button when the ``checkout.guest`` option of the application configuration is ``true``, all items of the shopping list have a price, and the subtotal is greater than zero (see :ref:`Application Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration--app-config>`).
* For a signed-in customer user, the shopping list widget in the header does not have a checkout button. It links to the shopping list edit page, an embedded page rendered by OroCommerce, where the customer user starts the checkout. The checkout page of the reference storefront has the same path as the checkout page of OroCommerce, ``/customer/checkout/<checkout ID>``, so the storefront router opens the storefront page (see :ref:`Navigation <dev-doc-headless-storefront-architecture-embedded-pages--navigation>` on Embedded Storefront Pages).

The checkout button of the widget sends ``POST /api/shoppinglists/<shopping list ID>/checkout`` to the storefront server. The ``server/api/shoppinglists/[id]/checkout.post.ts`` server route of the layer creates the checkout through the ``checkout`` subresource of the shopping list (see `Create a Checkout`_). The ``actualize`` option of its request body is ``true`` by default, so OroCommerce updates an existing checkout of the shopping list with the latest changes of the shopping list.

Then the widget opens ``/customer/checkout/<checkout ID>``. The ``redirectToOro()`` route middleware of this page opens the OroCommerce checkout page with Session Transfer. For the page file, see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`. For the requests of the checkout, see :ref:`Delegated Checkout <dev-doc-headless-storefront-architecture-request-flow--delegated>` in Request Flows.

.. _dev-doc-headless-storefront-commerce-capabilities-checkout--delegated:

Delegated Checkout
------------------

A storefront built with another framework can delegate the checkout in the same way as the Nuxt reference storefront:

#. On the storefront server, create a checkout with the access token of the customer user or the guest (see `Create a Checkout`_). For a customer user, the source is a shopping list or an order, with ``POST /api/shoppinglists/<shopping list ID>/checkout`` or ``POST /api/orders/<order ID>/checkout``. For a guest, the source is the guest shopping list. The response contains the ID of the checkout.
#. Request a Session Transfer token with ``oro_checkout_frontend_checkout`` as the target route and the checkout ID as the ``id`` route parameter. The ``createSessionTransferUrl()`` method of the SDK requests the token and returns the consume URL (see :ref:`Create Session Transfer URLs <dev-doc-headless-storefront-sdk-authentication--session-transfer>` in Authentication).
#. Redirect the browser to the consume URL. OroCommerce opens an OroCommerce storefront session for the browser and redirects it to the checkout page.

The delegated checkout has the following requirements:

* the headless application has **Session Transfer Allowed** selected;
* the browsers can open the consume URL on OroCommerce (see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`);
* for a guest, the storefront server has an access token of a customer visitor, and the headless application has **Enable Guest Checkout** selected.

The consume URL contains a one-time credential, so do not log, cache, or share it (see :ref:`Session Transfer for Delegated Pages <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-delegated>`).

In a session opened through Session Transfer, OroCommerce shows the checkout without the storefront navigation and menus. The **Back to shopping** link and the logo open the **Checkout Return URL** of the headless application, or its **Application URL** if the return URL is empty. After the order is placed, the order confirmation page shows the order number. It links the number to the **Order View URL** of the headless application, with the order ID in place of ``{id}``, if this URL is set and the customer user can view the order. Without the Order View URL, the page shows the order number without a link. For the Nuxt reference storefront, this URL is ``https://<storefront host>/customer/order/view/{id}`` (see :ref:`URLs of the Headless Application <dev-doc-headless-storefront-architecture-deployment--headless-app-urls>`). For the layout of the checkout in this mode, see :ref:`Checkout in Session Transfer Mode <bundle-docs-commerce-headless-storefront-bundle--checkout>`.

The return to the storefront is a full page load, so the storefront loads its data again, for example, the shopping lists.

.. _dev-doc-headless-storefront-commerce-capabilities-checkout--custom:

Custom Checkout with the Storefront API
---------------------------------------

A custom checkout renders all checkout pages in the storefront application and sends each checkout step to the Checkout API. The :ref:`Storefront Checkout API Guide <bundle-docs-commerce-checkout-bundle--checkout-api>` describes the following steps:

#. Create a checkout, for example, from a shopping list:

   .. code-block:: http

      POST /api/shoppinglists/1/checkout HTTP/1.1

#. Set the billing and shipping addresses. The ``availableBillingAddresses`` and ``availableShippingAddresses`` subresources return the addresses available to the customer user.
#. Get the available shipping and payment methods with the ``availableShippingMethods`` and ``availablePaymentMethods`` subresources, and set the selected methods with ``PATCH /api/checkouts/<checkout ID>``. The available methods depend on the checkout data, such as the addresses, so set the addresses first, and request the methods again after the addresses change.
#. Check whether the checkout is ready for payment with ``GET /api/checkouts/<checkout ID>/payment``. The response contains the URL of the payment request for the selected payment method in ``paymentUrl``, or the errors that prevent the payment.
#. Send the payment request of the selected payment method, as described in the "Process Payment" step of the :ref:`Storefront Checkout API Guide <bundle-docs-commerce-checkout-bundle--checkout-api>`. The requests of this step depend on the payment method. When the last request succeeds, the checkout is completed, and the response contains the created order.

On the pages of a custom checkout, show the prices and the totals returned by the Checkout API, and the validation errors of its responses.

With the SDK, send these requests from the storefront server, with the generated API classes and the access token of the customer user or the guest (see :ref:`API Client <dev-doc-headless-storefront-sdk-api-client>`). In an application based on the Nuxt reference storefront, ``useOroApiSdk(event)`` does not have an API object for checkouts. In a server route, create one from the ``config`` property, and add the OAuth middleware of the storefront application session from ``useOroOAuthMiddleware(event)``, so that the requests have the access token. For an example, see :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`.

.. _dev-doc-headless-storefront-commerce-capabilities-checkout--customization:

Customization
-------------

The following table shows where to customize each part of the checkout:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Part
     - Where to customize
   * - The steps, forms, and logic of the OroCommerce checkout
     - In OroCommerce, with the checkout workflow (see :ref:`Checkout Customization <bundle-docs-commerce-checkout-bundle--checkout-customization>`). These changes apply to the delegated checkout and to the built-in storefront.
   * - The checkout page header, the return link, and other blocks in Session Transfer mode
     - In OroCommerce, with a layout update with the ``context["is_in_session_transfer_mode"]`` condition. Such a layout update does not change the checkout of the built-in storefront (see :ref:`Customize the Checkout in Session Transfer Mode <bundle-docs-commerce-headless-storefront-bundle--extend--checkout>`).
   * - The styles of the checkout in Session Transfer mode
     - In OroCommerce, with the SCSS variables of OroHeadlessStorefrontBundle in your theme (see :ref:`Customize the Checkout in Session Transfer Mode <bundle-docs-commerce-headless-storefront-bundle--extend--checkout>`).
   * - The return URLs and the logos
     - In the back-office, in the :ref:`headless application <back-office--integrations--headless-applications--create>`.
   * - Guest checkout
     - In the back-office, with the **Enable Guest Checkout** option of the headless application. In the Nuxt reference storefront, the ``checkout.guest`` option shows or hides the checkout button for guests. It does not change the **Enable Guest Checkout** option.
   * - The button that starts the checkout, and the pages of a custom checkout
     - In the storefront application.

The OroCommerce checkout pages use the OroCommerce theme, and the storefront pages use the styles of the storefront application. So a change of the storefront styles does not change the delegated checkout.

Limitations
-----------

* The Storefront Checkout API Guide states that the selection of shipping methods described there does not apply to multi-organization setups, such as OroMarketplace.
* The Nuxt reference storefront does not have a custom checkout, so a custom checkout needs its own implementation of all checkout pages.
* In the current version, the quote acceptance page of the Nuxt reference storefront does not start a checkout (see :ref:`Requests for Quote and Quotes <dev-doc-headless-storefront-commerce-capabilities-requests-for-quote>`).

Common Errors
-------------

``403 Forbidden`` with ``The guest checkout is disabled.``
    A guest sent a Checkout API request while guest checkout is disabled. Select **Enable Guest Checkout** in the headless application.

``500 Internal Server Error`` with ``unsupported source entity exception``
    The request reads the ``totalValue`` or ``discount`` field of the line items of a checkout created from a quote. Leave these fields out with the ``fields[checkoutlineitems]`` parameter. A change of a line item is saved before OroCommerce returns this error.

``400 Bad Request`` with ``Actualize must be a boolean`` or ``Shopping list ID must be a positive integer``
    The checkout server route of the Nuxt reference storefront received an invalid ``actualize`` value or shopping list ID.

``invalid_client`` in the response to the Session Transfer token request
    The client ID does not belong to an active headless application, or the headless application does not have **Session Transfer Allowed** selected.

The error page with ``502 Bad Gateway`` instead of the checkout page
    The ``/api/auth/session-transfer`` route of the Nuxt reference storefront did not return a consume URL. For a failed Session Transfer request, the error page shows the status of the failed request (see :ref:`Error Handling <dev-doc-headless-storefront-architecture-error-handling>`).

For the error responses of the payment requests, see the :ref:`Storefront Checkout API Guide <bundle-docs-commerce-checkout-bundle--checkout-api>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
