:title: Select a Framework | OroCommerce Headless Storefront

.. meta::
   :description: The requirements for the framework, the server runtime, the rendering, the UI components, and the embedded pages of a headless storefront built without the reference storefront layer

.. _dev-doc-headless-storefront-build-your-own-select-framework:

Select a Framework
==================

The headless storefront packages do not require a specific application framework. This page lists the requirements for the framework of a server-based storefront, as described in :ref:`Build Your Own Storefront <dev-doc-headless-storefront-build-your-own>`. The requirements come from OroCommerce, the Storefront JavaScript SDK, the UI component library, and the features of your storefront.

Storefront Server
-----------------

The storefront needs a server for the following tasks:

* signing in customer users as a confidential OAuth 2.0 client, because the client secret must not be in the code that runs in the browser (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>` in the SDK section);
* keeping the OAuth 2.0 access tokens and refresh tokens of customer users and guests in the storefront application sessions (see :ref:`Session Storage and Cookies <dev-doc-headless-storefront-architecture-authentication-and-sessions--storage>`);
* requesting the access tokens of guests with the SDK, which reads the authorization code from the ``Location`` header of a redirect response. A browser does not let JavaScript code read this header (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>` in the SDK section);
* requesting Session Transfer tokens for embedded and delegated pages (see :ref:`Session Transfer <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer>`);
* keeping the OroCommerce session cookie of embedded pages and forwarding the requests of embedded pages to OroCommerce (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`).

The storefront server can be the server part of a full-stack framework or a separate backend application. It sends the Storefront API requests with the SDK, and the SDK supports Node.js 24 LTS or later (see :ref:`Installation and Configuration <dev-doc-headless-storefront-sdk-installation-and-configuration>`). For the requirements of other server runtimes, see :ref:`Server Runtime <dev-doc-headless-storefront-reference-browser-and-runtime-support--server-runtime>`.

Each feature in the following table is needed only for the tasks in its **Used for** column. A feature can come from the framework or from a server library used with it:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Feature
     - Used for
   * - ``GET`` endpoints that redirect the browser
     - The start of the sign-in and the OAuth 2.0 callback (see :ref:`Implement Authentication <dev-doc-headless-storefront-build-your-own-implement-authentication>`).
   * - ``GET``, ``POST``, ``PATCH``, and ``DELETE`` endpoints that return JSON
     - The data of the pages, the changes of shopping lists, the sign-out, and Session Transfer.
   * - Reading and setting cookies, with the ``HttpOnly``, ``Secure``, and ``SameSite`` attributes
     - The session cookie of the storefront application session.
   * - Setting response headers
     - For example, ``Cache-Control: no-store`` on the response with a Session Transfer consume URL.
   * - Server-side HTTP requests that do not follow redirects
     - The guest sessions of the reference storefront: the server sends the request to the visitor authorization URL with the ``redirect: 'manual'`` option of ``fetch`` and reads the ``Location`` header of the response (see :ref:`Guest Sessions <dev-doc-headless-storefront-build-your-own-implement-authentication--guest-sessions>`).
   * - Session storage with an expiration time for each entry
     - The storefront application sessions, the ``state`` values of the sign-ins, and the OroCommerce session cookies of embedded pages. When the storefront runs in several server processes or instances, they must share this storage. For example, the Nuxt reference storefront can use Redis.
   * - Server-side configuration that is not sent to the browser
     - The client secret of the headless application, the secrets of the session cookie and the CSRF tokens, and the credentials of the session storage.
   * - CSRF protection for ``POST``, ``PUT``, ``PATCH``, and ``DELETE`` requests
     - The endpoints that change data or the session (see :ref:`CSRF Protection <dev-doc-headless-storefront-architecture-authentication-and-sessions--csrf>`).
   * - Forwarding requests to OroCommerce with their methods, bodies, query strings, and cookies
     - The AJAX requests and form submissions of embedded pages. Needed only for embedded pages.

Rendering
---------

The Storefront API and the SDK do not require server-side rendering. The pages can be rendered on the server, in the browser, or both, and a storefront can use a different approach for each type of page. The Nuxt reference storefront renders its pages on the server (see :ref:`Rendering and Caching <dev-doc-headless-storefront-architecture-rendering-and-caching>`).

Pages generated in advance or stored in a shared cache can show only data that is the same for all visitors. Prices, shopping lists, and the account pages depend on the customer user or the guest (see :ref:`Customer-Specific Responses <dev-doc-headless-storefront-architecture-rendering-and-caching--customer-specific>`).

UI Component Library
--------------------

The UI component library is optional. A storefront can use the SDK with its own components or with another UI library.

The UI component library has Vue 3 components and a framework-agnostic foundation (see :ref:`UI Component Library <dev-doc-headless-storefront-ui-components>`). A Vue 3 application can use the whole library, and an application built with another framework can use the foundation:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Framework
     - Parts of the UI component library
   * - Vue 3
     - The Vue 3 components, composables, and directives, and the foundation. The build of the application must compile the Vue single-file components, the TypeScript files, and the SCSS files of the library. For a tested Vite setup, see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`.
   * - Another framework, such as React or Svelte
     - The foundation: the stylesheets, the design tokens, the TypeScript types, the helper functions, the icons, and the placeholder images. The component styles apply to the markup and the class names of the Vue components. So to reuse the style of a component, your component renders the same markup and class names (see :ref:`Other Frameworks <dev-doc-headless-storefront-ui-components-framework-integration--other>`). The styles do not include the behavior of the Vue components, such as the keyboard interaction and the accessibility attributes, so your components implement it.

The headless storefront supports the latest versions of Firefox, Chrome, Edge, and Safari (see :ref:`Browsers <dev-doc-headless-storefront-reference-browser-and-runtime-support--browsers>`).

Embedded Pages
--------------

The ``oro-embedded-fragment`` module, which shows embedded pages in the Nuxt reference storefront, is part of the reference storefront layer. So a storefront of your own implements the server-side and client-side parts of embedded pages itself: the OroCommerce storefront session, the fragment requests, the fragment component, the proxy, and the navigation (see :ref:`Integrate Embedded Pages <dev-doc-headless-storefront-build-your-own-integrate-sdk-and-components--embedded>`). A storefront without embedded pages does not need these parts.

Nuxt Without the Reference Storefront Layer
-------------------------------------------

A Nuxt application can implement its own pages and server routes without the reference storefront layer, and still use some of the Nuxt modules of the reference storefront. The following modules are separate packages:

.. list-table::
   :header-rows: 1
   :widths: 40 35 25

   * - Package
     - Purpose
     - Nuxt versions
   * - ``@oroinc-enterprise/commerce-ui-nuxt``
     - Sets up the UI component library (see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`).
     - ``^4.0.0``
   * - ``@oroinc-enterprise/nuxt-csrf``
     - The CSRF checks of the Nuxt reference storefront.
     - ``>=4.6.1 <5``
   * - ``@oroinc-enterprise/nuxt-oroapi-sdk-resolver``
     - The ``@orosdk`` aliases for the SDK package or a project-specific SDK (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).
     - ``>=4.6.1 <5``

The server routes for authentication and data, and the ``oro-embedded-fragment`` module for embedded pages, are part of the reference storefront layer and are not available as separate packages.

The ``@oroinc-enterprise/nuxt-csrf`` module also works in a Nuxt application without the layer. As in the reference storefront, set ``NUXT_CSRF_SECRET`` when the application is built. Without this variable, the module logs the ``"NUXT_CSRF_SECRET" is required in production`` message during a production build, and the build does not have the CSRF checks. Do not deploy such a build (see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration--csrf>`).

The ``@oroinc-enterprise/nuxt-oroapi-sdk-resolver`` module also works in a Nuxt application without the layer. Add the module and ``@oroinc-enterprise/storefront-json-api-sdk`` to the dependencies of the application, and the module to ``modules`` in ``nuxt.config.ts``. The ``@orosdk`` aliases then point to the SDK package, or to a project-specific SDK in the ``.orosdk`` directory of the application root after ``nuxt prepare``. The module does not need other options. For the packages, see :ref:`Package Reference <dev-doc-headless-storefront-reference-package-reference>`.

Storefront Without a Server
---------------------------

A storefront that sends the Storefront API requests from the browser cannot use a headless application, because a headless application is always a confidential OAuth 2.0 client. Such a storefront can use a customer user OAuth application with the **Confidential Client** option cleared and the authorization code grant type. With PKCE and without a client secret, it gets the access tokens of guests from ``/oauth2-token/authorize-visitor`` and the access tokens of customer users from ``/oauth2-token/authorize``. If the **Enable Session Transfer** option of the OAuth application is selected, it can also get Session Transfer URLs. OroCommerce does not send CORS headers by default, so the API requests from a browser on another origin need a CORS configuration in OroCommerce (see :ref:`Requests to the Storefront API <dev-doc-headless-storefront-overview-architecture-overview--api-requests>`).

Embedded pages need a storefront server, because the server keeps the OroCommerce session cookie and forwards the requests of the pages to OroCommerce. The SDK and the Nuxt reference storefront are built for a storefront with a server, and this guide does not describe a storefront without a server.

.. include:: /include/include-links-dev.rst
   :start-after: begin
