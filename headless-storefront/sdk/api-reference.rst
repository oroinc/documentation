:title: API Reference | OroCommerce Headless Storefront

.. meta::
   :description: The contents of the Storefront JavaScript SDK reference: the generated API classes and models, the middleware, and the storefront utilities

.. _dev-doc-headless-storefront-sdk-api-reference:

API Reference
=============

This page lists the exports of the three entry points of the Storefront JavaScript SDK package, with links to the pages that describe them. The TypeScript declarations of the package contain the signatures of the classes, methods, and functions.

Generated API Client
--------------------

The ``@oroinc-enterprise/storefront-json-api-sdk`` entry point exports the generated API client:

* the API classes with a method for each operation, and the ``Raw`` methods (see :ref:`API Client <dev-doc-headless-storefront-sdk-api-client>`);
* the request types, the models, the ``Resolved`` and ``Normalized`` response types, the model functions, and the enumerations (see :ref:`TypeScript Types and Models <dev-doc-headless-storefront-sdk-typescript-types>`);
* the ``Configuration`` class (see :ref:`Installation and Configuration <dev-doc-headless-storefront-sdk-installation-and-configuration>`);
* the ``Middleware`` interface, the ``RequestContext``, ``ResponseContext``, and ``ErrorContext`` types (see :ref:`Middleware <dev-doc-headless-storefront-sdk-api-client--middleware>`);
* the ``ResponseError``, ``FetchError``, and ``RequiredError`` classes (see :ref:`Errors <dev-doc-headless-storefront-sdk-errors-pagination-caching--errors>`).

The API classes, methods, and models depend on the OpenAPI specification used to generate the SDK (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`). The TypeScript declarations of the API methods contain the summaries and descriptions of the operations from the specification. For the resources, operations, and parameters of your OroCommerce application, see its API sandbox at ``https://<hostname>/api/doc`` (see :ref:`API Sandbox <web-services-api--sandbox>`).

Middleware
----------

The ``@oroinc-enterprise/storefront-json-api-sdk/middleware`` entry point exports the following classes and types. For their options and use, see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Export
     - Purpose
   * - ``OAuthMiddleware``
     - Adds the access token to API requests and refreshes the access token.
   * - ``OAuthMiddlewareConfig``
     - The options and the callbacks of ``OAuthMiddleware``.
   * - ``TokenData``
     - The tokens in a token store.
   * - ``TokenStore``
     - The interface of a token store.
   * - ``InMemoryTokenStore``
     - The token store that keeps the tokens in memory.
   * - ``RefreshCoalescer``
     - The interface of an object that shares one refresh request between several middleware objects.
   * - ``PendingRefreshCoalescer``
     - The ``RefreshCoalescer`` implementation for the middleware objects of one process.
   * - ``FetchParams``, ``RequestContext``, ``ResponseContext``
     - The types of the parameters and return values of the ``pre`` and ``post`` methods of ``OAuthMiddleware``.

Storefront Utilities
--------------------

The ``@oroinc-enterprise/storefront-json-api-sdk/utils`` entry point exports the following functions, classes, constants, and types:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Area
     - Exports
   * - :ref:`Products <dev-doc-headless-storefront-sdk-utilities--products>`
     - ``productIsSimple()``, ``productIsConfigurable()``, ``productIsKit()``, ``getProductCategoryPath()``, ``getProductUnits()``, ``getProductAvailability()``, ``getSearchedProducts()``; the types ``ProductType``, ``ProductUnit``, ``ProductCategoryAttributes``, ``ProductAvailability``, ``ProductAvailabilitySource``, ``ProductInventoryStatusLike``, ``SearchRowWithProduct``
   * - :ref:`Product images <dev-doc-headless-storefront-sdk-utilities--images>`
     - ``filterProductSources()``
   * - :ref:`Prices <dev-doc-headless-storefront-sdk-utilities--prices>`
     - ``toPriceTiers()``, ``tiersForUnit()``, ``pricedUnitCodes()``, ``findTierPrice()``, ``lowestTierPrice()``, ``groupPricesByQuantity()``, ``groupPricesByUnit()``; the types ``PriceTier``, ``PriceTyped``, ``PricesByQuantity``
   * - :ref:`Shopping lists <dev-doc-headless-storefront-sdk-utilities--shopping-lists>`
     - ``findItemInList()``, ``groupItemsByProductId()``, ``getShoppingListsWithoutProduct()``, ``getShoppingListName()``, ``getUnitLabelsByCode()``, ``hasShoppingListItemPrice()``, ``sumShoppingListItemPrices()``
   * - :ref:`Localization <dev-doc-headless-storefront-sdk-utilities--localization>`
     - ``findDefaultLocale()``
   * - :ref:`Search <dev-doc-headless-storefront-sdk-utilities--search>`
     - ``escapeSearchQuery()``
   * - :ref:`Structured data (JSON-LD) <dev-doc-headless-storefront-sdk-utilities--jsonld>`
     - ``buildProductJsonLd()``, ``buildOfferJsonLd()``, ``selectBaseOfferPrice()``, ``buildBreadcrumbListJsonLd()``, ``buildItemListJsonLd()``, ``buildJsonLdGraph()``, ``serializeJsonLd()``, ``ItemAvailability``; the types ``ProductJsonLdOptions``, ``OfferJsonLdOptions``, ``BreadcrumbItem``, ``JsonLdNode``, ``OptionalJsonLdNode``, ``JsonLdInput``, and the ``schema-dts`` types ``BreadcrumbList``, ``Graph``, ``ItemList``, ``ListItem``, ``Offer``, ``Product``, ``Thing``, ``WithContext``
   * - :ref:`OAuth 2.0 and Session Transfer <dev-doc-headless-storefront-sdk-authentication--urls>`
     - ``getAuthLoginLink()``, ``getAuthVisitorLink()``, ``getAuthLogoutLink()``, ``extractAuthorizationCode()``, ``SessionTransferApi``; the types ``AuthLoginLinkParams``, ``AuthVisitorLinkParams``, ``AuthLogoutLinkParams``, ``SessionTransferRequest``, ``SessionTransferRouteParameters``

.. include:: /include/include-links-dev.rst
   :start-after: begin
