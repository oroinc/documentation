:title: API Client | OroCommerce Headless Storefront

.. meta::
   :description: Read, create, and update Storefront API resources with the API classes of the Storefront JavaScript SDK, use normalized responses, and add middleware to API requests

.. _dev-doc-headless-storefront-sdk-api-client:

API Client
==========

The API client of the Storefront JavaScript SDK is generated from the OpenAPI specification of the Storefront API with the OpenAPI Generator ``typescript-fetch`` generator and Oro templates. Unlike a standard ``typescript-fetch`` client, the generated methods build the JSON:API request body from flat request objects and return normalized responses.

API Classes and Methods
-----------------------

The API client has an API class for each group of resources in the OpenAPI specification, for example, ``ProductsApi`` for products, ``ShoppinglistsApi`` for shopping lists, and ``OauthApi`` for the OAuth 2.0 token requests.

OroCommerce builds the ID of each operation in the specification from the resource path and the HTTP method. So the name of an API method combines the resource path and the HTTP method:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Method
     - Request
   * - ``productsGet()``
     - ``GET /api/products``
   * - ``productsIdGet()``
     - ``GET /api/products/{id}``
   * - ``shoppinglistitemsPost()``
     - ``POST /api/shoppinglistitems``
   * - ``shoppinglistsIdPatch()``
     - ``PATCH /api/shoppinglists/{id}``
   * - ``shoppinglistitemsIdDelete()``
     - ``DELETE /api/shoppinglistitems/{id}``
   * - ``shoppinglistsIdItemsPost()``
     - ``POST /api/shoppinglists/{id}/items``

To see the resources, operations, and parameters of your OroCommerce application, use the API sandbox at ``https://<hostname>/api/doc`` (see :ref:`Storefront API <web-services-api--storefront-api>`). The sandbox also shows the custom resources of your application. The SDK package does not include custom resources (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`). For the classes, methods, and types of the SDK package, see :ref:`API Reference <dev-doc-headless-storefront-sdk-api-reference>`.

Request Parameters
------------------

An API method takes one object with the path parameters, query parameters, headers, and request body of the operation. The parameter names are the camel-case forms of the parameters in the OpenAPI specification:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Request parameter
     - SDK parameter
   * - ``{id}`` in the path
     - ``id``
   * - ``filter[sku]``
     - ``filterSku``
   * - ``page[number]``
     - ``pageNumber``
   * - ``page[size]``
     - ``pageSize``
   * - ``sort``
     - ``sort``
   * - ``include``
     - ``include``
   * - ``fields[products]``
     - ``fieldsProducts``
   * - ``X-Localization-ID`` header
     - ``xLocalizationID``
   * - ``X-Currency`` header
     - ``xCurrency``
   * - ``X-Include`` header
     - ``xInclude``

For example, the following call requests the SKU and the name of the products with one SKU:

.. code-block:: typescript

    const products = await productsApi.productsGet({
        filterSku: 'SKU-001',
        fieldsProducts: 'sku,name',
        pageSize: 25,
    }) as ProductsCollectionModelNormalized;

The following server route of the Nuxt reference storefront requests a product with its images and inventory status:

.. code-block:: typescript

    const product = await productsApi.productsIdGet({
        id,
        include: 'images,inventoryStatus',
    }) as ProductsModelNormalized;

The ``as ProductsModelNormalized`` type assertion tells TypeScript to treat the result as a normalized product. It does not change the result at runtime: the method returns a normalized response only when the ``normalizeApiJson`` option of the configuration is ``true`` (see :ref:`TypeScript Types and Models <dev-doc-headless-storefront-sdk-typescript-types>`).

For the filters, sorting, inclusion of related resources, and sparse fieldsets, see :ref:`Filters <web-services-api--filters>`. For pagination, see :ref:`Pagination <dev-doc-headless-storefront-sdk-errors-pagination-caching--pagination>`. For the ``X-Localization-ID`` and ``X-Currency`` headers, see :ref:`HTTP Header Specifics <web-services-api--http-header-specifics>`.

When a required parameter is missing, the API method throws a ``RequiredError`` and does not send the request. OroCommerce validates the parameter values when it receives the request.

Fetch Options and Cancellation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The optional second argument of an API method contains the Fetch API options of the request. To cancel a request, pass the ``signal`` of an ``AbortController``, and call ``abort()`` when you no longer need the result:

.. code-block:: typescript

    const controller = new AbortController();

    const request = productsApi.productsGet({ pageSize: 25 }, { signal: controller.signal });

    // When the result is no longer needed
    controller.abort();

After ``abort()``, the API method throws a ``FetchError``, unless an ``onError`` method of the middleware returns a response.

The options of the second argument replace the options built by the SDK. For example, a ``headers`` option replaces all request headers, including the ``headers`` of the configuration. The ``pre`` methods of the middleware run after that and can change the request again.

.. _dev-doc-headless-storefront-sdk-api-client--responses:

Responses
---------

By default, an API method returns a normalized response. The SDK creates the normalized response from the JSON:API document of the response as follows:

* a single resource is an object with the ``type``, ``id``, ``attributes``, and ``relationships`` properties of the resource;
* a collection is an array of such objects;
* each related resource from the ``included`` section of the document is added to the resource as a property named after the relationship: an object for a to-one relationship, and an array for a to-many relationship;
* the SDK resolves the relationships of the included resources in the same way;
* the ``meta`` and ``links`` sections of the document are added as the ``meta`` and ``links`` properties of the resource or the array.

A related resource that is not in the ``included`` section is not added as a property. Its ID stays in ``relationships``. An empty to-many relationship is not added as a property either.

For example, a request with ``include: 'images'`` returns the following JSON:API document (shortened):

.. code-block:: json

    {
        "data": {
            "type": "products",
            "id": "42",
            "attributes": { "name": "Safety Gloves" },
            "relationships": {
                "images": { "data": [{ "type": "productimages", "id": "7" }] }
            }
        },
        "included": [
            { "type": "productimages", "id": "7", "attributes": { "files": [] } }
        ]
    }

The normalized response of the API method is the following object:

.. code-block:: typescript

    {
        type: 'products',
        id: '42',
        attributes: { name: 'Safety Gloves' },
        relationships: {
            images: { data: [{ type: 'productimages', id: '7' }] },
        },
        images: [
            { type: 'productimages', id: '7', attributes: { files: [] } },
        ],
    }

``JSON.stringify()`` does not include the ``meta`` and ``links`` properties of an array. So when a server route returns a normalized collection to the browser, these properties are lost. To pass the total number of records, the Nuxt reference storefront copies the ``X-Include-Total-Count`` header to the response of its server route (see :ref:`Middleware <dev-doc-headless-storefront-sdk-api-client--middleware>`).

To get the JSON:API documents instead of normalized responses, set ``normalizeApiJson`` to ``false`` in the configuration. The option applies to all API objects created with this configuration:

.. code-block:: typescript

    const config = new Configuration({
        basePath: 'https://acme.example.com',
        headers: { Accept: 'application/vnd.api+json' },
        normalizeApiJson: false,
    });

Raw Methods
^^^^^^^^^^^

Each API method also has a ``Raw`` method, for example, ``productsGetRaw()``. Use a ``Raw`` method to read the status or the headers of the response, or to send a JSON:API request body built in your code. A ``Raw`` method returns an object with the following members:

* ``raw`` --- The ``Response`` object of the Fetch API, with the status and the headers of the response.
* ``value()`` --- Returns a promise with the JSON:API document of the response.
* ``normalizedValue()`` --- Returns a promise with the normalized response.

Both ``value()`` and ``normalizedValue()`` read the body of the response. So call only one of them, and only once. For an example that reads the ``X-Include-Total-Count`` header, see :ref:`Pagination <dev-doc-headless-storefront-sdk-errors-pagination-caching--pagination>`.

A ``Raw`` method runs the same middleware as the API method, and throws the same errors.

.. _dev-doc-headless-storefront-sdk-api-client--create-update:

Create and Update Resources
---------------------------

The methods that create and update resources accept a flat request object. The attributes and relationships of the resource are properties of this object, next to the other request parameters. The SDK builds the JSON:API request body from them:

.. code-block:: typescript

    const item = await shoppingListItemsApi.shoppinglistitemsPost({
        quantity: 1,
        product: 2,
        unit: 'item',
        include: 'product',
    }) as ShoppinglistitemsModelNormalized;

The SDK sends ``include`` as a query parameter, and sends the following request body:

.. code-block:: json

    {
        "data": {
            "type": "shoppinglistitems",
            "attributes": { "quantity": 1 },
            "relationships": {
                "product": { "data": { "type": "products", "id": "2" } },
                "unit": { "data": { "type": "productunits", "id": "item" } }
            }
        }
    }

For an update method, the SDK takes the resource ID for the request body from the ``id`` path parameter.

Relationship Values
^^^^^^^^^^^^^^^^^^^

A relationship accepts the following values:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Value
     - Request body
   * - The ID of an existing resource, or an object with its ``id``
     - A reference to the resource.
   * - An array of such values
     - The references of a to-many relationship. An empty array sends an empty list of references.
   * - An object with the attributes of a new related resource
     - The new resource in the ``included`` section of the request body, with the ``id`` of the object or an ID generated by the SDK, such as ``shoppinglistitems-1``. The relationship refers to this ID (see :ref:`Creating and Updating Related Resources with Primary API Resource <web-services-api--create-update-related-resources>`).
   * - ``null``
     - An empty to-one relationship.
   * - No value
     - The SDK does not send the relationship.

Each Storefront API resource accepts only some of these requests. For example, not every resource allows creating related resources.

Related Resources and Relationships
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The methods for the related resources and the relationships of a resource accept the new resources or the IDs in a property named after the relationship. For example, ``shoppinglistsIdItemsPost()`` adds new items to a shopping list and accepts them in the ``items`` property:

.. code-block:: typescript

    const items = await shoppingListsApi.shoppinglistsIdItemsPost({
        id,
        items: [
            { quantity: 2, product: 5, unit: 'item' },
        ],
    });

Request Body Built in Your Code
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A ``Raw`` method accepts the JSON:API request body in a parameter named after the request model of the operation, and sends it without changes:

.. code-block:: typescript

    const response = await shoppingListItemsApi.shoppinglistitemsIdPatchRaw({
        id: 42,
        shoppinglistitems2Model: {
            data: {
                type: 'shoppinglistitems',
                id: '42',
                attributes: { quantity: 5 },
                relationships: {
                    unit: { data: { type: 'productunits', id: 'set' } },
                },
            },
        },
    });

The other request parameters of a ``Raw`` method, such as ``include`` and the headers, are the same as for the API method. For the name of the request model parameter, see the type of the ``Raw`` method in :ref:`API Reference <dev-doc-headless-storefront-sdk-api-reference>`.

.. _dev-doc-headless-storefront-sdk-api-client--middleware:

Middleware
----------

Middleware can change a request before the SDK sends it, change a response, and handle request errors. A middleware object can have the following methods:

* ``pre(context)`` --- Runs before the request is sent. It can return a new URL and new ``fetch`` options for the request.
* ``post(context)`` --- Runs after the response is received. It can return another response.
* ``onError(context)`` --- Runs when the request fails or the response has an error status. It can return a response instead of the error (see :ref:`Handle Errors in Middleware <dev-doc-headless-storefront-sdk-errors-pagination-caching--middleware-errors>`).

When a method returns nothing, the SDK keeps the request or the response as it is.

The SDK runs the middleware from the ``middleware`` option of the configuration. To add middleware to one API object, call ``withMiddleware()``, ``withPreMiddleware()``, or ``withPostMiddleware()``. These methods return a copy of the API object and do not change the original object (see :ref:`Reuse API Objects in a Server Application <dev-doc-headless-storefront-sdk-installation-and-configuration--reuse>`). The SDK adds the new middleware after the existing middleware, and runs the ``pre``, ``post``, and ``onError`` methods in this order.

The following middleware is a simplified version of the middleware of the product search route of the Nuxt reference storefront. It copies the ``X-Include-Total-Count`` response header of OroCommerce to the response of the server route. ``H3Event`` and ``setResponseHeader()`` come from the H3 server of Nuxt.

.. code-block:: typescript

    import type { Middleware, ResponseContext } from '@oroinc-enterprise/storefront-json-api-sdk';

    const proxyHeadersMiddleware = (event: H3Event): Middleware => ({
        post: async (context: ResponseContext): Promise<Response> => {
            const value = context.response.headers.get('x-include-total-count');

            if (value) {
                setResponseHeader(event, 'x-include-total-count', value);
            }

            return context.response;
        },
    });

    const result = await productSearchApi
        .withMiddleware(proxyHeadersMiddleware(event))
        .productsearchGet(requestParameters);

The SDK includes ``OAuthMiddleware``, which adds the OAuth 2.0 access token to the requests (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`).

Storefront Utilities
--------------------

For the functions that work with the data of the API methods, such as product prices and schema.org JSON-LD data, see :ref:`Storefront Utilities <dev-doc-headless-storefront-sdk-utilities>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
