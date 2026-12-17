:title: Installation | OroCommerce Headless Storefront

.. meta::
   :description: Install the UI component library and its Nuxt module, the requirements of the library package, and its entry points

.. _dev-doc-headless-storefront-ui-components-installation:

Installation
============

The UI component library is distributed as two npm packages:

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - Package
     - Registry
   * - ``@oroinc/commerce-ui``
     - Public npm registry
   * - ``@oroinc-enterprise/commerce-ui-nuxt``
     - Oro package registry (see :ref:`Access to the Oro Package Registry <dev-doc-headless-storefront-get-started-prerequisites--registry>`)

Requirements
------------

The ``@oroinc/commerce-ui`` package publishes its source files: TypeScript files, Vue single-file components, and SCSS files. The build of your application compiles them. The package also contains a compiled stylesheet, ``styles.css``.

The package declares the following peer dependencies:

* ``vue`` ``^3.5.44``;
* ``vue-router`` ``^5.4.0``.

To compile the ``<style>`` blocks of the Vue components, the build of your application needs ``sass``. The Nuxt reference storefront declares ``sass`` ``^1.105.1``.

The ``@oroinc-enterprise/commerce-ui-nuxt`` module requires Nuxt 4 (its compatibility setting is ``^4.0.0``).

Install in a Nuxt Application
-----------------------------

#. Install the library, the Nuxt module, and ``sass``:

   .. code-block:: bash

      pnpm add @oroinc/commerce-ui @oroinc-enterprise/commerce-ui-nuxt
      pnpm add -D sass

#. Add the module to the ``nuxt.config.ts`` file:

   .. code-block:: ts

      export default defineNuxtConfig({
          modules: ['@oroinc-enterprise/commerce-ui-nuxt'],
      });

``@oroinc/commerce-ui`` is a peer dependency of the Nuxt module, so install it in your application. The Nuxt module and the components must use the same copy of the library. If the dependency tree contains two copies, the components do not receive the configuration provided by the Nuxt module. The module stops the build with an error if it cannot find ``@oroinc/commerce-ui``.

For the module options and the components, composables, and directives registered by the module, see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`.

Install in Another Vue 3 Application
------------------------------------

Install the library with its peer dependencies and ``sass``:

.. code-block:: bash

   pnpm add @oroinc/commerce-ui vue vue-router
   pnpm add -D sass

To set up the library in the application, see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`.

Entry Points
------------

The ``@oroinc/commerce-ui`` package has the following entry points:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Entry point
     - Contents
   * - ``@oroinc/commerce-ui``
     - The Vue 3 components, composables, and directives, the ``createOroUI`` plugin, the toast plugin, and the form functions and types
   * - ``@oroinc/commerce-ui/types``
     - The TypeScript types of the components, for example, ``Button`` and ``IconSize``
   * - ``@oroinc/commerce-ui/core``
     - Framework-agnostic helper functions, for example, for focusable elements, placement, quantity values, and form errors, and the ``tokens`` object with the design tokens
   * - ``@oroinc/commerce-ui/components/*``
     - The files of the Vue components, including the component parts not exported from ``@oroinc/commerce-ui``, such as ``dialog/DialogHeader.vue``
   * - ``@oroinc/commerce-ui/scss/*``
     - The SCSS files. For the main files, see :ref:`Design Tokens and Styling <dev-doc-headless-storefront-ui-components-design-tokens-and-styling>`
   * - ``@oroinc/commerce-ui/styles.css``
     - The compiled stylesheet with the theme, the base styles, the utility classes, and the styles of all components
   * - ``@oroinc/commerce-ui/tokens.json``
     - The design tokens in JSON format
   * - ``@oroinc/commerce-ui/oro-svg-icons/*``
     - The SVG sprite of the icons (``theme-icons.svg``) and its metadata
   * - ``@oroinc/commerce-ui/oro-placeholders/*``
     - The placeholder images for products without an image

The ``types`` and ``core`` entry points do not import Vue.

.. include:: /include/include-links-dev.rst
   :start-after: begin
