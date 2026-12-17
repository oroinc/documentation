:title: Rendering, Data Fetching, and State Management | OroCommerce Headless Storefront

.. meta::
   :description: How to load data, send requests, keep shared state, and set page titles in the pages and components of the Nuxt reference storefront

.. _dev-doc-headless-storefront-nuxt-storefront-rendering-and-state:

Rendering, Data Fetching, and State Management
==============================================

This page describes the composables of the Nuxt reference storefront for loading data, sending requests, keeping shared state, setting page metadata, and showing translated texts in your pages and components. The mechanisms behind them are described in :ref:`Rendering and Caching <dev-doc-headless-storefront-architecture-rendering-and-caching>` and :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>`.

Rendering
---------

The Nuxt reference storefront uses server-side rendering. On a full page load, the storefront server renders the page and returns its HTML and its data payload. Nuxt then hydrates the page in the browser, so that the page responds to user actions. The browser renders the pages of the later navigation and requests their data from the storefront server.

So the code of a page or a component runs both on the server and in the browser. Browser APIs, such as ``window``, ``document``, and ``localStorage``, are not available during server-side rendering. Use them only in code that runs in the browser, for example, in ``onMounted()``.

The reference storefront does not change the rendering mode of any route. For the details, see :ref:`Server-Side Rendering <dev-doc-headless-storefront-architecture-rendering-and-caching--ssr>`.

Load Data
---------

In the Nuxt reference storefront, pages and components request their data from the server routes of the storefront, not from the Storefront API. To load the data of a page or a component, use the ``useOroFetch()`` composable. During server-side rendering, the data is loaded on the server and passed to the browser in the page payload.

For example, the product page of the layer loads the product with its images, category path, and inventory status:

.. code-block:: typescript
   :caption: app/pages/product/view/[id].vue

   const route = useRoute();
   const { data: product } = await useOroFetch(`/api/products/${route.params.id}`, {
       query: { include: 'images,category.categoryPath,inventoryStatus' },
   });

``useOroFetch()`` has the parameters and the return value of the `useFetch() <https://nuxt.com/docs/api/composables/use-fetch>`__ composable of Nuxt, for example, ``data``, ``error``, ``status``, and ``refresh()``. It also adds the CSRF token to the request. To request the data again when a reactive value changes, pass the URL as a function, for example, ``() => '/api/products/' + productId.value``.

The ``query`` parameters override the defaults of the server route (see :ref:`Server Routes <dev-doc-headless-storefront-architecture-data-fetching--server-routes>` in Data Fetching).

``useOroFetch()`` handles error responses as follows:

* for ``401 Unauthorized``, it clears the signed-in state in the browser, and it opens the home page if the current page uses the ``auth`` route middleware;
* for the other error statuses, it shows the error page.

To handle the errors in your code, pass your own ``onResponseError`` hook, which replaces the default handling (see :ref:`Handle API Errors <dev-doc-headless-storefront-how-to-handle-api-errors>`).

If the server routes of the layer do not return the data needed by your page, add a server route to your application (see :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`).

Send Requests
-------------

Use ``useOroFetch()`` for the data shown by a page or a component, including during server-side rendering. For a request sent after a user action, such as a form submission, use the function returned by ``useOroRequest()``. For example, the following code sends a form to a server route of your application:

.. code-block:: typescript

   const request = useOroRequest();
   await request('/api/acme/warranty-registrations', {
       method: 'POST',
       body: { serialNumber: serialNumber.value },
   });

The function adds the CSRF token to the request. For ``401 Unauthorized``, it clears the signed-in state in the browser, as ``useOroFetch()`` does. For every error status, the function throws an error, and your code handles it. To send a request with another client, add the CSRF token yourself (see :ref:`CSRF Protection <dev-doc-headless-storefront-architecture-authentication-and-sessions--csrf>`).

To change a shopping list, do not send the request yourself. Use the functions of ``useShoppingLists()`` instead (see `Shopping List State`_).

Shared State
------------

Shopping List State
^^^^^^^^^^^^^^^^^^^

The ``useShoppingLists()`` composable provides the shopping lists and their items to all components of a page, for example, to the shopping list widget and to the controls that add products. To change a shopping list, use the functions of this composable, so that the components show the change. For example, the following code adds a product to the default shopping list:

.. code-block:: typescript

   const { defaultShoppingListId, addProductToList } = useShoppingLists();

   if (defaultShoppingListId.value) {
       const isAdded = await addProductToList({
           productId: product.value.id,
           shoppingListId: defaultShoppingListId.value,
           unitCode: 'item',
           quantity: 1,
       });
   }

The composable also returns the ``shoppingLists`` list and functions such as ``updateProductInList()``, ``removeProductFromList()``, ``createShoppingList()``, and ``reloadShoppingLists()``. After a change, it loads the changed data again and sends the change to the other browser tabs of the storefront. Only the shopping list state of the reference storefront does this. For the updates of this state, see :ref:`Shared Client-Side State <dev-doc-headless-storefront-architecture-data-fetching--state>` in Data Fetching.

State of Your Application
^^^^^^^^^^^^^^^^^^^^^^^^^

For your own state shared between components, use the ``useState()`` composable of Nuxt, not a variable at the module level. During server-side rendering, ``useState()`` creates a separate state for each request, so the state of one visitor is not shared with another visitor. Components that use the same key share the state:

.. code-block:: typescript

   const selectedProductIds = useState<string[]>('acme:selected-product-ids', () => []);

Nuxt passes this state to the browser in the page payload. So the state must be serializable to JSON, and it must not contain secrets, such as access tokens. The state is not sent to other browser tabs.

Signed-In State
^^^^^^^^^^^^^^^

The ``useOroAuth()`` composable returns the signed-in state of the customer user, ``isLoggedIn``, and the ``login()`` and ``logout()`` functions. For example:

.. code-block:: html

   <script setup lang="ts">
   const { isLoggedIn, login } = useOroAuth();
   </script>

   <template>
       <button v-if="!isLoggedIn" type="button" @click="login">Sign In</button>
   </template>

The signed-in state comes from a cookie that can be changed in the browser, so use it only to adapt the user interface. The server routes and OroCommerce check the access (see :ref:`Access Checks <dev-doc-headless-storefront-architecture-responsibilities>` in Application Responsibilities).

Page Titles and Metadata
------------------------

API-based pages set their title and metadata with the ``usePageSeo()`` composable. For example, the product page of the layer uses the attributes of the product:

.. code-block:: typescript
   :caption: app/pages/product/view/[id].vue

   usePageSeo(() => ({
       title: attributes.value?.name,
       metaTitle: attributes.value?.metaTitle,
       metaDescription: attributes.value?.metaDescription,
       metaKeywords: attributes.value?.metaKeywords,
       image: socialImageSources.value?.[0]?.url,
       canonicalUrl: canonicalUrl.value,
   }));

The composable accepts the following options:

* ``title`` --- The title of the page. The ``metaTitle`` value takes precedence over it;
* ``metaTitle`` --- The title for search engines. The composable uses it for the page title, for the ``title`` meta tag, and for the ``og:title`` tag;
* ``metaDescription`` --- The ``description`` and ``og:description`` meta tags;
* ``metaKeywords`` --- The ``keywords`` meta tag;
* ``image`` --- The ``og:image`` tag. Without it, the composable uses the ``seo.socialImage`` option of the application configuration;
* ``canonicalUrl`` --- The canonical link and the ``og:url`` tag. Without it, the composable uses the URL of the current page.

A path in ``image`` or ``canonicalUrl`` becomes an absolute URL on the origin of the request, with ``NUXT_APP_BASE_URL``. The ``seo.title`` options of the application configuration add the prefix and the suffix to every page title, separated by the delimiter (see :ref:`Application Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration--app-config>`).

Embedded pages do not build their titles from the data of API resources. They use the title rendered by OroCommerce: the ``OroEmbeddedFragment`` component passes it in the ``page-title`` event, and the ``usePageTitleFromOroFragment()`` composable sets it (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`).

For the search engine optimization of a headless storefront, see :ref:`SEO <dev-doc-headless-storefront-commerce-capabilities-seo>`.

Localization
------------

Localized Data
^^^^^^^^^^^^^^

The storefront server sends the ID of the default localization of OroCommerce with each Storefront API request, so the API returns the localized data for it. The reference storefront does not switch the localization. For the details, see :ref:`Storefront API Request Configuration <dev-doc-headless-storefront-architecture-data-fetching--request-config>` in Data Fetching.

Texts of the User Interface
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The texts of the storefront user interface are in the ``i18n/locales/en.yml`` file of the layer. In your components, use the ``$t()`` function or the ``useI18n()`` composable of ``@nuxtjs/i18n`` for them:

.. code-block:: html

   <script setup lang="ts">
   const { t } = useI18n();
   </script>

   <template>
       <h1>{{ t('acme.warranties.title') }}</h1>
   </template>

To add your own texts or change the texts of the layer, see :ref:`Translations <dev-doc-headless-storefront-nuxt-storefront-customization--translations>` in Customization. The layer has only the English texts. The language of the user interface does not depend on the localization of the Storefront API data. For the localization of a headless storefront, see :ref:`Localization <dev-doc-headless-storefront-commerce-capabilities-localization>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
