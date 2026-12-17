:title: Routing and Page Types | OroCommerce Headless Storefront

.. meta::
   :description: The routes of the Nuxt reference storefront from page files, menu files, and server routes, and the API-based, embedded, and delegated pages it uses

.. _dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types:

Routing and Page Types
======================

This page describes the sources of the routes of the Nuxt reference storefront, the implementation of its page types, and the file to add or change for a route in your application.

Sources of Routes
-----------------

The storefront pages get their routes from the following sources:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Source
     - Routes
   * - Page files in ``app/pages/``
     - Nuxt creates a route for each Vue page component in the ``app/pages`` directories of your application and of the layer. For example, ``app/pages/product/view/[id].vue`` handles ``/product/view/<id>``.
   * - Menu files in ``app/menus/``
     - The menu module creates a route for each menu item with a ``resource`` key, such as the home page, the landing pages in the footer, and the product listings of the main menu (see `Routes from Menu Files`_).

The storefront server also handles the following routes, which return data or redirects instead of pages:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Source
     - Routes
   * - Server routes in ``server/api/``
     - The ``/api/...`` endpoints called by the pages for their data (see :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>`).
   * - Server routes in ``server/routes/``
     - ``/auth/login`` and ``/auth/callback`` for the sign-in (see :ref:`Customer User Sign-In <dev-doc-headless-storefront-architecture-authentication-and-sessions--sign-in>`), and ``/health`` for health checks.
   * - The embedded fragment module
     - ``/oro-embedded-fragment/**``, ``/__oro/**``, and ``/build/**`` for embedded pages (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`).

Page Types
----------

The Nuxt reference storefront implements its pages with three approaches: API-based pages, embedded pages, and delegated pages. For the comparison of the approaches, see :ref:`Architecture Overview <dev-doc-headless-storefront-overview-architecture-overview>`.

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Page type
     - Implementation
     - Pages
   * - API-based page
     - The storefront application renders the page with the storefront components, from the data of its server routes (see :ref:`API-Based Page <dev-doc-headless-storefront-architecture-request-flow--api-based>`).
     - The home page and other landing pages, the product listings and the search results (``/product``), and the product page (``/product/view/<id>``).
   * - Embedded page
     - OroCommerce renders a fragment, and the ``OroEmbeddedFragment`` component shows it in a page of the storefront application (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`).
     - Most pages under ``/customer/``, such as the order history, the customer user profile, the address book, the requests for quote, and the shopping list edit page.
   * - Delegated page
     - The storefront application redirects the browser to a page rendered by OroCommerce, with Session Transfer (see :ref:`Delegated Checkout <dev-doc-headless-storefront-architecture-request-flow--delegated>`).
     - The checkout (``/customer/checkout/<id>``) and the invoice payment (``/customer/invoice/pay/<id>``).

The **Contact Us** page is a page of the storefront application. In the browser, it loads the contact request form from OroCommerce (see :ref:`Contact Request Form <dev-doc-headless-storefront-nuxt-storefront-configuration--contact-form>` in Configuration).

Delegated Page Implementation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A delegated page has a page file without a template. Its ``redirectToOro()`` route middleware opens the OroCommerce page with Session Transfer:

.. code-block:: html
   :caption: app/pages/customer/checkout/[id].vue

   <script setup lang="ts">
   definePageMeta({
       validate: route => /^\d+$/.test(String(route.params.id)),
       middleware: [redirectToOro({
           route: 'oro_checkout_frontend_checkout',
           routeParameters: to => ({ id: String(to.params.id) }),
       })],
   });
   </script>

The parts of the example do the following:

* ``validate`` checks the format of the route parameter. It does not check that the checkout exists or that the user is allowed to open it. OroCommerce checks both;
* ``route`` is the name of the OroCommerce route;
* ``routeParameters`` builds the parameters of the OroCommerce route from the storefront route.

The target route must be allowed for Session Transfer in OroCommerce (see :ref:`Session Transfer <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer>`).

To add an embedded page, see :ref:`Add an Embedded Storefront Page <dev-doc-headless-storefront-architecture-embedded-pages--add>`. To add an API-based page, see :ref:`Add a Custom Page <dev-doc-headless-storefront-how-to-add-custom-page>`.

.. _dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types--menu-routes:

Routes from Menu Files
----------------------

The menu module of the layer loads the YAML files in the ``app/menus`` directory of the layer and of your application. Each file defines one menu, and the file name is the ID of the menu, for example, ``main`` for ``main.yml``. The storefront components show the menus, for example, the main menu in the header.

A menu item with only a ``to`` path links to an existing route, for example, to a page in ``app/pages``. A menu item with a ``to`` path and a ``resource`` key also defines a route. The ``resourceType`` value selects the page component of the route, ``app/resources/<resourceType>.vue``. The module looks for this file in your application first, and then in the layer. So a ``products.vue`` file in your application changes all routes of the ``products`` type. The layer has the following page components:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Resource type
     - Page
   * - ``landing_page``
     - Shows the landing page with the ID in ``resourceId``.
   * - ``products``
     - Shows a product listing. The ``filterSearchQuery`` value of ``queryParams`` filters the products, for example, ``category = 3``.

The ``landing_page`` type requires ``resourceId``. Without it, the page returns ``404 Not Found``.

For example, the ``pages.yml`` file of the layer defines the home page:

.. code-block:: yaml
   :caption: app/menus/pages.yml

   items:
     - label: Home
       to: /
       resource:
         resourceType: landing_page
         resourceId: '1'

A menu item of the ``products`` type shows a product listing without a page file. For example, the following item shows the products of the category with ID ``3``:

.. code-block:: yaml

   items:
     - label: Lighting
       to: /lighting
       resource:
         resourceType: products
         queryParams:
           filterSearchQuery: 'category = 3'

For a product listing with other markup or behavior, add a page file instead (see :ref:`Add a Custom Page <dev-doc-headless-storefront-how-to-add-custom-page>`).

The menu files of the layer refer to the IDs of landing pages, categories, and product collections of one OroCommerce website. In your OroCommerce application, these IDs can refer to other content in your OroCommerce application, or to content that does not exist. The back-office shows the ID of a landing page or a category in the URL of its page. To use the IDs of your website, add a menu file with the same name to the ``app/menus`` directory of your application. The storefront then shows your menu instead of the menu of the layer.

The module still adds the routes of the menu items of the layer, so the paths of these items stay available. The menu module does not have an option to remove these routes.

If a menu file of your application has an item with the same path as a menu item of the layer, the storefront shows the resource of the menu item of the layer at this path. So use other paths for the menu items of your application.

A page file with the same path as a menu item takes precedence over the route of the menu item, both for the page files and menu items of your application and for those of the layer. For example, ``app/pages/contact-us.vue`` handles ``/contact-us``, although the ``footer_information.yml`` menu file also has an item with this path.

Access to Pages
---------------

The access to pages and data depends on the following mechanisms:

* the ``auth`` route middleware of a page redirects a guest to the home page. The middleware reads a cookie that can be changed in the browser, so it only controls the navigation;
* the ``protected: true`` route rule of a server route returns ``401 Unauthorized`` without a session of a customer user;
* the ``guest: true`` route rule of a server route creates a guest session for a request without a session. It does not restrict the access;
* OroCommerce checks the access to the data and operations of each API request.

Most pages under ``/customer/`` use the ``auth`` route middleware. The checkout page, ``/customer/checkout/<id>``, and the guest shopping list edit page, ``/customer/shoppinglist/update``, do not use it, so guests can open them. For the route rules, see :ref:`Route Rules <dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules>`.

Layouts
-------

A page selects its layout with the ``layout`` key of ``definePageMeta()``. Pages without this key use the ``default`` layout. Most embedded pages under ``/customer/`` use the ``customer`` layout, which adds the breadcrumbs and the customer account menu. For example, a customer account page of the layer has the following settings:

.. code-block:: typescript

   definePageMeta({
       layout: 'customer',
       middleware: ['auth'],
   });

The layout does not restrict the access to the page. Use the ``auth`` middleware for the navigation, and the route rules for the server routes.

The layouts are in the ``app/layouts`` directory of the layer. To replace a layout, see :ref:`Customization <dev-doc-headless-storefront-nuxt-storefront-customization>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
