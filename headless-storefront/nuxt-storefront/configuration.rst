:title: Configuration | OroCommerce Headless Storefront

.. meta::
   :description: The environment variables of the Nuxt reference storefront with their defaults, the variables read at build time, and the options in app.config.ts and nuxt.config.ts

.. _dev-doc-headless-storefront-nuxt-storefront-configuration:

Configuration
=============

The Nuxt reference storefront has the following configuration files and settings:

* environment variables --- the connection to OroCommerce, the OAuth 2.0 client, the session storage, the CSRF secret, and the other settings that differ between deployments;
* the ``app/app.config.ts`` file of your application --- the logo, the favicons, the guest controls, the search suggestions, and the page titles;
* the ``nuxt.config.ts`` file of your application --- the options of the Nuxt modules and of Nuxt itself.

Where to Set the Variables
--------------------------

The ``nuxt dev`` and ``nuxt build`` commands load the ``.env`` file in the root directory of the application. For local development, put the variables into this file, as described in :ref:`Run the Reference Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront>`.

The production server in ``.output/server/index.mjs`` does not load the ``.env`` file. Set the variables in the environment of the server process, such as the container environment or the settings of the hosting platform.

The **Read** column of the tables below has the following values:

* **Build** --- The ``nuxt build`` command reads the variable, and its value is in the build output. Setting the variable only for the server does not change it. To change the value, build the application again;
* **Runtime** --- The storefront server reads the variable when it starts or when it handles a request. Set the variable in the environment of the server;
* **Build and runtime** --- The build and the server both read the variable. The server uses the runtime value, but the results of the build, such as the downloaded theme files, keep the build value.

For the consequences for a deployment, see :ref:`Build-Time Settings <dev-doc-headless-storefront-architecture-deployment--build-time>`.

.. important:: The server code in the build output contains the values of the build-time variables, including the Redis password and the CSRF secret. Restrict access to the build output, to the container images built from it, and to the build caches. Do not use a build with production values in other environments.

OroCommerce and OAuth 2.0
-------------------------

.. list-table::
   :header-rows: 1
   :widths: 35 20 15 30

   * - Variable
     - Default
     - Read
     - Description
   * - ``NUXT_PUBLIC_ORO_API_URI``
     - ``http://localhost``
     - Build and runtime
     - The URL of the OroCommerce website selected in the headless application, without the ``/api`` path. The storefront server sends the Storefront API, OAuth 2.0, and embedded page requests to this URL, and the browser opens the sign-in and sign-out pages on it. The build uses it to download the theme files (see :ref:`Theme Files in the Build Output <dev-doc-headless-storefront-architecture-rendering-and-caching--theme-files>`).
   * - ``NUXT_PUBLIC_ORO_STOREFRONT_URL``
     - The value of ``NUXT_PUBLIC_ORO_API_URI``
     - Runtime
     - The URL of the OroCommerce storefront for the consume URL of delegated pages (see :ref:`Session Transfer for Delegated Pages <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-delegated>`). Set it if the storefront of the OroCommerce website has another URL than ``NUXT_PUBLIC_ORO_API_URI``.
   * - ``NUXT_PUBLIC_ORO_OAUTH_CLIENT_ID``
     - Empty
     - Runtime
     - The Client ID of the headless application. Required.
   * - ``NUXT_ORO_OAUTH_CLIENT_SECRET``
     - Empty
     - Runtime
     - The Client Secret of the headless application. The storefront uses it only on the server. Required.
   * - ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI``
     - Empty
     - Runtime
     - The full URL of the ``/auth/callback`` route of the storefront, including ``NUXT_APP_BASE_URL``. It must be one of the **Redirect URLs** of the headless application. Required.
   * - ``NUXT_PUBLIC_ORO_OAUTH_POST_LOGIN_REDIRECT_PATH``
     - ``/``
     - Runtime
     - The path of the storefront page that opens after the sign-in. The storefront adds ``NUXT_APP_BASE_URL`` in front of this path, so a value such as ``/customer/profile`` opens ``/shop/customer/profile`` for the base path ``/shop/``. An external URL does not work.
   * - ``NUXT_PUBLIC_ORO_OAUTH_POST_LOGOUT_REDIRECT_PATH``
     - ``/``
     - Runtime
     - The path of the storefront page that opens after the sign-out. The storefront adds ``NUXT_APP_BASE_URL`` in front of this path, as for the sign-in. OroCommerce redirects the browser to the resulting path on the origin of ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI``, so the resulting URL must be one of the **Post-Logout URLs** of the headless application.
   * - ``NUXT_ORO_OAUTH_REFRESH_BUFFER_SECONDS``
     - ``30``
     - Runtime
     - The number of seconds before the expiration of the access token when the storefront server refreshes the token (see :ref:`Token Refresh <dev-doc-headless-storefront-architecture-authentication-and-sessions--token-refresh>`).

``NUXT_PUBLIC_ORO_API_URI`` and ``NUXT_PUBLIC_ORO_STOREFRONT_URL`` are usually the same URL. The fragments of embedded pages also use ``NUXT_PUBLIC_ORO_API_URI``, unless the ``oroEmbeddedFragment.oroBaseUrl`` module option sets another URL (see `Module Options`_).

For the URLs of the headless application, see :ref:`URLs of the Headless Application <dev-doc-headless-storefront-architecture-deployment--headless-app-urls>`.

Sessions and Cookies
--------------------

.. list-table::
   :header-rows: 1
   :widths: 35 20 15 30

   * - Variable
     - Default
     - Read
     - Description
   * - ``NUXT_SESSION_DRIVER``
     - ``memory``
     - Build
     - The session storage driver: ``memory``, ``redis``, or ``upstash``. The ``memory`` driver keeps the sessions in the memory of one server process. Use ``redis`` or ``upstash`` for several server processes or instances, including PM2 cluster mode.

       .. warning:: Any other value, such as a misspelled driver name, selects ``memory``. The storefront does not report it.
   * - ``NUXT_SESSION_REDIS_HOST``
     - ``127.0.0.1``
     - Build
     - The host name or IP address of the Redis server, for the ``redis`` driver.
   * - ``NUXT_SESSION_REDIS_PORT``
     - ``6379``
     - Build
     - The port of the Redis server.
   * - ``NUXT_SESSION_REDIS_USERNAME``
     - Empty
     - Build
     - The user name of a Redis ACL user. Leave it empty if the Redis server does not use ACL users.
   * - ``NUXT_SESSION_REDIS_PASSWORD``
     - Empty
     - Build
     - The password of the Redis server.
   * - ``NUXT_SESSION_REDIS_DB``
     - ``0``
     - Build
     - The number of the Redis database. All session storage locations use this database, and their key prefixes are fixed. So two independent storefront deployments that use one Redis server need different databases or separate Redis servers.
   * - ``UPSTASH_REDIS_REST_URL``
     - Empty
     - Runtime
     - The REST URL of the Upstash Redis database. Required for the ``upstash`` driver.
   * - ``UPSTASH_REDIS_REST_TOKEN``
     - Empty
     - Runtime
     - The REST token of the Upstash Redis database. Required for the ``upstash`` driver.
   * - ``NUXT_SESSION_TTL``
     - ``2592000`` (30 days)
     - Runtime
     - The lifetime of the session of a customer user, in seconds. Each sign-in and each token refresh starts this lifetime again. It also sets the lifetime of the session cookies. The value must be a positive integer, or the server does not start. Use the refresh token lifetime of OroCommerce (``oro_oauth2_server.authorization_server.refresh_token_lifetime``, 30 days by default). With a shorter value, a customer user who does not use the storefront for this time must sign in again, although the refresh token is still valid. With a longer value, the storefront shows such a customer user as signed in after the refresh token has expired, and the next Storefront API request ends the session (see :ref:`Token Refresh <dev-doc-headless-storefront-architecture-authentication-and-sessions--token-refresh>`).
   * - ``NUXT_VISITOR_SESSION_TTL``
     - ``172800`` (48 hours)
     - Runtime
     - The lifetime of the session of a guest, in seconds. The value must be a positive integer, or the server does not start.
   * - ``NUXT_SESSION_COOKIE_SAME_SITE``
     - ``lax``
     - Runtime
     - The ``SameSite`` attribute of the session cookies: ``lax`` or ``none``. With ``none``, the session cookies are also ``Secure``, so serve the storefront over HTTPS. The server does not start with ``strict`` or another value.
   * - ``NUXT_ORO_SESSION_COOKIE_NAME``
     - ``oro_session``
     - Runtime
     - The name of the session cookie.
   * - ``NUXT_PUBLIC_ORO_SESSION_AUTHENTICATED_COOKIE_NAME``
     - ``oro_authenticated``
     - Runtime
     - The name of the cookie read by the client-side code to show the signed-in state. The server does not use this cookie for access checks.

For the storage locations and the cookies, see :ref:`Session Storage and Cookies <dev-doc-headless-storefront-architecture-authentication-and-sessions--storage>`. For the requirements of several server processes, see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`.

.. _dev-doc-headless-storefront-nuxt-storefront-configuration--csrf:

CSRF Secret
-----------

.. list-table::
   :header-rows: 1
   :widths: 35 20 15 30

   * - Variable
     - Default
     - Read
     - Description
   * - ``NUXT_CSRF_SECRET``
     - ``THIS_IS_NOT_A_SECRET_32_BYTE_VAL``
     - Build
     - A random value of exactly 32 bytes, for example, 32 ASCII characters. The storefront server uses it as the AES-256 key of the CSRF tokens and to sign the session cookie. To generate a value of 32 hexadecimal characters, run ``openssl rand -hex 16``.
   * - ``NUXT_CSRF_ENCRYPT_SECRET``
     - The value of ``NUXT_CSRF_SECRET`` at build time
     - Runtime
     - Replaces the CSRF secret of the build when the server starts, for the CSRF tokens and for the session cookie. Use it to set the secret of each environment for one build.

Set ``NUXT_CSRF_SECRET`` in the environment of every build. The default value is the same in every installation, so it does not protect the storefront.

.. warning:: If ``NUXT_CSRF_SECRET`` is not set when a production build runs, the CSRF module of the storefront logs the ``"NUXT_CSRF_SECRET" is required in production`` error and turns itself off. ``NUXT_CSRF_ENCRYPT_SECRET`` does not turn the module on again, because the module is set up during the build. Always set ``NUXT_CSRF_SECRET`` for a production build.

Use the same secret for all server processes and instances of one deployment. A change of the secret makes the existing session cookies invalid, and all users must sign in again.

.. _dev-doc-headless-storefront-nuxt-storefront-configuration--contact-form:

Contact Request Form
--------------------

The **Contact Us** page shows the contact request form of the headless application. To create this form, select **Enable Contact Request Form** in the headless application (see :ref:`Configure API Access <dev-doc-headless-storefront-get-started-configure-api-access--headless-application>`). Then set both variables below in the storefront. If one of them is empty, the page responds with ``500 Internal Server Error`` and shows the error page, and a link to this page in the storefront opens an empty page. The main menu and the footer of the reference storefront link to this page, so set both variables.

.. list-table::
   :header-rows: 1
   :widths: 35 20 15 30

   * - Variable
     - Default
     - Read
     - Description
   * - ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_SCRIPT_URL``
     - Empty
     - Runtime
     - The base URL of the OroCommerce application. The storefront loads the script of the form from this URL and submits the form to it. It does not use ``NUXT_PUBLIC_ORO_API_URI`` as a fallback.
   * - ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_HASH``
     - Empty
     - Runtime
     - The **Contact Request Form ID** of the headless application.

Application URL and Port
------------------------

.. list-table::
   :header-rows: 1
   :widths: 35 20 15 30

   * - Variable
     - Default
     - Read
     - Description
   * - ``NUXT_APP_BASE_URL``
     - ``/``
     - Build and runtime
     - The path of the storefront on its domain, with a slash at both ends, for example, ``/shop/``. Use ``/`` for a storefront at the root of the domain. Change ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI`` and the URLs of the headless application together with it.
   * - ``PORT``
     - ``3000``
     - Runtime
     - The port of the production server. The ``NITRO_PORT`` variable takes precedence over it.
   * - ``HOST``
     - All network interfaces
     - Runtime
     - The address of the production server. The ``NITRO_HOST`` variable takes precedence over it.

The ``ecosystem.config.cjs`` file and the Docker image of the sample storefront application set ``PORT`` to ``3000`` and ``HOST`` to ``0.0.0.0``.

For example, a storefront at ``https://storefront.example.com/shop/`` has the following values:

* ``NUXT_APP_BASE_URL`` --- ``/shop/``;
* ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI`` --- ``https://storefront.example.com/shop/auth/callback``;
* the **Post-Logout URLs** of the headless application, with the default ``NUXT_PUBLIC_ORO_OAUTH_POST_LOGOUT_REDIRECT_PATH`` --- ``https://storefront.example.com/shop/``.

.. _dev-doc-headless-storefront-nuxt-storefront-configuration--app-config:

Application Configuration
-------------------------

The ``app.config.ts`` file of the reference storefront layer has the following options. To change them, add an ``app.config.ts`` file with only the changed options to the ``app`` directory of your application. Nuxt merges this file with the file of the layer, so you do not need to copy the other options.

.. list-table::
   :header-rows: 1
   :widths: 35 20 45

   * - Option
     - Default
     - Description
   * - ``logo``
     - The logo files in the ``public/images/logo`` directory of the layer
     - The ``img`` key sets the logo image in the header, with its size and ``alt`` text. The ``sources`` key adds images for other screen widths, for example, a wider logo on desktop.
   * - ``search.resultsLimit``
     - ``6``
     - The number of products in the search suggestions of the header.
   * - ``shoppingList.guest``
     - ``true``
     - Shows the shopping list controls to guests. This option controls only the user interface. OroCommerce allows guests to use shopping lists only when the **Enable Guest Shopping List** option of the headless application is selected.
   * - ``shoppingList.staleAfterSeconds``
     - ``30``
     - The age of the shared shopping list state after which the storefront loads it again (see :ref:`Data Fetching <dev-doc-headless-storefront-architecture-data-fetching>`).
   * - ``checkout.guest``
     - ``true``
     - Shows the checkout button of the shopping list widget to guests. This option controls only the user interface. OroCommerce allows guests to check out only when the **Enable Guest Checkout** option of the headless application is selected.
   * - ``seo.title.prefix``, ``seo.title.suffix``, ``seo.title.delimiter``
     - Empty, empty, ``-``
     - The text before and after the page titles built by the storefront, and the text between the parts of a title. Embedded pages use the page titles rendered by OroCommerce instead.
   * - ``seo.socialImage``
     - Empty
     - The image for the ``og:image`` tag of pages without their own image.
   * - ``seo.apiCanonicalUrl``
     - ``true``
     - Uses the canonical URL returned by the Storefront API for the canonical link of a page with an API resource, such as a product page. OroCommerce builds this URL on the URL of the website, so the website URL must point to the storefront. With ``false``, the canonical link is the URL of the storefront page.
   * - ``seo.favicons``
     - The favicon files in the ``public/favicons`` directory of the layer
     - The ``<link>`` tags of the favicons and the web app manifest.

The following example replaces the logo and hides the checkout button from guests:

.. code-block:: typescript
   :caption: app/app.config.ts

   export default defineAppConfig({
       logo: {
           img: {
               src: '/images/acme-logo.svg',
               width: 120,
               height: 32,
               alt: 'Acme',
               loading: 'eager',
           },
           sources: {
               desktop: {
                   srcset: '/images/acme-logo-wide.svg',
                   type: 'image/svg+xml',
                   width: 180,
                   height: 32,
                   media: '(width > 767px)',
               },
           },
       },
       checkout: {
           guest: false,
       },
   });

Put the logo files into the ``public/images`` directory of the application. The storefront adds ``NUXT_APP_BASE_URL`` in front of the logo paths.

Nuxt merges the two files as follows:

* the nested keys are merged, so the ``desktop`` source of the layer stays in effect until you set your own ``desktop`` source. When you change the logo, check all its sources;
* the arrays are joined, so the ``seo.favicons`` links of your application are added to the links of the layer;
* to replace a value of the layer instead, set the option to a function that returns the new value, for example, ``favicons: () => [...]``.

Module Options
--------------

The modules of the reference storefront layer read the following options from the ``nuxt.config.ts`` file:

.. list-table::
   :header-rows: 1
   :widths: 35 20 45

   * - Option
     - Default
     - Description
   * - ``oroEmbeddedFragment.oroBaseUrl``
     - The value of ``NUXT_PUBLIC_ORO_API_URI``
     - The OroCommerce URL for embedded pages and for the theme files of the build.
   * - ``oroEmbeddedFragment.proxyPrefix``
     - ``/__oro``
     - The path of the proxy for the AJAX requests of embedded pages.
   * - ``oroEmbeddedFragment.assetProxyRoots``
     - ``['/build']``
     - The paths of the theme file proxy.
   * - ``oroEmbeddedFragment.themeAssetsDir``
     - ``.cache/oro-embedded-theme`` in the ``node_modules`` directory
     - The directory for the theme files downloaded by the build.
   * - ``menuProvider.menusDir``
     - ``menus``
     - The directory of the menu files, relative to the ``app`` directory of each layer (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).
   * - ``menuProvider.resourceDirSrc``
     - ``resources``
     - The directory of the resource page components, relative to the ``app`` directory of each layer.
   * - ``menuProvider.prerenderResourcePages``
     - ``false``
     - Prerenders the pages of the menu items during the build. With ``true``, the build needs access to the Storefront API, and the prerendered pages show the content of the build time until the next build.
   * - ``oroSdkResolver.enabled``
     - ``true``
     - Defines the ``@orosdk`` aliases. With ``false``, define the aliases yourself (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

The ``oroUi`` key contains the options of the UI component library (see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`).

To set the OroCommerce URL of embedded pages when the server starts, set the ``NUXT_ORO_EMBEDDED_FRAGMENT_ORO_BASE_URL`` variable. For the Session Transfer and fragment requests of the storefront server, it takes precedence over the ``oroEmbeddedFragment.oroBaseUrl`` option and over ``NUXT_PUBLIC_ORO_API_URI``. The client-side code of embedded pages reads a separate public setting, so also set ``NUXT_PUBLIC_ORO_EMBEDDED_FRAGMENT_ORO_BASE_URL`` to the same value.

For the options that do not depend on Nuxt, such as the options of the SDK, see :ref:`Configuration and Environment Variables <dev-doc-headless-storefront-reference-configuration>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
