:title: Commerce Capabilities | OroCommerce Headless Storefront

.. meta::
   :description: How a headless storefront implements the commerce features of OroCommerce with the Storefront API, embedded pages, or delegated pages, and how the Nuxt reference storefront implements them

.. _dev-doc-headless-storefront-commerce-capabilities:

Commerce Capabilities
=====================

This section describes how a headless storefront implements the commerce features of OroCommerce. It is for developers who extend the Nuxt reference storefront and for developers who build their own storefront.

For each feature, the pages describe the Storefront API resources and their access rules, how the Nuxt reference storefront implements the feature, and how to implement it with the SDK. Where they apply, the pages also describe the embedded or delegated pages, the customization, the limitations, and the common errors. The reference storefront shows some features as embedded pages, such as the customer account pages, although the Storefront API has resources for them.

.. note:: The examples import the API classes from the SDK package, ``@oroinc-enterprise/storefront-json-api-sdk``. The SDK package has only the API classes of the resources used by the Nuxt reference storefront. For other resources, such as orders, customers, addresses, and inventory levels, generate a project-specific SDK with these resources, and import the API classes from it (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

* :ref:`Product Catalog, Search, and Navigation <dev-doc-headless-storefront-commerce-capabilities-catalog-search-navigation>` --- Get product data, build product listings and search with filters and sorting, and build the navigation of the storefront.
* :ref:`Pricing and Inventory <dev-doc-headless-storefront-commerce-capabilities-pricing-and-inventory>` --- Show product prices, price tiers by quantity, minimal prices, inventory statuses, and inventory quantities.
* :ref:`Customer Account Management <dev-doc-headless-storefront-commerce-capabilities-customer-accounts>` --- Work with the profile of a customer user, the customer users and roles of a customer, and the address books, with the Storefront API or embedded pages.
* :ref:`Shopping Lists <dev-doc-headless-storefront-commerce-capabilities-shopping-lists>` --- Create shopping lists, add and change their items for customer users and guests, and start a checkout from a shopping list.
* :ref:`Checkout <dev-doc-headless-storefront-commerce-capabilities-checkout>` --- Delegate the checkout to OroCommerce, or build a custom checkout with the Storefront API, and customize the checkout pages of OroCommerce.
* :ref:`Orders <dev-doc-headless-storefront-commerce-capabilities-orders>` --- Show the order history, the order details, and the previously purchased products, start a new checkout from an order, and create orders with the Storefront API.
* :ref:`Requests for Quote and Quotes <dev-doc-headless-storefront-commerce-capabilities-requests-for-quote>` --- Show the requests for quote and the quotes of a customer user as embedded pages, and accept quotes.
* :ref:`Content Management and Web Catalogs <dev-doc-headless-storefront-commerce-capabilities-content-and-web-catalogs>` --- Show landing pages managed in OroCommerce, build the navigation from a web catalog, and resolve storefront URLs.
* :ref:`Localization, Currencies, and Websites <dev-doc-headless-storefront-commerce-capabilities-localization>` --- Request data in a localization and a currency, and understand how the website of the storefront affects the Storefront API requests.
* :ref:`SEO <dev-doc-headless-storefront-commerce-capabilities-seo>` --- Render page titles, meta tags, canonical links, and structured data from the SEO data of the Storefront API.

.. toctree::
   :hidden:
   :titlesonly:
   :maxdepth: 1

   catalog-search-navigation
   pricing-and-inventory
   customer-accounts
   shopping-lists
   checkout
   orders
   requests-for-quote
   content-and-web-catalogs
   localization
   seo
