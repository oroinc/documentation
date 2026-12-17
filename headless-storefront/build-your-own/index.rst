:title: Build Your Own Storefront | OroCommerce Headless Storefront

.. meta::
   :description: Requirements and steps for a headless storefront built without the reference storefront layer, with a framework of your choice, the Storefront JavaScript SDK, and the UI component library

.. _dev-doc-headless-storefront-build-your-own:

Build Your Own Storefront
=========================

This section describes how to build a headless storefront without the reference storefront layer, with a framework of your choice and the Storefront JavaScript SDK. The UI component library is optional: a Vue 3 application can use its components, and an application built with another framework can use its framework-agnostic foundation.

The pages describe a server-based storefront. In this architecture, a storefront server sends the Storefront API requests with the SDK, keeps the OAuth 2.0 tokens, and manages the storefront application sessions. The storefront server can be the server part of a full-stack framework or a separate backend application. The Nuxt reference storefront uses this architecture, so the pages use its code as the example. For a storefront that sends the Storefront API requests from the browser, see :ref:`Requests to the Storefront API <dev-doc-headless-storefront-overview-architecture-overview--api-requests>`.

A storefront of your own has its own pages, and it can still show OroCommerce pages as embedded pages and delegate the checkout to OroCommerce (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-overview-architecture-overview--embedded>`). So you do not have to implement every commerce feature with the Storefront API.

* :ref:`Select a Framework <dev-doc-headless-storefront-build-your-own-select-framework>` --- Check the requirements for the framework, its server runtime, its rendering, and its build.
* :ref:`Integrate the SDK and UI Components <dev-doc-headless-storefront-build-your-own-integrate-sdk-and-components>` --- Install the packages, set up the SDK and the endpoints of the storefront server, use the UI component library, and integrate embedded pages.
* :ref:`Implement Authentication <dev-doc-headless-storefront-build-your-own-implement-authentication>` --- Implement the sign-in, the sign-out, the guest sessions, the session storage, the token refresh, and Session Transfer on the storefront server.
* :ref:`Implement Core Commerce Flows <dev-doc-headless-storefront-build-your-own-implement-commerce-flows>` --- Connect the product search, the shopping list, the sign-in, the checkout delegated to OroCommerce, and the order page into one purchase flow.
* :ref:`Production Readiness Checklist <dev-doc-headless-storefront-build-your-own-production-readiness>` --- Check the security, session, caching, and configuration requirements before the storefront goes live.

.. toctree::
   :hidden:
   :titlesonly:
   :maxdepth: 1

   select-framework
   integrate-sdk-and-components
   implement-authentication
   implement-commerce-flows
   production-readiness

.. include:: /include/include-links-dev.rst
   :start-after: begin
