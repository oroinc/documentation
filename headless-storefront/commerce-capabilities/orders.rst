:title: Orders | OroCommerce Headless Storefront

.. meta::
   :description: The order history, order details, and previously purchased products in a headless storefront: the Storefront API resources for orders, the embedded order pages of the Nuxt reference storefront, and their customization

.. _dev-doc-headless-storefront-commerce-capabilities-orders:

Orders
======

A headless storefront shows the orders of a customer user with the Storefront API or with embedded pages, starts new checkouts from orders, and can create orders with the Storefront API. The Nuxt reference storefront uses embedded pages for the order history, the order details, and the previously purchased products.

OroCommerce Concepts
--------------------

In OroCommerce, an order is created when a checkout is completed, through the API, or by a sales representative in the back-office. A checkout is a purchase in progress, and an order is a placed purchase: the Storefront API changes a checkout, but does not change an order after it is placed. In the storefront, customer users see the orders of their customer in the order history, according to the permissions of their roles, and open the details of each order. For the storefront pages, see :ref:`Manage Order History in the Storefront <frontstore-guide--orders-order-history>`. For the order management in the back-office, see :ref:`Manage Orders in the Back-Office <user-guide--sales--orders>`.

.. _dev-doc-headless-storefront-commerce-capabilities-orders--api:

API Resources and Permissions
-----------------------------

The Storefront API has the following resources for orders:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Resource
     - Operations
   * - ``orders``
     - Get and list orders, and create an order with the Payment Term payment method. The list can be filtered, for example, by ``identifier``, ``poNumber``, ``createdAt``, and ``updatedAt``, and sorted, for example, by ``createdAt`` and ``updatedAt``. An order has the totals, the statuses, the payment and shipping methods, the shipping tracking numbers, the discounts, and the documents of the order, and relationships to its line items and addresses.
   * - ``orderlineitems``, ``orderproductkititemlineitems``, ``orderaddresses``
     - Get the line items, the kit item line items, and the addresses of an order. They can be created only together with an order, in the ``included`` section of the order creation request.
   * - ``orderstatuses``, ``ordershippingstatuses``
     - Get and list the values of the order status and the shipping status.
   * - ``checkout`` subresource of ``orders``
     - Create a checkout from an order (see :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>`).
   * - ``orderedAt`` field of ``productsearch``
     - The date of the latest order of the current customer user with this product. The ``searchQuery`` filter and the sorting of the product search accept this field. OroCommerce adds this date to the search index only when the **Enable Purchase History** option is selected for the website (see `Previously Purchased Products`_).

For the fields and filters of each resource in your OroCommerce application, open the :ref:`API sandbox <web-services-api--sandbox>`.

Orders are protected by ACL. For a customer user, OroCommerce checks the order permissions of the customer user roles (see :ref:`Manage Customer User Roles in the Back-Office <user-guide--customers--customer-user-roles>`). The access level of a permission decides whether a customer user sees only their own orders or also the orders of other customer users of the customer. A guest cannot read orders: the API returns ``403 Forbidden``. A guest can create an order through the API only when the **Enable Guest Checkout** option of the :ref:`headless application <back-office--integrations--headless-applications--create>` is selected.

.. _dev-doc-headless-storefront-commerce-capabilities-orders--reference:

Reference Storefront Implementation
-----------------------------------

The Nuxt reference storefront shows the order pages as embedded pages. OroCommerce renders their content, including the datagrids, filters, and actions:

.. list-table::
   :header-rows: 1
   :widths: 40 30 30

   * - Storefront page
     - Fragment
     - OroCommerce route
   * - Order history, ``/customer/order``
     - ``embedded_orders``
     - ``oro_order_frontend_index``
   * - Order details, ``/customer/order/view/<order ID>``
     - ``embedded_order_view``
     - ``oro_order_frontend_view``
   * - Previously purchased products, ``/customer/order/products/previously-purchased``
     - ``embedded_previously_purchased``
     - ``oro_order_products_frontend_previously_purchased``

These pages use the ``customer`` layout and the ``auth`` route middleware. The middleware redirects a guest to the home page, and only controls the navigation. OroCommerce checks the access to the orders when it renders the fragments and processes the actions of the pages (see :ref:`Access Checks <dev-doc-headless-storefront-architecture-responsibilities--access-checks>`). The reference storefront also has embedded pages for recurring orders under ``/customer/recurring-order``.

The order details page is the example on :ref:`Add an Embedded Storefront Page <dev-doc-headless-storefront-architecture-embedded-pages--add>`. Its path is also the **Order View URL** of the headless application for the reference storefront, so the confirmation page of the delegated checkout links to it (see :ref:`URLs of the Headless Application <dev-doc-headless-storefront-architecture-deployment--headless-app-urls>`).

The links inside the order pages use OroCommerce paths. The storefront router opens the links with a matching storefront page, such as the order details page. If an action on an order page opens the OroCommerce checkout page, the storefront router opens the delegated checkout page at the same path. For example, **Re-Order** on the order details page opens the OroCommerce checkout. For the other links, see :ref:`Navigation <dev-doc-headless-storefront-architecture-embedded-pages--navigation>` on Embedded Storefront Pages.

.. _dev-doc-headless-storefront-commerce-capabilities-orders--api-based:

API-Based Implementation
------------------------

Order History and Order Details
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Send the requests from the storefront server with the access token of the customer user. Use a project-specific SDK generated with the ``orders`` resource (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`). The following example loads the latest orders and one order with its line items and addresses:

.. code-block:: typescript

    import {
        OrdersApi,
        type OrdersCollectionModelNormalized,
        type OrdersModelNormalized,
    } from '@oroinc-enterprise/storefront-json-api-sdk';

    const ordersApi = new OrdersApi(config);

    const orders = await ordersApi.ordersGet({
        sort: '-createdAt',
        pageNumber: 1,
        pageSize: 10,
    }) as OrdersCollectionModelNormalized;

    const order = await ordersApi.ordersIdGet({
        id: orderId,
        include: 'lineItems,billingAddress,shippingAddress',
    }) as OrdersModelNormalized;

``-createdAt`` sorts the orders from the newest. ``-updatedAt`` sorts them from the latest change, so an old order with a recent change comes first. For the total number of orders, see :ref:`Pagination <dev-doc-headless-storefront-sdk-errors-pagination-caching--pagination>`.

An order has its own prices, totals, and addresses, saved when the order was placed. Show these values on the order pages, not the current prices of the products or the current address book.

In an application based on the Nuxt reference storefront, ``useOroApiSdk(event)`` does not have an API object for orders. In a server route, create one from the ``config`` property, and add the OAuth middleware of the storefront application session from ``useOroOAuthMiddleware(event)``, so that the requests have the access token. For an example, see :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`.

Previously Purchased Products
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For a listing of the products previously ordered by the current customer user, request ``productsearch`` with a ``searchQuery`` condition on ``orderedAt``, and sort the results by this field:

.. code-block:: typescript

    import {
        ProductsearchApi,
        type ProductsearchCollectionModelNormalized,
    } from '@oroinc-enterprise/storefront-json-api-sdk';

    const productSearchApi = new ProductsearchApi(config);

    const rows = await productSearchApi.productsearchGet({
        filterSearchQuery: 'orderedAt >= "2026-01-01 00:00:00"',
        sort: '-orderedAt',
        include: 'product.images,product.inventoryStatus',
    }) as ProductsearchCollectionModelNormalized;

``orderedAt`` is indexed for each customer user, so each customer user gets only the products of their own orders. The field has values only when the **Enable Purchase History** option is selected for the website. For the product search, see :ref:`Product Catalog, Search, and Navigation <dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation>`.

Start a Checkout from an Order
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

To start a new checkout with the items of an order, create a checkout from the order with ``POST /api/orders/<order ID>/checkout``, and continue with a delegated or a custom checkout (see :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>`). If a checkout already exists for the order, the request returns this checkout (see :ref:`Create a Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout--create>` in Checkout).

Create an Order Without a Checkout
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``POST /api/orders`` creates an order with the Payment Term payment method, without a checkout. The request contains the line items and the billing and shipping addresses in its ``included`` section. For a guest, the request also contains the ``customerUser`` relationship, with a customer user in the ``included`` section that has the email address of the guest. The response contains the created order. For an example request and the required fields, see the documentation of the ``orders`` resource in the :ref:`API sandbox <web-services-api--sandbox>`. To place an order with another payment method, use a checkout.

.. _dev-doc-headless-storefront-commerce-capabilities-orders--customization:

Customization
-------------

The following table shows where to customize each part of the order pages:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Part
     - Where to customize
   * - The content, datagrids, and actions of the embedded order pages
     - In OroCommerce, with layout updates and datagrid configuration. A layout update with the ``context["is_embedded_fragment"]`` condition changes only the embedded page (see :ref:`Customize Embedded Fragments <bundle-docs-commerce-storefront-embedded-bundle--extend>`).
   * - The order fields in the Storefront API
     - In OroCommerce, in the ``Resources/config/oro/api_frontend.yml`` file of your bundle (see :ref:`Storefront REST API <web-api--storefront>`). To use the new fields with typed methods, generate a project-specific SDK (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).
   * - The page around a fragment, the routes of the order pages, and API-based order pages
     - In the storefront application (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`).
   * - The link from the checkout confirmation page
     - In the back-office, with the **Order View URL** of the :ref:`headless application <back-office--integrations--headless-applications--create>`.

Limitations
-----------

* The Storefront API does not update or delete orders.
* The ``orderlineitems``, ``orderproductkititemlineitems``, and ``orderaddresses`` resources cannot create records on their own.
* ``POST /api/orders`` creates an order only with the Payment Term payment method. To place an order with another payment method, use a checkout.

Common Errors
-------------

``403 Forbidden`` for an ``orders`` request of a guest
    A guest cannot read orders. Show the order pages only to signed-in customer users.

For the errors of the embedded order pages, see :ref:`Embedded Fragment Errors <dev-doc-headless-storefront-architecture-error-handling--embedded>` in Error Handling. For the errors of the Storefront API, see :ref:`Storefront API Errors <dev-doc-headless-storefront-architecture-error-handling--api>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
