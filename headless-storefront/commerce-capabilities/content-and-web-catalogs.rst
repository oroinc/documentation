:title: Content Management and Web Catalogs | OroCommerce Headless Storefront

.. meta::
   :description: Landing pages, web catalogs, and URL routes in a headless storefront: the Storefront API resources, the landing pages of the Nuxt reference storefront, and the sanitizing of landing page content

.. _dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs:

Content Management and Web Catalogs
===================================

A headless storefront gets the content managed in the OroCommerce back-office, such as landing pages and the web catalog, from the Storefront API, and can resolve storefront URLs to API resources. The Nuxt reference storefront shows landing pages, and builds its navigation and page paths from menu files instead of the web catalog.

OroCommerce Concepts
--------------------

In OroCommerce, a landing page, also called a CMS page, is a page with content created in a WYSIWYG editor. The content can include content blocks and content widgets. A web catalog defines the navigation and the pages of a website as a tree of content nodes. Each content node has content variants, such as a landing page, a category, a product page, a product collection, or a system page. For the back-office, see :ref:`Manage Landing Pages in the Back-Office <user-guide--landing-pages>` and :ref:`Manage Web Catalogs in the Back-Office <user-guide--web-catalog>`.

.. _dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs--api:

API Resources and Permissions
-----------------------------

The Storefront API has the following resources for content:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Resource
     - Description
   * - ``landingpages``
     - Get and list landing pages. The ``content`` field contains the content with its CSS, rendered by OroCommerce as HTML. The ``url`` field contains the relative URL for the current localization, and ``urls`` the URLs for the other localizations.
   * - ``webcatalogtree``
     - Get and list the content nodes of the web catalog visible to the customer user or the guest. The list is not paginated, is sorted by the ``order`` field, and can be filtered by ``level`` and by ``root``, which returns the nodes below a node, with the ``gt`` or ``gte`` operator. The ``content`` relationship of a node points to its content variant, and the ``path`` subresource returns the nodes from the root to the node.
   * - ``webcatalogs``
     - Get a web catalog.
   * - ``systempages``
     - Get the URL of a storefront page by its route name, for links to pages without their own paths in the storefront. The ID of a system page is the name of the storefront route.
   * - ``routes``
     - Get the resource of a storefront URL path. The ID is the path with each ``/`` replaced by ``:``, for example, ``:navigation-root:new-arrivals:medical-apparel`` for ``/navigation-root/new-arrivals/medical-apparel``. The response contains the ``resourceType`` of the resource, such as ``landing_page`` or ``product``, and its ``apiUrl``, a path of the Storefront API such as ``/api/products/1``. For a slug that is an alias of another URL, it contains ``redirectUrl``, the storefront path to redirect to, and ``redirectStatusCode``, such as ``301``. For a path without a page, the API returns ``404 Not Found``.

The ``landingpages`` and ``webcatalogtree`` resources also have the SEO fields of the page or the node (see :ref:`SEO <dev-doc-headless-storefront-commerce-capabilities-seo>`).

OroCommerce renders the ``content`` field of a landing page with the same Twig filter as the landing pages of the built-in storefront. So the HTML contains the rendered content blocks and content widgets of the page, with the markup and the options of their OroCommerce JavaScript components, such as product sliders. For example, on the home page of the sample data, the image URLs are absolute URLs of OroCommerce, and the links are relative paths, such as ``/product/view/1``. The Storefront API does not have resources that return content blocks or content widgets on their own. For the fields and filters of each resource in your OroCommerce application, open the :ref:`API sandbox <web-services-api--sandbox>`.

When **Enable Guest Storefront API** is selected, visitors can request these resources without an access token (see :ref:`Guest Access <dev-doc-headless-storefront-architecture-authentication-and-sessions--guest-access>`).

.. _dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs--reference:

Reference Storefront Implementation
-----------------------------------

The Nuxt reference storefront shows landing pages for the routes of its menu files. A menu item with the ``landing_page`` resource type and the ID of a landing page defines a route for this landing page. For example, the ``pages.yml`` menu file of the layer defines the home page as the landing page with the ID ``1``, and the ``footer_resources.yml`` menu file defines the information pages of the footer. For the menu files, see :ref:`Routes from Menu Files <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types--menu-routes>` in Routing and Page Types.

The ``app/resources/landing_page.vue`` component of the layer renders such a route:

#. It requests the landing page from the ``/api/landingpages/<landing page ID>`` server route, which requests the ``landingpages`` resource of the Storefront API.
#. It sets the page title, the meta tags, and the canonical link with ``usePageSeo()``, from the title and the SEO fields of the landing page (see :ref:`SEO <dev-doc-headless-storefront-commerce-capabilities-seo>`).
#. It renders the ``content`` field with the ``OroViewCmsContent`` component.

The ``OroViewCmsContent`` component sanitizes the content with the ``v-sanitize-html`` directive of the layer. The directive keeps only the elements and attributes in the allow list of the ``app/utils/sanitizeStorefrontHtml.ts`` file of the layer. For example, it keeps the ``style`` elements and the images, and removes the ``script`` and ``iframe`` elements. So landing page content that needs scripts or embedded frames does not work in the reference storefront.

With the default ``secure`` content restrictions mode, OroCommerce does not save form elements in landing page content. If landing page content has a form, for example, with the ``unsecure`` mode, the sanitizer keeps the ``action``, ``method``, and ``name`` attributes of the form, and the browser sends the form to the ``action`` URL. A ``GET`` form with the path of a storefront page, such as ``/product?search=...``, opens this page. A ``POST`` form does not work, because the pages of the storefront do not process posted data. The **Contact Us Form** content widget renders only the form fields, without the ``form`` element and the submit button, so it cannot be submitted in the reference storefront. For a contact form, use the Contact Us page of the reference storefront (see :ref:`Contact Request Form <dev-doc-headless-storefront-nuxt-storefront-configuration--contact-form>` in Configuration).

The component inserts the sanitized HTML into a ``div`` element with the ``cms-page`` class, and does not change the URLs in it. It does not start the OroCommerce JavaScript components of the content widgets. The markup of a content widget is in the page, but the widget does not work. For example, on the home page of the sample data:

* the image slider shows only its first slide, without navigation;
* the product segments, such as the featured products and the new arrivals, do not have carousel arrows, and their product cards show only the product images, without the name, the price, and the **Add to Shopping List** button.

So do not use content widgets on the landing pages shown in the reference storefront, or render these parts of the page with components of the storefront.

The ``style`` elements of the content apply to the whole storefront page, because the browser does not limit them to the content. A link in the content opens a page of the storefront only if the storefront has a page at the same path.

The reference storefront does not use the ``webcatalogtree``, ``systempages``, and ``routes`` resources. Its navigation comes from the menu files of the layer and of your application, so a change of the web catalog in the back-office does not change the menus of the reference storefront. For the menus, see :ref:`Product Catalog, Search, and Navigation <dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation>`.

.. _dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs--api-based:

API-Based Implementation
------------------------

A storefront that builds its navigation from the web catalog requests the content nodes. For example, the following request returns the root node and the nodes of the first two levels below it:

.. code-block:: http

   GET /api/webcatalogtree?filter[level][lte]=2 HTTP/1.1
   Accept: application/vnd.api+json

The list is not paginated, so one response contains all requested nodes. The response is sorted by the ``order`` field, so the nodes come in the order configured in the back-office. Use ``parent`` and ``level`` to build the tree, ``title`` for the menu labels, and ``url`` for the links. To load the nodes below a node later, filter by ``root`` with the ``gt`` operator, for example, ``filter[root][gt]=6``. This filter returns the nodes of all levels below the node, so add a ``level`` filter to limit the levels.

To show the page for a storefront URL path, the storefront can resolve the path with the ``routes`` resource and then request the resource from ``apiUrl``:

.. code-block:: http

   GET /api/routes/:navigation-root:new-arrivals:medical-apparel HTTP/1.1
   Accept: application/vnd.api+json

A storefront that resolves its URLs this way handles a request for a path in the following steps:

#. Request the path from ``routes``. For ``404 Not Found``, show the not found page of the storefront.
#. If the response has ``redirectUrl``, redirect the browser to this path with the status code in ``redirectStatusCode``.
#. Select the page component by ``resourceType``, for example, a landing page or a product listing, and show the not found page for an unsupported resource type.
#. Request the resource from ``apiUrl``, a path relative to the URL of OroCommerce, and render the page. For some resource types, such as ``master_catalog_category_product_collection``, ``apiUrl`` is a list request with filters, such as ``/api/products?filter[rootCategory][gte]=1``.

The ``routes`` resource only resolves a path. The storefront decides itself whether a path is resolved with ``routes`` or has its own page.

With the SDK, use the generated API classes of these resources, for example, ``LandingpagesApi.landingpagesIdGet()``, ``WebcatalogtreeApi.webcatalogtreeGet()``, and ``RoutesApi.routesIdGet()`` (see :ref:`API Client <dev-doc-headless-storefront-sdk-api-client>`). In an application based on the Nuxt reference storefront, ``useOroApiSdk(event)`` has an API object for landing pages, but not for the web catalog and the routes. Generate a project-specific SDK with the ``webcatalogtree`` and ``routes`` resources (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`). Then in a server route, create the API object from the ``config`` property, and add the OAuth middleware of the storefront application session from ``useOroOAuthMiddleware(event)``, so that a signed-in customer user gets the content visible to them. For an example, see :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`.

Render the ``content`` field of a landing page as HTML, and sanitize it before the storefront inserts it into the page. When a landing page needs scripts, frames, or the OroCommerce JavaScript components of its content widgets, consider building this part as a component of the storefront instead of allowing more elements in the sanitizer.

.. _dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs--customization:

Customization
-------------

The following table shows where to customize the content of the storefront:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Part
     - Where to customize
   * - The content of landing pages and the web catalog
     - In the OroCommerce back-office.
   * - The landing pages shown by the Nuxt reference storefront, and their paths
     - In the menu files in the ``app/menus`` directory of your application (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).
   * - The page component of all landing page routes
     - In the storefront application, with an ``app/resources/landing_page.vue`` file (see :ref:`Customization <dev-doc-headless-storefront-nuxt-storefront-customization>`).
   * - A navigation built from the web catalog
     - In the storefront application, with the ``webcatalogtree`` resource and your own menu components.
   * - The fields of the content resources in the Storefront API
     - In OroCommerce, in the ``Resources/config/oro/api_frontend.yml`` file of your bundle (see :ref:`Storefront REST API <web-api--storefront>`).

Limitations
-----------

* The Storefront API does not have resources for content blocks and content widgets.
* The Nuxt reference storefront does not build its navigation from the web catalog, and does not resolve storefront URL paths with the ``routes`` resource.
* The Nuxt reference storefront removes the ``script`` and ``iframe`` elements, and the other elements and attributes outside its allow list, from the content of landing pages.
* The Nuxt reference storefront does not start the OroCommerce JavaScript components of the content widgets in landing pages, so image sliders and product segments do not work.
* The Nuxt reference storefront shows products only at ``/product/view/<product ID>``. A link to the slug of a product in the content of a landing page opens the not found page of the storefront.

Common Errors
-------------

``404 Not Found`` from ``routes``
    The storefront path does not have a page in OroCommerce. Show the not found page of the storefront.

``404 Not Found`` for a menu item of the ``landing_page`` type
    The menu item does not have ``resourceId``, or the landing page with this ID does not exist in your OroCommerce application. The menu files of the layer refer to the IDs of one OroCommerce website, so add your own menu files with the IDs of your landing pages (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).

.. include:: /include/include-links-dev.rst
   :start-after: begin
