:title: Choosing a Storefront Approach for OroCommerce

.. meta::
   :description: Compare the built-in OroCommerce storefront with a headless storefront and choose the approach that fits your project

.. _dev-doc-choosing-storefront-approach:

Choosing a Storefront Approach
==============================

OroCommerce supports two approaches to building a storefront:

* The **built-in storefront**, which is part of the OroCommerce application and is customized with the OroCommerce theme and layout system.
* A **headless storefront**, which is a separate application that connects to OroCommerce through the :ref:`Storefront API <web-services-api--storefront-api>`.

Both approaches use the same back-office, commerce data, and business logic, including the product catalog, pricing, inventory, customer management, and order processing. With either approach, you can use the :ref:`Figma style guide <frontend--storefront-design>` as a starting point for the visual design of your storefront.

Built-In Storefront
-------------------

The built-in storefront includes the pages for all storefront features of OroCommerce, such as the product catalog, shopping lists, checkout, requests for quote, and customer accounts. The OroCommerce application renders these pages on the server.

To customize the built-in storefront, you create a theme in a bundle of your application. With a theme, you can change the existing pages, add new pages, and customize storefront features. The theme is developed, tested, and deployed together with the backend code.

To start with the built-in storefront, see the :ref:`Quick Start <dev-doc-frontend-layouts-quick-start>` and the :ref:`Storefront Customization <dev-doc-frontend-storefront>` section of this guide.

Headless Storefront
-------------------

A headless storefront is a separate application responsible for page rendering, navigation, presentation, and user interactions. It connects to OroCommerce through the Storefront API to retrieve commerce data and perform operations, such as adding products to shopping lists and placing orders. It can also show storefront pages rendered by OroCommerce as embedded pages, and delegate checkout to OroCommerce.

A headless storefront has its own codebase. It can be developed, tested, released, and deployed separately from the backend code. The storefront application depends only on the OroCommerce Storefront API, and on embedded pages and delegated checkout if it uses them (see :ref:`Version Compatibility <dev-doc-headless-storefront-reference-version-compatibility>`).

For headless storefronts, OroCommerce provides a :ref:`Storefront JavaScript SDK <dev-doc-headless-storefront-sdk>` for the Storefront API, a :ref:`UI component library <dev-doc-headless-storefront-ui-components>`, and a :ref:`validation library <dev-doc-headless-storefront-overview-development-tools--validation-library>` for storefront forms.

OroCommerce also provides the :ref:`Nuxt reference storefront <dev-doc-headless-storefront-nuxt-storefront>`, a storefront application built with the Nuxt framework and the Vue 3 components of the UI component library. You can use it as a starting point for your project, or :ref:`build your own storefront <dev-doc-headless-storefront-build-your-own>` with a framework of your choice, the SDK, and the applicable resources of the UI component library.

To start with a headless storefront, see the :ref:`Get Started <dev-doc-headless-storefront-get-started>` section of the :ref:`Headless Storefront Developer Guide <dev-doc-headless-storefront>`.

Comparing the Approaches
------------------------

.. list-table::
   :header-rows: 1
   :widths: 25 37 38

   * -
     - **Built-in storefront**
     - **Headless storefront**
   * - Application architecture
     - Part of the OroCommerce application
     - A separate storefront application
   * - Starting point
     - The complete built-in storefront
     - The Nuxt reference storefront or a custom implementation
   * - Customization and extensibility
     - A storefront theme with layout updates, Twig templates, styles, and scripts
     - Changes to the code of the storefront application, and a storefront theme in OroCommerce for embedded pages and the checkout page
   * - Rendering
     - On the OroCommerce server
     - On the storefront server, in the browser, or both. OroCommerce can also render embedded pages and the checkout page.
   * - Backend integration
     - Direct integration with OroCommerce application services and data providers
     - Integration through the Storefront API, embedded pages, and delegated checkout
   * - Authentication and session management
     - Provided by OroCommerce
     - Managed by the storefront application, with OAuth 2.0 access tokens from OroCommerce
   * - Hosting and infrastructure
     - Part of the OroCommerce deployment
     - A separate deployment of the storefront application
   * - Release and deployment
     - Together with the backend
     - Separately from the backend
   * - Upgrade considerations
     - OroCommerce upgrade and theme compatibility
     - Storefront API compatibility and integration with OroCommerce
   * - Development and maintenance
     - One application and one technology stack
     - A separate application and its integration with OroCommerce
   * - Commerce feature coverage
     - All storefront features of OroCommerce
     - Depends on the storefront implementation, which can use the Storefront API, embedded pages, and delegated checkout (see :ref:`Supported Capabilities and Current Limitations <dev-doc-headless-storefront-overview-capabilities-and-limitations>`)
   * - Technology stack
     - PHP, Symfony, Twig, Oro Layouts, SCSS, and JavaScript
     - JavaScript or TypeScript, with Nuxt or a framework of your choice

Choosing an Approach
--------------------

Consider the built-in storefront in the following cases:

* The built-in storefront, customized with a theme, meets the project requirements.
* The team works with PHP, Symfony, and Twig.
* The project benefits from maintaining and deploying a single application.

Consider a headless storefront in the following cases:

* The storefront requirements are better addressed by a separate frontend application than by a theme.
* The frontend team prefers to work with a JavaScript framework, such as Vue or React, and has more experience with JavaScript frameworks than with Twig and Oro Layouts.
* The storefront needs a release and deployment process that is independent of OroCommerce.
* The team can take on the additional work of a separate application: hosting, authentication and session management, and integration with the Storefront API.
