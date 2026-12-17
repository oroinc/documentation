:title: Data Fetching | OroCommerce Headless Storefront

.. meta::
   :description: How the Nuxt reference storefront gets its data: the page code calls the server routes of the storefront application, and the server routes call the Storefront API with the SDK and the access token of the session

.. _dev-doc-headless-storefront-architecture-data-fetching:

Data Fetching
=============

In the Nuxt reference storefront, pages and components do not call the Storefront API. They call the server routes of the storefront application, and the server routes call the Storefront API with the Storefront JavaScript SDK. This layer of server routes is often called a Backend for Frontend (BFF). It has the following purposes:

* the OAuth 2.0 tokens stay on the storefront server;
* the configuration of the Storefront API requests, such as the headers and the authentication, is in one place;
* each server route requests only the data needed by its pages.

For the request flow of a page, see :ref:`API-Based Page <dev-doc-headless-storefront-architecture-request-flow--api-based>`.

.. _dev-doc-headless-storefront-architecture-data-fetching--server-routes:

Server Routes
-------------

The server routes are in the ``server/api`` directory of the reference storefront layer. Nuxt maps each file to an endpoint, for example, ``server/api/products/[id].get.ts`` to ``GET /api/products/<id>``. The routes do not have to match the Storefront API resources one to one. The reference storefront has routes for products, product search, landing pages, menus, localizations, shopping lists, shopping list items, and customer users. Other routes handle the sign-in, the sign-out, and Session Transfer.

A server route takes the following steps:

#. It checks the request parameters. For example, a route returns ``400 Bad Request`` if an ID is not a positive integer.
#. It gets the SDK with ``useOroApiSdk(event)``. If the request has a storefront application session, the SDK adds the access token of the session to each request and refreshes it when needed. The token belongs to a customer user or to a customer visitor. Without a session, the SDK sends the requests without an access token (see :ref:`Authentication and Sessions <dev-doc-headless-storefront-architecture-authentication-and-sessions>`).
#. It calls the SDK method of the Storefront API operation, with the default parameters of the route, such as the included relationships, the fields, and the page size.
#. It returns the response normalized by the SDK (see :ref:`API Client <dev-doc-headless-storefront-sdk-api-client>`).

For example, the product route of the reference storefront:

.. code-block:: typescript

   export default defineEventHandler(async (event): Promise<ProductsModelNormalized> => {
       const id = requireNumericField(getRouterParam(event, 'id'), 'Product ID');
       const query = getQuery<Omit<ProductsIdGetRequest, 'id'>>(event);

       const { products } = await useOroApiSdk(event);

       return await products.productsIdGet({
           include: 'images,inventoryStatus',
           ...query,
           id,
       }) as ProductsModelNormalized;
   });

The ``GET`` routes of the reference storefront pass all query parameters of the request to the SDK method, after the defaults. So a caller can override any parameter of the Storefront API request, such as the fields or the page size, and the routes do not limit these values. OroCommerce still checks the access to the data.

The ``/api/productsearch`` route requests only the product fields and relationships shown in a product listing, such as the name, the SKU, the prices, the images, and the inventory status.

.. _dev-doc-headless-storefront-architecture-data-fetching--request-config:

Storefront API Request Configuration
------------------------------------

The Nuxt reference storefront configures the SDK to send the following headers with each Storefront API request:

.. list-table::
   :header-rows: 1
   :widths: 25 30 45

   * - Header
     - Value
     - Purpose
   * - ``Accept``
     - ``application/vnd.api+json``
     - Requests a JSON:API response.
   * - ``X-Include``
     - ``totalCount``
     - Requests the total number of resources of a collection. OroCommerce returns it in the ``X-Include-Total-Count`` response header.
   * - ``X-Localization-ID``
     - The ID of the default localization
     - Sets the localization of the localized data in the response.

When the storefront server starts, it requests the localizations from the Storefront API and sets the ID of the default localization in the ``X-Localization-ID`` header. The reference storefront does not switch the localization later. So after a change of the default localization in OroCommerce, restart the storefront server. If the localizations request fails, the requests do not have this header, and OroCommerce uses its own default.

The reference storefront does not send the ``X-Currency`` header, so OroCommerce selects the currency of each request.

The ``/api/productsearch`` route copies the following headers of the Storefront API response to its own response:

* ``X-Include-Total-Count`` --- The client-side code reads it for the pagination and for the number of search results.
* ``X-Localization-ID`` and ``X-Currency`` --- The client-side code of the reference storefront does not read them.

For the request headers of the Storefront API, see :ref:`Storefront API <web-services-api--storefront-api>`.

.. _dev-doc-headless-storefront-architecture-data-fetching--pages:

Data Fetching in Pages and Components
-------------------------------------

Pages, components, and composables call the server routes with the following composables:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Composable
     - Use
   * - ``useOroFetch()``
     - Loads the data of a page or a component. It is built on the ``useFetch()`` composable of Nuxt. During server-side rendering, the data is loaded on the server and passed to the browser in the page payload, so the browser does not request it again during hydration. It adds the CSRF token and shows the error page for an error response (see :ref:`Error Handling <dev-doc-headless-storefront-architecture-error-handling>`).
   * - ``useOroRequest()``
     - Returns a function that sends a request when the code calls it, for example, when the user adds a product to a shopping list. It adds the CSRF token and handles ``401 Unauthorized`` responses. The caller handles the other errors.

For example:

.. code-block:: typescript

   const { data: product } = await useOroFetch(`/api/products/${id}`);

   const request = useOroRequest();
   await request(`/api/shoppinglistitems/${itemId}`, {
       method: 'PATCH',
       body: { quantity: 5 },
   });

The storefront server checks the CSRF token of ``POST``, ``PUT``, ``PATCH``, and ``DELETE`` requests marked by the browser as ``same-site`` or ``cross-site`` in the ``Sec-Fetch-Site`` header. A caller that does not use these composables sends the token in the ``x-csrf-token`` header itself. For the details, see :ref:`CSRF Protection <dev-doc-headless-storefront-architecture-authentication-and-sessions--csrf>`.

.. _dev-doc-headless-storefront-architecture-data-fetching--state:

Shared Client-Side State
------------------------

The reference storefront keeps the shopping lists and their items in a state shared by the components of the page, for example, by the shopping list widget and the controls that add products to a shopping list. The ``useShoppingLists()`` composable provides this state. It uses the ``useState()`` composable of Nuxt, so during server-side rendering each request has its own state, and the state of one visitor is not shared with another.

The state is loaded when the application starts. After that, the following events update it:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Event
     - Update
   * - A change made through ``useShoppingLists()``, such as adding a product
     - The changed shopping list is loaded again.
   * - A change in another browser tab of the storefront
     - The other tab sends the change through a ``BroadcastChannel``, and this tab applies it.
   * - Sign-in or sign-out
     - The state is cleared and loaded again for the new session.
   * - The start of a page navigation, the return to the browser tab, or the opening of the shopping list widget
     - If the state is older than ``shoppingList.staleAfterSeconds`` of the application configuration (30 seconds by default), it is loaded again. This is not a periodic reload.

A change made on an embedded page, such as the shopping list edit page, does not notify the shared state. The state receives such a change on the next event in the table above, after the state becomes older than ``shoppingList.staleAfterSeconds``. Delegated checkout opens OroCommerce in the browser, so the return to the storefront is a full page load, and the storefront loads the state again.

Embedded Pages
--------------

An embedded page does not get structured data from the Storefront API. It shows the markup rendered by OroCommerce. The storefront requests the fragment from its own ``/oro-embedded-fragment/<fragment name>`` server route, and the AJAX requests of the page components go through the proxy of the storefront server. For details, see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>` and :ref:`Embedded Page <dev-doc-headless-storefront-architecture-request-flow--embedded>` in Request Flows.

.. include:: /include/include-links-dev.rst
   :start-after: begin
