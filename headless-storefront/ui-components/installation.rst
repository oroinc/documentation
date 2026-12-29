:title: Installation | OroCommerce Headless Storefront

.. meta::
   :description: Install the UI component library and its Nuxt module, the requirements of the library package, and its entry points

.. _dev-doc-headless-storefront-ui-components-installation:

Installation
============

The UI component library is distributed as three npm packages through the Oro package registry (see :ref:`Access to the Oro Package Registry <dev-doc-headless-storefront-get-started-prerequisites--registry>`):

* ``@oroinc/commerce-ui`` --- The framework-agnostic foundation: TypeScript types, helper functions, SCSS styles, design tokens, icons, and fonts.
* ``@oroinc/commerce-ui-vue`` --- The Vue 3 components, composables, and directives. The package installs ``@oroinc/commerce-ui`` of the same version as a dependency, and also provides its types, helper functions, and SCSS styles.
* ``@oroinc-enterprise/commerce-ui-nuxt`` --- The Nuxt module that registers both packages in a Nuxt application.

Requirements
------------

The library packages publish their source files. The ``@oroinc/commerce-ui`` package contains TypeScript and SCSS files, and the ``@oroinc/commerce-ui-vue`` package contains TypeScript files and Vue single-file components. The build of your application compiles them. The ``@oroinc/commerce-ui`` package also contains a compiled stylesheet, ``styles.css``.

The ``@oroinc/commerce-ui`` package has no peer dependencies. The ``@oroinc/commerce-ui-vue`` package declares exact versions of the following peer dependencies:

* ``vue`` ``3.5.44``;
* ``vue-router`` ``5.4.0``.

To compile the ``<style>`` blocks of the Vue components, the build of your application needs ``sass``. The Nuxt reference storefront declares ``sass`` ``1.105.1``.

The ``@oroinc-enterprise/commerce-ui-nuxt`` module requires Nuxt 4 (its compatibility setting is ``^4.0.0``).

Install in a Nuxt Application
-----------------------------

#. Install the library, the Nuxt module, and ``sass``:

   .. code-block:: bash

      pnpm add @oroinc/commerce-ui-vue @oroinc-enterprise/commerce-ui-nuxt
      pnpm add -D sass

#. Add the module to the ``nuxt.config.ts`` file:

   .. code-block:: ts

      export default defineNuxtConfig({
          modules: ['@oroinc-enterprise/commerce-ui-nuxt'],
      });

``@oroinc/commerce-ui-vue`` is a peer dependency of the Nuxt module, so install it in your application. The Nuxt module finds ``@oroinc/commerce-ui`` through ``@oroinc/commerce-ui-vue``, so do not install ``@oroinc/commerce-ui`` separately. The Nuxt module and the components must use the same copy of the library. If the dependency tree contains two copies, the components do not receive the configuration provided by the Nuxt module. The module stops the build with an error if it cannot find one of these packages.

For the module options and the components, composables, and directives registered by the module, see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`.

Install in Another Vue 3 Application
------------------------------------

Install the library with its peer dependencies and ``sass``:

.. code-block:: bash

   pnpm add @oroinc/commerce-ui-vue vue@3.5.44 vue-router@5.4.0
   pnpm add -D sass

To set up the library in the application, see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`.

.. _dev-doc-headless-storefront-ui-components-installation--entry-points:

Entry Points
------------

The ``@oroinc/commerce-ui-vue`` package has the following entry points:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Entry point
     - Contents
   * - ``@oroinc/commerce-ui-vue``
     - The Vue 3 components, composables, and directives, the ``createOroUI`` plugin, the toast plugin, and the form functions and types
   * - ``@oroinc/commerce-ui-vue/components/*``
     - The files of the Vue components, including the component parts not exported from ``@oroinc/commerce-ui-vue``, such as ``dialog/DialogHeader.vue``
   * - ``@oroinc/commerce-ui-vue/types``
     - Everything exported from ``@oroinc/commerce-ui/types``
   * - ``@oroinc/commerce-ui-vue/core``
     - Everything exported from ``@oroinc/commerce-ui/core``
   * - ``@oroinc/commerce-ui-vue/scss/*``
     - The SCSS files of ``@oroinc/commerce-ui/scss/*``, at the same paths

In a Vue 3 or Nuxt application, use the entry points of the ``@oroinc/commerce-ui-vue`` package. The examples on the other pages of this section use ``@oroinc/commerce-ui/scss``, ``@oroinc/commerce-ui/types``, and ``@oroinc/commerce-ui/core``. In these examples, replace ``@oroinc/commerce-ui`` with ``@oroinc/commerce-ui-vue``.

The ``@oroinc/commerce-ui`` package has the following entry points:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Entry point
     - Contents
   * - ``@oroinc/commerce-ui``
     - Everything exported from the ``types`` and ``core`` entry points
   * - ``@oroinc/commerce-ui/types``
     - The TypeScript types of the components, for example, ``Button`` and ``IconSize``
   * - ``@oroinc/commerce-ui/core``
     - Framework-agnostic helper functions, for example, for focusable elements, placement, quantity values, and form errors, and the ``tokens`` object with the design tokens
   * - ``@oroinc/commerce-ui/scss/*``
     - The SCSS files. To load a directory, add ``/index`` to its path, for example, ``@oroinc/commerce-ui/scss/components/button/index``. For the main files, see :ref:`Design Tokens and Styling <dev-doc-headless-storefront-ui-components-design-tokens-and-styling>`
   * - ``@oroinc/commerce-ui/styles.css``
     - The compiled stylesheet with the theme, the base styles, the utility classes, and the styles of all components
   * - ``@oroinc/commerce-ui/tokens.json``
     - The design tokens in JSON format
   * - ``@oroinc/commerce-ui/oro-svg-icons/*``
     - The SVG sprite of the icons (``theme-icons.svg``) and its metadata
   * - ``@oroinc/commerce-ui/oro-placeholders/*``
     - The placeholder images for products without an image

The ``@oroinc/commerce-ui`` package does not import Vue.

.. include:: /include/include-links-dev.rst
   :start-after: begin
