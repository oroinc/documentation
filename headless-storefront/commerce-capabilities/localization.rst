:title: Localization, Currencies, and Websites | OroCommerce Headless Storefront

.. meta::
   :description: How the Storefront API selects the localization, the currency, and the website of a request, and how the Nuxt reference storefront handles localized data, the texts of its user interface, and prices

.. _dev-doc-headless-storefront-commerce-capabilities-localization:

Localization, Currencies, and Websites
======================================

This page describes how a headless storefront requests data in a localization and a currency, how these settings apply to embedded and delegated pages, and how the website of the storefront affects the Storefront API requests.

OroCommerce Concepts
--------------------

A localization in OroCommerce combines a language with the formatting settings, such as the formats of dates and numbers. The localized data, such as product names and descriptions, can have a value for each localization, with a fallback to the parent localization or the default value. Each website has its enabled localizations and currencies, and a default localization and currency. For the details, see :ref:`Localization and Translation Concept Guide <concept-guide--localization-translation>`, :ref:`Manage Prices in Multiple Currencies <user-guide--pricing--multiple--currencies>`, and :ref:`Multiple Websites Concept Guide <website-management-concept-guide>`.

A multilingual storefront has the following parts, set separately:

* the localized data of OroCommerce, such as product names, selected by the ``X-Localization-ID`` request header;
* the texts of the user interface of the storefront application, such as button labels;
* the formats of numbers, dates, and prices in the storefront application.

The currency is also set separately from the localization.

API Resources and Permissions
-----------------------------

The Storefront API has the following resources and request headers:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Resource or header
     - Use
   * - ``localizations``
     - The localizations enabled for the website of the request, with the ``title``, the ``languageCode``, the ``formattingCode``, and the ``default`` flag of the default localization of the website. In the SDK models, the ``default`` attribute is called ``_default``. The resource is read-only and returns the localizations in one response, without pagination.
   * - ``currencies``
     - The currencies available for the website, with the ``code``, the ``title``, the ``symbol``, and the ``default`` flag. The resource is read-only.
   * - ``X-Localization-ID`` header
     - The ID of the localization of the request. Without the header, OroCommerce uses the localization selected for the website. An ID of a localization that is not enabled for the website gives ``400 Bad Request``.
   * - ``X-Currency`` header
     - The code of the currency of the request, such as ``EUR``. Without the header, OroCommerce uses the currency selected for the website. A currency that is not available for the website gives ``400 Bad Request``.

For the headers, see :ref:`HTTP Header Specifics <web-services-api--http-header-specifics>`. Check the API sandbox of your application at ``https://<hostname>/api/doc`` for the resources available in it.

A customer user and a guest can read ``localizations`` and ``currencies``. A guest needs the **Enable Guest Storefront API** option for requests without an access token, or an access token of a customer visitor.

Websites
^^^^^^^^

OroCommerce processes each Storefront API request in the context of a website, and applies the configuration of this website, such as the enabled localizations and currencies. This is the website whose **URL** or **Secure URL** option matches the URL of the request, the same as for a page of the built-in storefront. If no website matches, OroCommerce uses the default website. So a storefront that works with several websites sends the requests for each website to the URL of this website.

The **Website** option of a headless application does not select the website of a request. It only restricts the application to this website: OroCommerce denies the Storefront API requests sent to the URL of another website with ``403 Forbidden`` and the message "The headless application is not accessible on the current website." (see :ref:`Website Restriction <bundle-docs-commerce-headless-storefront-bundle--website-restriction>`). For a headless application without a website, OroCommerce does not apply this restriction.

An access token is not bound to a website, so it works on every website allowed for the application. A Session Transfer token works only on the website where it was requested. On another website, OroCommerce returns ``410 Gone``.

Embedded and Delegated Pages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

OroCommerce reads the ``X-Localization-ID`` and ``X-Currency`` headers only for Storefront API requests. So a localization or a currency selected for the API requests of a storefront does not apply to its embedded pages and delegated pages, such as the delegated checkout.

Reference Storefront Implementation
-----------------------------------

Localized Data
^^^^^^^^^^^^^^

When the storefront server starts, the ``sync-localizations`` server plugin requests the localizations and sets the ID of the default localization in the ``X-Localization-ID`` header of all Storefront API requests. The reference storefront does not switch the localization later, so all visitors get the data in the default localization of the website. After a change of the default localization in OroCommerce, restart the storefront server. For the details, see :ref:`Storefront API Request Configuration <dev-doc-headless-storefront-architecture-data-fetching--request-config>` in Data Fetching.

The layer also has the ``GET /api/localizations`` server route. The pages and components of the layer do not call it.

Texts of the User Interface
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The texts of the user interface come from the ``i18n/locales/en.yml`` file of the layer, through ``@nuxtjs/i18n``. The layer has only the ``en`` locale, and the language of the user interface does not depend on the localization of the Storefront API data. To change or add texts, see :ref:`Translations <dev-doc-headless-storefront-nuxt-storefront-customization--translations>` in Customization. For right-to-left languages, see :ref:`Accessibility and Right-to-Left Support <dev-doc-headless-storefront-ui-components-accessibility-and-rtl>`.

OroCommerce renders the embedded pages, so their texts come from OroCommerce.

Currencies
^^^^^^^^^^

The reference storefront does not send the ``X-Currency`` header, so OroCommerce selects the currency of each request. The components of the layer format prices with the currency returned by the API, such as the ``currencyId`` of a product price or the ``currency`` of a shopping list, except for the price table of the product page and the search suggestions in the header (see :ref:`Pricing and Inventory <dev-doc-headless-storefront-commerce-capabilities-pricing-and-inventory>`). The number formats are in the ``i18n/i18n.config.ts`` file of the layer, for the ``en`` locale only, with ``USD`` as the currency of the ``currency`` format.

Websites
^^^^^^^^

The reference storefront connects to one headless application, with one client ID and one OroCommerce URL in ``NUXT_PUBLIC_ORO_API_URI`` (see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`). The menu files of the layer refer to the IDs of landing pages, categories, and product collections of one website (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).

API-Based Implementation
------------------------

The generated methods of the Storefront API resources have the ``xLocalizationID`` and ``xCurrency`` parameters. They set the ``X-Localization-ID`` and ``X-Currency`` headers of one request. The methods of ``OauthApi``, which requests OAuth 2.0 tokens, do not have them. To use the same values for all requests, set the headers in the ``headers`` option of the ``Configuration`` object (see :ref:`Installation and Configuration <dev-doc-headless-storefront-sdk-installation-and-configuration>`).

The following example finds the default localization and requests a product in the localization selected by the customer user and in euros. The ``EUR`` currency must be available for the website:

.. code-block:: typescript

    import {
        LocalizationsApi,
        ProductsApi,
        type LocalizationsCollectionModelNormalized,
        type ProductsModelNormalized,
    } from '@oroinc-enterprise/storefront-json-api-sdk';
    import { findDefaultLocale } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const localizations = await new LocalizationsApi(config).localizationsGet() as LocalizationsCollectionModelNormalized;
    const defaultLocalization = findDefaultLocale(localizations);

    const product = await new ProductsApi(config).productsIdGet({
        id,
        xLocalizationID: selectedLocalizationId ?? defaultLocalization?.id,
        xCurrency: 'EUR',
    }) as ProductsModelNormalized;

To let a customer user select a localization or a currency, a storefront does the following:

#. Lists the available values with the ``localizations`` and ``currencies`` resources.
#. Saves the selection of the customer user, for example, in the storefront application session or in the URL.
#. Passes the selection to each Storefront API request in ``xLocalizationID`` and ``xCurrency``, after a check that the value is in the list from step 1.
#. Loads the data again after a change of the selection, and selects the matching texts and formats of its user interface.

The data of a response depends on the website, the localization, and the currency of the request, and can also depend on the customer user. So when a storefront caches responses or pages, the cache key must include the website, the localization, and the currency, and a response for a customer user must not be shared with others (see :ref:`Customer-Specific Responses <dev-doc-headless-storefront-architecture-rendering-and-caching--customer-specific>` in Rendering and Caching).

Customization
-------------

The localizations, the currencies, and their defaults are configured in OroCommerce for each website.

In the reference storefront, the ``sync-localizations`` server plugin sets the ``X-Localization-ID`` header on the SDK configuration shared by all requests of the server process. So a change of this header applies to all visitors, and the shared configuration must not hold the selection of one customer user. To request the data in the localization or the currency of a customer user, add your own server routes that pass ``xLocalizationID`` or ``xCurrency`` to the SDK methods (see :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`).

Limitations
-----------

The reference storefront has the following limitations:

* the customer user cannot select a localization or a currency;
* the user interface has only English texts and number formats, and its language does not depend on the localization of the Storefront API data;
* it connects to one headless application and one OroCommerce URL, and does not select a website for each request.

Common Errors
-------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Error
     - Cause
   * - ``400 Bad Request``, ``invalid header value exception``, ``The value "<ID>" is unknown localization ID.``
     - The ``X-Localization-ID`` header has the ID of a localization that is not enabled for the website. The error message lists the available IDs.
   * - ``400 Bad Request``, ``invalid header value exception``, ``The value "<code>" is unknown currency.``
     - The ``X-Currency`` header has a currency that is not available for the website. The error message lists the available currencies.
   * - ``403 Forbidden``
     - The request of a headless application with a selected website goes to another website.

.. include:: /include/include-links-dev.rst
   :start-after: begin
