:title: TypeScript Types and Models | OroCommerce Headless Storefront

.. meta::
   :description: The TypeScript models, normalized response types, request types, and helper types of the Storefront JavaScript SDK, generated from the OpenAPI specification of the Storefront API

.. _dev-doc-headless-storefront-sdk-typescript-types:

TypeScript Types and Models
===========================

The TypeScript types of the API client are generated from the schemas and operations of the OpenAPI specification of the Storefront API. They describe the resources, attributes, and relationships of the API, and the parameters and responses of its operations. To get the types of the custom resources and fields of your OroCommerce application, generate a project-specific SDK (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

The types are checked only when TypeScript compiles your code. They do not change or check any data at runtime.

Models
------

The generator creates a model for each schema of the specification. The schema names define the model names. For example, the following models describe products:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Model
     - Describes
   * - ``ProductsModel``
     - The JSON:API document with one product, in its ``data`` property.
   * - ``ProductsCollectionModel``
     - The JSON:API document with a list of products, in its ``data`` property, and the ``meta`` and ``links`` properties.
   * - ``ProductsDataModel``
     - One product resource, with ``type``, ``id``, ``attributes``, and ``relationships``.
   * - ``ProductsDataModelAttributes``
     - The attributes of a product.
   * - ``ProductsDataModelRelationships``
     - The relationships of a product.

Model Functions
^^^^^^^^^^^^^^^

For each model, the SDK also exports the following functions:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Function
     - Purpose
   * - ``<Model>FromJSON()``
     - Converts an object parsed from the JSON of the API into the model, for example, the ``code_verifier`` property into ``codeVerifier``.
   * - ``<Model>ToJSON()``
     - Converts the model into an object for the JSON of the API.
   * - ``instanceOf<Model>()``
     - Returns ``true`` when an object has all required properties of the model. For example, ``instanceOfProductsDataModel()`` checks only that ``type`` and ``id`` are set.

These functions work with JavaScript objects, not with JSON strings. ``instanceOf<Model>()`` does not check the types and the values of the properties, so it does not replace the validation of data received by your application.

Enumerations
^^^^^^^^^^^^

For a property with a list of allowed values, the generator creates a constant object and a type of its values with the same name, for example:

.. code-block:: typescript

    import { OauthTokenRequestModelGrantTypeEnum } from '@oroinc-enterprise/storefront-json-api-sdk';

    const grantType = OauthTokenRequestModelGrantTypeEnum.AuthorizationCode;

Response Types
--------------

For each model, the SDK provides the following types of the normalized response (see :ref:`Responses <dev-doc-headless-storefront-sdk-api-client--responses>`):

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Type
     - Describes
   * - ``<Model>``
     - The JSON:API document, for example, ``ProductsModel``.
   * - ``<Model>Resolved``
     - One resource, with the related resources from the ``included`` section as properties named after the relationships, for example, ``ProductsModelResolved``.
   * - ``<Model>Normalized``
     - The ``<Model>Resolved`` type for a single resource, or an array of ``<Model>Resolved`` for a collection, with the other top-level members of the document, such as ``meta`` and ``links``. For example, ``ProductsModelNormalized`` is the normalized response of ``productsIdGet()``, and ``ProductsCollectionModelNormalized`` is the normalized response of ``productsGet()``.

The name of the product is in a different place in each type:

.. code-block:: typescript

    const document = result as ProductsModel;
    document.data.attributes?.name;

    const product = result as ProductsModelNormalized;
    product.attributes?.name;
    product.inventoryStatus?.id;

The ``ProductsCollectionModelNormalized`` type contains the ``meta`` and ``links`` properties of the array. ``JSON.stringify()`` does not include these properties of an array (see :ref:`Responses <dev-doc-headless-storefront-sdk-api-client--responses>`).

Return Types and Type Assertions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The return type of an API method is a union of the model and its normalized type, for example, ``Promise<ProductsModel | ProductsModelNormalized>``. The ``normalizeApiJson`` option of the configuration selects the returned type. Its default value is ``true``, so the method returns the normalized response.

To use the normalized type, add a type assertion, as the Nuxt reference storefront does:

.. code-block:: typescript

    import type { ProductsCollectionModelNormalized, ProductsGetRequest } from '@oroinc-enterprise/storefront-json-api-sdk';

    const query: ProductsGetRequest = { pageSize: 25, pageNumber: 1, include: 'images,inventoryStatus' };

    const products = await productsApi.productsGet(query) as ProductsCollectionModelNormalized;

    for (const product of products) {
        console.log(product.id, product.attributes?.name, product.inventoryStatus?.id);
    }

The type assertion does not change or check the response. It must match the ``normalizeApiJson`` option of the configuration. The ``normalizedValue()`` method of a ``Raw`` method takes the type as a parameter, for example, ``response.normalizedValue<ProductsCollectionModelNormalized>()``, and does not check the response either.

Fields and Related Resources
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The types do not depend on the ``fields`` and ``include`` parameters of the request. So TypeScript does not show an error when your code reads a property not requested with these parameters:

* the attributes are optional in the types, and an attribute is missing from the response when the ``fields`` parameter does not list it;
* the properties of the related resources are not optional in the ``<Model>Resolved`` types, but a property is missing from the response when the ``include`` parameter does not list the relationship.

Read the related resources with optional chaining, for example, ``product.inventoryStatus?.id``.

Request Types
-------------

For each operation, the SDK provides the types of the request parameters:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Type
     - Describes
   * - ``<Operation>Request``
     - The parameters of the operation, for example, ``ProductsGetRequest``. For an operation with a request body, it contains the JSON:API request body in a property named after the request model, such as ``shoppinglistitems1Model``. The ``Raw`` method takes this type.
   * - ``<Operation>DenormalizedRequest``
     - The flat request of an operation with a JSON:API request body, with the attributes and relationships as properties, for example, ``ShoppinglistitemsPostDenormalizedRequest``. The API method takes this type, and the SDK builds the JSON:API request body from it (see :ref:`Create and Update Resources <dev-doc-headless-storefront-sdk-api-client--create-update>`).

For example:

.. code-block:: typescript

    import type { ShoppinglistitemsPostDenormalizedRequest } from '@oroinc-enterprise/storefront-json-api-sdk';

    const request: ShoppinglistitemsPostDenormalizedRequest = {
        quantity: 1,
        product: 2,
        unit: 'item',
    };

    const item = await shoppingListItemsApi.shoppinglistitemsPost(request);

SDK Types in Server Routes
^^^^^^^^^^^^^^^^^^^^^^^^^^

The following server route of the Nuxt reference storefront uses a request type for its request body. The Nuxt reference storefront imports the SDK through the ``@orosdk`` alias (see :ref:`Storefront JavaScript SDK <dev-doc-headless-storefront-sdk>`).

.. code-block:: typescript

    import type { ShoppinglistitemsModelNormalized, ShoppinglistitemsPostDenormalizedRequest } from '@orosdk';

    export default defineEventHandler(async (event): Promise<ShoppinglistitemsModelNormalized> => {
        const body = await readBody<ShoppinglistitemsPostDenormalizedRequest>(event);
        const { shoppingListItems } = await useOroApiSdk(event);

        return await shoppingListItems.shoppinglistitemsPost({
            include: 'product,unit,shoppingList',
            ...body,
        }) as ShoppinglistitemsModelNormalized;
    });

The type parameter of ``readBody()`` does not check the request body. The route passes all properties of the body to the API method, after the default ``include`` value, so the browser can set any parameter of the request, ``include`` too. To make a parameter fixed, put it after ``...body``.

To check a request body, validate it in the server route before you pass it to the SDK. The checkout route of the Nuxt reference storefront, for example, returns ``400 Bad Request`` when the ``actualize`` property of its body is not a boolean. OroCommerce validates the request again with the rules of the API resource.

Other Types
-----------

The SDK also exports the following types:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Entry point
     - Types
   * - ``@oroinc-enterprise/storefront-json-api-sdk``
     - ``Middleware``, ``RequestContext``, ``ResponseContext``, ``ErrorContext``, and the other types of the generated runtime.
   * - ``@oroinc-enterprise/storefront-json-api-sdk/middleware``
     - ``TokenData``, ``TokenStore``, ``RefreshCoalescer``, and ``OAuthMiddlewareConfig``.
   * - ``@oroinc-enterprise/storefront-json-api-sdk/utils``
     - The parameter and result types of the utilities, for example, ``PriceTier``, ``ProductUnit``, and ``SessionTransferRequest``.

The JSON-LD utilities return values of the schema.org types of the ``schema-dts`` package. For all types, see :ref:`API Reference <dev-doc-headless-storefront-sdk-api-reference>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
