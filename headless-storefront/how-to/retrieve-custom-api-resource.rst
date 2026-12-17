:title: Retrieve a Custom API Resource | OroCommerce Headless Storefront

.. meta::
   :description: Add a server route to an application based on the Nuxt reference storefront that requests a custom Storefront API resource with a project-specific SDK, and load its data in a page

.. _dev-doc-headless-storefront-how-to-retrieve-custom-api-resource:

Retrieve a Custom API Resource
==============================

This page shows how to request a custom Storefront API resource in an application based on the Nuxt reference storefront. In this storefront, pages load their data from the server routes of the storefront application, and the server routes request the Storefront API with the Storefront JavaScript SDK (see :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>`). So you add a server route for the resource and load its data in a page.

The examples use a custom ``acmewarranties`` API resource. Replace it with your resource, and replace the SDK names with the names generated for your resource.

Before You Begin
----------------

The SDK package has only the API classes of the Storefront API resources used by the Nuxt reference storefront. So before you start, make the custom resource available in the Storefront API of your OroCommerce application, and generate a project-specific SDK from the OpenAPI specification of this application. For both steps, see :ref:`Connect to a Customized OroCommerce Application <dev-doc-headless-storefront-how-to-connect-to-customized-orocommerce>`.

The SDK names come from the resource name in the OpenAPI specification. For example, the project-specific SDK has the following names for the ``GET /api/acmewarranties`` operation of the ``acmewarranties`` resource:

* ``AcmewarrantiesApi`` --- The API class of the resource.
* ``acmewarrantiesGet()`` --- The method of the operation.
* ``AcmewarrantiesGetRequest`` --- The type of the request parameters of the method.
* ``AcmewarrantiesCollectionModelNormalized`` --- The type of the normalized response.

For the methods of the other operations, see :ref:`API Client <dev-doc-headless-storefront-sdk-api-client>`.

Add the Server Route
--------------------

Nuxt creates a server route for each file in the ``server/api`` directory of the application. Create the ``server/api/acmewarranties/index.get.ts`` file in the root directory of your application. Nuxt maps this file to ``GET /api/acmewarranties``:

.. code-block:: typescript

   import {
       AcmewarrantiesApi,
       type AcmewarrantiesCollectionModelNormalized,
       type AcmewarrantiesGetRequest,
   } from '@orosdk';

   export default defineEventHandler(async (event): Promise<AcmewarrantiesCollectionModelNormalized> => {
       const query = getQuery<AcmewarrantiesGetRequest>(event);

       const { config } = await useOroApiSdk(event);
       const oauth = await useOroOAuthMiddleware(event);

       const api = new AcmewarrantiesApi(config);
       const warranties = oauth ? api.withMiddleware(oauth.middleware) : api;

       return await warranties.acmewarrantiesGet({
           pageSize: 10,
           ...query,
       }) as AcmewarrantiesCollectionModelNormalized;
   });

The route uses the following parts of the reference storefront layer without imports, because Nuxt imports them automatically in server routes:

* ``useOroApiSdk(event)`` --- Returns the SDK objects of the request. Its API objects cover only the resources used by the reference storefront, so the route creates its own API object from the ``config`` property. ``config`` is the SDK configuration of the reference storefront, with the base URL of OroCommerce, the ``Accept`` and ``X-Include: totalCount`` request headers, and the ``ApiErrorMiddleware`` (see :ref:`Storefront API Errors <dev-doc-headless-storefront-architecture-error-handling--api>` in Error Handling).
* ``useOroOAuthMiddleware(event)`` --- Returns an object with the ``OAuthMiddleware`` of the storefront application session in its ``middleware`` property, or ``null`` if the request does not have a session. This middleware adds the access token of the session to each request and refreshes the token before it expires. ``useOroApiSdk(event)`` uses the same middleware object for its own API objects.

``withMiddleware()`` returns a copy of the API object with the added middleware, so the route sends its request with this copy (see :ref:`Middleware <dev-doc-headless-storefront-sdk-api-client--middleware>` in API Client).

Without a session, the route sends the request without an access token. OroCommerce accepts such a request only if the **Enable Guest Storefront API** option is selected, and processes it as a request of a guest (see :ref:`Guest Access <dev-doc-headless-storefront-architecture-authentication-and-sessions--guest-access>`).

The import from ``@orosdk`` loads the project-specific SDK (see :ref:`Use a Project-Specific SDK in Nuxt <dev-doc-headless-storefront-sdk-extending--nuxt>`).

Set the Request Parameters
^^^^^^^^^^^^^^^^^^^^^^^^^^

``getQuery()`` returns the query parameters of the request as strings. Its type argument sets only the TypeScript type, and does not check or convert the values.

The route passes all query parameters of its request to the SDK method, after its own defaults, as the ``GET`` routes of the reference storefront do. So a caller can change any parameter of the Storefront API request, such as ``pageSize``, ``include``, a filter, or a header parameter such as ``xInclude``. A caller cannot change a parameter that comes after ``...query``. For example, the product route of the reference storefront puts the ``id`` path parameter after ``...query``.

To limit the parameters of the Storefront API request, pass only the parameters needed by your pages, and check their values. For example, the following route accepts only the page number. ``requireNumericField()`` of the reference storefront layer returns ``400 Bad Request`` for a value that is not a positive integer:

.. code-block:: typescript

   const { pageNumber } = getQuery(event);

   return await warranties.acmewarrantiesGet({
       pageSize: 10,
       pageNumber: pageNumber === undefined ? 1 : requireNumericField(pageNumber, 'Page number'),
   }) as AcmewarrantiesCollectionModelNormalized;

Copy Response Headers
^^^^^^^^^^^^^^^^^^^^^

The normalized response of an SDK method does not include the response headers. To copy headers of the Storefront API response to the response of the route, send the request with a copy of the API object that has the ``H3ProxyHeadersMiddleware`` of the reference storefront layer, as the ``/api/productsearch`` route of the layer does. The ``#layers/server`` alias points to the ``server`` directory of the layer:

.. code-block:: typescript

   import { H3ProxyHeadersMiddleware } from '#layers/server/commerce/middleware/H3ProxyHeadersMiddleware';

   // ...

   return await warranties.withMiddleware(H3ProxyHeadersMiddleware(event)).acmewarrantiesGet({
       pageSize: 10,
       ...query,
   }) as AcmewarrantiesCollectionModelNormalized;

By default, the middleware copies the ``X-Include-Total-Count``, ``X-Localization-ID``, and ``X-Currency`` headers, if the response has them. The second argument of ``H3ProxyHeadersMiddleware()`` sets another list of header names.

OroCommerce returns the ``X-Include-Total-Count`` header only for a request with the ``X-Include: totalCount`` header. The SDK configuration of the reference storefront sends this header with each request (see :ref:`Pagination <dev-doc-headless-storefront-sdk-errors-pagination-caching--pagination>` in Errors and Pagination).

Set the Route Rules
-------------------

Without a route rule, the route sends the request with the access token of the existing storefront application session, or without an access token if the request does not have a session. Set a route rule for the route in the ``nuxt.config.ts`` file of your application if the resource needs one of the following:

* ``guest: true`` --- An access token for a guest. OroCommerce stores some data of a guest, such as a guest shopping list, for its customer visitor, so a request for such data needs an access token of a customer visitor. For a request without a session, the storefront server opens a guest session.
* ``protected: true`` --- A signed-in customer user. For a request without a session of a customer user, the route returns ``401 Unauthorized``.

For example, if the warranties are only for signed-in customer users:

.. code-block:: typescript

   export default defineNuxtConfig({
       routeRules: {
           '/api/acmewarranties': {
               protected: true,
           },
       },
   });

The ``/api/acmewarranties`` key applies only to this path. If you add routes under this path, such as ``/api/acmewarranties/<id>``, add the ``/api/acmewarranties/**`` key too.

For the details, see :ref:`Route Rules <dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules>`.

Load the Data in a Page
-----------------------

Create the ``app/pages/warranties.vue`` file in your application. The page opens at ``/warranties`` and loads the data from the route with ``useOroFetch()``:

.. code-block:: html

   <script setup lang="ts">
   definePageMeta({
       middleware: ['auth'],
   });

   const { data: warranties } = await useOroFetch('/api/acmewarranties', {
       query: { pageSize: 5 },
   });
   </script>

   <template>
       <ul>
           <li
               v-for="warranty in warranties"
               :key="warranty.id"
           >
               {{ warranty.id }}
           </li>
       </ul>
   </template>

The route has the ``protected: true`` route rule, so the page uses the ``auth`` route middleware (see :ref:`Restrict the Page to Signed-In Customer Users <dev-doc-headless-storefront-how-to-add-custom-page--restrict>` in Add a Custom Page). ``useOroFetch()`` takes the type of ``warranties`` from the return type of the server route.

To send a request when the user does something, for example, clicks a button, use ``useOroRequest()``. For both composables, see :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>`. For the errors of the route, see :ref:`Handle API Errors <dev-doc-headless-storefront-how-to-handle-api-errors>`.

Check the Result
----------------

Start the development server, sign in as a customer user, and check the following:

* ``/api/acmewarranties`` returns the normalized response as JSON;
* ``/api/acmewarranties?pageSize=5`` returns at most five warranties;
* ``/warranties`` shows the IDs of the warranties.

After you sign out, ``/api/acmewarranties`` returns ``401 Unauthorized``, and ``/warranties`` opens the home page.

.. include:: /include/include-links-dev.rst
   :start-after: begin
