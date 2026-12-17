:title: Deployment Architecture | OroCommerce Headless Storefront

.. meta::
   :description: The hosting of the storefront server, the network connections between the browser, the storefront server, and OroCommerce, the URLs of the headless application, and the requirements of a deployment with several server instances

.. _dev-doc-headless-storefront-architecture-deployment:

Deployment Architecture
=======================

The storefront application is deployed separately from OroCommerce. This page describes the infrastructure needed for a deployment of the storefront, with the Nuxt reference storefront as the example. For the platform-specific steps, see :ref:`Build and Deployment <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment>`.

.. image:: /img/headless-storefront/deployment-nuxt-storefront.png
   :alt: The browser sends the requests for pages, /api, /auth, /oro-embedded-fragment, /__oro, and /build to a load balancer or CDN, which terminates HTTPS and sets X-Forwarded-Proto. The load balancer forwards the requests and the /health checks to several storefront server processes, each running the Node.js server .output/server/index.mjs. All processes use the same session storage, NUXT_CSRF_SECRET, and OroCommerce URLs, and keep the shared sessions in Redis or Upstash. The storefront server processes send the Storefront API, token, Session Transfer, fragment, and proxied requests to OroCommerce. The browser also connects to OroCommerce directly, past the load balancer and the storefront, for the sign-in, the sign-out, the consume URL, checkout, and images, so OroCommerce must be accessible from the storefront server and from the browsers. Optionally, the build environment downloads the theme files from OroCommerce during nuxt build.

Storefront Server
-----------------

The storefront server runs the server-side code of the storefront: server-side rendering, the sessions and the OAuth 2.0 tokens, the Storefront API requests, and the requests of embedded pages.

The ``nuxt.config.ts`` file of the Nuxt reference storefront layer uses the ``node-server`` preset of Nitro. With this preset, the build creates a Node.js server in ``.output/server/index.mjs``. For the supported Node.js versions, see :ref:`Prerequisites <dev-doc-headless-storefront-get-started-prerequisites>`.

The layer also has an ``ecosystem.config.cjs`` file for PM2. This file starts the server in cluster mode, with one process for each CPU core, on port 3000. A deployment can also run the server as a system service or in a container. For the commands, see :ref:`Build and Deployment <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment>`.

.. important:: PM2 cluster mode starts several processes, and the default ``memory`` session storage driver does not share the sessions between them. Before you use ``ecosystem.config.cjs``, select the ``redis`` or the ``upstash`` driver (see `Several Server Processes`_).

.. _dev-doc-headless-storefront-architecture-deployment--build-time:

Build-Time Settings
^^^^^^^^^^^^^^^^^^^

``nuxt.config.ts`` reads some environment variables when the build runs, so their values are in the build output, and setting them only when the server starts does not change them:

* ``NUXT_SESSION_DRIVER`` and the ``NUXT_SESSION_REDIS_*`` variables of the ``redis`` driver;
* ``NUXT_CSRF_SECRET``;
* ``NUXT_PUBLIC_ORO_API_URI``, for the theme files in the build output (see :ref:`Theme Files in the Build Output <dev-doc-headless-storefront-architecture-rendering-and-caching--theme-files>`).

So set these variables in the build environment. To set the CSRF secret when the server starts instead, use the ``NUXT_CSRF_ENCRYPT_SECRET`` variable, which overrides the value of the build. The build output contains the Redis password and the CSRF secret, so protect it like the other secrets of the deployment. For one build deployed to several environments, see :ref:`Compatibility and Updates <dev-doc-headless-storefront-architecture-rendering-and-caching--compatibility>`.

Health Check
^^^^^^^^^^^^

The ``/health`` endpoint of the storefront server returns ``{"status": "OK", "timestamp": ...}``. It shows only that the server process responds. It does not check the connection to OroCommerce or to the session storage. Use it for the health checks of a load balancer or a hosting platform.

.. _dev-doc-headless-storefront-architecture-deployment--processes:

Several Server Processes
------------------------

The following rules apply both to several processes on one machine, such as PM2 cluster mode, and to several instances behind a load balancer:

* Select the ``redis`` or the ``upstash`` session storage driver. The default ``memory`` driver keeps the sessions in the memory of one process, so another process does not find them. With a shared storage, the load balancer does not need sticky sessions.
* Set the same ``NUXT_CSRF_SECRET`` value for all processes and instances. The storefront server uses this secret for the CSRF tokens and for the signature of the session cookie.
* Use the same OAuth 2.0 client, session, and OroCommerce URL settings for all processes and instances.

The processes share the session data, but each process coordinates the token refresh and Session Transfer only for its own requests (see :ref:`Token Refresh <dev-doc-headless-storefront-architecture-authentication-and-sessions--token-refresh>`).

The storage locations of the reference storefront have fixed names, such as ``oro:sessions``. So two independent storefront deployments that use one Redis server need different Redis databases (``NUXT_SESSION_REDIS_DB``) or different Redis servers, and different ``NUXT_CSRF_SECRET`` values.

For the session storage, see :ref:`Session Storage and Cookies <dev-doc-headless-storefront-architecture-authentication-and-sessions--storage>`.

HTTPS, Load Balancers, and CDNs
-------------------------------

HTTPS
^^^^^

Use HTTPS for the storefront and for OroCommerce in production. The sessions, the OAuth 2.0 tokens, and the Session Transfer consume URLs need an encrypted connection.

If a load balancer or a web server in front of the storefront server terminates HTTPS, it must set the ``X-Forwarded-Proto`` header of each request to the protocol of the original request. The storefront server uses this header to set the ``Secure`` attribute of the session cookie and to choose the name of the CSRF cookie of OroCommerce for embedded pages. The storefront server reads this header from every request, so the load balancer must replace a value sent by the browser instead of passing it on.

Request Forwarding
^^^^^^^^^^^^^^^^^^

A load balancer, a CDN, or a web server in front of the storefront server must forward the following paths to the storefront server, with the HTTP methods, the request bodies, the query strings, the cookies, and the ``Set-Cookie`` and ``Location`` headers of the responses unchanged:

* the pages of the storefront and the static files of the Nuxt build;
* the server routes under ``/api`` and ``/auth``;
* ``/oro-embedded-fragment/**``, ``/__oro/**``, and ``/build/**`` for embedded pages;
* ``/health``, for the health checks.

Caching
^^^^^^^

A cache in front of the storefront server must not store the pages, the server route responses, and the fragments of one visitor for another visitor. The reference storefront does not set caching headers on these responses (see :ref:`Customer-Specific Responses <dev-doc-headless-storefront-architecture-rendering-and-caching--customer-specific>` in Rendering and Caching).

Network Connections
-------------------

.. list-table::
   :header-rows: 1
   :widths: 20 20 60

   * - From
     - To
     - Requests
   * - Browser
     - Storefront server
     - Pages, server routes, the fragments and the proxy of embedded pages (``/oro-embedded-fragment/**`` and ``/__oro/**``), and the theme files (``/build/**``).
   * - Storefront server
     - OroCommerce
     - Storefront API requests, ``/oauth2-token`` requests, Session Transfer for embedded pages, fragment requests, the AJAX requests of embedded pages, and the theme stylesheets.
   * - Browser
     - OroCommerce
     - The sign-in page, the sign-out endpoint, the consume URL of delegated pages, the checkout and invoice payment pages, the images on embedded pages, and the script of the contact request form.
   * - Storefront server
     - Redis or Upstash
     - The session storage, with the ``redis`` or the ``upstash`` driver.
   * - Build environment
     - OroCommerce
     - Optional. The list of theme files and the theme files (see :ref:`Theme Files in the Build Output <dev-doc-headless-storefront-architecture-rendering-and-caching--theme-files>`).
   * - Load balancer
     - Storefront server
     - The requests of the browsers, and the health checks.

So OroCommerce must be accessible both from the browsers of the users and from the storefront server.

The Nuxt reference storefront uses the ``NUXT_PUBLIC_ORO_API_URI`` URL for the requests of the storefront server and for the browser redirects to the sign-in and sign-out pages. So this URL must work from both places. The storefront cannot use an internal OroCommerce URL for the server requests and a public URL for the sign-in. A deployment that needs an internal network path can resolve the public host name of OroCommerce to an internal address on the storefront server.

Cross-Origin Requests
^^^^^^^^^^^^^^^^^^^^^

The Nuxt reference storefront sends the Storefront API requests from its server, so its Storefront API integration does not need a CORS configuration in OroCommerce. A storefront that sends Storefront API requests from the browser needs a CORS configuration in OroCommerce for the origin of the storefront (see :ref:`CORS Configuration <api-cors-config>`). CORS does not apply to the browser navigation to the sign-in page or to delegated pages, so it does not solve problems with these redirects.

.. _dev-doc-headless-storefront-architecture-deployment--headless-app-urls:

URLs of the Headless Application
--------------------------------

The :ref:`headless application <back-office--integrations--headless-applications--create>` in the OroCommerce back-office has the following URLs and options for the storefront. The values in the table are for the Nuxt reference storefront at ``https://storefront.example.com``:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Field
     - Value
   * - **Website**
     - The OroCommerce website of the storefront. If a website is selected, OroCommerce denies the requests of the headless application to another website with ``403 Forbidden`` (see :ref:`Website Restriction <bundle-docs-commerce-headless-storefront-bundle--website-restriction>`).
   * - **Session Transfer Allowed**
     - Selected. Embedded pages and delegated pages need Session Transfer.
   * - **Redirect URLs**
     - ``https://storefront.example.com/auth/callback``. It must be the same as ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI``.
   * - **Enable Logout**
     - Selected.
   * - **Post-Logout URLs**
     - ``https://storefront.example.com/``. The post-logout URL is the path set in ``NUXT_PUBLIC_ORO_OAUTH_POST_LOGOUT_REDIRECT_PATH`` on the origin of the redirect URI.
   * - **Application URL**
     - ``https://storefront.example.com``. The contact request form accepts requests only from the host of this URL. The checkout uses this URL if **Checkout Return URL** is empty.
   * - **Checkout Return URL**
     - Optional. The **Back to shopping** link and the logo on the checkout pages open this URL. The checkout does not redirect the browser to it automatically.
   * - **Order View URL**
     - ``https://storefront.example.com/customer/order/view/{id}``, the order page of the Nuxt reference storefront. OroCommerce replaces ``{id}`` with the ID of the order.

Each environment with its own storefront, such as staging and production, usually has its own headless application. Then each environment has its own client credentials and URLs.

OroCommerce URLs in the Storefront Configuration
------------------------------------------------

The Nuxt reference storefront uses the following settings for the URLs of OroCommerce:

.. list-table::
   :header-rows: 1
   :widths: 30 45 25

   * - Setting
     - Used for
     - Default
   * - ``NUXT_PUBLIC_ORO_API_URI``
     - The Storefront API, the OAuth 2.0 endpoints, including the browser redirects to the sign-in and sign-out pages, and the defaults below.
     - ``http://localhost``, so set it in every deployment.
   * - ``NUXT_PUBLIC_ORO_STOREFRONT_URL``
     - The consume URL of delegated pages. Set it if the OroCommerce storefront of the website has another URL than ``NUXT_PUBLIC_ORO_API_URI``.
     - ``NUXT_PUBLIC_ORO_API_URI``
   * - The ``oroBaseUrl`` option of the embedded fragment module, under the ``oroEmbeddedFragment`` key in ``nuxt.config.ts``
     - The fragment requests, the proxy, the stylesheets, and the Session Transfer of embedded pages.
     - ``NUXT_PUBLIC_ORO_API_URI``

All three settings are base URLs and can include a path, such as ``https://commerce.example.com/shop``. In a simple deployment, OroCommerce has one URL, so only ``NUXT_PUBLIC_ORO_API_URI`` is needed, for example:

.. code-block:: ini

   NUXT_PUBLIC_ORO_API_URI=https://commerce.example.com
   NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI=https://storefront.example.com/auth/callback

For all configuration variables, see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
