:title: Browser and Runtime Support | OroCommerce Headless Storefront

.. meta::
   :description: The Node.js, pnpm, and Java versions required by the headless storefront packages, the server runtime of the Nuxt reference storefront, and the browser requirements of the packages

.. _dev-doc-headless-storefront-reference-browser-and-runtime-support:

Browser and Runtime Support
===========================

This page lists the versions of the tools required by the headless storefront packages, the server runtimes of the Nuxt reference storefront, and the supported browsers.

Development Tools
-----------------

.. list-table::
   :header-rows: 1
   :widths: 20 30 50

   * - Tool
     - Version
     - Required for
   * - |Node.js|
     - 24 LTS or later
     - The Nuxt reference storefront layer, the sample storefront application, and the generation of a project-specific SDK with the ``@oroinc-enterprise/json-api-sdk-generator`` package.
   * - |PNPM|
     - 10.16.1 or later
     - The sample storefront application.
   * - Java
     - 11 or later
     - The generation of a project-specific SDK. The generator runs OpenAPI Generator, and stops with an error if the ``java`` command is not available.

For the installation of these tools, see :ref:`Prerequisites <dev-doc-headless-storefront-get-started-prerequisites>`.

.. _dev-doc-headless-storefront-reference-browser-and-runtime-support--server-runtime:

Server Runtime
--------------

The Nuxt reference storefront layer builds a Node.js server with the ``node-server`` preset of Nitro (see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`). The ``vercel.json`` file of the sample storefront application builds the application with the ``vercel`` preset instead. For the deployment platforms, see :ref:`Build and Deployment <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment>`.

The server code of the reference storefront imports the ``node:crypto`` module of Node.js for the CSRF tokens and for the storage keys of embedded sessions. So a server runtime other than Node.js must provide at least this module.

.. _dev-doc-headless-storefront-reference-browser-and-runtime-support--browsers:

Browsers
--------

The headless storefront supports the latest versions of the following browsers:

* Mozilla Firefox;
* Google Chrome;
* Microsoft Edge;
* Safari.

The Nuxt build of the reference storefront uses the default browser targets of Nuxt and Vite.

Request Header Dependencies
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The security checks of the Nuxt reference storefront depend on the ``Sec-Fetch-Site`` request header set by the browser:

* the CSRF check: the storefront server checks the CSRF token of a ``POST``, ``PUT``, ``PATCH``, or ``DELETE`` request only when this header is ``same-site`` or ``cross-site``, and does not check a request without this header (see :ref:`CSRF Protection <dev-doc-headless-storefront-architecture-authentication-and-sessions--csrf>`);
* the proxy of embedded pages: the storefront server refuses requests with ``cross-site`` in this header, and accepts requests without this header (see :ref:`Security <dev-doc-headless-storefront-architecture-embedded-pages--security>` in Embedded Storefront Pages).

Storefront JavaScript SDK Runtime
---------------------------------

The SDK sends the requests with the Fetch API, on the server and in the browser. By default, it uses the global ``fetch`` function. To use another implementation, pass it in the ``fetchApi`` option of the ``Configuration`` class (see :ref:`Installation and Configuration <dev-doc-headless-storefront-sdk-installation-and-configuration>`).

The SDK supports Node.js 24 LTS or later on the server, and the browsers listed in :ref:`Browsers <dev-doc-headless-storefront-reference-browser-and-runtime-support--browsers>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
