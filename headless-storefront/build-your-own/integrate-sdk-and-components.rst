:title: Integrate the SDK and UI Components | OroCommerce Headless Storefront

.. meta::
   :description: Install the Storefront JavaScript SDK and the UI component library in a storefront of your own, set up the SDK on the storefront server, use the components with the API data, and integrate embedded pages

.. _dev-doc-headless-storefront-build-your-own-integrate-sdk-and-components:

Integrate the SDK and UI Components
===================================

This page describes how a storefront built without the reference storefront layer uses the Storefront JavaScript SDK and the UI component library. In the server-based architecture of this section, the storefront server sends the Storefront API requests with the SDK, and the pages of the storefront show the data and handle the actions of the user. For the setup steps of each library, the page links to the SDK and UI component library pages.

Install the Packages
--------------------

The packages are distributed through the Oro package registry (see :ref:`Access to the Oro Package Registry <dev-doc-headless-storefront-get-started-prerequisites--registry>`).

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Package
     - Installation
   * - ``@oroinc-enterprise/storefront-json-api-sdk``
     - Required. The SDK generator, the OAuth 2.0 middleware, and the storefront utilities (see :ref:`Installation and Configuration <dev-doc-headless-storefront-sdk-installation-and-configuration>`).
   * - ``@oroinc/commerce-ui``
     - Optional. The framework-agnostic foundation of the UI component library, for an application without Vue (see :ref:`Installation <dev-doc-headless-storefront-ui-components-installation>`).
   * - ``@oroinc/commerce-ui-vue``
     - Optional. The Vue 3 components of the UI component library. In a Vue 3 application, install it with ``vue``, ``vue-router``, and ``sass`` (see :ref:`Installation <dev-doc-headless-storefront-ui-components-installation>`).
   * - ``@oroinc/validation``
     - Optional. Client-side constraints for the validation rules of OroCommerce storefront forms (see :ref:`Form Validation <dev-doc-headless-storefront-ui-components-component-catalog--validation>`). The package does not load the validation rules from OroCommerce, and OroCommerce validates the submitted data again.

Install the same version of all headless storefront packages, and select the version for your OroCommerce version (see :ref:`Version Compatibility <dev-doc-headless-storefront-reference-version-compatibility>`).

The API client of the SDK package has only the API classes of the resources used by the Nuxt reference storefront. When your storefront uses other resources, or custom resources and fields of your OroCommerce application, generate a project-specific SDK from the OpenAPI specification of this application, and use it instead of the SDK package (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

Set Up the SDK on the Storefront Server
---------------------------------------

The storefront server handles the requests of many visitors at the same time. So create the ``Configuration`` object and the API objects once, and add the ``OAuthMiddleware`` object of the current storefront application session to each request with ``withMiddleware()`` (see :ref:`Reuse API Objects in a Server Application <dev-doc-headless-storefront-sdk-installation-and-configuration--reuse>`). For the ``OAuthMiddleware`` object of a session, see :ref:`Implement Authentication <dev-doc-headless-storefront-build-your-own-implement-authentication>`.

Set the following options in the ``Configuration`` object:

* ``basePath`` --- The URL of OroCommerce, without ``/api`` and without a trailing slash (see :ref:`Base URL <dev-doc-headless-storefront-sdk-installation-and-configuration--base-url>`).
* ``headers`` --- ``Accept: application/vnd.api+json``, because the generated client does not add it. Add ``X-Include: totalCount`` when your pages show the total number of records (see :ref:`Storefront API Request Configuration <dev-doc-headless-storefront-architecture-data-fetching--request-config>`).

All requests share the ``Configuration`` object. So do not put the values of one visitor into it, such as an access token, or the localization or currency selected by a customer user. Pass the localization and the currency of a request in the ``xLocalizationID`` and ``xCurrency`` parameters of the API method instead.

.. _dev-doc-headless-storefront-build-your-own-integrate-sdk-and-components--endpoints:

Server Endpoints for the Pages
------------------------------

The pages request their data from the endpoints of the storefront server. Each endpoint sends the Storefront API requests with the SDK. The endpoints do not have to match the Storefront API resources one to one, and an endpoint can combine several Storefront API requests. For the endpoints of the Nuxt reference storefront and the steps of each endpoint, see :ref:`Server Routes <dev-doc-headless-storefront-architecture-data-fetching--server-routes>`.

The following example shows the code of a product endpoint without the code of a framework. The function receives the product ID from the request and the ``OAuthMiddleware`` object of the session, or ``null`` for a request without a session:

.. code-block:: typescript

    import { Configuration, ProductsApi } from '@oroinc-enterprise/storefront-json-api-sdk';
    import type { ProductsModelNormalized } from '@oroinc-enterprise/storefront-json-api-sdk';
    import type { OAuthMiddleware } from '@oroinc-enterprise/storefront-json-api-sdk/middleware';

    // Once for the process
    const config = new Configuration({
        basePath: 'https://commerce.example.com',
        headers: { Accept: 'application/vnd.api+json' },
    });
    const baseProductsApi = new ProductsApi(config);

    // For each request to the product endpoint of the storefront server
    export const getProduct = async (
        productId: string,
        oauthMiddleware: OAuthMiddleware | null,
    ): Promise<ProductsModelNormalized> => {
        const id = Number(productId);
        if (!Number.isInteger(id) || id <= 0) {
            throw new Error('The product ID must be a positive integer');
        }

        const productsApi = oauthMiddleware ? baseProductsApi.withMiddleware(oauthMiddleware) : baseProductsApi;

        return await productsApi.productsIdGet({
            id,
            include: 'images,inventoryStatus',
        }) as ProductsModelNormalized;
    };

The endpoint returns the normalized product as JSON, and the page passes the product data to its components. Without the middleware, the SDK sends the request without an access token. The ``as`` assertion is needed because the generated methods return the normalized type or the raw type (see :ref:`API Client <dev-doc-headless-storefront-sdk-api-client>`).

An endpoint defines the Storefront API request parameters accepted from the browser. In the example, the browser can set only the product ID. Validate the parameters sent by the browser, and set limits for the page size, the included relationships, the fields, and the filters accepted from the browser. OroCommerce checks the access to the data of each request, but it does not limit these parameters for your storefront. The ``GET`` routes of the reference storefront pass all query parameters of the request to the SDK, so the browser can set any of these parameters.

For the errors of the Storefront API and their handling in middleware, see :ref:`Errors and Pagination <dev-doc-headless-storefront-sdk-errors-pagination-caching>`. ``OAuthMiddleware`` refreshes the tokens and repeats a request after a ``401 Unauthorized`` response, and the error-handling code of your storefront converts the other errors into the responses of your endpoints. A middleware that throws an error for a ``401 Unauthorized`` response in its ``onError`` method prevents this refresh (see :ref:`Refresh and Error-Handling Middleware <dev-doc-headless-storefront-sdk-authentication--refresh-middleware>`).

The normalized result of an API method does not contain the response headers, such as ``X-Include-Total-Count``. To read them, use the ``Raw`` method of the API method, or read them in a middleware (see :ref:`API Client <dev-doc-headless-storefront-sdk-api-client>`).

For the product, price, shopping list, and search data in the API responses, the SDK provides helper functions (see :ref:`Storefront Utilities <dev-doc-headless-storefront-sdk-utilities>`).

Use the UI Components
---------------------

The UI component library does not request data, does not manage sessions, and does not keep the commerce state, such as the shopping lists. Your pages request the data from the endpoints of the storefront server, pass it to the components in their props, and handle the events of the components.

The components of the library are general storefront components, such as buttons, forms, dialogs, and data grids. The commerce components of the Nuxt reference storefront, such as the product listing and the shopping list widget, are part of the reference storefront layer. So a storefront of your own implements its commerce components with the components of the library or with its own components.

In a Vue 3 application, set up the library as described in :ref:`Vue 3 Application <dev-doc-headless-storefront-ui-components-framework-integration--vue>` in Framework Integration. The section covers the plugins, the directives, the files to serve, and the SCSS configuration. In an application built with another framework, use the framework-agnostic foundation of the library, as described in :ref:`Other Frameworks <dev-doc-headless-storefront-ui-components-framework-integration--other>` in Framework Integration.

To change the theme values, such as the colors, see :ref:`Design Tokens and Styling <dev-doc-headless-storefront-ui-components-design-tokens-and-styling>`.

Forms and Validation Errors
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The ``Form`` component and the ``useOroForm`` composable validate the form values in the browser (see :ref:`Form Validation <dev-doc-headless-storefront-ui-components-component-catalog--validation>`). The page then sends the form values to an endpoint of the storefront server, and the endpoint sends them to the Storefront API. OroCommerce validates the submitted data again, checks the access, and returns the validation errors in the error response of the Storefront API. The ``source.pointer`` property of each error points to the attribute or the relationship of the request, for example, ``/data/attributes/firstName``.

To show these errors at the form fields, pass a function in the ``toFormErrors`` option of the form. The function converts the errors of the response to form errors, for example, the ``/data/attributes/firstName`` pointer to the ``firstName`` field. The ``Form`` component shows the errors without a field, or for a field that is not in the form, at the top of the form.

The Nuxt reference storefront creates this function with the ``useOroFormErrors()`` composable. This composable is part of the reference storefront layer, so a storefront of your own implements its own function. For the conversion rules of the reference storefront, see :ref:`Handle API Errors <dev-doc-headless-storefront-how-to-handle-api-errors>`.

.. _dev-doc-headless-storefront-build-your-own-integrate-sdk-and-components--embedded:

Integrate Embedded Pages
------------------------

Embedded pages show storefront pages rendered by OroCommerce, such as the order history, in your storefront (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`). The ``oro-embedded-fragment`` module of the reference storefront layer is a Nuxt module and is not a separate package. So a storefront of your own implements the following parts:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Part
     - Description
   * - OroCommerce storefront session
     - The storefront server opens the session with Session Transfer and the ``oro_storefront_embedded_session`` target route, and keeps the session cookie (see :ref:`Session Transfer for Embedded Pages <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-embedded>`).
   * - Fragment endpoint
     - Sends the fragment request to ``/embedded/fragment/<fragment>`` in OroCommerce with the session cookie, and returns the fragment to the browser (see :ref:`Fragment Request <bundle-docs-commerce-storefront-embedded-bundle--fragment-request>`).
   * - Fragment component
     - Adds the stylesheets, inserts the markup, loads the JavaScript runtime of OroCommerce, calls its ``init()`` function, and calls ``dispose()`` before it removes the markup (see :ref:`JavaScript Runtime <bundle-docs-commerce-storefront-embedded-bundle--javascript-runtime>`).
   * - Proxy
     - Forwards the AJAX requests and form submissions of the runtime to OroCommerce with the session cookie and the ``X-Oro-Embedded`` header, and passes the CSRF cookie of OroCommerce to the browser (see :ref:`AJAX Requests <dev-doc-headless-storefront-architecture-request-flow--embedded>` in Request Flows).
   * - Storefront pages at the OroCommerce paths
     - Open the links inside a fragment, or handle them in the ``navigate`` option of the runtime (see :ref:`Navigation <dev-doc-headless-storefront-architecture-embedded-pages--navigation>`).

The proxy of the reference storefront forwards requests only to the configured OroCommerce URL, refuses cross-site requests, and removes the cookies of the OroCommerce responses, except for the CSRF cookie (see :ref:`Security <dev-doc-headless-storefront-architecture-embedded-pages--security>`).

When OroCommerce redirects a fragment request, the reference storefront opens a new session with Session Transfer and sends the fragment request again, once (see :ref:`Session Transfer for Embedded Pages <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-embedded>`).

When a customer user or a guest changes the localization or the currency in your storefront, send the new values to the ``/embedded/preferences`` endpoint of OroCommerce, so that the embedded pages use them. The request needs the OroCommerce storefront session and a CSRF token. OroCommerce stores the values in the settings of a customer user, or in the OroCommerce storefront session of a guest (see :ref:`Endpoints <bundle-docs-commerce-storefront-embedded-bundle--endpoints>`).

.. include:: /include/include-links-dev.rst
   :start-after: begin
