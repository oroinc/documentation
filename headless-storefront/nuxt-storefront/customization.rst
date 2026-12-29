:title: Customization | OroCommerce Headless Storefront

.. meta::
   :description: Override pages, components, layouts, menus, and styles of the Nuxt reference storefront in your storefront application, and find where to change the other parts of the storefront

.. _dev-doc-headless-storefront-nuxt-storefront-customization:

Customization
=============

You customize the Nuxt reference storefront in your storefront application and keep the reference storefront layer unchanged, so that you can update the layer to new versions. Depending on the change, you change the application configuration, change the styles, wrap a component of the layer, or replace a page, a component, or a server route of the layer. For the parts of the storefront changed in OroCommerce instead, see :ref:`Where to Make a Change <dev-doc-headless-storefront-architecture-responsibilities>` in Application Responsibilities.

Choose a Customization Approach
-------------------------------

A file copied from the layer to your application does not receive the changes of new layer versions. So prefer an approach that copies less code of the layer:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Change
     - Approach
   * - The logo, the favicons, the guest controls, and the page title options
     - The application configuration (see `Branding and Application Settings`_).
   * - The placeholder images of products without an image
     - The ``placeholdersPath`` option of the UI component library module (see `Placeholder Images`_).
   * - Colors, fonts, spacing, and other design tokens
     - The SCSS configuration of the UI component library (see `Design Tokens`_ and `Fonts`_).
   * - Additional markup or behavior around a component of the layer
     - A wrapper component (see :ref:`Customize a Component <dev-doc-headless-storefront-how-to-customize-component>`).
   * - The markup or the behavior inside a component of the layer
     - A component with the same name in your application (see `Override and Extend Layer Files`_).
   * - A new page, or another implementation of a page of the layer
     - A page file in ``app/pages`` (see :ref:`Add a Custom Page <dev-doc-headless-storefront-how-to-add-custom-page>`).
   * - The menus and the landing pages or product listings of their items
     - A menu file in ``app/menus`` (see :ref:`Routes from Menu Files <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>` in Routing and Page Types).
   * - Other data from the Storefront API
     - Query parameters or a server route (see `Data from the Storefront API`_).
   * - The content of embedded and delegated pages
     - The OroCommerce theme and the OroCommerce application (see `Embedded and Delegated Pages`_).

Override and Extend Layer Files
-------------------------------

Your application extends the layer as a `Nuxt layer <https://nuxt.com/docs/getting-started/layers>`__. For the following files, the file of your application takes precedence over the file of the layer with the same path or name, or Nuxt merges the two files:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - File
     - How to override it
   * - Page
     - Add a file with the same path to ``app/pages``, for example, ``app/pages/product/view/[id].vue``.
   * - Component
     - Add a component with the same name to ``app/components``. Nuxt names a component after its path, so ``app/components/Oro/Header/HeaderLayout.vue`` replaces the ``OroHeaderLayout`` component of the layer.
   * - Layout
     - Add a file with the same name to ``app/layouts``, for example, ``app/layouts/customer.vue``.
   * - Resource page component
     - Add a file with the same name to ``app/resources``, for example, ``app/resources/landing_page.vue`` (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).
   * - Menu
     - Add a file with the same name to ``app/menus``, for example, ``app/menus/main.yml`` (see :ref:`Routing and Page Types <dev-doc-headless-storefront-nuxt-storefront-routing-and-page-types>`).
   * - Server route
     - Add a file with the same path and HTTP method to ``server/api`` or ``server/routes``, for example, ``server/api/productsearch/index.get.ts``.
   * - Static file
     - Add a file with the same path to ``public``, for example, ``public/favicons/favicon.svg``.
   * - Application configuration
     - Add the changed options to ``app/app.config.ts``. Nuxt merges this file with the file of the layer (see :ref:`Application Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration--app-config>`).
   * - Nuxt configuration
     - Add the changed options to ``nuxt.config.ts``. Nuxt merges the configuration of your application with the configuration of the layer.

These overrides have the following limits:

* a file of the layer that imports a component by its file path still uses the component of the layer (see :ref:`Customize a Component <dev-doc-headless-storefront-how-to-customize-component>`);
* a resource page component changes all routes of its resource type, for example, ``app/resources/products.vue`` changes all product listings defined in the menu files;
* a menu file replaces the menu of the layer, but the routes of the menu items of the layer stay available;
* a server route replaces the route of the layer for all its callers. Keep the request parameters, the response format, and the response headers expected by the pages and components of the layer;
* the application configuration and the Nuxt configuration add to the configuration of the layer, so an option not set in your application keeps the value of the layer.

The ``@layers/core`` alias points to the ``app`` directory of the layer. Use it to import a file of the layer in your own file, for example, the original component in a wrapper component, or a stylesheet of the layer:

.. code-block:: scss

   @use '@layers/core/assets/scss/components';

An import from ``@layers/core`` depends on the path and on the interface of the file in the layer. So when you upgrade, check your imports from ``@layers/core`` and your copies of layer files (see :ref:`Upgrading the Reference Storefront <dev-doc-headless-storefront-nuxt-storefront-upgrading>`).

For step-by-step examples, see :ref:`Add a Custom Page <dev-doc-headless-storefront-how-to-add-custom-page>` and :ref:`Customize a Component <dev-doc-headless-storefront-how-to-customize-component>`.

.. _dev-doc-headless-storefront-nuxt-storefront-customization--styles:

Styles
------

Design Tokens
^^^^^^^^^^^^^

The design tokens, such as the colors, are set in the ``app/assets/scss/oro-config.scss`` file of the sample storefront application. The ``@oroinc-enterprise/commerce-ui-nuxt`` module loads this file before every SCSS compilation, including the ``<style>`` blocks of the Vue components, so the components also use your values. The ``$vars`` map is merged with the default tokens, so it contains only the changed tokens. For example:

.. code-block:: scss
   :caption: app/assets/scss/oro-config.scss

   @forward '@oroinc/commerce-ui-vue/scss/config' with (
       $vars: (
           'theme-primary-main': #006ad9,
           'theme-primary-hover': #004fa2,
           'theme-border-radius': 0,
       )
   );

For the design tokens and the other variables of this file, see :ref:`Configure the SCSS Variables <dev-doc-headless-storefront-ui-components-design-tokens-and-styling--scss-config>` in Design Tokens and Styling.

Stylesheets of the Application
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The layer loads the stylesheet set in the ``#theme/css`` alias. The layer sets this alias to its own ``app/assets/scss/app.scss`` file. The sample storefront application sets the alias to its own ``app/assets/scss/app.scss`` file in its ``nuxt.config.ts`` file:

.. code-block:: typescript
   :caption: nuxt.config.ts

   import { fileURLToPath } from 'node:url';

   export default defineNuxtConfig({
       extends: ['@oroinc-enterprise/nuxt-storefront'],
       alias: {
           '#theme/css': fileURLToPath(new URL('./app/assets/scss/app.scss', import.meta.url)),
       },
   });

The ``app.scss`` file of the sample storefront application loads the following files:

* ``app/assets/scss/theme.scss`` of the application, which outputs the design tokens of the UI component library as CSS custom properties;
* the font of the UI component library;
* the base, component, layout, and utility styles of the layer, and the styles of the CMS content, through the ``@layers/core`` alias.

To add your own styles, add a stylesheet to your application and load it at the end of your ``app.scss`` file:

.. code-block:: scss
   :caption: app/assets/scss/app.scss

   @use '~/assets/scss/theme';
   @use '@oroinc/commerce-ui-vue/scss/font-face';
   @use '@layers/core/assets/scss/base';
   @use '@layers/core/assets/cms-content';
   @use '@layers/core/assets/scss/components';
   @use '@layers/core/assets/scss/layouts';
   @use '@layers/core/assets/scss/utils';
   @use '~/assets/scss/acme';

The UI component library puts its CSS into cascade layers, and CSS outside any layer takes precedence over all layers. To change the styles of a component of the library, see :ref:`Design Tokens and Styling <dev-doc-headless-storefront-ui-components-design-tokens-and-styling>`.

To remove a stylesheet of the layer, remove its line from your ``app.scss`` file.

Fonts
^^^^^

The sample storefront application uses the Plus Jakarta Sans font of the UI component library. Its ``app.scss`` file loads the ``@font-face`` rule of the library with ``@use '@oroinc/commerce-ui-vue/scss/font-face'``, and the layer serves the font file from its ``public/fonts`` directory.

To use another font, for example, Acme Sans:

#. Put the font file into the ``public`` directory of your application, for example, ``public/fonts/AcmeSans/AcmeSans-variable.woff2``.

#. Add a stylesheet with the ``@font-face`` rule of the font:

   .. code-block:: scss
      :caption: app/assets/scss/font-face.scss

      @font-face {
          font-family: 'Acme Sans';
          src: url('/fonts/AcmeSans/AcmeSans-variable.woff2') format('woff2');
          font-display: swap;
          font-weight: 300 700;
      }

      :root {
          font-family: var(--theme-font-family);
      }

   The base stylesheet of the layer sets the font of the ``:root`` element to Plus Jakarta Sans in a cascade layer. The ``:root`` rule outside any cascade layer takes precedence over it, so the body text and the headings also use the font of the ``theme-font-family`` token.

#. In your ``app.scss`` file, replace the font of the UI component library with your stylesheet:

   .. code-block:: scss
      :caption: app/assets/scss/app.scss

      @use '~/assets/scss/theme';
      @use '~/assets/scss/font-face';
      @use '@layers/core/assets/scss/base';
      @use '@layers/core/assets/cms-content';
      @use '@layers/core/assets/scss/components';
      @use '@layers/core/assets/scss/layouts';
      @use '@layers/core/assets/scss/utils';

#. Set the ``theme-font-family`` design token in the ``app/assets/scss/oro-config.scss`` file:

   .. code-block:: scss
      :caption: app/assets/scss/oro-config.scss

      @forward '@oroinc/commerce-ui-vue/scss/config' with (
          $vars: (
              'theme-font-family': "'Acme Sans', Helvetica, Arial, sans-serif",
          )
      );

The buttons, the dropdown items, and the form fields of the UI component library use this token directly. Without the ``@use '@oroinc/commerce-ui-vue/scss/font-face'`` line, browsers do not download the Plus Jakarta Sans font file.

Styles of Embedded Pages
^^^^^^^^^^^^^^^^^^^^^^^^

The fragments of embedded pages use the styles of the OroCommerce storefront theme. Change the look of a fragment in the OroCommerce theme, not with the styles of the storefront application (see :ref:`Customization of Embedded Pages <dev-doc-headless-storefront-architecture-embedded-pages--customization>`).

Branding and Application Settings
---------------------------------

The logo, the favicons, the guest shopping list and guest checkout controls, and the title prefix and suffix are options of the application configuration (see :ref:`Application Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration--app-config>`). Put the image files into the ``public`` directory of your application.

These options apply only to the pages of the storefront application. The checkout pages in Session Transfer mode show the logo of the headless application in OroCommerce (see :ref:`Checkout in Session Transfer Mode <bundle-docs-commerce-headless-storefront-bundle--checkout>`).

Placeholder Images
------------------

The ``OroNoImage`` component shows a placeholder image for a product without an image. The pages of the layer use the following images:

* ``no_image_medium.png`` (350x260 pixels) in the product cards, the search suggestions, and the shopping list widget;
* ``no_image_big.png`` (700x520 pixels) in the image gallery of the product page.

The component also has the ``small`` size with ``no_image_small.png`` (260x260 pixels). The pages of the layer do not use this size.

To replace the images, put your images with the same file names into a directory in the ``public`` directory of your application, for example, ``public/acme-placeholders``. Then set the URL path of this directory in the ``placeholdersPath`` option of the ``@oroinc-enterprise/commerce-ui-nuxt`` module:

.. code-block:: typescript
   :caption: nuxt.config.ts

   export default defineNuxtConfig({
       extends: ['@oroinc-enterprise/nuxt-storefront'],
       oroUi: {
           placeholdersPath: '/acme-placeholders',
       },
   });

The module uses this value as is, so include the ``baseURL`` of your application in it, if the application has one. When the option is set, the ``NUXT_PUBLIC_ORO_UI_CONFIG_PLACEHOLDERS_PATH`` environment variable can change it at runtime.

Keep the aspect ratio of the original images. A product card scales the image to fit its box, and the gallery shows the image at its full width, so the height of the gallery depends on the aspect ratio of the image.

.. note:: A file with the same name in the ``public/oro-placeholders`` directory of your application also replaces the image of the module. The storefront server sends the files of this directory with a cache lifetime of one year, so browsers that already have the original image keep showing it. Use another directory for a storefront that is already in use.

.. _dev-doc-headless-storefront-nuxt-storefront-customization--translations:

Translations
------------

The texts of the user interface are in the ``i18n/locales/en.yml`` file of the layer. Your components can use the keys of this file with ``$t()`` or ``useI18n()``.

To add translations or change a translation of the layer, declare the locale in the ``nuxt.config.ts`` file of your application, and put the locale file into the ``i18n/locales`` directory of your application:

.. code-block:: typescript

    export default defineNuxtConfig({
        extends: ['@oroinc-enterprise/nuxt-storefront'],
        i18n: {
            locales: [
                { code: 'en', files: ['en.yml'] },
            ],
        },
    });

.. note:: Without the ``locales`` option in your application, the module does not read the locale files of your application.

The ``@nuxtjs/i18n`` module reads the locale files of each layer that declares the locale, and merges them. When the file of your application and the file of the layer have the same key, the text of your application is used. For example, the following file adds a text and changes the title of the **Contact Us** page:

.. code-block:: yaml
   :caption: i18n/locales/en.yml

   acme:
       warranties:
           title: 'Product Warranties'
   oro:
       contact_us:
           title: 'Contact Our Team'

A component shows the new text with ``$t('acme.warranties.title')``.

This configuration changes the texts of the English user interface. The layer does not switch the language of the user interface, and the localization of the Storefront API data does not depend on it (see :ref:`Localization <dev-doc-headless-storefront-nuxt-storefront-rendering-and-state>` in Rendering, Data Fetching, and State Management).

.. _dev-doc-headless-storefront-nuxt-storefront-customization--number-formats:

Number Formats
--------------

The number formats of the layer are in its ``i18n/i18n.config.ts`` file: ``currency`` with the ``USD`` currency, ``decimal``, and ``percent``, only for the ``en`` locale. To change them, add an ``i18n/i18n.config.ts`` file to your application:

.. code-block:: typescript

    export default defineI18nConfig(() => ({
        numberFormats: {
            en: {
                currency: { currency: 'EUR' },
            },
        },
    }));

The ``@nuxtjs/i18n`` module reads this file only if the ``nuxt.config.ts`` file of your application has the ``i18n`` option, for example, ``i18n: {}`` or the ``locales`` option shown in `Translations`_. The module merges the configuration of your application with the configuration of the layer, key by key. So the other formats and properties of the layer stay, and a format of your application can change only one property, such as ``currency``.

A change of the currency of the ``currency`` format changes the currency symbol in ``OroProductUnitQuantityTable`` and in the search suggestions of the header, but does not convert the prices (see :ref:`Pricing and Inventory <dev-doc-headless-storefront-commerce-capabilities-pricing-and-inventory>`). For another locale, add the ``currency``, ``decimal``, and ``percent`` formats for its code. Without these formats, the pages of this locale show empty prices.

Data from the Storefront API
----------------------------

The server routes of the layer request the data shown on the pages of the layer. To show other data, use one of the following options:

* to request other fields or relationships of the same resources, pass the parameters in the query string of the server route request (see :ref:`Rendering, Data Fetching, and State Management <dev-doc-headless-storefront-nuxt-storefront-rendering-and-state>`). Read the code of the server route in the layer to see the parameters set by this route;
* to change the default parameters or the response of a server route of the layer, add a server route with the same path and method to your application (see `Override and Extend Layer Files`_);
* to use another Storefront API resource, generate a project-specific SDK with this resource, and add a server route to your application (see :ref:`Retrieve a Custom API Resource <dev-doc-headless-storefront-how-to-retrieve-custom-api-resource>`);
* to use the API resources and fields of a customized OroCommerce application with typed methods, generate a project-specific SDK (see :ref:`Connect to a Customized OroCommerce Application <dev-doc-headless-storefront-how-to-connect-to-customized-orocommerce>`).

Embedded and Delegated Pages
----------------------------

OroCommerce renders the fragments of embedded pages and the pages of delegated checkout. So you customize their content in OroCommerce:

* for an embedded page, you change the page around the fragment in the storefront application, and the markup, forms, and styles of the fragment in OroCommerce;
* for a delegated page, you change the storefront page that opens it, and the content of the page and its return links in OroCommerce.

For details, see :ref:`Customization of Embedded Pages <dev-doc-headless-storefront-architecture-embedded-pages--customization>` and :ref:`Checkout in Session Transfer Mode <bundle-docs-commerce-headless-storefront-bundle--checkout>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
