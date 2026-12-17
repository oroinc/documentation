:title: Make Your First API Request | OroCommerce Headless Storefront

.. meta::
   :description: Send a first Storefront API request to OroCommerce with the Storefront JavaScript SDK from a TypeScript script

.. _dev-doc-headless-storefront-get-started-first-api-request:

Make Your First API Request
===========================

This page shows how to retrieve a list of products from OroCommerce with the Storefront JavaScript SDK in a standalone TypeScript script, without the Nuxt reference storefront.

Prepare OroCommerce
-------------------

The script sends the request without an access token, as a guest. So it does not need a headless application or OAuth 2.0 client credentials, but the following options must be selected for the website (see :ref:`Storefront API <web-services-api--storefront-api>`):

* **Enable Storefront API**;
* **Enable Guest Storefront API**.

The script returns only the products that are available to guests on this website.

Create the Project
------------------

Create a directory for the script, and create a ``package.json`` file in it:

.. code-block:: bash

   mkdir storefront-api-example
   cd storefront-api-example
   pnpm init

The SDK is distributed through the Oro package registry. Create an ``.npmrc`` file in this directory with the registry configuration described in :ref:`Access to the Oro Package Registry <dev-doc-headless-storefront-get-started-prerequisites--registry>`, and set the ``ORO_NPM_TOKEN`` environment variable.

Then install the SDK:

.. code-block:: bash

   pnpm add @oroinc-enterprise/storefront-json-api-sdk@<VERSION>

Replace ``<VERSION>`` with the SDK version that supports your OroCommerce version (see :ref:`Version Compatibility <dev-doc-headless-storefront-reference-version-compatibility>`).

Send the Request
----------------

Create the ``products.mts`` file with the following code. Replace ``https://commerce.example.test`` with the URL of your OroCommerce website, without the ``/api`` path:

.. code-block:: typescript

   import {
       Configuration,
       ProductsApi,
       type ProductsCollectionModelNormalized,
   } from '@oroinc-enterprise/storefront-json-api-sdk';

   const config = new Configuration({
       basePath: 'https://commerce.example.test',
       headers: {
           Accept: 'application/vnd.api+json',
       },
   });

   const productsApi = new ProductsApi(config);

   const products = await productsApi.productsGet({
       pageSize: 5,
   }) as ProductsCollectionModelNormalized;

   for (const product of products) {
       console.log(product.id, product.attributes?.sku, product.attributes?.name);
   }

The code uses the following parts of the SDK:

* ``Configuration`` --- Sets the base URL of OroCommerce and the headers of every request. The SDK does not add the ``Accept`` header of JSON:API by itself, so the configuration sets it.
* ``ProductsApi`` --- The generated client of the ``products`` API resource.
* ``productsGet()`` --- Sends a ``GET`` request to ``/api/products``. The ``pageSize`` parameter sets the ``page[size]`` query parameter.

By default, the SDK normalizes the JSON:API response: a collection becomes an array of resources, each with its ``id`` and ``attributes``. So the script iterates over the products directly. The return type of ``productsGet()`` includes both the normalized and the original response types, because the ``normalizeApiJson`` option of ``Configuration`` can turn normalization off. The ``as ProductsCollectionModelNormalized`` assertion selects the normalized type for TypeScript and does not change the response.

Run the script with Node.js:

.. code-block:: bash

   node products.mts

Node.js runs the TypeScript code without a compilation step, and the ``.mts`` extension makes the file an ES module, so the code can use the top-level ``await``. The script prints one line for each product, with its ID, SKU, and name. If no products are available to guests on the website, the script does not print anything.

Next Steps
----------

* To send requests on behalf of a signed-in customer user, configure the SDK to send an OAuth 2.0 access token, as described in :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`.
* For the other API clients and request parameters of the SDK, see :ref:`API Client <dev-doc-headless-storefront-sdk-api-client>`.
* To build a storefront without the reference storefront, see :ref:`Build Your Own Storefront <dev-doc-headless-storefront-build-your-own>`.
