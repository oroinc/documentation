:title: SEO | OroCommerce Headless Storefront

.. meta::
   :description: Search engine optimization of a headless storefront: the SEO fields of the Storefront API, page titles and meta tags, canonical URLs, structured data, sitemaps, and robots.txt in the Nuxt reference storefront

.. _dev-doc-headless-storefront-commerce-capabilities-seo:

SEO
===

A headless storefront renders the page titles, meta tags, canonical links, and structured data of its pages itself, from the SEO data of the Storefront API. This page describes the SEO data of the API and its use in the Nuxt reference storefront.

OroCommerce Concepts
--------------------

In OroCommerce, content managers set the localized meta title, meta description, and meta keywords of products, categories, content nodes, and landing pages. OroCommerce also builds a canonical URL for each product, category, and landing page, and generates the ``sitemap.xml`` and ``robots.txt`` files of its websites. These files and the meta tags of the built-in storefront do not cover the pages of a headless storefront, which runs as a separate application. For details, see :ref:`OroSEOBundle <bundle-docs-commerce-seo-bundle>`. For the URL options of a website, such as **Canonical URL Type**, see :ref:`Configure Global Routing Settings <sys--config--sysconfig--websites--routing>`.

.. _dev-doc-headless-storefront-commerce-capabilities-seo--api:

API Resources and Permissions
-----------------------------

The Storefront API returns the following SEO fields:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Field
     - Resources
   * - ``metaTitle``, ``metaDescription``, ``metaKeywords``
     - ``products``, ``mastercatalogcategories``, ``webcatalogtree``, ``landingpages``. The values are for the localization of the request.
   * - ``canonicalUrl``
     - ``products``, ``mastercatalogcategories``, ``landingpages``. The absolute canonical URL for the localization of the request, with the scheme and the host of the website.
   * - ``url``, ``urls``
     - ``products``, ``mastercatalogcategories``, ``landingpages``, ``webcatalogtree``. The relative URL for the localization of the request, and the relative URLs for the other localizations.

These fields follow the access rules of their resources. For the fields of each resource in your OroCommerce application, open the :ref:`API sandbox <web-services-api--sandbox>`.

.. _dev-doc-headless-storefront-commerce-capabilities-seo--reference:

Reference Storefront Implementation
-----------------------------------

Server-Side Rendering
^^^^^^^^^^^^^^^^^^^^^

The Nuxt reference storefront renders a page on the storefront server on each full page load. So the HTML returned to a search engine crawler already contains the content, the meta tags, and the structured data of the page (see :ref:`Server-Side Rendering <dev-doc-headless-storefront-architecture-rendering-and-caching--ssr>` in Rendering and Caching).

Page Titles and Meta Tags
^^^^^^^^^^^^^^^^^^^^^^^^^

API-based pages set their title, meta tags, and canonical link with the ``usePageSeo()`` composable. The page title is ``metaTitle``, or the title passed by the page, such as the product name, if ``metaTitle`` is empty. For its options, see :ref:`Rendering, Data Fetching, and State Management <dev-doc-headless-storefront-nuxt-storefront-rendering-and-state>`. The pages of the layer pass the following values:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Page
     - Values
   * - Product page, ``/product/view/<product ID>``
     - The name, the SEO fields, and the canonical URL of the product, and the first image of the product for ``og:image``.
   * - Landing pages
     - The title, the SEO fields, and the canonical URL of the landing page.
   * - Product listings of the menu items
     - The label of the menu item as the title.
   * - Search results, ``/product``
     - A translated title with the search text.

The ``seo`` options of the application configuration set the prefix, the suffix, and the delimiter of the page titles, and the default image for ``og:image`` (see :ref:`Application Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration--app-config>`). Embedded pages use the page titles rendered by OroCommerce.

.. _dev-doc-headless-storefront-commerce-capabilities-seo--canonical:

Canonical URLs
^^^^^^^^^^^^^^

The ``seo.apiCanonicalUrl`` option of the application configuration selects the canonical link of the product page and the landing pages:

* ``true`` (default) --- The canonical link is the ``canonicalUrl`` value of the API resource. If the resource does not have this value, the canonical link is the URL of the storefront page;
* ``false`` --- The canonical link is the URL of the storefront page.

.. important:: With the default ``true``, the reference storefront uses ``canonicalUrl`` unchanged. OroCommerce builds this value from the URL of the OroCommerce website, so the canonical links of the product page and the landing pages point to the host of OroCommerce, not to the host of the storefront. With the default **Canonical URL Type**, the canonical link of a landing page has a path without a page in the storefront, such as ``/cms/page/view/2``. With a canonical URL type that uses slugs, the canonical links have slugs, and the reference storefront does not resolve these slugs. If these links do not open the same pages in the storefront, set ``seo.apiCanonicalUrl`` to ``false``.

The other pages always use the URL of the storefront page. This URL is the path of the page, without the query string, on the origin of the request, with ``NUXT_APP_BASE_URL``. So the pages of a product listing with different filters, sorting, or page numbers have the same canonical link, also when they show different products.

OroCommerce builds ``canonicalUrl`` from the URL of the website and the **Canonical URL Type** option:

* with **System URL** (default), the path of a product is ``/product/view/<product ID>``, the same path as the product page of the reference storefront, and the path of a landing page is ``/cms/page/view/<landing page ID>``;
* with **Direct URL**, the path is the slug of the product or the landing page, if it has one.

Structured Data
^^^^^^^^^^^^^^^

The ``useJsonLd()`` composable of the layer adds a ``<script type="application/ld+json">`` element with the JSON-LD data built by the SDK utilities. The reference storefront adds the following structured data:

* the product page has a ``Product`` node, with an offer when the product has prices, and a ``BreadcrumbList`` node with the category path of the product;
* the product listings and the search results have an ``ItemList`` node with a ``Product`` node for each product shown.

The ``url`` of a ``Product`` node is the URL of the product page of the storefront. For the data in each node, see :ref:`Structured Data (JSON-LD) <dev-doc-headless-storefront-sdk-utilities--jsonld>` in Storefront Utilities. The offer of a product has the availability ``PreOrder`` for an upcoming product and ``InStock`` otherwise, also for a product that is out of stock, and the price of the first unit in ``prices``. When you change the prices or the availability shown on a page, check that the structured data shows the same values.

Sitemaps and robots.txt
^^^^^^^^^^^^^^^^^^^^^^^

The reference storefront does not generate a sitemap, and does not add ``robots`` meta tags or ``X-Robots-Tag`` headers to any page. The ``public/robots.txt`` file of the layer and of the sample storefront application allows all paths and does not refer to a sitemap. To change it, add a ``public/robots.txt`` file to your application, which replaces the file of the layer. The headless packages do not use the ``sitemap.xml`` and ``robots.txt`` files generated by OroCommerce. The URLs in the sitemap generated by OroCommerce follow the slugs of OroCommerce, so they may not match the paths of your storefront.

.. _dev-doc-headless-storefront-commerce-capabilities-seo--api-based:

API-Based Implementation
------------------------

A storefront built with another framework requests the SEO fields together with the other data of the page, for example, ``GET /api/products/<product ID>``, and renders them on the server:

* the ``metaTitle``, ``metaDescription``, and ``metaKeywords`` values in the ``<title>`` element and the meta tags;
* the canonical link, from ``canonicalUrl`` or from the URL of the storefront page;
* the JSON-LD data, with the SDK utilities (see :ref:`Structured Data (JSON-LD) <dev-doc-headless-storefront-sdk-utilities--jsonld>`).

For pages with several localizations, the ``urls`` field contains the relative URLs of the other localizations in OroCommerce. For ``hreflang`` alternate links, build the URLs of the matching storefront pages from them.

.. _dev-doc-headless-storefront-commerce-capabilities-seo--customization:

Customization
-------------

The following table shows where to customize the SEO data of the storefront:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Part
     - Where to customize
   * - The meta titles, descriptions, and keywords
     - In the OroCommerce back-office, for each product, category, content node, and landing page.
   * - The canonical URLs returned by the Storefront API
     - In the OroCommerce back-office, with the website URL and the routing options of the website.
   * - The title prefix and suffix, the default social image, and the source of canonical links
     - In the ``seo`` options of the application configuration of the Nuxt reference storefront.
   * - The meta tags and the structured data of a page
     - In the storefront application, with ``usePageSeo()`` and ``useJsonLd()`` in the page component.

Limitations
-----------

* The Nuxt reference storefront does not generate a sitemap, and does not mark any page as not indexable, such as the customer account pages or the search results.
* The canonical link of a product listing is the same for all page numbers, filters, and sorting options.
* The structured data of a product marks a product that is out of stock as ``InStock``.
* The Nuxt reference storefront does not add links to the pages of other localizations, such as ``hreflang`` alternate links. It shows one localization for each server process (see :ref:`Localization, Currencies, and Websites <dev-doc-headless-storefront-commerce-capabilities-localization>`).
* The Nuxt reference storefront does not resolve the slugs of OroCommerce, so its product pages are available only at ``/product/view/<product ID>``, and the slug of a product opens the not found page.

.. include:: /include/include-links-dev.rst
   :start-after: begin
