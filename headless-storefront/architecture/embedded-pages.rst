:title: Embedded Storefront Pages | OroCommerce Headless Storefront

.. meta::
   :description: How a headless storefront shows storefront pages rendered by OroCommerce as embedded pages: the integration components of the Nuxt reference storefront, navigation, requirements, adding an embedded page, customization, and security

.. _dev-doc-headless-storefront-architecture-embedded-pages:

Embedded Storefront Pages
=========================

An embedded storefront page is a page rendered by OroCommerce and inserted into a page of the storefront application without an iframe. Its datagrids, filters, dialogs, forms, and actions work the same way as in the built-in storefront. So the storefront application can reuse an OroCommerce storefront page instead of implementing it with the Storefront API.

This page explains how a headless storefront integrates embedded pages, and uses the Nuxt reference storefront as the example. For the fragment request and response, the OroCommerce endpoints, and the JavaScript runtime, see :ref:`OroStorefrontEmbeddedBundle <bundle-docs-commerce-storefront-embedded-bundle>`. For the introduction, see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-overview-architecture-overview--embedded>` in Architecture Overview.

Embedded Pages of the Nuxt Reference Storefront
-----------------------------------------------

The Nuxt reference storefront uses embedded pages for the following storefront features:

* the customer user profile and the customer user dashboard;
* customer users, roles, and address books;
* the list of shopping lists, and the shopping list view and edit pages;
* requests for quote and quotes;
* orders, previously purchased products, and recurring orders;
* the invoice list, the invoice view, and the result pages of the invoice payment.

The invoice payment page itself is a delegated page, not an embedded page (see :ref:`Delegated Checkout <dev-doc-headless-storefront-architecture-request-flow--delegated>` in Request Flows).

These pages are in the ``app/pages/customer/`` directory of the reference storefront layer. Each page shows one embedded fragment with the ``OroEmbeddedFragment`` component. For example, ``/customer/order`` shows the ``embedded_orders`` fragment.

Integration Components
----------------------

The ``oro-embedded-fragment`` module of the reference storefront layer has the following components:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Responsibilities
   * - ``OroEmbeddedFragment`` component
     - Requests a fragment from the fragment server route, inserts its markup into the page, loads the JavaScript runtime of OroCommerce, and starts the page components of the fragment. Before the component is unmounted, it calls the ``dispose()`` function of the runtime, which stops these page components.
   * - ``/oro-embedded-fragment/<fragment name>`` server route
     - Sends the fragment request to OroCommerce with the OroCommerce storefront session of the visitor.
   * - ``/oro-embedded-fragment/styles`` server route
     - Loads the theme stylesheets of the fragment from OroCommerce and limits them to the fragment.
   * - ``/__oro/**`` proxy
     - Forwards the AJAX requests and form submissions of the page components to OroCommerce, with the OroCommerce storefront session of the visitor.
   * - ``/build/**`` proxy
     - Returns the theme files, such as the JavaScript runtime, from the build output of the storefront, or forwards the request to OroCommerce without a session.

.. image:: /img/headless-storefront/embedded-pages-components.png
   :alt: In the browser, the OroEmbeddedFragment component on a storefront page contains the fragment markup and the page components, which the JavaScript runtime starts. The component requests the fragment from the fragment route of the storefront server, which sends the fragment request to OroCommerce with the OroCommerce session cookie from the session storage. The page loads the stylesheets from the styles route, which loads them from OroCommerce. The runtime and the theme files come from the /build proxy, which returns them from the build output or forwards the request to OroCommerce without a session. The page components send AJAX requests and form submissions to the /__oro proxy, which forwards them to OroCommerce with the session cookie. The browser loads images directly from OroCommerce.

For the requests between these components, see :ref:`Embedded Page <dev-doc-headless-storefront-architecture-request-flow--embedded>` in Request Flows. For the rendering and caching, see :ref:`Embedded Pages <dev-doc-headless-storefront-architecture-rendering-and-caching--embedded>` in Rendering and Caching.

.. _dev-doc-headless-storefront-architecture-embedded-pages--navigation:

Navigation
----------

The Nuxt reference storefront uses the same paths for embedded pages as OroCommerce. For example, both applications use ``/customer/order`` for the order history. So the links inside a fragment, which have OroCommerce paths, can open the matching pages of the storefront.

The following table shows how the JavaScript runtime and the ``OroEmbeddedFragment`` component handle a link inside a fragment:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Link
     - Behavior
   * - A path that matches a route of the storefront router
     - The storefront router opens the page without a full page load.
   * - A path that does not match any route of the storefront router
     - The browser opens this path on the storefront origin with a full page load.
   * - An absolute URL of OroCommerce, such as the back link of a form
     - The runtime converts the URL to a path, and the rules above apply.
   * - A link handled by the ``navigate`` function of the component
     - The ``navigate`` function decides how to open it.

So for each link that must open a page of the storefront, add a storefront page at the same path, or handle the link in the ``navigate`` function. Links to files, such as invoice PDF documents, open through the ``/__oro`` proxy (see :ref:`JavaScript Runtime <bundle-docs-commerce-storefront-embedded-bundle--javascript-runtime>`).

Requirements
------------

OroCommerce Storefront Session
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The fragment requests and the AJAX requests need an OroCommerce storefront session. The storefront server opens this session with :ref:`Session Transfer <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-embedded>`, so the headless application must have **Session Transfer Allowed** selected.

Session Transfer needs an access token. A customer user has one after sign-in. A guest gets one only on a route with the ``guest: true`` route rule. For a request to such a route, the storefront server gets an access token of a customer visitor and opens a guest session (see :ref:`Guest Access <dev-doc-headless-storefront-architecture-authentication-and-sessions--guest-access>`). So an embedded page available to guests needs this rule in ``nuxt.config.ts``, for example:

.. code-block:: typescript

   export default defineNuxtConfig({
       routeRules: {
           '/customer/shoppinglist/update': {
               guest: true,
           },
       },
   });

Without the rule, the fragment request of a guest returns ``403 Forbidden``.

Theme Assets and Compatibility
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The JavaScript runtime and the theme stylesheets come from the theme build of OroCommerce, for the storefront theme of the website. So the theme must be built in OroCommerce. After a change of the theme, rebuild it with the following command, where ``<theme>`` is the name of the storefront theme:

.. code-block:: bash

   php bin/console oro:assets:build <theme>

The production build of the storefront can contain the theme files, as they were at build time (see :ref:`Theme Files in the Build Output <dev-doc-headless-storefront-architecture-rendering-and-caching--theme-files>`). In this case, build the storefront again after an OroCommerce upgrade or a change of the theme, so that the runtime matches the OroCommerce version.

Network Connections
^^^^^^^^^^^^^^^^^^^

The storefront server sends the fragment requests and the proxied requests to OroCommerce. The browser loads the images on embedded pages directly from OroCommerce. So OroCommerce must be available both to the storefront server and to the browsers (see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`).

.. _dev-doc-headless-storefront-architecture-embedded-pages--add:

Add an Embedded Storefront Page
-------------------------------

The following example shows the order details page of the Nuxt reference storefront, which uses the ``embedded_order_view`` fragment. The fragments used by the reference storefront are already defined in OroCommerce. To show another OroCommerce page, first define an embedded fragment for it, as described in :ref:`Create an Embedded Fragment <bundle-docs-commerce-storefront-embedded-bundle--embedded-fragment>`.

In the storefront application, add a page at the same path as the OroCommerce page. The order details page is ``/customer/order/view/<id>``, so the file is ``app/pages/customer/order/view/[id].vue``:

.. code-block:: html

   <script setup lang="ts">
   definePageMeta({
       layout: 'customer',
       middleware: ['auth'],
   });

   const route = useRoute();
   const pageTitle = usePageTitleFromOroFragment();
   </script>

   <template>
       <OroEmbeddedFragment
           block="embedded_order_view"
           :params="{ id: String(route.params.id) }"
           v-on:page-title="pageTitle = $event"
       />
   </template>

The ``OroEmbeddedFragment`` component and the ``usePageTitleFromOroFragment()`` composable come from the reference storefront layer, so they are available in an application that extends this layer. The ``auth`` route middleware redirects a guest to the home page, and only controls the navigation. OroCommerce checks the access to the data when it renders the fragment (see :ref:`Access Checks <dev-doc-headless-storefront-architecture-responsibilities--access-checks>`). A page available to guests does not use this middleware and needs the ``guest: true`` route rule instead.

The component has the following props:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Prop
     - Description
   * - ``block``
     - The name of the fragment.
   * - ``params``
     - Optional. The route parameters of the OroCommerce page, such as ``id``. The component adds them to the query string of the fragment request, together with the query string of the storefront page.
   * - ``navigate``
     - Optional. A function that receives the URL of a link inside the fragment and returns ``true`` if it handles the navigation. Without it, the component uses the behavior described in `Navigation`_.

The ``page-title`` event passes the page title rendered by OroCommerce. The ``usePageTitleFromOroFragment()`` composable sets this title as the title of the storefront page.

After you add the page, open it in the storefront and check that the fragment is shown, that its datagrids and forms work, and that its links open the expected storefront pages.

.. _dev-doc-headless-storefront-architecture-embedded-pages--customization:

Customization
-------------

OroCommerce renders the fragments, and the storefront application renders the page around them. The following table shows where to customize each part of an embedded page:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Customize in OroCommerce
     - Customize in the storefront application
   * - The content and markup of the fragment, with layout updates and templates (see :ref:`Customize Embedded Fragments <bundle-docs-commerce-storefront-embedded-bundle--extend>`)
     - The page that contains the fragment, and the position of the fragment on it
   * - The styles of the fragment, with the storefront theme
     - The header, the footer, and the navigation of the storefront
   * - The datagrids, filters, forms, and actions of the fragment
     - The routes of the embedded pages, and the ``navigate`` function
   * - The business logic and the validation
     - The other components and styles of the storefront application

The fragments use the theme stylesheets of OroCommerce, and the other pages of the storefront use the styles of the storefront application. So a change of the storefront styles, such as the design tokens of the UI component library, does not change the embedded pages. For the same look on all pages, change both the storefront styles and the OroCommerce theme.

.. _dev-doc-headless-storefront-architecture-embedded-pages--security:

Security
--------

The page components of a fragment work with the OroCommerce storefront session of the visitor, so OroCommerce checks the permissions of the customer user for every request, and the CSRF token for form submissions and other requests that change data, as in the built-in storefront.

The storefront server keeps the OroCommerce session cookie, and the browser does not receive it. The ``/__oro/**`` proxy forwards requests only to the configured OroCommerce URL. It refuses cross-site requests with ``403 Forbidden``, and removes the cookies of OroCommerce responses, except for the CSRF cookie. For the details, see :ref:`Authentication and Sessions <dev-doc-headless-storefront-architecture-authentication-and-sessions>` and :ref:`Request Flows <dev-doc-headless-storefront-architecture-request-flow>`.

For the errors of fragment requests, see :ref:`Embedded Fragment Errors <dev-doc-headless-storefront-architecture-error-handling--embedded>` in Error Handling.

.. include:: /include/include-links-dev.rst
   :start-after: begin
