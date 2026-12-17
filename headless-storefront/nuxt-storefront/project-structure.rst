:title: Overview and Project Structure | OroCommerce Headless Storefront

.. meta::
   :description: How a storefront application extends the reference storefront layer of the Nuxt reference storefront, the files of the sample storefront application, and the directories of the layer

.. _dev-doc-headless-storefront-nuxt-storefront-project-structure:

Overview and Project Structure
==============================

The Nuxt reference storefront is a storefront built with `Nuxt <https://nuxt.com/>`__ 4. It is distributed as a Nuxt layer. Your storefront application extends this layer and contains your configuration, styles, and customizations, and the files that build and deploy the application.

Application and Layer
---------------------

The Nuxt reference storefront consists of the following packages:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Package
     - Contents
   * - ``@oroinc-enterprise/nuxt-storefront``
     - The reference storefront layer: the pages, layouts, components, composables, server routes, sessions, and the integration of embedded and delegated pages.
   * - ``@oroinc-enterprise/storefront-nuxt``
     - The sample storefront application: an application that extends the reference storefront layer, with the configuration, styles, public files, and deployment files of a project. Start your project from a copy of this application (see :ref:`Run the Reference Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront>`).

You change the files of your application. The reference storefront layer stays an npm dependency of your application, and you update it to new versions.

Your application extends the layer with the ``extends`` option in its ``nuxt.config.ts`` file:

.. code-block:: typescript
   :caption: nuxt.config.ts

   export default defineNuxtConfig({
       extends: [
           '@oroinc-enterprise/nuxt-storefront',
       ],
   });

The ``nuxt.config.ts`` file of the sample storefront application also sets the stylesheet of the application (see :ref:`Styles <dev-doc-headless-storefront-nuxt-storefront-customization--styles>`).

Nuxt combines the application and the layer into one application. For pages, components, layouts, and the other files resolved by Nuxt from their path or name, the file of your application takes precedence over the file of the layer. A file of the layer that imports another file by its file path still uses the file of the layer. Make your changes in your application, not in the installed layer package. For the details and limits, see :ref:`Customization <dev-doc-headless-storefront-nuxt-storefront-customization>` and the `Nuxt Layers <https://nuxt.com/docs/getting-started/layers>`__ documentation.

The layer uses the following packages:

* the :ref:`Storefront JavaScript SDK <dev-doc-headless-storefront-sdk>` for the Storefront API requests;
* the :ref:`UI component library <dev-doc-headless-storefront-ui-components>` with its Nuxt module, ``@oroinc-enterprise/commerce-ui-nuxt``;
* the validation library, ``@oroinc/validation``, for the client-side validation of forms;
* ``@oroinc-enterprise/nuxt-csrf`` for the CSRF protection of the server routes;
* ``@oroinc-enterprise/nuxt-oroapi-sdk-resolver``, which provides the ``@orosdk``, ``@orosdk/middleware``, and ``@orosdk/utils`` import aliases for the SDK. The aliases point to a project-specific SDK if you generate one (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`);
* ``@nuxtjs/i18n`` for the translations of the user interface.

Sample Storefront Application
-----------------------------

The sample storefront application contains the following application and development files:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - File or directory
     - Purpose
   * - ``nuxt.config.ts``
     - Extends the reference storefront layer, sets the stylesheet of the application, and configures the Vercel and Cloudflare presets.
   * - ``package.json``
     - The dependencies with their exact versions, and the ``dev``, ``build``, ``preview``, ``typecheck``, and ``generate-sdk`` scripts (see :ref:`Upgrading the Reference Storefront <dev-doc-headless-storefront-nuxt-storefront-upgrading>`).
   * - ``pnpm-workspace.yaml``
     - The pnpm settings, including the ``overrides`` field, which sets the Vue version of all dependencies from the ``storefront-nuxt`` catalog.
   * - ``app/assets/scss/``
     - The styles of the application: ``app.scss`` loads the styles, ``oro-config.scss`` sets the design tokens of the UI component library, and ``theme.scss`` outputs the tokens as CSS custom properties (see :ref:`Customization <dev-doc-headless-storefront-nuxt-storefront-customization>`).
   * - ``public/``
     - The static files, such as the favicons.
   * - ``env-example``
     - A template of the ``.env`` file with the supported environment variables (see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`).
   * - ``oroapi.config.mjs``
     - The input and output of the ``generate-sdk`` script for a project-specific SDK.
   * - ``lighthouse.config.mjs``
     - The pages and score thresholds of the Lighthouse audits (see :ref:`Testing <dev-doc-headless-storefront-nuxt-storefront-testing>`).

The sample storefront application also contains the following deployment files:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - File or directory
     - Purpose
   * - ``ecosystem.config.cjs``
     - The PM2 configuration of the production server.
   * - ``Dockerfile``, ``docker-bake.hcl``
     - The build of the Docker images of the storefront and of the SDK generator.
   * - ``compose.yaml``
     - A Docker Compose file that builds and runs these images.
   * - ``docker-entrypoint.sh``, ``healthcheck``
     - The entry point and the health check script of the storefront image.
   * - ``vercel.json``, ``wrangler.jsonc``
     - The settings for the deployment to Vercel and to Cloudflare Workers.
   * - ``deployment/``
     - Deployment guides and an example Docker Compose stack with nginx and Redis.

For the deployment files, see :ref:`Build and Deployment <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment>`.

Add Project-Specific Files
--------------------------

Add your own files to the following directories of your application:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Directory or file
     - Contents
   * - ``app/pages/``
     - Pages, and pages that replace the pages of the layer.
   * - ``app/components/``
     - Vue components, and components that replace the components of the layer.
   * - ``app/layouts/``
     - Page layouts.
   * - ``app/composables/``
     - Composables of your application.
   * - ``app/menus/``, ``app/resources/``
     - Menu files, and the page components of the routes defined in the menu files.
   * - ``app/app.config.ts``
     - The changed options of the application configuration.
   * - ``server/api/``, ``server/routes/``
     - Server routes, for example, routes that call other Storefront API resources.
   * - ``i18n/locales/``
     - Translations. Your application must also declare the locale in its ``nuxt.config.ts`` file (see :ref:`Translations <dev-doc-headless-storefront-nuxt-storefront-customization--translations>`).

For how to replace the files of the layer, see :ref:`Customization <dev-doc-headless-storefront-nuxt-storefront-customization>`. For step-by-step examples, see :ref:`How-To Guides <dev-doc-headless-storefront-how-to>`.

Reference Storefront Layer
--------------------------

After ``pnpm install``, the layer is in the ``node_modules/@oroinc-enterprise/nuxt-storefront`` directory of the application. Read its files to find the components and composables available to your code, and the file to replace for a change. Do not change the files of the installed package, because the next installation of the package overwrites them.

The layer has the following files and directories:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - File or directory
     - Contents
   * - ``nuxt.config.ts``
     - The Nuxt configuration of the layer: the modules, the route rules, the aliases, and the runtime configuration.
   * - ``app/pages/``
     - The pages with fixed routes, such as the product listing, the product page, the **Contact Us** page, and the embedded and delegated pages under ``customer/``.
   * - ``app/resources/``
     - The page components of the routes defined in the menu files: ``landing_page.vue`` for landing pages, and ``products.vue`` for product listings.
   * - ``app/menus/``
     - The menu files, which define the main menu, the footer menus, and the routes of their items.
   * - ``app/layouts/``
     - The page layouts, such as ``default`` and ``customer``.
   * - ``app/components/Oro/``
     - The storefront components, such as the header, the footer, the product cards and grids, the filters, and the menus.
   * - ``app/composables/``
     - The composables, such as ``useOroFetch()``, ``useOroRequest()``, ``useOroAuth()``, and ``useShoppingLists()``.
   * - ``app/middleware/``
     - The ``auth`` route middleware.
   * - ``app/plugins/``
     - The Nuxt plugins, for example, for the page titles and the shopping list state.
   * - ``app/assets/``
     - The SCSS files of the storefront, the icons, and the styles of the CMS content.
   * - ``app/app.config.ts``
     - The application configuration (see :ref:`Application Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration--app-config>`).
   * - ``server/api/``
     - The server routes that call the Storefront API, and the sign-out and Session Transfer routes.
   * - ``server/routes/``
     - The ``/auth/login`` and ``/auth/callback`` routes of the sign-in, and the ``/health`` route.
   * - ``server/middleware/``
     - The server middleware that creates guest sessions and checks the ``protected`` route rule.
   * - ``server/utils/``, ``server/plugins/``, ``server/commerce/``
     - The SDK setup, the sessions, the OAuth 2.0 tokens, the error handling, and the localization of the Storefront API requests.
   * - ``modules/oro-embedded-fragment/``
     - The Nuxt module of embedded pages (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`).
   * - ``modules/menu-provider/``
     - The Nuxt module that loads the menu files and adds the routes of their items.
   * - ``i18n/locales/``
     - The translations of the user interface.
   * - ``public/``
     - The static files, such as the logo, the favicons, and the fonts.

For how the parts work together, see :ref:`Architecture <dev-doc-headless-storefront-architecture>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
