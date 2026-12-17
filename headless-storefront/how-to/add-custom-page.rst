:title: Add a Custom Page | OroCommerce Headless Storefront

.. meta::
   :description: Add an API-based page to an application based on the Nuxt reference storefront, load its data from a server route, and restrict it to signed-in customer users

.. _dev-doc-headless-storefront-how-to-add-custom-page:

Add a Custom Page
=================

This page shows how to add an API-based page to an application based on the Nuxt reference storefront. To show a page rendered by OroCommerce instead, see :ref:`Add an Embedded Storefront Page <dev-doc-headless-storefront-architecture-embedded-pages--add>` in Embedded Storefront Pages.

Create the Page File
--------------------

Nuxt creates the routes of the storefront from the page files in the ``app/pages`` directories of your application and of its layers. The path of a page file sets the URL path of the page. For example, the ``app/pages/lighting-products.vue`` file of your application opens at ``/lighting-products``. A page file of your application replaces the page file of the reference storefront layer with the same path.

The reference storefront layer also creates routes from its menu files (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).

Show a Component of the Reference Storefront
--------------------------------------------

Some components of the reference storefront layer load their own data. For example, the ``OroProductSearch`` component requests the products from the ``/api/productsearch`` server route and shows them in a product listing with filters, sorting, and pagination. So a page with this component does not need any code to load the data.

Create the ``app/pages/lighting-products.vue`` file in your application:

.. code-block:: html

   <script setup lang="ts">
   usePageSeo(() => ({ title: 'Lighting Products' }));
   </script>

   <template>
       <OroLayoutPage title="Lighting Products">
           <OroProductSearch
               uid="lighting-products"
               filter-search-query="category = 3"
           />
       </OroLayoutPage>
   </template>

The page uses the following parts of the reference storefront layer without imports, because Nuxt imports them automatically:

* ``usePageSeo()`` --- Sets the document title (the ``<title>`` element) and the SEO meta tags of the page, such as ``og:title`` and the canonical link.
* ``OroLayoutPage`` --- Shows the ``title`` prop as the heading of the page, and the page content under it.
* ``OroProductSearch`` --- Shows the product listing.

``OroProductSearch`` has the following props in this example:

* ``filter-search-query`` --- The ``searchQuery`` filter of the ``productsearch`` API resource. In this example, the filter selects the products of the category with ID ``3``. Replace ``3`` with the ID of a category of your OroCommerce application. For the syntax of the filter, see the ``productsearch`` resource in the API sandbox at ``https://<hostname>/api/doc``.
* ``uid`` --- The ID of the listing. The listing keeps its filters, sorting, and page number in the ``grid[<uid>]`` query parameter of the page URL. Each listing on a page needs its own ``uid``.

A product listing can also be added without a page file, as a menu item with the ``products`` resource type (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).

The page uses the ``default`` layout, which shows the page content under the storefront header. To use another layout of the reference storefront layer, set the ``layout`` option of ``definePageMeta()``. For example, the ``customer`` layout adds the breadcrumbs and the customer account menu:

.. code-block:: typescript

   definePageMeta({
       layout: 'customer',
   });

The examples on this page use English texts. The pages of the reference storefront layer use translation keys instead (see :ref:`Translations <dev-doc-headless-storefront-nuxt-storefront-customization--translations>` in Customization).

Load Data from a Server Route
-----------------------------

In the Nuxt reference storefront, pages load their data from the server routes of the storefront application, and the server routes request the Storefront API (see :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>`). Use ``useOroFetch()`` to load the data of a page. During server-side rendering, ``useOroFetch()`` loads the data on the storefront server, and Nuxt passes the data to the browser with the page.

The following page shows the name and the email address of the signed-in customer user. Unlike the product listing, this page loads its data itself, from the ``/api/customerusers/mine`` server route of the reference storefront layer. Create the ``app/pages/my-details.vue`` file in your application:

.. code-block:: html

   <script setup lang="ts">
   definePageMeta({
       middleware: ['auth'],
   });

   const { data: customerUser } = await useOroFetch('/api/customerusers/mine');
   const fullName = useOroCustomerFullName(() => customerUser.value?.attributes);

   usePageSeo(() => ({ title: 'My Details' }));
   </script>

   <template>
       <OroLayoutPage title="My Details">
           <p>{{ fullName }}</p>
           <p>{{ customerUser?.attributes?.email }}</p>
       </OroLayoutPage>
   </template>

The page uses the following functions:

* ``definePageMeta()`` --- Adds the ``auth`` route middleware to the page (see `Restrict the Page to Signed-In Customer Users`_).
* ``useOroFetch()`` --- Loads the customer user from the server route. The ``mine`` ID selects the signed-in customer user.
* ``useOroCustomerFullName()`` --- Builds the full name from the ``firstName`` and ``lastName`` attributes, with the ``oro.customer.user.view.fullName`` translation key.

If the server routes do not return the data needed by the page, add a server route to your application, as described in :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`.

If the server route returns an error, ``useOroFetch()`` shows the error page. To handle the error on the page instead, see :ref:`Handle API Errors <dev-doc-headless-storefront-how-to-handle-api-errors>`.

.. _dev-doc-headless-storefront-how-to-add-custom-page--restrict:

Restrict the Page to Signed-In Customer Users
---------------------------------------------

The ``my-details.vue`` page shows the data of a customer user, so it uses the following checks:

* the ``auth`` route middleware of the page opens the home page for a guest;
* the ``/api/customerusers/**`` server routes have the ``protected: true`` route rule in the ``nuxt.config.ts`` file of the layer, so they return ``401 Unauthorized`` for a request without a session of a customer user.

The ``auth`` route middleware checks a cookie that can be changed in the browser, so it only controls the navigation and does not protect the data. The ``protected: true`` route rule and the access checks of OroCommerce protect the data. So for a page with the data of a customer user, use both the middleware and the route rule.

For a server route of your application, set the route rule in the ``nuxt.config.ts`` file of your application, for example:

.. code-block:: typescript

   export default defineNuxtConfig({
       routeRules: {
           '/api/acmewarranties': {
               protected: true,
           },
       },
   });

For the route rules, see :ref:`Route Rules <dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules>`.

Link to the Page
----------------

To open the page from another page or component, use the ``NuxtLink`` component of Nuxt:

.. code-block:: html

   <NuxtLink to="/lighting-products">Lighting Products</NuxtLink>

To show a link to the page in a menu of the storefront, add a menu item with the ``label`` and ``to`` keys to a menu file of your application, for example, to ``app/menus/main.yml`` for the main menu in the header. A menu item without the ``resource`` key adds only the link, without a route. A menu file of your application replaces the menu file of the layer with the same name, so start with a copy of the layer file (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`):

.. code-block:: yaml
   :caption: app/menus/main.yml

   items:
     # The items copied from app/menus/main.yml of the layer
     - label: Lighting Products
       to: /lighting-products

Check the Pages
---------------

Open the pages in the storefront and check the following:

* ``/lighting-products`` shows the products of the selected category, and the filters, sorting, and pagination change the listing;
* ``/my-details`` shows the name and the email address of a signed-in customer user;
* for a guest, ``/my-details`` opens the home page, and ``/api/customerusers/mine`` returns ``401 Unauthorized``.

.. include:: /include/include-links-dev.rst
   :start-after: begin
