:title: Product Catalog, Search, and Navigation | OroCommerce Headless Storefront

.. meta::
   :description: Storefront API resources for products, product search, and the master catalog, and the product listings, search, product page, and menus of the Nuxt reference storefront

.. _dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation:

Product Catalog, Search, and Navigation
=======================================

This page describes the Storefront API resources for products, product listings, search results, and navigation data, and the catalog pages and menus of the Nuxt reference storefront.

OroCommerce Concepts
--------------------

The master catalog organizes products in a tree of categories. A web catalog defines another navigation structure, with content nodes for categories, product collections, products, and landing pages. The storefront finds products through the website search index, which can also select the products of a category, a product collection, or a brand. OroCommerce applies the visibility settings of the products and categories to each request, so a customer user or a guest receives only the products and categories visible to them. For the details, see :ref:`Product Management Concept Guide <concept-guides--product-management>`, :ref:`Master Catalog Management Concept Guide <concept-guide-master-catalog>`, and :ref:`Manage Category Visibility <master-catalog-visibility>`.

Web catalogs and landing pages are described in more detail in :ref:`Content Management and Web Catalogs <dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs>`, and prices and inventory in :ref:`Pricing and Inventory <dev-doc-headless-storefront-commerce-capabilities-pricing-and-inventory>`.

API Resources and Permissions
-----------------------------

The Storefront API has the following resources for the catalog. All of them are read-only:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Resource
     - Data
   * - ``products``
     - The product data, such as the name, the SKU, the descriptions, the product type, the product units (``unitPrecisions``), the prices, the inventory status, the images, the category, the variants of a configurable product, and the kit items of a product kit. The ``productAttributes`` field contains the visible product attributes.
   * - ``productsearch``
     - Product listings and search results from the website search index. The ``searchQuery`` filter selects the products, the ``aggregations`` filter returns aggregated values, such as the number of products of each product type, and the ``sort`` parameter sorts the results, for example, by relevance, name, SKU, or minimal price. Each result has the ``product`` relationship to the ``products`` resource. The resource supports only the list operation.
   * - ``mastercatalogtree``
     - The nodes of the master catalog tree visible to the customer user, with the ``parent``, ``path``, and ``category`` relationships. The ``order`` field gives the order of the nodes configured in the back-office.
   * - ``mastercatalogcategories``
     - The categories of the master catalog, with the title, the descriptions, the URL, the images, and the ``categoryPath`` relationship from the top category to the category.
   * - ``productcollection``
     - The products of a product collection of a web catalog node. It supports the same ``searchQuery`` and ``aggregations`` filters as ``productsearch``.
   * - ``productimages``, ``productunits``, ``productinventorystatuses``, ``productfamilies``, ``brands``, ``productkititems``, ``productkititemproducts``
     - The related resources of the products.
   * - ``menus``
     - The items of a storefront menu of OroCommerce as a flat list, with the label, the URI, and the ``parent`` relationship of each item. The ``menu`` filter selects the menu (``frontend_menu`` by default), and the ``depth`` filter limits the depth of the menu tree. The resource supports only the list operation.
   * - ``routes``
     - Resolves a storefront URL to the API resource of the page, such as a product or a category (see :ref:`Content Management and Web Catalogs <dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs--api-based>`).

Use the resources in the following way:

* ``products`` for a product page;
* ``productsearch`` for product listings and search, with filters, sorting, and aggregated values;
* ``productcollection`` for the products of a product collection of a web catalog;
* ``mastercatalogtree`` and ``mastercatalogcategories`` for category menus and category pages;
* ``menus`` for the menus configured in OroCommerce;
* ``routes`` to find the resource of a storefront URL.

The ``searchQuery`` filter of ``productsearch`` has its own query language, for example, ``name ~ "headlamp" and minimalPrice < 10``. It accepts fields such as ``allText``, ``sku``, ``name``, ``inventory_status``, ``category``, ``productCollection``, ``brand``, and ``minimalPrice``, and the product attributes marked as filterable. For example, ``sku ~ "8TF"`` selects the products whose SKU contains ``8TF``, and ``inventory_status = "in_stock"`` selects the products in stock. For the full syntax, see the documentation of the ``productsearch`` resource in the :ref:`API sandbox <web-services-api--sandbox>` at ``https://<hostname>/api/doc``. For the filters of the other resources, see :ref:`Filters <web-services-api--filters>`.

A customer user and a guest can read the catalog resources. A guest needs one of the following:

* the **Enable Guest Storefront API** option, for requests without an access token;
* an access token of a customer visitor.

Without either of them, the API returns ``401 Unauthorized`` (see :ref:`Guest Access <dev-doc-headless-storefront-architecture-authentication-and-sessions--guest-access>`).

Reference Storefront Implementation
-----------------------------------

The Nuxt reference storefront implements the catalog with API-based pages:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Page
     - Implementation
   * - Search results, ``/product`` and ``/product/search``
     - ``app/pages/product/index.vue`` shows the products that match the ``search`` query parameter, or all products without it.
   * - Product listings of the menus
     - Each menu item with the ``products`` resource type defines a route with a product listing. The ``filterSearchQuery`` value of the item selects the products, for example, ``category = 3`` (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).
   * - Product page, ``/product/view/<id>``
     - ``app/pages/product/view/[id].vue`` shows the product with its images, category breadcrumbs, inventory status, prices, and the shopping list controls.

The pages get their data from the following server routes:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Server route
     - Storefront API request
   * - ``GET /api/productsearch``
     - ``productsearch`` with a fixed list of product fields for the listing cards, the ``product.images`` and ``product.inventoryStatus`` relationships, and an ``allText ~ "<phrase>"`` filter for the ``search`` query parameter.
   * - ``GET /api/products/<id>``
     - ``products`` with the ``images`` and ``inventoryStatus`` relationships by default. The product page also requests ``category.categoryPath`` for the breadcrumbs.
   * - ``GET /api/products``
     - ``products`` with 25 products per page by default. The layer components do not call this route.
   * - ``GET /api/menu/<menu ID>``
     - ``menus`` with the items of one OroCommerce storefront menu.

These routes do not need a session. For a request with a storefront application session, the storefront server sends the access token of the session. For a request without a session, it sends the Storefront API request without an access token, so it needs the **Enable Guest Storefront API** option. For the defaults and the query parameters of the server routes, see :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>`.

The ``OroProductSearch`` component shows a product listing. It has the following features:

* the filter sidebar, with the default filters from ``useFilterDefaultList()``, such as SKU, name, new arrivals, and price. The component converts the filters into a ``searchQuery`` expression and joins it to the ``filterSearchQuery`` value of the menu item with ``and``;
* sorting by relevance, SKU, name, and minimal price;
* the page size (10, 25, 50, or 100 products) and the pagination, with the total number from the ``X-Include-Total-Count`` header;
* the gallery, list, and compact views. The selected view is saved in the ``product-view-mode`` cookie.

The component keeps the filters, the sorting, the page size, and the page number in the URL, so a listing can be shared or bookmarked. The search field in the header shows suggestions from ``/api/productsearch``. The ``search.resultsLimit`` option of the application configuration sets the number of suggestions (6 by default).

.. _dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation--navigation:

Navigation
^^^^^^^^^^

The reference storefront gets its menus from the following sources:

* the main menu and the footer menus come from the YAML files in ``app/menus`` (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`). The reference storefront does not build these menus from the master catalog or a web catalog of OroCommerce;
* the customer account menu comes from the ``oro_customer_menu_refreshing_teal`` storefront menu of OroCommerce, through ``/api/menu/<menu ID>``. The storefront leaves out the menu items whose path does not match a page of the storefront router.

The product page builds its breadcrumbs from the category path of the product with ``getProductCategoryPath()`` (see :ref:`Products <dev-doc-headless-storefront-sdk-utilities--products>` in Storefront Utilities). For the page titles, the meta tags, and the structured data of the catalog pages, see :ref:`SEO <dev-doc-headless-storefront-commerce-capabilities-seo>`.

API-Based Implementation
------------------------

Product Listings and Search
^^^^^^^^^^^^^^^^^^^^^^^^^^^

To build a product listing or a search, request ``productsearch`` with a ``searchQuery`` filter, and include the ``product`` relationship and the related resources shown by the listing. The ``getSearchedProducts()`` function returns the products from the normalized response, and ``escapeSearchQuery()`` escapes the text entered by a customer user (see :ref:`Search <dev-doc-headless-storefront-sdk-utilities--search>` in Storefront Utilities):

.. code-block:: typescript

    import {
        ProductsearchApi,
        type ProductsearchCollectionModelNormalized,
    } from '@oroinc-enterprise/storefront-json-api-sdk';
    import { escapeSearchQuery, getSearchedProducts } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const productSearchApi = new ProductsearchApi(config);

    const rows = await productSearchApi.productsearchGet({
        filterSearchQuery: `allText ~ "${escapeSearchQuery(phrase)}" and category = 3`,
        include: 'product.images,product.inventoryStatus',
        sort: '-minimalPrice',
        pageNumber: 1,
        pageSize: 25,
    }) as ProductsearchCollectionModelNormalized;

    const products = getSearchedProducts(rows);

``config`` is the ``Configuration`` object of the SDK (see :ref:`Installation and Configuration <dev-doc-headless-storefront-sdk-installation-and-configuration>`). In this example:

* ``category = 3`` limits the search to one category. Without it, the search covers all products;
* the ``-`` prefix of ``-minimalPrice`` sorts the products from the highest minimal price;
* ``include`` adds the related resources to the response, so the listing can show the images and the inventory status of each product without other requests.

To get the total number of products for the pagination, see :ref:`Pagination <dev-doc-headless-storefront-sdk-errors-pagination-caching--pagination>`.

.. _dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation--aggregations:

Filter Values with Aggregations
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For a filter sidebar, request aggregated values together with the search results. The ``filterAggregations`` parameter contains a comma-separated list of aggregations, each as a field name and a function, such as ``count``. The ``count`` function returns each value of the field with the number of products that have it. The aggregations accept the fields of the ``searchQuery`` filter and the filterable product attributes:

.. code-block:: typescript

    const rows = await productSearchApi.productsearchGet({
        filterSearchQuery: 'category = 3',
        filterAggregations: 'brand count,inventoryStatus count',
        include: 'product',
    }) as ProductsearchCollectionModelNormalized;

    const brandCounts = rows.meta?.aggregatedData?.brandCount;

The response contains the results in ``meta.aggregatedData``, with a name built from the field and the function, such as ``brandCount``. A result of ``count`` is an array of objects with ``value`` and ``count``. For a relationship, such as ``brand``, ``value`` is the ID of the related resource, so request the names separately, for example, from the ``brands`` resource. For the full syntax, see the documentation of the ``productsearch`` resource in the API sandbox.

Product Pages
^^^^^^^^^^^^^

For a product page, request the product with ``ProductsApi.productsIdGet()`` and the relationships shown by the page:

.. code-block:: typescript

    import { ProductsApi, type ProductsModelNormalized } from '@oroinc-enterprise/storefront-json-api-sdk';

    const productsApi = new ProductsApi(config);

    const product = await productsApi.productsIdGet({
        id: productId,
        include: 'images,inventoryStatus,category.categoryPath',
    }) as ProductsModelNormalized;

The functions in :ref:`Storefront Utilities <dev-doc-headless-storefront-sdk-utilities>` read the product type, the units, the images, and the category path of the product. For the variants of a configurable product or the kit items of a product kit, include the ``variantProducts`` or ``kitItems`` relationship.

Menus and Category Navigation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A storefront can build its menus from the following sources:

* its own configuration, as the Nuxt reference storefront does for the main menu and the footer menus;
* the master catalog, with ``MastercatalogtreeApi.mastercatalogtreeGet()`` of a project-specific SDK. The list of nodes is not paginated, so one response contains all nodes visible to the customer user or the guest. The nodes are sorted by the ``order`` field, and the ``parent`` relationship of each node gives its place in the tree;
* a storefront menu of OroCommerce, with the ``menus`` resource;
* a web catalog, with the ``webcatalogtree`` resource (see :ref:`Content Management and Web Catalogs <dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs--api-based>`).

Customization
-------------

The data of the catalog comes from OroCommerce. To add product fields to the Storefront API, configure them in OroCommerce (see :ref:`Storefront REST API <web-api--storefront>`), and generate a project-specific SDK for them (see :ref:`Connect to a Customized OroCommerce Application <dev-doc-headless-storefront-how-to-connect-to-customized-orocommerce>`). A product attribute marked as filterable can be used in the ``searchQuery`` filter.

In the reference storefront, you can change the following parts:

* the items of the main menu and their listings, with a menu file of the same name in the ``app/menus`` directory of your application (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`);
* the product listing pages of the ``products`` resource type, with an ``app/resources/products.vue`` file in your application;
* the product page and the components of the listings (see :ref:`Customize a Component <dev-doc-headless-storefront-how-to-customize-component>`);
* the data of a page, with your own server route (see :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`).

The ``/api/productsearch`` route requests a fixed list of product fields, defined in its ``LISTING_FIELDS`` constant. A ``fieldsProducts`` query parameter replaces this list instead of extending it. So to show another product field on the listing cards, pass all fields used by the listing components together with the new field, and change the components that show it.

The ``OroProductSearch`` component passes the filters from ``useFilterDefaultList()`` to the listing. The ``OroSorting`` component has a default list of sorting options, and its ``options`` property replaces this list. To change the filters or the sorting options of the listings, replace ``OroProductSearch`` in your application (see :ref:`Customize a Component <dev-doc-headless-storefront-how-to-customize-component>`). A filter can use any field accepted by the ``searchQuery`` filter, including a filterable product attribute.

Limitations
-----------

The reference storefront has the following limitations:

* the product page shows the prices, the quantity, and the shopping list controls only for simple products, and only simple products can be added to a shopping list. Configurable products and product kits are shown without these controls;
* the main menu and the footer menus do not change when the master catalog or a web catalog changes in OroCommerce, because they come from the menu files;
* the filters of the product listings are a fixed list in ``useFilterDefaultList()``. The filterable product attributes configured in OroCommerce do not appear in the filter sidebar;
* a filter selected on the search results page replaces the search phrase. For example, after **In Stock Only** is selected on ``/product?search=headlamp``, the page still shows the search phrase in its title, but lists all products in stock. The ``/api/productsearch`` route builds the ``allText ~ "<phrase>"`` filter from the ``search`` query parameter, and the ``filterSearchQuery`` query parameter with the filters of the sidebar replaces it;
* the product pages are available only at ``/product/view/<product ID>``. A link to the slug of a product, for example, from an embedded page, opens the not found page of the storefront.

Common Errors
-------------

The following errors are specific to the catalog. For the errors of all requests, see :ref:`Error Handling <dev-doc-headless-storefront-architecture-error-handling>`.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Error
     - Cause
   * - ``400 Bad Request``, ``filter constraint``, for example, ``The field "<name>" is not supported.``
     - The ``searchQuery`` filter of ``productsearch`` has a field that is not supported, or a syntax error.
   * - ``400 Bad Request``, ``sort constraint``, ``Sorting by "<name>" field is not supported.``
     - The ``sort`` parameter of ``productsearch`` has a field that is not supported.
   * - ``403 Forbidden``, ``access denied exception``, ``No access to the entity.``
     - The product requested from ``products`` is disabled.
   * - ``400 Bad Request``, ``Product ID must be a positive integer``
     - The ``/api/products/<id>`` server route of the reference storefront received an ID that is not a positive integer.
   * - ``401 Unauthorized``
     - The request does not have an access token, and the **Enable Guest Storefront API** option is not selected.

.. include:: /include/include-links-dev.rst
   :start-after: begin
