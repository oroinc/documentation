:title: Design Tokens and Styling | OroCommerce Headless Storefront

.. meta::
   :description: The design tokens, stylesheets, and cascade layers of the UI component library, and how to change the theme values, the breakpoints, the spacing scale, and the fonts

.. _dev-doc-headless-storefront-ui-components-design-tokens-and-styling:

Design Tokens and Styling
=========================

The UI component library defines its theme values as design tokens, such as colors, font sizes, spacing steps, and breakpoints. The SCSS styles of the library and of the Vue components use these tokens. Storefronts built with other frameworks can use the same tokens and styles.

Design Tokens
-------------

The ``tokens/tokens.json`` file of the library contains all design tokens, divided into groups. The build of the package generates the SCSS files and the ``tokens`` TypeScript object from this file. The package publishes the file as ``@oroinc/commerce-ui/tokens.json``.

Each group is available either as CSS custom properties or as an SCSS map:

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Group
     - Output
     - Examples
   * - ``fonts``
     - CSS custom properties
     - ``--theme-font-family``
   * - ``typography``
     - CSS custom properties
     - ``--theme-font-size``, ``--theme-line-height``
   * - ``colorPalette``
     - CSS custom properties
     - ``--theme-primary-main``, ``--theme-text-link``
   * - ``componentColors``
     - CSS custom properties
     - ``--theme-background``, ``--theme-border-color``
   * - ``utils``
     - CSS custom properties
     - ``--theme-border-radius``, ``--theme-focus-visible-outline``
   * - ``motion``
     - CSS custom properties
     - ``--theme-motion-base``
   * - ``pageSizes``
     - CSS custom properties
     - ``--theme-page-max-width``
   * - ``breakpoints``
     - The ``$breakpoints`` SCSS map, read with the ``bp()`` function and the ``media()`` mixin
     - ``md`` (``48rem``), ``xl`` (``80rem``)
   * - ``spacing``
     - The ``$spaces`` SCSS map, read with the ``spacing()`` function
     - ``sm`` (``.5rem``), ``base`` (``1rem``)
   * - ``zLayers``
     - The ``$layers`` SCSS map, read with the ``z()`` function
     - ``dropdown`` (``50``), ``popup`` (``150``)
   * - ``fontWeights``
     - The ``$weights`` SCSS map, read with the ``font-weight()`` function
     - ``normal`` (``400``), ``semi-bold`` (``600``)

The ``scss/theme`` stylesheet declares the CSS custom properties on ``:root`` and ``:host``. The SCSS maps do not become custom properties: the SCSS functions return their values as literals, for example, ``spacing('lg')`` returns ``1.5rem``.

In TypeScript, import the ``tokens`` object or the ``breakpoints`` object from ``@oroinc/commerce-ui/core``:

.. code-block:: ts

   import { breakpoints, tokens } from '@oroinc/commerce-ui/core';

   const desktopQuery = `(width >= ${breakpoints.xl})`;
   const primaryColor = tokens.colorPalette['theme-primary-main'];

The ``motion`` tokens hold the durations of the animations. For their behavior with the reduced motion setting of the browser, see :ref:`Accessibility and Right-to-Left Support <dev-doc-headless-storefront-ui-components-accessibility-and-rtl>`.

Stylesheets
-----------

The package publishes its SCSS files under ``@oroinc/commerce-ui/scss/``. The main files are:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - File
     - Contents
   * - ``scss/theme``
     - Declares the design tokens as CSS custom properties
   * - ``scss/font-face``
     - Declares the Plus Jakarta Sans font (see `Fonts`_)
   * - ``scss/base``
     - Base styles of the page and of the HTML elements
   * - ``scss/utils``
     - Utility classes
   * - ``scss/directives``
     - Styles of the ``v-scroll-shadow`` and ``v-tooltip`` directives
   * - ``scss/index``
     - Loads ``theme``, ``font-face``, ``base``, ``utils``, and ``directives``
   * - ``scss/config``
     - Forwards the configurable SCSS variables, functions, and mixins: breakpoints, design token variables, ``spacing()``, ``z()``, ``font-weight()``, the media query functions and mixins, and the named screens
   * - ``scss/components``
     - Forwards the stylesheet of each component with a prefix, for example, ``button-styles``
   * - ``scss/components/<name>/...``
     - The stylesheet of one component, for example, ``scss/components/button/index``
   * - ``scss/mixins/...``
     - Mixins, for example, ``layer``, ``media-query``, ``reduced-motion``, and ``visually-hidden``

A component stylesheet does not output CSS until you include its ``styles`` mixin:

.. code-block:: scss

   @use '@oroinc/commerce-ui/scss/components/button/index' as button;

   @include button.styles;

Each Vue component includes its own stylesheet in its ``<style>`` block. So with the Vue components, your application needs only the global styles of the library: the theme, the base styles, and, if needed, the utility classes and the directive styles. The ``scss/index`` file loads all global styles:

.. code-block:: scss

   @use '@oroinc/commerce-ui/scss/index';

To load only some of the global styles, load the required files separately:

.. code-block:: scss

   @use '@oroinc/commerce-ui/scss/theme';
   @use '@oroinc/commerce-ui/scss/font-face';
   @use '@oroinc/commerce-ui/scss/base';
   @use '@oroinc/commerce-ui/scss/directives';

The ``@oroinc/commerce-ui/styles.css`` file is the compiled stylesheet of the theme, the base styles, the utility classes, the directive styles, and the styles of all components. It does not contain the ``@font-face`` rule. ``styles.css`` is compiled with the default values, so the SCSS configuration described below does not affect it. To change the theme values for ``styles.css``, set the CSS custom properties (see `Override CSS Custom Properties`_).

Breakpoints and Media Queries
-----------------------------

The breakpoints are minimum screen widths. The ``media()`` mixin applies styles from the specified breakpoint and above. The ``each-media`` mixin repeats its content for every breakpoint:

.. code-block:: scss

   @use '@oroinc/commerce-ui/scss/config' as *;

   .acme-panel {
       display: none;

       @include media('md') {
           display: block;
       }
   }

   @include each-media using ($bp) {
       .acme-panel-#{$bp} {
           display: block;
       }
   }

The ``media()`` and ``media-max()`` functions return the media conditions, for example, ``(width >= 48rem)`` and ``(width < 48rem)``.

The ``scss/screens`` file defines named screens on top of the breakpoints, such as ``desktop``, ``tablet``, and ``mobile``. Use the ``screen()`` mixin to apply styles to a named screen, and the ``each-screen`` mixin to repeat its content for every named screen.

Cascade Layers
--------------

The library puts all its CSS into cascade layers (``@layer``). The ``layer`` mixin from ``scss/mixins/layer`` declares the layers in the following order, from the lowest to the highest precedence:

#. ``oro-core``
#. ``oro-components``
#. ``components``
#. ``oro-overrides``
#. ``overrides``
#. ``oro-utils``
#. ``final``

The layers with the ``oro-`` prefix belong to the library. The ``components``, ``overrides``, and ``final`` layers are for your application. CSS outside any layer takes precedence over all layers.

This order applies to declarations without ``!important``. For ``!important`` declarations, the order is reversed: the ``oro-core`` layer has the highest precedence, and CSS outside any layer has the lowest. For example, the ``hide`` utility classes use ``!important`` in the ``oro-utils`` layer, so an ``!important`` declaration outside any layer does not override them.

To change the styles of a library component, put your rules into the ``overrides`` layer. A rule in this layer takes precedence over the component styles in the ``oro-components`` layer, whatever the specificity of the selectors:

.. code-block:: scss

   @use '@oroinc/commerce-ui/scss/mixins/layer' as *;

   @include layer(overrides) {
       .acme-prices-table :deep(.table-cell:first-child) {
           padding-inline-start: 0;
       }
   }

The ``:deep()`` selector in the example is for a ``<style scoped>`` block of a Vue component.

Change the Theme Values
-----------------------

Override CSS Custom Properties
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Set the ``--theme-*`` custom properties to change the design tokens. The component stylesheets also read component-specific custom properties with the ``--oro-`` prefix, for example, ``--oro-btn-outlined-background``:

.. code-block:: css

   :root {
       --theme-primary-main: #057888;
       --oro-btn-outlined-background: #f0f0f0;
   }

The library declares its custom properties in the ``oro-core`` layer, so a declaration outside any layer takes precedence.

.. _dev-doc-headless-storefront-ui-components-design-tokens-and-styling--scss-config:

Configure the SCSS Variables
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The ``scss/config`` file forwards the following variables. They have the ``!default`` flag, so you can configure them with the Sass ``with`` keyword:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Variable
     - Description
   * - ``$vars``
     - Changes or adds the design tokens declared as CSS custom properties in ``scss/theme``. The map is merged into the default tokens
   * - ``$breakpoints``
     - Changes or adds breakpoints. The map is merged into the default breakpoints
   * - ``$spaces``
     - Changes or adds spacing steps
   * - ``$layers``
     - Changes or adds z-index values
   * - ``$weights``
     - Changes or adds font weights
   * - ``$screens``
     - Changes or adds named screens
   * - ``$grid-column-count``
     - The number of columns of the ``Grid`` component classes. The default value is ``12``

A Sass module can be configured only once, before it is loaded. In a Nuxt application, the ``@oroinc-enterprise/commerce-ui-nuxt`` module loads a project configuration file before every SCSS compilation, including the ``<style>`` blocks of the Vue components. As a result, the component styles also use your values. The module uses the first of the following files in the source directory of the application:

* ``assets/scss/oro-config.scss``;
* ``assets/scss/oro-config/index.scss``.

To use another file, set its path, relative to the source directory, in the ``config`` option of the module. Without a project configuration file, the module uses the default values.

The configuration file forwards ``scss/config`` with your values:

.. code-block:: scss
   :caption: app/assets/scss/oro-config.scss

   @forward '@oroinc/commerce-ui/scss/config' with (
       $vars: (
           'theme-primary-main': #057888,
           'theme-acme-gap': 2rem,
       ),
       $breakpoints: (
           'md': 50rem,
           'wide': 100rem,
       ),
       $spaces: (
           'lg': 2rem,
       ),
   );

The sample storefront application sets its theme colors in its ``app/assets/scss/oro-config.scss`` file.

For the configuration in a Vue 3 application without Nuxt, see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`.

Configure a Component Stylesheet
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Each component stylesheet has its own variables with the ``!default`` flag. Configure them when you include the stylesheet:

.. code-block:: scss

   @use '@oroinc/commerce-ui/scss/components/button/index' as button with (
       $btn-rounded-border-radius: 4px,
       $btn-sizes-default-min-height: 40px
   );

   @include button.styles;

The ``@include`` rule outputs a separate copy of the component styles with your values. Use it to build the styles for your own markup. The ``<style>`` blocks of the Vue components are compiled separately and keep the default values of these variables.

Fonts
-----

The ``scss/font-face`` stylesheet declares the Plus Jakarta Sans variable font with the ``/fonts/Plus_Jakarta_Sans/PlusJakartaSans-variable.woff2`` URL. The package contains this font file in its ``dist/fonts`` directory, but your application must serve the file at this URL. The Nuxt reference storefront has the file in its ``public/fonts`` directory.

To use another font:

#. Declare your font with your own ``@font-face`` rule, and do not load ``scss/font-face``.
#. Set the ``theme-font-family`` design token to the new font family, with ``$vars`` or with the ``--theme-font-family`` custom property.

Utility Classes
---------------

The ``scss/utils`` stylesheet provides the following utility classes in the ``oro-utils`` layer:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Classes
     - Purpose
   * - ``text-nowrap``, ``text-uppercase``, ``text-start``, ``text-center``, ``text-end``, ``text-bold``
     - Set the wrapping, the case, the alignment, or the weight of the text
   * - ``text-clip``
     - Shows the text in one line and replaces the overflowing part with an ellipsis
   * - ``space-between``, ``margin-inline-start``
     - Set ``justify-content: space-between`` and ``margin-inline-start: auto``
   * - ``hide``
     - Hides an element at every screen width
   * - ``hide-<breakpoint>``
     - Hides an element from the breakpoint and up
   * - ``show-<breakpoint>``
     - Shows an element hidden by a ``hide``, ``visually-hidden``, or ``visually-hidden-focusable`` class again from the breakpoint and up
   * - ``visually-hidden``, ``visually-hidden-focusable``
     - Hide an element visually and keep it available to screen readers. An element with ``visually-hidden-focusable`` becomes visible when it or an element inside it has the focus. Both classes also have breakpoint suffixes
   * - ``hide-on-empty``
     - Hides an empty element (the ``:empty`` pseudo-class)
   * - ``hide-on-print``
     - Hides an element on a printed page

.. include:: /include/include-links-dev.rst
   :start-after: begin
