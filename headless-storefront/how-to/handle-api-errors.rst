:title: Handle API Errors | OroCommerce Headless Storefront

.. meta::
   :description: Read the OroCommerce error response in the pages and components of the Nuxt reference storefront, show validation errors in a form, replace the default error handling of useOroFetch, and handle errors in a server route

.. _dev-doc-headless-storefront-how-to-handle-api-errors:

Handle API Errors
=================

This page shows how to change the handling of Storefront API errors in an application based on the Nuxt reference storefront. For the default handling, see :ref:`Error Handling <dev-doc-headless-storefront-architecture-error-handling>`.

Error Response of a Server Route
--------------------------------

By default, when the Storefront API returns an error response, the server route returns an error with the same status code. The ``data`` property of its JSON body contains the error document of OroCommerce unchanged. For example, for a validation error:

.. code-block:: json

   {
       "error": true,
       "url": "http://localhost:3000/api/shoppinglists",
       "statusCode": 400,
       "statusMessage": "Bad Request",
       "message": "Bad Request",
       "data": {
           "errors": [
               {
                   "status": "400",
                   "title": "not blank constraint",
                   "detail": "This value should not be blank.",
                   "source": {
                       "pointer": "/data/attributes/name"
                   }
               }
           ]
       }
   }

For the error document of OroCommerce, see :ref:`Error Messages <web-services-api--error-messages>`.

The ``statusMessage`` and ``message`` properties contain the HTTP reason phrase of the OroCommerce response, such as ``Bad Request``, or ``API request failed`` when the response does not have a reason phrase, for example, over HTTP/2. In development mode, the body also has the ``stack`` property.

In the browser, the error of ``useOroFetch()`` and ``useOroRequest()`` has the parsed JSON body of the server route response in its ``data`` property. So the error document of OroCommerce is in ``error.data.data``, and its error objects are in ``error.data.data.errors``.

An error response does not always have an OroCommerce error document. If the request to OroCommerce fails without a response, the server route returns ``502 Bad Gateway`` without the ``data`` property. The errors of the storefront server itself, such as ``401 Unauthorized`` for a route with the ``protected: true`` route rule, do not have this property either.

Handle the Error of a User Action
---------------------------------

``useOroRequest()`` throws an error for an error response. For ``401 Unauthorized``, it throws the error after its own handling (see :ref:`Storefront API Errors <dev-doc-headless-storefront-architecture-error-handling--api>` in Error Handling). The caller catches the error:

.. code-block:: typescript

   import type { FetchError } from 'ofetch';

   const request = useOroRequest();
   const toast = useToast();
   const { t } = useI18n();

   const createShoppingList = async (name: string) => {
       try {
           await request('/api/shoppinglists', {
               method: 'POST',
               body: { name },
           });
       } catch (error) {
           const { statusCode, data } = error as FetchError;

           if (statusCode === 401) {
               return;
           }

           const apiErrors = data?.data?.errors ?? [];

           if (apiErrors.length === 0) {
               toast.error(t('oro.exception.default'));
           }

           for (const apiError of apiErrors) {
               toast.error(apiError.detail ?? apiError.title ?? t('oro.exception.default'));
           }
       }
   };

The example shows each error of OroCommerce in a toast message with ``useToast()`` of the UI component library. For an error without an OroCommerce error document, such as ``502 Bad Gateway``, it shows the message of the ``oro.exception.default`` translation key. For ``401 Unauthorized``, ``useOroRequest()`` has already shown the signed-out state, so the example does not show a message. The shopping list code of the reference storefront also skips its toast message for ``401 Unauthorized``.

Show Validation Errors in a Form
--------------------------------

For a form built with ``useOroForm()`` of the UI component library, the ``useOroFormErrors()`` composable of the reference storefront layer converts the errors of OroCommerce into the errors of the form. ``useOroFormErrors()`` returns a function for the ``toFormErrors`` option of the form. The shopping list dialogs of the reference storefront use it, for example:

.. code-block:: typescript

   const toFormErrors = useOroFormErrors('oro.shopping_list.toast.failed');

   const form = useOroForm<ShoppingListNameValues>({
       initialValues: { name: '' },
       schema: shoppingListNameSchema(),
       submit: values => props.submit(values.name.trim()),
       toFormErrors,
   });

The ``submit`` function must throw the error of the failed request, or return a promise that is rejected with this error, as ``useOroRequest()`` does. If ``submit`` catches the error and does not throw it again, the form does not show the errors.

The function returned by ``useOroFormErrors()`` converts each error in ``data.data.errors`` as follows:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Error of OroCommerce
     - Error of the form
   * - ``source.pointer`` to an attribute or a relationship
     - An error of the field with the name of the attribute or the relationship. For example, ``/data/attributes/name`` becomes the ``name`` field, and ``/data/relationships/product`` becomes the ``product`` field. The parts of a longer pointer are joined with dots: ``/data/attributes/address/city`` becomes ``address.city``.
   * - ``source.pointer`` to another part of the document, or no pointer
     - An error of the whole form.
   * - ``detail``, or ``title`` if the error does not have a ``detail``
     - The message of the error.

The form shows the errors of the whole form, and the errors of fields that are not in the form, in an error notification at the top of the form.

If the thrown error does not have an OroCommerce error document, for example, after ``502 Bad Gateway``, the function returns one error of the whole form. Its message comes from the translation key passed to ``useOroFormErrors()``. The default key is ``oro.form.submit_failed``.

For the forms of the UI component library, see :ref:`Component Catalog <dev-doc-headless-storefront-ui-components-component-catalog>`.

Replace the Default Handling When Loading Data
----------------------------------------------

By default, ``useOroFetch()`` shows the signed-out state for ``401 Unauthorized``, and shows the error page for the other error responses (see :ref:`Storefront API Errors <dev-doc-headless-storefront-architecture-error-handling--api>` in Error Handling). To handle the error on the page instead, pass your own ``onResponseError`` hook. The hook replaces the default handling, including the handling of ``401 Unauthorized``, so the hook must handle this status too.

For example, the hook of the customer menu of the reference storefront handles only ``401 Unauthorized``, so a failed menu request does not show the error page:

.. code-block:: typescript

   const { clearAuth } = useOroAuth();

   const { data: menu } = useOroFetch(`/api/menu/${CUSTOMER_MENU_ID}`, {
       onResponseError: ({ response }) => {
           if (response.status === 401) {
               clearAuth();
           }
       },
   });

``clearAuth()`` removes the ``oro_authenticated`` cookie, so the storefront shows the signed-out state. It does not sign the customer user out, and does not delete the storefront application session on the storefront server. Unlike the default handling, this hook does not open the home page on a page with the ``auth`` route middleware.

With such a hook, the error stays in the ``error`` value returned by ``useOroFetch()``, and the page can show a message instead of the data:

.. code-block:: html

   <script setup lang="ts">
   const { clearAuth } = useOroAuth();

   const { data: products, error } = await useOroFetch('/api/products', {
       query: { pageSize: 5 },
       onResponseError: ({ response }) => {
           if (response.status === 401) {
               clearAuth();
           }
       },
   });
   </script>

   <template>
       <p v-if="error">
           {{ $t('oro.exception.default') }}
       </p>
       <ul v-else>
           <li
               v-for="product in products"
               :key="product.id"
           >
               {{ product.attributes?.name }}
           </li>
       </ul>
   </template>

The errors of OroCommerce are in ``error.value?.data?.data?.errors``.

To show the error page later, for example, only for some status codes, call ``useHandleError()`` with the error. ``useHandleError()`` shows the error page with the translated message of the status code, in the same way as the default handling. It also accepts an object with the status code and the response data, for example:

.. code-block:: typescript

   useHandleError({ status: 403, data: response._data });

``useHandleError()`` needs the Nuxt context. During server-side rendering, the code in a callback, for example, in a ``then()`` or ``setTimeout()`` callback, runs without this context, and ``useHandleError()`` throws the Nuxt error ``E1001``. In such a callback, call it in ``runWithContext()`` of the Nuxt app:

.. code-block:: typescript

   const nuxtApp = useNuxtApp();

   loadProducts().then((response) => {
       if (response.status === 404) {
           nuxtApp.runWithContext(() => useHandleError({ status: 404 }));
       }
   });

A call directly in ``<script setup>`` after ``await``, or in an event handler in the browser, does not need ``runWithContext()``.

Handle the Error in a Server Route
----------------------------------

In a server route, an SDK method throws the error created by ``ApiErrorMiddleware`` for a failed request. The error has the status code in ``statusCode``, and the error document of OroCommerce in ``data`` if OroCommerce returned one. To handle an error in the route instead of returning it, catch it.

For example, the following route returns a product, and returns an empty response for a product that does not exist. Create the ``server/api/product-preview/[id].get.ts`` file in your application:

.. code-block:: typescript

   import type { ProductsModelNormalized } from '@orosdk';

   export default defineEventHandler(async (event): Promise<ProductsModelNormalized | null> => {
       const id = requireNumericField(getRouterParam(event, 'id'), 'Product ID');

       const { products } = await useOroApiSdk(event);

       try {
           return await products.productsIdGet({ id }) as ProductsModelNormalized;
       } catch (error) {
           if (isError(error) && error.statusCode === 404) {
               return null;
           }

           throw error;
       }
   });

For a product that does not exist, the route returns ``null``, and h3 sends ``204 No Content`` with an empty body for this value. So a page that loads the data from this route does not show the error page for a missing product. The route returns the other errors unchanged. ``isError()`` and ``requireNumericField()`` are imported automatically in server routes. ``isError()`` comes from h3, and ``requireNumericField()`` from the reference storefront layer.

A Nitro plugin of the reference storefront logs each error thrown by a server route (see :ref:`Error Handling <dev-doc-headless-storefront-architecture-error-handling>`). The plugin does not log an error caught in the route, unless the route throws it again.

.. include:: /include/include-links-dev.rst
   :start-after: begin
