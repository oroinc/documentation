:title: Installation and Configuration | OroCommerce Headless Storefront

.. meta::
   :description: Install the Storefront JavaScript SDK package and configure the API client with the OroCommerce URL, request headers, middleware, and response options

.. _dev-doc-headless-storefront-sdk-installation-and-configuration:

Installation and Configuration
==============================

The SDK code does not import any framework, so the SDK can be used without the Nuxt reference storefront.

Install the SDK
---------------

The SDK is distributed as the ``@oroinc-enterprise/storefront-json-api-sdk`` package through the Oro package registry. Before you install the package, configure your project to access the registry as described in :ref:`Prerequisites <dev-doc-headless-storefront-get-started-prerequisites>`.

To install the SDK, run the following command in your project:

.. code-block:: bash

    pnpm add @oroinc-enterprise/storefront-json-api-sdk@<VERSION>

Replace ``<VERSION>`` with the SDK version for your OroCommerce version (see :ref:`Version Compatibility <dev-doc-headless-storefront-reference-version-compatibility>`). When your application also uses other headless storefront packages, install the same version of all of them (see :ref:`Development Tools and Compatibility <dev-doc-headless-storefront-overview-development-tools>`).

Runtime Requirements
^^^^^^^^^^^^^^^^^^^^

The SDK sends requests with the Fetch API. By default, it uses the global ``fetch`` function. In a runtime without a global ``fetch`` function, pass a Fetch API-compatible function in the ``fetchApi`` option of the configuration.

All entry points of the package (``@oroinc-enterprise/storefront-json-api-sdk``, ``/middleware``, and ``/utils``) are available as ECMAScript modules (ESM) and CommonJS modules.

The SDK supports Node.js 24 LTS or later, and the browsers listed in :ref:`Browsers <dev-doc-headless-storefront-reference-browser-and-runtime-support--browsers>`.

Project-Specific SDK
^^^^^^^^^^^^^^^^^^^^

The API client of the package has only the API classes of the Storefront API resources used by the Nuxt reference storefront (see :ref:`OpenAPI Specification Requirements <dev-doc-headless-storefront-sdk-extending--specification>`). For other resources, or custom resources and fields of your OroCommerce application, generate a project-specific SDK from the OpenAPI specification of your application (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

Configure the API Client
------------------------

Each API class of the SDK takes a ``Configuration`` object with the URL of OroCommerce, the default request headers, the middleware, and other options of the HTTP requests:

.. code-block:: typescript

    import { Configuration, ProductsApi } from '@oroinc-enterprise/storefront-json-api-sdk';

    const config = new Configuration({
        basePath: 'https://acme.example.com',
        headers: {
            Accept: 'application/vnd.api+json',
        },
    });

    const productsApi = new ProductsApi(config);

One ``Configuration`` object can be passed to several API classes.

.. _dev-doc-headless-storefront-sdk-installation-and-configuration--base-url:

Base URL
^^^^^^^^

Set ``basePath`` to the URL of the OroCommerce application, without ``/api`` and without a trailing slash. The client appends the path of the operation, such as ``/api/products``, to ``basePath`` without changes:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - ``basePath``
     - URL of the product list
   * - ``https://acme.example.com``
     - ``https://acme.example.com/api/products``
   * - ``https://acme.example.com/shop``
     - ``https://acme.example.com/shop/api/products``
   * - ``https://acme.example.com/api`` (wrong)
     - ``https://acme.example.com/api/api/products``
   * - ``https://acme.example.com/`` (wrong)
     - ``https://acme.example.com//api/products``

When ``basePath`` is not set, the client uses the server URL from the OpenAPI specification used to generate the SDK (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`). Set ``basePath`` in your application, so that requests go to the OroCommerce application of each environment.

Request Headers
^^^^^^^^^^^^^^^

The generated client does not add the ``Accept`` header to requests. Set the default request headers in the ``headers`` option. The Nuxt reference storefront sets the following headers:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Header
     - Purpose
   * - ``Accept: application/vnd.api+json``
     - The JSON:API media type. A Storefront API request should have this header (see :ref:`Client Requirements <web-services-api--client-requirements>`).
   * - ``X-Include: totalCount``
     - Asks OroCommerce for the total number of records of a list. The Nuxt reference storefront uses this number for pagination.

For the ``X-Localization-ID`` and ``X-Currency`` headers, see :ref:`HTTP Header Specifics <web-services-api--http-header-specifics>`.

Configuration Options
^^^^^^^^^^^^^^^^^^^^^

The ``Configuration`` class accepts the following options:

.. list-table::
   :header-rows: 1
   :widths: 22 52 26

   * - Option
     - Description
     - Default value
   * - ``basePath``
     - The URL of the OroCommerce application (see :ref:`Base URL <dev-doc-headless-storefront-sdk-installation-and-configuration--base-url>`).
     - The server URL from the OpenAPI specification
   * - ``headers``
     - The default headers of the requests, for example, ``Accept`` and ``X-Localization-ID``.
     - None
   * - ``middleware``
     - The middleware that processes the requests, the responses, and the errors (see :ref:`Middleware <dev-doc-headless-storefront-sdk-api-client--middleware>`).
     - None
   * - ``fetchApi``
     - The Fetch API-compatible function that sends the requests, for example, a mock function in tests.
     - The global ``fetch`` function
   * - ``credentials``
     - The ``credentials`` option of the Fetch API requests. It defines whether a browser sends its cookies with the requests. This option does not set the OAuth 2.0 access token (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`).
     - Not set, so the default of the Fetch API applies
   * - ``queryParamsStringify``
     - The function that converts the query parameters to a query string. A custom function must keep the format of the filter, sorting, inclusion, and pagination parameters of the Storefront API.
     - The ``querystring`` function of the SDK
   * - ``normalizeApiJson``
     - Defines whether the API methods return the normalized data of the response or the JSON:API document (see :ref:`Responses <dev-doc-headless-storefront-sdk-api-client--responses>`). This option does not change the TypeScript return types of the API methods.
     - ``true``

The ``Configuration`` class also accepts the ``username``, ``password``, ``apiKey``, and ``accessToken`` options of the OpenAPI Generator ``typescript-fetch`` client. With the ``accessToken`` option, the generated client sends the token value in the ``Authorization`` header without the ``Bearer`` prefix. To send an OAuth 2.0 access token with Storefront API requests, use ``OAuthMiddleware``, which adds the ``Authorization: Bearer <token>`` header (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`).

.. _dev-doc-headless-storefront-sdk-installation-and-configuration--reuse:

Reuse API Objects in a Server Application
-----------------------------------------

A storefront server handles the requests of many customer users at the same time. So in a server application, create the configuration and the API objects once, and add the middleware of each request with ``withMiddleware()``:

.. code-block:: typescript

    // Once, for all requests
    const config = new Configuration({ basePath, headers });
    const baseProductsApi = new ProductsApi(config);

    // For each request, with the OAuthMiddleware object of the current session
    const productsApi = baseProductsApi.withMiddleware(oauthMiddleware);
    const products = await productsApi.productsGet({ pageSize: 25 });

The ``withMiddleware()`` method returns a copy of the API object with the added middleware and does not change the original object. The copy uses the same ``Configuration`` object as the original object. So put into the configuration only the settings that are the same for all requests, for example, the URL of OroCommerce and the ``Accept`` header. Pass the access token of a customer user or a guest only through the middleware of each request.

The Nuxt reference storefront creates one configuration and one object of each API class when it handles the first request. For a request of a signed-in customer user or a guest, the reference storefront calls ``withMiddleware()`` with the ``OAuthMiddleware`` object of the storefront application session. For ``OAuthMiddleware``, see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
