:title: Framework Integration | OroCommerce Headless Storefront

.. meta::
   :description: Use the UI component library in a Nuxt application with its Nuxt module, in another Vue 3 application, and in a storefront built with another framework

.. _dev-doc-headless-storefront-ui-components-framework-integration:

Framework Integration
=====================

The Vue 3 components of the UI component library work in any Vue 3 application. For Nuxt applications, the ``@oroinc-enterprise/commerce-ui-nuxt`` module sets up the library. Storefronts built with other frameworks can use the framework-agnostic foundation of the library.

To install the packages, see :ref:`Installation <dev-doc-headless-storefront-ui-components-installation>`.

Nuxt Application
----------------

When you add ``@oroinc-enterprise/commerce-ui-nuxt`` to the ``modules`` option of ``nuxt.config.ts``, the module does the following:

* registers every Vue component of the library, including the component parts, as a Nuxt component with the ``Oro`` prefix, so you can use ``<OroButton>``, ``<OroDialog>``, or ``<OroDialogHeader>`` without an import;
* registers the composables of the library as auto-imports, for example, ``useToast``, ``useOroForm``, ``useUIAttrs``, and ``useFocusTrap``;
* registers the ``v-scroll-shadow``, ``v-placement``, and ``v-tooltip`` directives;
* installs the toast plugin, so you can call ``useToast()`` in any component;
* installs the library configuration with the icon and placeholder paths under the ``baseURL`` of the application, and with ``NuxtLink`` as the link component;
* serves the ``oro-svg-icons`` and ``oro-placeholders`` directories of the library as public assets at ``/oro-svg-icons`` and ``/oro-placeholders``;
* loads the project SCSS configuration file before every SCSS compilation (see :ref:`Configure the SCSS Variables <dev-doc-headless-storefront-ui-components-design-tokens-and-styling--scss-config>`);
* adds both library packages to the ``build.transpile`` option of Nuxt and excludes them from the Vite dependency optimization, because they publish source files.

Module Options
^^^^^^^^^^^^^^

Set the module options under the ``oroUi`` key of ``nuxt.config.ts``:

.. code-block:: ts

   export default defineNuxtConfig({
       modules: ['@oroinc-enterprise/commerce-ui-nuxt'],

       oroUi: {
           toast: {
               position: 'bottom-end',
               duration: 8000,
           },
       },
   });

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Option
     - Description
   * - ``iconsPath``
     - The URL of the directory with the icon sprite. The default value is ``/oro-svg-icons`` under the ``baseURL`` of the application. The module serves the icons at this URL
   * - ``placeholdersPath``
     - The URL of the directory with the placeholder images. The default value is ``/oro-placeholders`` under the ``baseURL`` of the application
   * - ``linkComponent``
     - The name of the global component that renders the links of the components, such as dropdown items. The default value is ``NuxtLink``. The module registers ``NuxtLink`` as a global component
   * - ``toast``
     - The default settings of the toast messages (see the table below)
   * - ``config``
     - The path of the project SCSS configuration file, relative to the source directory of the application. By default, the module uses ``assets/scss/oro-config.scss`` or ``assets/scss/oro-config/index.scss``, if one of them exists

The ``toast`` option accepts the following settings:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Setting
     - Default value
   * - ``position``
     - ``top-end``
   * - ``max``
     - ``5``
   * - ``variant``
     - ``error``
   * - ``icons``
     - ``check-circle`` for ``success``, ``alert-triangle`` for ``warning``, and ``alert-circle`` for ``error``
   * - ``duration``
     - ``5000`` (milliseconds)
   * - ``closable``
     - ``true``
   * - ``pauseOnHover``
     - ``true``
   * - ``ariaLabel``
     - ``Notifications``
   * - ``closeAriaLabel``
     - ``Close notification``

The module passes the options to the browser in the ``oroUiConfig`` key of the public runtime configuration. A value in ``runtimeConfig.public.oroUiConfig`` takes precedence over the module option with the same name. The option type is ``UIConfig``, exported from ``@oroinc/commerce-ui-vue/types``.

Toast Messages
^^^^^^^^^^^^^^

Render the ``Toast`` component once in your application, for example, in ``app.vue``. The ``useToast()`` composable adds messages to this component:

.. code-block:: html

   <template>
       <NuxtPage />
       <OroToast />
   </template>

.. code-block:: ts

   const toast = useToast();

   toast.success('The shopping list is saved.');

The Nuxt reference storefront renders ``<OroToast>`` in its ``app.vue`` file and passes translated labels to its ``aria-label`` and ``close-aria-label`` props.

.. _dev-doc-headless-storefront-ui-components-framework-integration--vue:

Vue 3 Application
-----------------

The library works in a Vue 3 application without Nuxt. The build of the application must compile the Vue single-file components, the TypeScript files, and the SCSS files of the library. The Storybook and the tests of the library use Vite, ``@vitejs/plugin-vue``, and ``sass``.

In a Vite application, exclude both library packages from the dependency optimization, as the Nuxt module does:

.. code-block:: ts
   :caption: vite.config.ts

   import { defineConfig } from 'vite';
   import vue from '@vitejs/plugin-vue';

   export default defineConfig({
       plugins: [vue()],
       optimizeDeps: {
           exclude: ['@oroinc/commerce-ui', '@oroinc/commerce-ui-vue'],
       },
   });

Without this option, the Vite development server bundles the TypeScript files of the library separately from its Vue components. So the components do not receive the configuration of ``createOroUI``, and the ``Toast`` component throws the ``useToast found no toast store`` error. A production build works without this option.

Set Up the Library
^^^^^^^^^^^^^^^^^^

Set up the library in the entry file of the application:

.. code-block:: ts

   import { createApp } from 'vue';
   import { createRouter, createWebHistory } from 'vue-router';
   import { createOroUI, toastPlugin, vPlacement, vScrollShadow, vTooltip } from '@oroinc/commerce-ui-vue';
   import '@oroinc/commerce-ui-vue/scss/index';
   import App from './App.vue';
   import routes from './routes';

   const app = createApp(App);

   app.use(createRouter({ history: createWebHistory(), routes }));
   app.use(createOroUI({
       iconsPath: '/oro-svg-icons',
       placeholdersPath: '/oro-placeholders',
   }));
   app.use(toastPlugin);
   app.directive('scroll-shadow', vScrollShadow);
   app.directive('placement', vPlacement);
   app.directive('tooltip', vTooltip);

   app.mount('#app');

The setup has the following parts:

* Router --- The ``Breadcrumbs`` component and the navigation links render ``RouterLink``, which is also the default link component of the library configuration.
* ``createOroUI`` plugin --- Installs the library configuration. It accepts the same options as the Nuxt module, except ``config``. Without the plugin, the components use the default values: ``/oro-svg-icons``, ``/oro-placeholders``, and ``RouterLink``.
* Global styles of the library (``scss/index``) --- The styles of the components themselves are in the ``<style>`` blocks of the Vue components.
* Toast plugin --- Without it, ``useToast()`` throws an error. To show the messages, render the ``Toast`` component once in your application, for example, in ``App.vue``.
* Directives --- Register only the directives used in your application.

``createOroUI`` provides the configuration to the application instance. So with server-side rendering, the application instance of each request has its own configuration.

Import the components from ``@oroinc/commerce-ui-vue``:

.. code-block:: html

   <script setup lang="ts">
   import { Button } from '@oroinc/commerce-ui-vue';
   </script>

   <template>
       <Button variant="outlined" icon="plus">Add to Shopping List</Button>
   </template>

Serve the Library Files
^^^^^^^^^^^^^^^^^^^^^^^

Your application must serve the following files of the library:

* the ``oro-svg-icons`` and ``oro-placeholders`` directories from the ``dist`` directory of the ``@oroinc/commerce-ui`` package, at the URLs set in ``iconsPath`` and ``placeholdersPath``;
* the font file from the ``dist/fonts`` directory of the same package, at the ``/fonts/Plus_Jakarta_Sans/PlusJakartaSans-variable.woff2`` URL. The ``scss/index`` stylesheet loads ``scss/font-face``, which uses this URL (see :ref:`Design Tokens and Styling <dev-doc-headless-storefront-ui-components-design-tokens-and-styling>`).

For example, the ``vite-plugin-static-copy`` plugin can copy the ``oro-svg-icons``, ``oro-placeholders``, and ``fonts`` directories from ``node_modules/@oroinc/commerce-ui/dist`` to the root of the build output.

With pnpm, the ``node_modules`` directory of your application contains only the packages that your application declares. To copy the files, add ``@oroinc/commerce-ui`` of the same version as ``@oroinc/commerce-ui-vue``:

.. code-block:: bash

   pnpm add -D @oroinc/commerce-ui

Apply the Project SCSS Configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Without the Nuxt module, the ``<style>`` blocks of the components are compiled with the default values of the SCSS variables. The Nuxt module applies a project configuration in two steps:

#. It defines the ``oro-config`` alias for the project configuration file.
#. It adds ``@use 'oro-config' as _oro-config;`` to the beginning of every SCSS compilation, except the compilation of the configuration file itself.

In a Vite application, define the alias in the ``resolve.alias`` option, and add the line in the ``css.preprocessorOptions.scss.additionalData`` option:

.. code-block:: ts
   :caption: vite.config.ts

   import { fileURLToPath } from 'node:url';
   import { defineConfig } from 'vite';
   import vue from '@vitejs/plugin-vue';

   const oroConfig = fileURLToPath(new URL('./src/assets/scss/oro-config.scss', import.meta.url));

   export default defineConfig({
       plugins: [vue()],
       resolve: {
           alias: { 'oro-config': oroConfig },
       },
       css: {
           preprocessorOptions: {
               scss: {
                   additionalData: (source: string, filename: string) =>
                       filename === oroConfig ? source : `@use 'oro-config' as _oro-config;\n${source}`,
               },
           },
       },
       optimizeDeps: {
           exclude: ['@oroinc/commerce-ui', '@oroinc/commerce-ui-vue'],
       },
   });

The function skips the configuration file itself. Without this check, Sass stops with the ``Module loop`` error when the configuration file is compiled on its own, for example, when the application imports it.

.. _dev-doc-headless-storefront-ui-components-framework-integration--other:

Other Frameworks
----------------

A storefront built with another framework, such as React or Svelte, can use the framework-agnostic foundation of the library, the ``@oroinc/commerce-ui`` package. For its styles, design tokens, types, helper functions, and assets, see :ref:`Entry Points <dev-doc-headless-storefront-ui-components-installation--entry-points>` in Installation. Do not install ``@oroinc/commerce-ui-vue`` in such a storefront, because this package imports Vue.

The library does not have components for other frameworks. The component styles target the class names rendered by the Vue components, for example, ``btn``, ``btn--outlined``, and ``btn--size-small``. To use these styles, the components of your storefront must render the same markup and class names. The Vue component files under ``@oroinc/commerce-ui-vue/components/`` show this markup.

For a storefront built without the Nuxt reference storefront, see :ref:`Integrate the SDK and UI Components <dev-doc-headless-storefront-build-your-own-integrate-sdk-and-components>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
