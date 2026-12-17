:title: Rendering and Caching | OroCommerce Headless Storefront

.. meta::
   :description: The rendering of API-based and embedded pages on the server and in the browser, the caching of responses in the Nuxt reference storefront, and the Vary headers of embedded responses in OroCommerce

.. _dev-doc-headless-storefront-architecture-rendering-and-caching:

Rendering and Caching
=====================

This page describes how the Nuxt reference storefront renders pages, shows embedded pages, caches responses, and delivers the theme files of OroCommerce. A storefront built with another framework can use other rendering modes. A storefront with embedded pages also needs the cache variation of OroCommerce responses described on this page.

.. _dev-doc-headless-storefront-architecture-rendering-and-caching--ssr:

Server-Side Rendering
---------------------

The Nuxt reference storefront renders a page on the storefront server when the browser loads it, on the first request and on each full page load. The ``nuxt.config.ts`` file of the reference storefront layer uses the default server-side rendering of Nuxt. Its route rules do not change the rendering mode of any route (see :ref:`Route Rules <dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules>`).

During server-side rendering, the pages and components request their data from the server routes. The storefront server returns the HTML together with this data in the page payload. In the browser, Nuxt hydrates the page with the data from the payload, so it does not request the data again, and starts the interactive components.

When the user then opens another page, the client-side router renders it in the browser, and the page requests its data from the server routes. For the data requests, see :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>`.

.. image:: /img/headless-storefront/rendering-lifecycle.png
   :alt: Full page load: the browser requests the page URL, such as GET /product/view/42. The storefront server runs the page and its components, loads the data from the server routes, and renders the HTML. The browser receives the HTML and the page payload, hydrates the page with the payload data without requesting the data again, and starts the interactive components. Client-side navigation: when the user opens another page, the browser renders the page itself, without a full page load and without HTML rendered on the server. It sends a data request to the server routes of the storefront server, receives the normalized data, and updates the page with the data.

.. _dev-doc-headless-storefront-architecture-rendering-and-caching--embedded:

Rendering Embedded Pages
------------------------

An embedded page is rendered in three stages:

#. **Server-side rendering.** The storefront server requests the fragment from OroCommerce and puts its markup into the HTML of the page. The HTML also has a ``preload`` link for the JavaScript runtime of OroCommerce, so the browser starts to load the runtime before the page needs it.
#. **Stylesheets.** The ``/oro-embedded-fragment/styles`` server route loads the theme stylesheets of the fragment from OroCommerce and changes their CSS selectors, so that the styles apply only inside the fragment. The changed styles also apply to the dialogs, drop-downs, and other elements of the fragment shown outside its container. Selectors for ``:root``, ``html``, and ``body`` apply to the fragment instead, and the rules inside ``@keyframes`` do not change.
#. **Client-side start.** After the page is mounted in the browser, the page loads the JavaScript runtime, if it is not loaded yet, and starts the page components of the fragment.

When the user opens another embedded page without a full page load, the page reuses the loaded runtime and stylesheets. The page components of the previous fragment are stopped when its page is unmounted, and the page components of the new fragment start.

Response Caching
----------------

Responses can be cached in several places: in the storefront server, in the browser, in a reverse proxy or a CDN in front of the storefront server, and in a cache between the storefront server and OroCommerce.

Default Caching Behavior
^^^^^^^^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Response
     - Cached by the storefront server
     - Caching headers
   * - Pages and the responses of the server routes
     - No.
     - Not set, except ``Cache-Control: no-store`` on ``/api/auth/session-transfer``.
   * - Fragments (``/oro-embedded-fragment/<fragment name>``)
     - No.
     - Not set.
   * - Scoped stylesheets (``/oro-embedded-fragment/styles``)
     - Yes, in production (see `Scoped Stylesheet Cache`_).
     - ``Cache-Control: no-store`` in development mode (``nuxt dev``).
   * - Responses of the proxy (``/__oro/**`` and ``/build/**``)
     - No.
     - The caching headers of OroCommerce. In development mode, ``Cache-Control: no-store``, and the ``ETag``, ``Last-Modified``, and ``Expires`` headers are removed.
   * - Images on embedded pages
     - Not applicable. The browser loads them from OroCommerce.
     - The caching headers of OroCommerce (see :ref:`Embedded Requests <bundle-docs-commerce-storefront-embedded-bundle--embedded-requests>`).

For the session storage of the storefront server, see :ref:`Session Storage and Cookies <dev-doc-headless-storefront-architecture-authentication-and-sessions--storage>`.

.. _dev-doc-headless-storefront-architecture-rendering-and-caching--customer-specific:

Customer-Specific Responses
^^^^^^^^^^^^^^^^^^^^^^^^^^^

Pages, server route responses, and fragments can contain data of one customer user or guest, such as prices, shopping lists, and orders. They also depend on the website, the localization, and the currency. Such a response must not be returned to another visitor.

The storefront server does not cache these responses. It does not set caching headers on them either, so it does not stop a reverse proxy or a CDN from caching them. If you put a cache in front of the storefront server, configure it not to store these responses. The following ``Cache-Control`` directives are commonly used for this:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Directive
     - Meaning
   * - ``no-store``
     - No cache may store the response.
   * - ``private``
     - Only the browser may store the response. Shared caches, such as a CDN, may not.
   * - ``no-cache``
     - A cache may store the response, but must check it with the server before each use.

Scoped Stylesheet Cache
^^^^^^^^^^^^^^^^^^^^^^^

In production, the storefront server caches each response of the ``/oro-embedded-fragment/styles`` route for one hour, with stale-while-revalidate. After the hour, the next request still gets the cached response, and the storefront server loads the stylesheets again in the background for the requests after it.

The cache key includes the OroCommerce URL and the requested stylesheet paths. The paths include the theme name and the ``?v=`` version parameter. OroCommerce keeps the same ``?v=`` value after a rebuild of the theme, so after a rebuild the storefront server can return the previous stylesheets for up to one hour and one more request. In development mode, the route does not cache the stylesheets.

HTTP Cache Variation for Embedded Requests
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

OroCommerce returns different responses for the same URL to a regular request and to an embedded request. It lists the request headers that select the response in the ``Vary`` response header: ``X-Oro-Embedded`` for each main storefront response, and also ``X-Oro-Hash-Navigation`` for an embedded request. For these request types, see :ref:`How It Works <bundle-docs-commerce-storefront-embedded-bundle--how-it-works>`.

A cache between the storefront server and OroCommerce that follows the ``Vary`` header keeps these responses apart. If you add such a cache, make sure that it follows the ``Vary`` header. The ``Vary`` header does not separate the responses of different customer users, so it does not make customer-specific responses safe to cache.

Theme File Delivery
-------------------

The JavaScript runtime and the other theme files under ``/build`` come from the theme build of OroCommerce. The storefront server returns them from its build output, or forwards the requests to OroCommerce.

.. _dev-doc-headless-storefront-architecture-rendering-and-caching--theme-files:

Theme Files in the Build Output
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

During a production build, the embedded fragment module requests the list of theme files from the ``/embedded/theme-assets`` endpoint of OroCommerce (see :ref:`Endpoints <bundle-docs-commerce-storefront-embedded-bundle--endpoints>`). It downloads the files and adds them to the ``/build`` path of the build output. The build uses the OroCommerce URL from the ``oroBaseUrl`` option of the module, or from the ``NUXT_PUBLIC_ORO_API_URI`` variable of the build environment. So this variable must be set when the build runs, not only when the server starts.

Access to OroCommerce during the build is optional. If neither URL is set, if OroCommerce is not available, or if a download fails, the build output does not contain any theme files, and the build log shows a ``theme dump`` warning. After a successful download, the log shows ``theme dump: wrote <number> files``.

At runtime, the storefront server returns the files of the build output itself and forwards the requests for other files under ``/build`` to OroCommerce. Without theme files in the build output, it forwards all of them.

.. _dev-doc-headless-storefront-architecture-rendering-and-caching--compatibility:

Compatibility and Updates
^^^^^^^^^^^^^^^^^^^^^^^^^

The theme files in the build output are the files of the OroCommerce theme at build time. So build the storefront again after each change of these files, such as a change of the theme, an OroCommerce upgrade, or a customization of the storefront theme in OroCommerce.

The same applies when one build is deployed to several environments, such as staging and production. The theme files in the build come from the OroCommerce application of the build environment. If the environments have different OroCommerce versions or theme builds, build the storefront for each environment, or build it without access to OroCommerce, so that the storefront server forwards the theme file requests.

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * -
     - Theme files in the build output
     - Theme files forwarded to OroCommerce
   * - Source of the files
     - OroCommerce of the build environment, at build time
     - OroCommerce of the deployment, at runtime
   * - Access to OroCommerce during the build
     - Required
     - Not required
   * - After a change of the theme files in OroCommerce
     - Build the storefront again
     - No action, subject to the caching headers of OroCommerce
   * - One build for several environments
     - Only if all environments have the same theme files
     - Possible

.. include:: /include/include-links-dev.rst
   :start-after: begin
