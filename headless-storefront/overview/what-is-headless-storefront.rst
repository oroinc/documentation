:title: What Is a Headless Storefront? | OroCommerce Headless Storefront

.. meta::
   :description: A headless storefront is an application that is developed and deployed separately from OroCommerce and integrates with it through the Storefront API and other interfaces of OroCommerce

.. _dev-doc-headless-storefront-overview-what-is-headless-storefront:

What Is a Headless Storefront?
==============================

A headless storefront is an application that is developed and deployed separately from the OroCommerce application and integrates with it through the :ref:`Storefront API <web-services-api--storefront-api>` and other interfaces of OroCommerce.

It can use its own technology stack and its own development, release, and deployment processes, while OroCommerce provides the commerce functionality.

The term *headless* refers to the separation of the presentation layer, the *head*, from the commerce backend. OroCommerce manages the commerce data and executes the business logic. The storefront application presents the data and handles user interactions.

How a Headless Storefront Works with OroCommerce
------------------------------------------------

The storefront application renders pages, manages navigation, and handles user interactions. It communicates with OroCommerce through the Storefront API to retrieve commerce data and perform operations, such as adding products to shopping lists and placing orders.

OroCommerce applies its business logic to the API requests, including pricing calculations, inventory availability checks, and access control. Requests are processed in the context of an OroCommerce website on behalf of a customer user or a guest visitor.

Authentication is based on OAuth 2.0. Depending on the OroCommerce configuration, some Storefront API resources are also available without authentication.

A headless storefront does not need to implement every page with the Storefront API. It can also show storefront pages rendered by OroCommerce as embedded pages, and delegate some features, such as checkout, to OroCommerce. For example, the Nuxt reference storefront implements the product pages with the Storefront API, shows the customer account pages as embedded pages, and redirects the browser to the checkout in OroCommerce. For details, see :ref:`Architecture Overview <dev-doc-headless-storefront-overview-architecture-overview>`.

Merchants continue to manage products, prices, inventory, customers, and orders in the OroCommerce back-office, as they do with the built-in storefront.

Related Topics
--------------

* :ref:`Choosing a Storefront Approach <dev-doc-choosing-storefront-approach>` --- Compare the built-in and headless storefront approaches and their architectural trade-offs.
* :ref:`Architecture Overview <dev-doc-headless-storefront-overview-architecture-overview>` --- Understand the main architectural components, their responsibilities, and how they interact.
* :ref:`Supported Capabilities and Current Limitations <dev-doc-headless-storefront-overview-capabilities-and-limitations>` --- Review the commerce capabilities available for headless storefront development and their current limitations.
* :ref:`Authentication and Sessions <dev-doc-headless-storefront-architecture-authentication-and-sessions>` --- Learn how authentication and session management work in a headless storefront.
