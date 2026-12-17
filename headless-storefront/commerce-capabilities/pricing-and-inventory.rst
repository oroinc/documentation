:title: Pricing and Inventory | OroCommerce Headless Storefront

.. meta::
   :description: Product prices, minimal prices, inventory statuses, and inventory levels in the Storefront API, and how the Nuxt reference storefront shows prices and availability

.. _dev-doc-headless-storefront-commerce-capabilities-pricing-and-inventory:

Pricing and Inventory
=====================

This page describes how a headless storefront gets the prices, the inventory statuses, and the inventory quantities of products from the Storefront API, and how the Nuxt reference storefront shows prices and availability.

OroCommerce Concepts
--------------------

OroCommerce calculates the prices of a product from the price lists assigned to the website, the customer group, and the customer. A price applies to a product unit and a minimum quantity, so one product can have several price tiers for each unit. The inventory status of a product, such as in stock or out of stock, is set for the product, and OroCommerce can also mark a product with low inventory or as upcoming. For the details, see :ref:`Price Management Concept Guide <user-guide--pricing>` and :ref:`Inventory and Warehouse Management Concept Guide <concept-guide--inventory>`.

OroCommerce selects the prices for the customer user or the guest of each Storefront API request, so a storefront shows the prices returned by the API. The storefront can select the price tier for the unit and the quantity entered by the customer user. The amounts of a shopping list, a checkout, and an order, such as the subtotal and the total, also come from OroCommerce, in the fields of their resources (see :ref:`Application Responsibilities <dev-doc-headless-storefront-architecture-responsibilities>`).

API Resources and Permissions
-----------------------------

The prices and the availability are fields of the product resources. The Storefront API also has resources for the inventory statuses and the inventory levels. All of them are read-only.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Resource and field
     - Data
   * - ``prices`` of ``products``
     - The prices of the product for the customer user or the guest. Each price has the ``price`` (a string), ``currencyId``, ``quantity`` (the minimum quantity), and ``unit`` properties, for example, ``{"price": "1.23", "currencyId": "USD", "quantity": 1, "unit": "set"}``.
   * - ``minimalPrices`` of ``productsearch``
     - The minimal price of each product unit, with the ``price``, ``currencyId``, and ``unit`` properties. The minimal price is the lowest price of all price tiers of the unit, so it can be the price of a tier for a larger quantity instead of the price of one item.
   * - ``inventoryStatus`` of ``products``
     - The relationship to the ``productinventorystatuses`` resource, which has the name of the status. The ``productsearch`` resource has the same relationship.
   * - ``lowInventory``, ``upcoming``, and ``availabilityDate`` of ``products``
     - ``lowInventory`` is ``true`` when the product might not have enough items in stock and the inventory settings of the product show this to customer users. ``upcoming`` is ``true`` when the product is marked as available later, and ``availabilityDate`` contains the availability date set for the product.
   * - ``inventorylevels``
     - The inventory quantity of a product for a product unit, in the ``quantity`` field (a string), with the ``product`` and ``unit`` relationships. If the application has warehouses, each warehouse has its own records, with the ``warehouse`` relationship.

The prices are returned in the currency of the request. By default, it is the currency selected for the website. The ``X-Currency`` request header selects another currency (see :ref:`Localization, Currencies, and Websites <dev-doc-headless-storefront-commerce-capabilities-localization>`).

The ``searchQuery`` filter of ``productsearch`` accepts the ``minimalPrice`` field, the lowest price of all units, and ``minimalPrice_<unit>`` for one product unit, for example, ``minimalPrice_set < 10``. The ``sort`` parameter accepts ``minimalPrice`` (see :ref:`Product Catalog, Search, and Navigation <dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation>`). Use the minimal prices for a "from" price on a product card and for price filters and sorting. To show the price of the unit and the quantity selected by the customer user, use the price tiers in ``prices``.

A customer user and a guest can read these resources. A guest needs the **Enable Guest Storefront API** option for requests without an access token, or an access token of a customer visitor. Without either of them, the API returns ``401 Unauthorized``.

Reference Storefront Implementation
-----------------------------------

The Nuxt reference storefront shows the prices and the availability on the product listings and on the product page. The ``/api/productsearch`` route requests the ``prices``, ``unitPrecisions``, ``lowInventory``, and ``upcoming`` fields and the ``inventoryStatus`` relationship of the products, and the product page requests the product with its ``inventoryStatus``. The reference storefront does not request ``minimalPrices`` or ``inventorylevels``.

The following components show the data:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Component
     - Shows
   * - ``OroProductCardPrice``
     - The price of the product for the selected unit and quantity, on the listing cards and on the product page. The first tier of a unit is the tier with the smallest minimum quantity. When the price differs from the price of the first tier, the component also shows the price and the minimum quantity of the first tier. A dropdown shows the price tiers of the unit. Without prices, the component shows ``Price not available``.
   * - ``OroProductUnitQuantityTable``
     - The table of prices by minimum quantity and unit on the product page.
   * - ``OroProductInventoryStatus``
     - The availability label of the product. For an upcoming product or a product with low inventory, the label is a translation of the layer (``Will be available soon``, ``Low Inventory``). For other products, the label is the name of the inventory status returned by the API.

The ``useProduct()`` composable reads the units, the price tiers, and the inventory status of a product with the functions of the SDK, such as ``toPriceTiers()``, ``findTierPrice()``, and ``getProductAvailability()`` (see :ref:`Prices <dev-doc-headless-storefront-sdk-utilities--prices>` and :ref:`Products <dev-doc-headless-storefront-sdk-utilities--products>` in Storefront Utilities). The price of a quantity is the price of the tier with the largest minimum quantity that is not greater than this quantity.

The ``toPrice()`` function of the ``useFormatters()`` composable formats a price with the ``currency`` number format of ``@nuxtjs/i18n`` and the currency passed to it. ``OroProductCardPrice`` passes the currency of each price. ``OroProductUnitQuantityTable`` and the search suggestions in the header format the prices with the ``currency`` number format without a currency, so they show the currency of this format, ``USD``, whatever the currency of the prices. The number formats are in the ``i18n/i18n.config.ts`` file of the layer, and only the ``en`` locale has them. To change them, add an ``i18n/i18n.config.ts`` file to your application (see :ref:`Number Formats <dev-doc-headless-storefront-nuxt-storefront-customization--number-formats>` in Customization). A change of the currency of the ``currency`` format changes only the currency symbol in these components, and does not convert the prices.

API-Based Implementation
------------------------

Request the ``prices`` field of a product, convert it into price tiers, and find the price of the unit and the quantity selected by the customer user:

.. code-block:: typescript

    import { ProductsApi, type ProductsModelNormalized } from '@oroinc-enterprise/storefront-json-api-sdk';
    import {
        findTierPrice,
        getProductAvailability,
        getProductUnits,
        toPriceTiers,
    } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const productsApi = new ProductsApi(config);

    const product = await productsApi.productsIdGet({
        id,
        include: 'inventoryStatus',
    }) as ProductsModelNormalized;

    const { defaultUnitCode } = getProductUnits(product.attributes);
    const unitCode = selectedUnitCode ?? defaultUnitCode;
    const tier = findTierPrice(toPriceTiers(product.attributes?.prices), unitCode, quantity);
    const availability = getProductAvailability(product);

``tier`` is ``undefined`` when the unit does not have a price for this quantity. Show such a product as a product without a price, not with a zero price. ``availability`` has the following properties, and is ``undefined`` when the response does not include the inventory status:

* ``code`` --- ``is_upcoming`` for an upcoming product, ``is_low_inventory`` for a product with low inventory and the ``in_stock`` status, and the inventory status code otherwise;
* ``statusCode`` and ``statusName`` --- the code and the name of the inventory status.

To show the inventory quantity, request ``inventorylevels`` with ``InventorylevelsApi.inventorylevelsGet()`` and the ``filterProduct`` parameter. Use a project-specific SDK generated with the ``inventorylevels`` resource (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`). The response has a record for each product unit, and for each warehouse if the application has warehouses. The ``productsearch`` resource returns ``minimalPrices`` by default. If a request limits the fields of ``productsearch`` with the ``fieldsProductsearch`` parameter, as the ``/api/productsearch`` route of the reference storefront does, add ``minimalPrices`` to this parameter.

Customization
-------------

The prices and the inventory statuses are configured in OroCommerce, with price lists, inventory settings, and product options.

To show inventory quantities in the reference storefront, add a server route for ``inventorylevels`` (see :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`) and a component that shows the quantities.

In the reference storefront, replace ``OroProductCardPrice``, ``OroProductUnitQuantityTable``, or ``OroProductInventoryStatus`` to change how the prices and the availability are shown (see :ref:`Customize a Component <dev-doc-headless-storefront-how-to-customize-component>`). ``OroProductInventoryStatus`` also has a default slot with the ``code`` and ``label`` of the status.

Limitations
-----------

The reference storefront has the following limitations:

* it does not send the ``X-Currency`` header, so OroCommerce selects the currency of the prices, and the customer user cannot select another currency;
* it does not show inventory quantities;
* ``OroProductUnitQuantityTable`` and the search suggestions show the prices with the currency of the ``currency`` number format, ``USD``, instead of the currency of the prices. For example, a price in euros is shown with ``$``.

Common Errors
-------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Error
     - Cause
   * - ``401 Unauthorized``
     - The request does not have an access token, and the **Enable Guest Storefront API** option is not selected.
   * - ``400 Bad Request``, ``filter constraint``
     - The ``searchQuery`` filter of ``productsearch`` has a syntax error or a field that is not supported.
   * - ``400 Bad Request``, ``invalid header value exception``, ``The value "<code>" is unknown currency.``
     - The ``X-Currency`` header has a currency that is not available for the website (see :ref:`Localization, Currencies, and Websites <dev-doc-headless-storefront-commerce-capabilities-localization>`).

.. include:: /include/include-links-dev.rst
   :start-after: begin
