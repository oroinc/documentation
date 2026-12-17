:title: Storefront Utilities | OroCommerce Headless Storefront

.. meta::
   :description: Functions of the Storefront JavaScript SDK for the product, price, shopping list, localization, and search data of the Storefront API, and for schema.org JSON-LD data

.. _dev-doc-headless-storefront-sdk-utilities:

Storefront Utilities
====================

The ``@oroinc-enterprise/storefront-json-api-sdk/utils`` entry point provides functions for common storefront tasks, such as reading product data and prices, working with shopping lists, building search filters, and creating structured data for search engines.

The functions that work with Storefront API resources take the normalized resources (see :ref:`Responses <dev-doc-headless-storefront-sdk-api-client--responses>`). When a function uses a related resource, the request must include the relationship in its ``include`` parameter. The tables below name these relationships.

The utilities for OAuth 2.0 and Session Transfer are described in :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`. For the types of the parameters and the return values, see :ref:`API Reference <dev-doc-headless-storefront-sdk-api-reference>`.

.. _dev-doc-headless-storefront-sdk-utilities--products:

Products
--------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Function
     - Description
   * - ``productIsSimple()``, ``productIsConfigurable()``, ``productIsKit()``
     - Return ``true`` when the ``productType`` attribute of the product is ``simple``, ``configurable``, or ``kit``.
   * - ``getProductCategoryPath()``
     - Returns the attributes of the categories of the product, from the top category to the category of the product. An optional mapping function converts the attributes of each category, for example, into a breadcrumb. Needs ``include=category.categoryPath``. Returns an empty array without the category path.
   * - ``getProductUnits()``
     - Returns the product units from the ``unitPrecisions`` attribute, with the quantity step of each unit, and the code of the default unit. The step is ``10 ** -precision``, for example, ``0.01`` for the precision ``2``, and the minimum quantity of the unit is the same as the step. The default unit is the unit marked as default, or the first unit. An optional argument contains the unit labels by unit code.
   * - ``getProductAvailability()``
     - Returns the inventory status code and name of the product. The code is ``is_upcoming`` for an upcoming product, ``is_low_inventory`` for a product with low inventory and the ``in_stock`` status, and the inventory status otherwise. Needs ``include=inventoryStatus``. Returns ``undefined`` without the inventory status, also for an upcoming product.
   * - ``getSearchedProducts()``
     - Returns the products from the normalized response of the ``productsearch`` resource. Needs ``include=product``.

The following example builds breadcrumbs from the category path of a product, as the Nuxt reference storefront does:

.. code-block:: typescript

    import { getProductCategoryPath } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const product = await productsApi.productsIdGet({
        id,
        include: 'category.categoryPath',
    }) as ProductsModelNormalized;

    const breadcrumbs = getProductCategoryPath(product, category => ({
        label: category.title || '',
        to: category.url || '/product',
    }));

.. _dev-doc-headless-storefront-sdk-utilities--images:

Product Images
--------------

The ``files`` attribute of a product image contains a file for each named image dimension, such as ``product_medium``. The ``filterProductSources()`` function returns the file of one dimension for each image in a list of product images. It keeps the order of the images and leaves out the images without a file for this dimension. The request must include ``images``.

.. code-block:: typescript

    import { filterProductSources } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const files = filterProductSources(product.images, 'product_medium');
    const imageUrl = files[0]?.url;

.. _dev-doc-headless-storefront-sdk-utilities--prices:

Prices
------

The ``prices`` attribute of a product contains prices for a product unit and a minimum quantity. The following functions work with this list:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Function
     - Description
   * - ``toPriceTiers()``
     - Converts the ``prices`` attribute into price tiers with the ``unit``, ``quantity``, ``price``, and ``currency`` properties, with numbers instead of strings. Leaves out the prices without a unit or with a quantity or a price that is not a number.
   * - ``tiersForUnit()``
     - Returns the price tiers of one unit, sorted by minimum quantity.
   * - ``pricedUnitCodes()``
     - Returns the codes of the units that have prices.
   * - ``findTierPrice()``
     - Returns the price tier for a unit and a quantity: the tier with the largest minimum quantity that is not greater than the given quantity. Returns ``undefined`` when the unit does not have prices, when the quantity is below the minimum quantity of every tier, and when the quantity is not a number or is negative.
   * - ``lowestTierPrice()``
     - Returns the price tier of a unit with the smallest minimum quantity, whatever its price.
   * - ``groupPricesByQuantity()``
     - Groups the ``prices`` attribute by minimum quantity, with the price of each unit for this quantity.
   * - ``groupPricesByUnit()``
     - Returns the first price of each unit, in the order of the ``prices`` attribute.

For example, the following code finds the price of 12 items. With price tiers for 1 and 10 items, ``findTierPrice()`` returns the tier for 10 items:

.. code-block:: typescript

    import { findTierPrice, toPriceTiers } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const tiers = toPriceTiers(product.attributes?.prices);
    const tier = findTierPrice(tiers, 'item', 12);

.. _dev-doc-headless-storefront-sdk-utilities--shopping-lists:

Shopping Lists
--------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Function
     - Description
   * - ``findItemInList()``
     - Returns the first item of a list of shopping list items with the given shopping list ID and unit code, or ``undefined``. The function does not compare the products, so pass the items of one product. Needs ``include=shoppingList,unit``.
   * - ``groupItemsByProductId()``
     - Returns the shopping list items for each of the given product IDs. Needs ``include=product``.
   * - ``getShoppingListsWithoutProduct()``
     - Returns the shopping lists whose ID is not the shopping list ID of any of the given items. Pass the items of one product to get the shopping lists without this product. Needs ``include=shoppingList`` for the items.
   * - ``getShoppingListName()``
     - Returns the name of a shopping list, or an empty string.
   * - ``getUnitLabelsByCode()``
     - Returns the short labels of the units of the shopping list items, by unit code. Needs ``include=unit``.
   * - ``hasShoppingListItemPrice()``
     - Returns ``true`` when the ``subTotal`` attribute of a shopping list item is greater than zero. Returns ``false`` for a zero subtotal and for an item without a subtotal.
   * - ``sumShoppingListItemPrices()``
     - Returns the sum of the ``subTotal`` attributes of the items for which ``hasShoppingListItemPrice()`` returns ``true``.

.. _dev-doc-headless-storefront-sdk-utilities--localization:

Localization
------------

The ``findDefaultLocale()`` function returns the localization whose ``_default`` attribute is ``true`` from the normalized response of the ``localizations`` resource.

.. _dev-doc-headless-storefront-sdk-utilities--search:

Search
------

The ``escapeSearchQuery()`` function escapes the backslashes and the double quotes of a string for a quoted value in a ``searchQuery`` filter. Use it for text entered by a customer user. It does not encode the string for a URL. The product search route of the Nuxt reference storefront builds its filter as follows:

.. code-block:: typescript

    import { escapeSearchQuery } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const searchQuery = `allText ~ "${escapeSearchQuery(phrase)}"`;

.. _dev-doc-headless-storefront-sdk-utilities--jsonld:

Structured Data (JSON-LD)
-------------------------

The following functions create `schema.org <https://schema.org/>`__ data in the JSON-LD format for product pages, product listings, and breadcrumbs. Search engines read this data to understand the content of a page. The functions that create one node return ``undefined`` when the data is not enough for the node.

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Function
     - Description
   * - ``buildProductJsonLd()``
     - Returns a ``Product`` node from the attributes of a product, with the name, the SKU, the description, and an offer. The description is the ``metaDescription`` attribute, or the short or long description without HTML tags. The ``url`` and ``image`` options set the absolute URLs of the product page and the images. Returns ``undefined`` when the product does not have a name.
   * - ``buildOfferJsonLd()``
     - Returns an ``Offer`` node from the attributes of a product. The price is the price of the first unit in the ``prices`` attribute, which is not always the default unit of the product, for the smallest minimum quantity of this unit. The availability is ``PreOrder`` when the ``upcoming`` attribute is ``true``, and ``InStock`` otherwise. The function does not read the inventory status. Returns ``undefined`` when the product does not have prices.
   * - ``selectBaseOfferPrice()``
     - Returns the price used by ``buildOfferJsonLd()``.
   * - ``buildBreadcrumbListJsonLd()``
     - Returns a ``BreadcrumbList`` node from a list of breadcrumbs with the ``name`` and the absolute ``item`` URL. Returns ``undefined`` for an empty list.
   * - ``buildItemListJsonLd()``
     - Returns an ``ItemList`` node from a list of nodes, for example, the products of a search results page.
   * - ``buildJsonLdGraph()``
     - Puts one or more nodes into a JSON-LD document with a ``@graph``. Leaves out ``undefined`` nodes.
   * - ``serializeJsonLd()``
     - Converts a JSON-LD document into a string for a ``<script type="application/ld+json">`` element. It escapes ``<``, so the data cannot close the ``script`` element.
   * - ``ItemAvailability``
     - The schema.org URLs of the ``InStock``, ``OutOfStock``, ``PreOrder``, and ``BackOrder`` availability values.

The product page of the Nuxt reference storefront adds one JSON-LD document with the product and the breadcrumbs. ``pageUrl``, ``imageUrl``, and ``storefrontUrl`` in this example are absolute URLs, and ``breadcrumbs`` comes from the example in `Products`_:

.. code-block:: typescript

    import {
        buildBreadcrumbListJsonLd,
        buildJsonLdGraph,
        buildProductJsonLd,
        serializeJsonLd,
    } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const graph = buildJsonLdGraph([
        buildProductJsonLd(product.attributes, { url: pageUrl, image: imageUrl }),
        buildBreadcrumbListJsonLd(breadcrumbs.map(crumb => ({
            name: crumb.label,
            item: new URL(crumb.to, storefrontUrl).href,
        }))),
    ]);

    const script = graph ? serializeJsonLd(graph) : undefined;

.. include:: /include/include-links-dev.rst
   :start-after: begin
