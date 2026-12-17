:title: Configuration and Environment Variables | OroCommerce Headless Storefront

.. meta::
   :description: Links to the descriptions of the OroCommerce settings, the environment variables and module options of the Nuxt reference storefront, the SDK options, and the SDK generation options

.. _dev-doc-headless-storefront-reference-configuration:

Configuration and Environment Variables
=======================================

This page shows where to configure OroCommerce, the Nuxt reference storefront, the Storefront JavaScript SDK, and the SDK generation, and links to the page that describes each setting.

OroCommerce
-----------

.. list-table::
   :header-rows: 1
   :widths: 35 30 35

   * - Setting
     - Location
     - Described in
   * - The headless application: the client credentials, the redirect and post-logout URLs, **Session Transfer Allowed**, the application URLs, and the guest options
     - **System > Integrations > Headless Applications** in the back-office
     - :ref:`Configure API Access <dev-doc-headless-storefront-get-started-configure-api-access--headless-application>`, :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`
   * - **Enable Storefront API**
     - **System > Configuration > General Setup > Application Settings > Web API**, at the global, organization, and website levels
     - :ref:`Storefront API <web-services-api--storefront-api>`
   * - **Enable Guest Storefront API**
     - **System > Configuration > General Setup > Application Settings > Web API**, at the global, organization, and website levels
     - :ref:`Make Your First API Request <dev-doc-headless-storefront-get-started-first-api-request>`
   * - CORS, for a storefront that sends Storefront API requests from the browser
     - The configuration of the OroCommerce application
     - :ref:`Cross-Origin Requests <dev-doc-headless-storefront-get-started-configure-api-access--cors>`
   * - Embedded fragments
     - The ``storefront_embedded.yml`` files and the layout updates of OroCommerce bundles
     - :ref:`OroStorefrontEmbeddedBundle <bundle-docs-commerce-storefront-embedded-bundle>`

Nuxt Reference Storefront
-------------------------

Environment Variables
^^^^^^^^^^^^^^^^^^^^^

The Nuxt reference storefront reads the OroCommerce URLs, the OAuth 2.0 client settings, the session settings, and the CSRF secret from environment variables. For the list of variables with their default values, see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`.

The variables with **Build** or **Build and runtime** in the **Read** column of that page are read at build time. Set them in the build environment, because the build output contains their values (see :ref:`Build-Time Settings <dev-doc-headless-storefront-architecture-deployment--build-time>`).

Module Options
^^^^^^^^^^^^^^

The Nuxt modules of the reference storefront read their options from the following keys of ``nuxt.config.ts``:

.. list-table::
   :header-rows: 1
   :widths: 25 40 35

   * - Key
     - Module
     - Described in
   * - ``oroUi``
     - ``@oroinc-enterprise/commerce-ui-nuxt``
     - :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`
   * - ``oroSdkResolver``
     - ``@oroinc-enterprise/nuxt-oroapi-sdk-resolver``
     - :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`
   * - ``oroEmbeddedFragment``
     - The ``oro-embedded-fragment`` module of the reference storefront layer
     - :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`
   * - ``oroCsrf``
     - ``@oroinc-enterprise/nuxt-csrf``
     - :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`
   * - ``oroLighthouse``
     - ``@oroinc-enterprise/nuxt-lighthouse``
     - :ref:`Testing <dev-doc-headless-storefront-nuxt-storefront-testing>`

Route Rules
^^^^^^^^^^^

The ``routeRules`` key of ``nuxt.config.ts`` sets the following rules for each route (see :ref:`Route Rules <dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules>` and :ref:`CSRF Protection <dev-doc-headless-storefront-architecture-authentication-and-sessions--csrf>`):

* ``guest: true`` --- The storefront server opens a guest session for a request without a session.
* ``protected: true`` --- The storefront server returns ``401 Unauthorized`` for a request without the session of a signed-in customer user.
* ``csrf: false`` --- The storefront server does not check the CSRF token of the requests to the route.

Storefront JavaScript SDK
-------------------------

The SDK does not read environment variables. Your application passes the settings to the following classes:

.. list-table::
   :header-rows: 1
   :widths: 25 40 35

   * - Class
     - Options
     - Described in
   * - ``Configuration``
     - ``basePath``, ``headers``, ``middleware``, ``fetchApi``, ``credentials``, ``queryParamsStringify``, ``normalizeApiJson``
     - :ref:`Installation and Configuration <dev-doc-headless-storefront-sdk-installation-and-configuration>`
   * - ``OAuthMiddleware``
     - ``tokenStore``, ``tokenEndpoint``, ``clientId``, ``clientSecret``, ``refreshBufferSeconds``, ``fetchApi``, ``refreshCoalescer``, and the callbacks ``onBeforeRefresh``, ``onTokenRefreshed``, ``onRefreshError``, ``onTokensCleared``, ``onRequestAuthenticated``, ``onBeforePerformRefreshTokens``
     - :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>`

SDK Generation
--------------

Both commands read an ``oroapi.config`` file in the directory where they run:

.. list-table::
   :header-rows: 1
   :widths: 25 20 25 30

   * - Command
     - Use for
     - Configuration file and options
     - Described in
   * - ``oro-storefront-generate-external-api`` of the ``@oroinc-enterprise/storefront-json-api-sdk`` package
     - A project-specific Storefront JavaScript SDK
     - ``oroapi.config.mjs``, with ``input``, ``output``
     - :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`
   * - ``oro-generate-api`` of the ``@oroinc-enterprise/json-api-sdk-generator`` package
     - The source files of an API client without the SDK utilities and middleware, for example, for the back-office API
     - ``oroapi.config.js``, ``oroapi.config.mjs``, or ``oroapi.config.cjs``, with ``input``, ``output``, ``cleanOutputDir``, ``additionalProperties``
     - :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`

Package Registry Authentication
-------------------------------

The ``.npmrc`` file in your home directory reads the access key of the Oro package registry from the ``ORO_NPM_TOKEN`` environment variable (see :ref:`Access to the Oro Package Registry <dev-doc-headless-storefront-get-started-prerequisites--registry>`).

.. include:: /include/include-links-dev.rst
   :start-after: begin
