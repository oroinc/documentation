:title: Shopping Lists | OroCommerce Headless Storefront

.. meta::
   :description: Storefront API resources for shopping lists and their items, guest shopping lists, and the shopping list controls, widgets, and embedded pages of the Nuxt reference storefront

.. _dev-doc-headless-storefront-commerce-capabilities-shopping-lists:

Shopping Lists
==============

This page describes how a headless storefront creates and changes shopping lists for customer users and guests, and starts a checkout from a shopping list. It also describes how the Nuxt reference storefront combines the shopping list controls built with the Storefront API with the embedded shopping list pages.

OroCommerce Concepts
--------------------

A shopping list contains the products that a customer user or a guest wants to buy, with a quantity and a product unit for each product. A customer user can have several shopping lists, and one of them is the default shopping list. The number of shopping lists of a customer user can be limited in the configuration. A guest can have one shopping list if guest shopping lists are enabled. A checkout starts from a shopping list. For the details, see :ref:`Manage Shopping Lists in the Storefront <frontstore-guide--shopping-lists>`, :ref:`Manage Shopping Lists for Guest Users in the Storefront <frontstore-guide--shopping-lists-guest>`, and :ref:`Configure Global Shopping List Settings <user-guide--system-configuration--commerce-sales-shopping-list>`.

API Resources and Permissions
-----------------------------

The Storefront API has the following resources for shopping lists:

.. list-table::
   :header-rows: 1
   :widths: 25 25 50

   * - Resource
     - Operations
     - Data
   * - ``shoppinglists``
     - Get, list, create, update, delete
     - The name, the ``default`` flag, the items, the items saved for later, the ``subTotal``, ``total``, and ``currency`` of the items, and the customer user and the customer. The ``savedForLaterItems``, ``customer``, and ``customerUser`` fields are read-only.
   * - ``shoppinglists/<id>/items``
     - Add
     - Adds one or more items to a shopping list. If the shopping list already has an item with the same product and unit, the API adds the quantity to the quantity of this item. The response contains the added and changed items. The request cannot have the ``included`` section, so it cannot add a product kit with its kit item line items.
   * - ``shoppinglists/<id>/checkout``
     - Create
     - Creates a checkout from the shopping list. The API returns ``201 Created`` for a new checkout and ``200 OK`` if a checkout already exists (see :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>`).
   * - ``shoppinglistitems``
     - Get, list, create, update, delete
     - An item of a shopping list, with the ``product``, ``unit``, ``quantity``, and ``kitItems``, and the ``value``, ``currency``, and ``subTotal`` calculated by OroCommerce. The ``shoppingList`` or the ``savedForLaterList`` relationship links the item to its list.
   * - ``shoppinglistkititems``
     - Get, list, create, update, delete
     - The kit items of a shopping list item of a product kit.

The ``items`` subresource and an update of an item work differently with the quantity. For example, for an item with the quantity 5, adding the quantity 3 with ``POST /api/shoppinglists/<id>/items`` gives the quantity 8, and ``PATCH /api/shoppinglistitems/<item ID>`` with the quantity 3 gives the quantity 3. So an add request sent again, for example, after a timeout, adds the quantity again.

``POST /api/shoppinglistitems`` does not add to the quantity of an existing item. For an item with the same product, unit, and kit item line items as an existing item of the shopping list, the API returns ``409 Conflict``. To add a product kit, use this resource and put its kit item line items in the ``included`` section. A product kit with other products or quantities in its kit items becomes a separate item.

The ID ``default`` identifies the default shopping list of the current customer user or guest, so the storefront does not need to know the ID of this list. When an item is added to the ``default`` shopping list, with the ``items`` subresource or with ``POST /api/shoppinglistitems``, and the customer user or the guest does not have a shopping list, OroCommerce creates it. A read request does not create the list: without a shopping list, ``GET /api/shoppinglists/default`` and ``GET /api/shoppinglists/default/items`` return ``404 Not Found``. To make another shopping list the default one, set its ``default`` field to ``true``. For the fields and filters of each resource, see the :ref:`API sandbox <web-services-api--sandbox>` at ``https://<hostname>/api/doc``.

OroCommerce calculates the prices of the items: ``value`` is the price of the product, and ``subTotal`` is this price multiplied by the quantity. The ``subTotal`` of a shopping list is the total cost of its items, and ``total`` is the amount due for payment. Show these values instead of prices calculated from the ``prices`` of the products.

OroCommerce checks the following for shopping list requests:

* the permissions of the customer user for shopping lists. Reading the items needs the **View** permission for shopping lists, and changing the items needs the **Edit** permission;
* the unit of an item must be a product unit of the product available for sale, and the quantity must match the precision of the unit;
* a customer user cannot create a shopping list when the shopping list limit of the customer user is reached.

Guest Shopping Lists
^^^^^^^^^^^^^^^^^^^^

OroCommerce stores the shopping list of a guest for its customer visitor, so a guest needs an access token of a customer visitor (see :ref:`Guest Access <dev-doc-headless-storefront-architecture-authentication-and-sessions--guest-access>`). The guest shopping list also needs the **Enable Guest Shopping List** option of the headless application, or the same option in the system configuration (**System > Configuration > Commerce > Sales > Shopping List**). Without this option, the API refuses the shopping list requests of guests with ``403 Forbidden``. The **Enable Guest Storefront API** option does not enable guest shopping lists: the shopping list resources return ``401 Unauthorized`` for a request without an access token, even when this option is selected. A guest can create only one shopping list.

When a guest signs in, OroCommerce transfers the shopping list of the guest to the customer user. If the customer user can create another shopping list, OroCommerce moves the guest shopping list to the customer user and makes it the default shopping list. If the shopping list limit is reached, OroCommerce adds the items of the guest shopping list to the default shopping list of the customer user. For this, the sign-in URL must have the access token of the guest (see :ref:`Authorization and Logout URLs <dev-doc-headless-storefront-sdk-authentication--urls>` in Authentication). The Nuxt reference storefront adds it when the browser has a guest session.

Reference Storefront Implementation
-----------------------------------

The Nuxt reference storefront adds products to shopping lists with the Storefront API, and shows the shopping list pages as embedded pages.

Server Routes
^^^^^^^^^^^^^

The following server routes call the shopping list resources. All of them have the ``guest: true`` route rule, so the storefront server opens a guest session for a guest without a session:

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - Server route
     - Storefront API request
   * - ``GET``, ``POST /api/shoppinglists``
     - Lists the shopping lists (25 per page by default), or creates one.
   * - ``GET``, ``PATCH``, ``DELETE /api/shoppinglists/<id>``
     - Gets, changes, or deletes a shopping list.
   * - ``POST /api/shoppinglists/<id>/items``
     - Adds items to a shopping list. The ``include`` parameter is ``product,unit`` by default, and ``useShoppingLists()`` sends ``unit`` instead (see `Common Errors`_).
   * - ``POST /api/shoppinglists/<id>/checkout``
     - Creates a checkout from the shopping list. The ``actualize`` option of the request body is ``true`` by default.
   * - ``GET``, ``POST /api/shoppinglistitems``
     - Lists the shopping list items (25 per page by default), or creates one, with the ``product``, ``unit``, and ``shoppingList`` relationships.
   * - ``GET``, ``PATCH``, ``DELETE /api/shoppinglistitems/<id>``
     - Gets, changes, or deletes a shopping list item.

State and Components
^^^^^^^^^^^^^^^^^^^^

The ``useShoppingLists()`` composable keeps the shopping lists and the items of the products shown on the page in a state shared by the components (see :ref:`Shared Client-Side State <dev-doc-headless-storefront-architecture-data-fetching--state>`). It sends the following requests:

* for a customer user, it loads the shopping lists with the ``customerUser`` filter set to ``mine``, newest first;
* for the products of a page, it loads their items with the ``product`` filter;
* to add a product, it sends ``POST /api/shoppinglists/<id>/items``. To change or remove an item, it sends ``PATCH`` or ``DELETE`` to ``/api/shoppinglistitems/<id>``;
* to make a shopping list the default one, it sets ``default`` to ``true`` with ``PATCH /api/shoppinglists/<id>``.

A request sent directly to the shopping list server routes changes the data in OroCommerce, but does not update this state. So in your own components, change the shopping lists through ``useShoppingLists()``.

The following components use this state:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Use
   * - ``OroShoppingListAddToCart``
     - The quantity, the unit, and the button that adds the product to a shopping list, on the product page and on the listing cards. It is shown only for simple products.
   * - ``OroShoppingListStatus``
     - The number of shopping lists that contain the product, on the product page and on the listing cards.
   * - ``OroShoppingWidgetMultipleLists``
     - The shopping list widget in the header for customer users. It shows the shopping lists, selects the default one, links to the edit page of each shopping list, and creates a new shopping list.
   * - ``OroShoppingWidgetSingleList``
     - The shopping list widget in the header for guests. It shows the items and the subtotal of the guest shopping list, links to ``/customer/shoppinglist/update``, and starts the checkout.

The guest widget shows the checkout button when the ``checkout.guest`` option of the application configuration is ``true``, all items have a price, and the subtotal is greater than zero. This condition controls only the button: OroCommerce checks whether the guest is allowed to start a checkout when the checkout is created. The button creates a checkout through ``/api/shoppinglists/<id>/checkout`` and opens the delegated checkout page (see :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>`).

The ``shoppingList.guest`` option of the application configuration shows the shopping list controls to guests, and it is ``true`` in the layer. The reference storefront does not read the **Enable Guest Shopping List** option of OroCommerce, so set both options to the same value (see :ref:`Application Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration--app-config>`). If **Enable Guest Shopping List** is not selected in OroCommerce, the layer still shows the controls to guests. OroCommerce then refuses the request that creates the guest shopping list with ``403 Forbidden``, and the storefront shows the ``The action could not be completed. Please try again.`` message.

Embedded or Delegated Pages
---------------------------

The reference storefront shows the following shopping list pages as embedded pages:

.. list-table::
   :header-rows: 1
   :widths: 35 30 35

   * - Path
     - Fragment
     - Access
   * - ``/customer/shoppinglist/all``
     - ``embedded_shopping_lists``
     - Customer users
   * - ``/customer/shoppinglist/<id>``
     - ``embedded_shopping_list_view``
     - Customer users
   * - ``/customer/shoppinglist/update/<id>``
     - ``embedded_shopping_list``
     - Customer users
   * - ``/customer/shoppinglist/update``
     - ``embedded_shopping_list``
     - Guests and customer users

The ``/customer/shoppinglist/update`` page shows the current shopping list: the shopping list of a guest, or the default shopping list of a customer user. The guest widget links to this page. It does not use the ``auth`` route middleware, and it has the ``guest: true`` route rule, so the storefront server opens a guest session for it. The other pages use the ``auth`` route middleware.

A change on an embedded page, such as a new quantity, does not update the shared state of ``useShoppingLists()`` at once. The storefront loads the state again when it is older than ``shoppingList.staleAfterSeconds``: on the next page navigation, when the browser tab becomes active again, or when the shopping list widget opens (see :ref:`Shared Client-Side State <dev-doc-headless-storefront-architecture-data-fetching--state>`).

API-Based Implementation
------------------------

Use the ``ShoppinglistsApi`` and ``ShoppinglistitemsApi`` classes of the SDK with the access token of the customer user or of the guest. The following example adds a product to the default shopping list, and OroCommerce creates this list if the customer user or the guest does not have a shopping list:

.. code-block:: typescript

    import {
        ShoppinglistsApi,
        type ShoppinglistitemsCollectionModelNormalized,
    } from '@oroinc-enterprise/storefront-json-api-sdk';

    const shoppingListsApi = new ShoppinglistsApi(config);

    const items = await shoppingListsApi.shoppinglistsIdItemsPost({
        id: 'default' as unknown as number,
        items: [{ product: 2, unit: 'item', quantity: 10 }],
        include: 'unit',
    }) as ShoppinglistitemsCollectionModelNormalized;

The generated methods type the ``id`` parameter as a number, although the API also accepts ``default``. So the code passes ``default`` with a type assertion. The ``include`` parameter does not have ``product``, because OroCommerce returns an error for this request when ``product`` is included (see `Common Errors`_). To show the products of the added items, request them separately with ``ProductsApi``. For the flat request objects, see :ref:`Create and Update Resources <dev-doc-headless-storefront-sdk-api-client--create-update>`.

The following example sets the quantity of an item, removes another item, and makes a shopping list the default one:

.. code-block:: typescript

    import { ShoppinglistitemsApi, ShoppinglistsApi } from '@oroinc-enterprise/storefront-json-api-sdk';

    const shoppingListItemsApi = new ShoppinglistitemsApi(config);
    const shoppingListsApi = new ShoppinglistsApi(config);

    await shoppingListItemsApi.shoppinglistitemsIdPatch({ id: itemId, quantity: 5 });
    await shoppingListItemsApi.shoppinglistitemsIdDelete({ id: otherItemId });
    await shoppingListsApi.shoppinglistsIdPatch({ id: shoppingListId, _default: true });

The SDK models name the ``default`` field of shopping lists ``_default``. So a flat request sets ``_default``, and a normalized response has ``attributes._default``. A flat request with ``default`` is sent without this field, and OroCommerce does not change the shopping list.

To list the shopping lists of the current customer user, filter ``shoppinglists`` by ``customerUser`` with the value ``mine``, as the reference storefront does. Without this filter, the list contains all shopping lists visible to the customer user. To start a checkout from a shopping list, see :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>`.

The functions in :ref:`Shopping Lists <dev-doc-headless-storefront-sdk-utilities--shopping-lists>` in Storefront Utilities find the items of a product in the shopping lists, group the items by product, and sum the item prices.

Customization
-------------

The rules of shopping lists, such as the shopping list limit, the guest shopping list, and the product units available for sale, are configured in OroCommerce. To change the content of the embedded shopping list pages, customize their fragments in OroCommerce (see :ref:`Customize Embedded Fragments <bundle-docs-commerce-storefront-embedded-bundle--extend>`).

In the reference storefront, replace the shopping list components to change the controls and the widgets (see :ref:`Customize a Component <dev-doc-headless-storefront-how-to-customize-component>`). The ``useShoppingListToast()`` composable imports its ``ToastMessage.vue`` component by its file path, so a component of your application with the same name does not replace it.

Limitations
-----------

The reference storefront has the following limitations:

* the product page and the product listings add only simple products to shopping lists. The embedded shopping list pages are rendered by OroCommerce, so they show and change all items;
* for a customer user, it loads at most 100 shopping lists, the newest first.

Common Errors
-------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Error
     - Cause
   * - ``404 Not Found``, ``An entity with the requested identifier does not exist.``
     - A request read the ``default`` shopping list of a customer user or a guest who does not have a shopping list.
   * - ``403 Forbidden``, ``The access to guest shopping lists is denied.``
     - A guest sent a shopping list request, and the **Enable Guest Shopping List** option is not selected.
   * - ``400 Bad Request``, ``create shopping list constraint``, ``It is not allowed to create a new shopping list.``
     - A guest who already has a shopping list tried to create another one, or a customer user reached the shopping list limit.
   * - ``400 Bad Request``, ``product unit exists constraint``, ``The product unit does not exist for the product.``
     - The unit of the item is not a product unit of the product available for sale.
   * - ``400 Bad Request``, ``quantity unit precision constraint``, ``The precision for the unit "<unit>" is not valid.``
     - The quantity has more decimal places than the precision of the unit allows.
   * - ``400 Bad Request``, ``Shopping list ID must be a positive integer``, ``Item ID must be a positive integer``
     - A server route of the reference storefront received an ID that is not a positive integer.
   * - ``500 Internal Server Error``, ``query exception``
     - The request to the ``items`` subresource of ``shoppinglists`` has ``product`` in the ``include`` parameter. OroCommerce saves the items before it returns this error, so a repeated request adds the quantities again. Leave ``product`` out of ``include``, or limit the fields of the products, for example, with ``fields[products]=sku,name`` (``fieldsProducts`` in the SDK). ``POST /api/shoppinglistitems`` does not have this error.
   * - ``400 Bad Request``, ``Actualize must be a boolean``
     - The request body of ``/api/shoppinglists/<id>/checkout`` has an ``actualize`` value that is not a boolean.

.. include:: /include/include-links-dev.rst
   :start-after: begin
