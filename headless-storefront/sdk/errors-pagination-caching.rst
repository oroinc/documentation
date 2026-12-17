:title: Errors and Pagination | OroCommerce Headless Storefront

.. meta::
   :description: The errors thrown by the Storefront JavaScript SDK, error handling in middleware, pagination parameters and the total number of records, and the request retry of OAuthMiddleware

.. _dev-doc-headless-storefront-sdk-errors-pagination-caching:

Errors and Pagination
=====================

The behavior described on this page applies to all API methods of the Storefront JavaScript SDK.

.. _dev-doc-headless-storefront-sdk-errors-pagination-caching--errors:

Errors
------

The SDK defines the following error classes:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Error
     - Thrown when
   * - ``ResponseError``
     - The response has an error status, outside the ``2xx`` range. The ``response`` property contains the ``Response`` object of the Fetch API.
   * - ``FetchError``
     - The request fails without a response, for example, because of a network error. The ``cause`` property contains the original error.
   * - ``RequiredError``
     - A required parameter of the API method is missing. The ``field`` property contains the name of the parameter.

The SDK exports these error classes from the ``@oroinc-enterprise/storefront-json-api-sdk`` entry point. An API method also throws the errors thrown by middleware, and the error of ``response.json()`` when the body of a successful response is not valid JSON.

For an error response, the Storefront API returns the errors in the ``errors`` array of a JSON:API document. An error can have the ``status``, ``title``, and ``detail`` properties, and the ``source`` property with a ``pointer`` to the invalid attribute or relationship of the request. To read the errors, parse the body of ``error.response``. The following example logs the errors of the API and throws all other errors again:

.. code-block:: typescript

    import { ResponseError } from '@oroinc-enterprise/storefront-json-api-sdk';

    try {
        await shoppingListItems.shoppinglistitemsPost({ quantity: 1, product: 2, unit: 'item' });
    } catch (error) {
        if (!(error instanceof ResponseError)) {
            throw error;
        }

        const body = await error.response.json().catch(() => null);

        if (!Array.isArray(body?.errors) || body.errors.length === 0) {
            throw error;
        }

        for (const apiError of body.errors) {
            console.log(error.response.status, apiError.detail ?? apiError.title, apiError.source?.pointer);
        }
    }

For the error format and the status codes of the API, see :ref:`Error Messages <web-services-api--error-messages>` and :ref:`Response Status Codes <web-services-api--response-status-codes>`.

.. _dev-doc-headless-storefront-sdk-errors-pagination-caching--middleware-errors:

Handle Errors in Middleware
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SDK calls the ``onError`` method of each middleware, in the order of the middleware, when a request fails or the response has an error status. The SDK does not call it for a ``RequiredError``, because this error is thrown before the request. The ``onError`` method receives the error and, if there is a response, a copy of the response. The ``onError`` method can do one of the following:

* return a ``Response`` object to use instead of the failed response;
* throw an error, so the API method throws this error;
* return nothing, so the SDK keeps the error or the response as it is.

The SDK calls the next ``onError`` method also after a method returns a response. When all ``onError`` methods return nothing, the API method throws a ``FetchError`` for a failed request. For an error response, the SDK runs the ``post`` methods of the middleware, and the API method throws a ``ResponseError`` if the final response still has an error status.

The SDK runs the ``onError`` methods before the ``post`` methods. When an ``onError`` method throws an error, the ``post`` methods do not run. So ``OAuthMiddleware`` does not refresh the access token after a ``401`` response in this case, because it does this in its ``post`` method (see :ref:`Refresh and Error-Handling Middleware <dev-doc-headless-storefront-sdk-authentication--refresh-middleware>`).

The Nuxt reference storefront converts the SDK errors to the HTTP errors of its server routes with the following middleware. The ``createError()`` function comes from the H3 server of Nuxt:

.. code-block:: typescript

    import type { Middleware } from '@oroinc-enterprise/storefront-json-api-sdk';

    export const ApiErrorMiddleware: Middleware = {
        async onError({ error, response }) {
            if (response) {
                let data;

                try {
                    data = await response.json();
                } catch {
                    // If parsing fails, we can ignore the response body
                }

                throw createError({
                    statusCode: response.status,
                    statusMessage: response.statusText || 'API request failed',
                    data,
                    cause: error,
                });
            }

            throw createError({ statusCode: 502, statusMessage: 'Bad Gateway', cause: error });
        },
    };

For the error handling of a headless storefront, see :ref:`Error Handling <dev-doc-headless-storefront-architecture-error-handling>` and :ref:`Handle API Errors <dev-doc-headless-storefront-how-to-handle-api-errors>`.

.. _dev-doc-headless-storefront-sdk-errors-pagination-caching--pagination:

Pagination
----------

The collection methods of the API client accept the ``pageNumber`` and ``pageSize`` parameters for the ``page[number]`` and ``page[size]`` parameters of the API. For the default values, see :ref:`Pagination Filter <web-services-api--filters--pagination>`.

.. code-block:: typescript

    const page = await products.productsGet({
        pageNumber: 2,
        pageSize: 25,
        sort: 'id',
    }) as ProductsCollectionModelNormalized;

Use the same sort order for all pages of a collection, for example, ``sort: 'id'``. A record added or deleted between two requests can still move other records to another page.

To get the total number of records, send the ``X-Include: totalCount`` request header. The API returns the number in the ``X-Include-Total-Count`` response header (see :ref:`HTTP Header Specifics <web-services-api--http-header-specifics>`). To send the header, use the ``xInclude`` parameter of the method or the ``headers`` option of the configuration.

The normalized response of an API method does not include the response headers. To read the ``X-Include-Total-Count`` header, use one of the following:

* the ``Raw`` method of the operation, for example, ``productsGetRaw()``, which returns the ``Response`` object in the ``raw`` property;
* a ``post`` middleware, which receives the response (see :ref:`Middleware <dev-doc-headless-storefront-sdk-api-client--middleware>`).

.. code-block:: typescript

    const response = await products.productsGetRaw({ pageNumber: 1, pageSize: 25, xInclude: 'totalCount' });

    const totalCountHeader = response.raw.headers.get('X-Include-Total-Count');
    const totalCount = totalCountHeader !== null ? Number(totalCountHeader) : undefined;
    const page = await response.normalizedValue?.<ProductsCollectionModelNormalized>();

The example checks the header before it converts the value, because ``Number(null)`` is ``0``, and a missing header would look like an empty collection.

If the response document contains the ``links`` or ``meta`` section, the normalized collection contains them as the ``links`` and ``meta`` properties of the array. ``JSON.stringify()`` does not include these properties. So when a server route returns the collection, put them into the response explicitly, or pass them in response headers.

The Nuxt reference storefront sets ``X-Include: totalCount`` in the ``headers`` option of its configuration. With a ``post`` middleware, the reference storefront copies the ``X-Include-Total-Count`` header of the product search response to the response of its server route.

Retries
-------

The API client does not send failed requests again. Only ``OAuthMiddleware`` does: after a ``401`` response, the middleware refreshes the access token and sends the request again, once. This retry does not run when the ``onError`` method of another middleware throws an error for the ``401`` response (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`).

To repeat a request after another error, implement it in your application or in the ``onError`` method of a middleware, which can return the response of a repeated request. Check the error and the HTTP method first: after a network error, OroCommerce may have processed the request already, so a repeated ``POST`` request can create a resource twice.

Caching
-------

The SDK does not cache API responses. Each call of an API method sends a request with the ``fetchApi`` function of the configuration. To cache responses, use a middleware, the data fetching of your application, or the HTTP cache of the runtime.

For caching in a headless storefront, see :ref:`Rendering and Caching <dev-doc-headless-storefront-architecture-rendering-and-caching>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
