:title: Upgrading the Reference Storefront | OroCommerce Headless Storefront

.. meta::
   :description: Update a storefront application based on the Nuxt reference storefront to a new version of the reference storefront layer and the other headless storefront packages

.. _dev-doc-headless-storefront-nuxt-storefront-upgrading:

Upgrading the Reference Storefront
==================================

To upgrade your storefront application, update the reference storefront layer and the related packages to a new version. Your configuration, customizations, and deployment files stay in your application, and the update does not change them. So after the update, check these files against the new version.

Package Versions
----------------

The following headless storefront packages are released together under one version number, and depend on each other with exact versions:

* ``@oroinc/validation``, ``@oroinc/commerce-ui``, and ``@oroinc/commerce-ui-vue``;
* ``@oroinc-enterprise/commerce-ui-nuxt``;
* ``@oroinc-enterprise/json-api-sdk-generator`` and ``@oroinc-enterprise/storefront-json-api-sdk``;
* ``@oroinc-enterprise/nuxt-lighthouse``;
* ``@oroinc-enterprise/nuxt-storefront``.

Update all these packages of your application to the same version. Other packages in the ``@oroinc`` and ``@oroinc-enterprise`` scopes can have their own versions. For the OroCommerce versions supported by a package version, see :ref:`Version Compatibility <dev-doc-headless-storefront-reference-version-compatibility>`.

The ``package.json`` file of the sample storefront application sets the exact versions of these packages, and of Nuxt, Vue, and Vue Router. Change these versions in the ``package.json`` file of your application:

.. code-block:: json
   :caption: package.json

   {
       "dependencies": {
           "nuxt": "4.6.1",
           "vue": "3.5.44",
           "vue-router": "5.4.0",
           "@oroinc/commerce-ui-vue": "0.1.1",
           "@oroinc-enterprise/commerce-ui-nuxt": "0.1.1",
           "@oroinc-enterprise/nuxt-storefront": "0.1.1",
           "@oroinc-enterprise/storefront-json-api-sdk": "0.1.1",
           "@oroinc/validation": "0.1.1"
       },
       "devDependencies": {
           "@oroinc-enterprise/nuxt-lighthouse": "0.1.1"
       }
   }

The ``overrides`` field of the ``pnpm-workspace.yaml`` file of the sample storefront application sets the Vue version of all dependencies to the ``vue`` version of the ``storefront-nuxt`` catalog. So when you change the Vue version in ``package.json``, also change it in the catalog:

.. code-block:: yaml
   :caption: pnpm-workspace.yaml

   overrides:
       vue: 'catalog:storefront-nuxt'

   catalogs:
       storefront-nuxt:
           vue: 3.5.44

The ``peerDependencies`` field in the ``package.json`` file of the layer lists version ranges. The ``package.json`` file of the sample storefront application of the same release has the exact versions of Nuxt, Vue, and Vue Router released with it, so use it as the reference.

Each package contains a ``CHANGELOG.md`` file with the changes of each version. Before you upgrade, read the changes of the layer and of the other packages used by your application, especially the breaking changes and the changed configuration. The ``node_modules`` directory contains the changelog of the installed version. To read the changelog of a new version before the update, download the package archive with ``npm pack @oroinc-enterprise/nuxt-storefront@<VERSION>`` and open the ``CHANGELOG.md`` file in it.

Upgrade Steps
-------------

#. Change the versions of the headless storefront packages to the new version. Change the versions of Nuxt, Vue, and the other packages in the ``peerDependencies`` field of the new layer version too, if they differ.

#. Install the dependencies:

   .. code-block:: bash

      pnpm install

#. Compare the files taken from the sample storefront application with the same files of the new version of the sample storefront application, and apply the changes needed in your project (see `Files of the Sample Storefront Application`_).

#. Compare each file copied from the layer to your application with the file in the new version of the layer, and apply the changes needed in your project. Your copies do not receive the changes of the layer. To find the changes of the layer, compare the file of the previous layer version with the file of the new version, and then apply these changes to your copy. For the files that can be overridden, see :ref:`Customization <dev-doc-headless-storefront-nuxt-storefront-customization>`.

#. Check your other code that uses the layer: wrapper components and their props, events, and slots, the composables, the imports from ``@layers/core``, the server routes, the application configuration options, and the design tokens.

#. Compare your configuration with the ``env-example`` file and the :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>` page of the new version. Look for new, renamed, and removed variables and options, and for changed defaults. Change the configuration in every environment, such as the container environment or the settings of the hosting platform. Keep the CSRF secret and the session storage settings, because a new CSRF secret makes the existing session cookies invalid.

#. If your application uses a project-specific SDK, generate it again with the new version of the SDK generator (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`). You do not need a new OpenAPI specification for this step, unless the Storefront API of your OroCommerce application has changed:

   .. code-block:: bash

      pnpm generate-sdk

#. Check the types, run the tests of your project, and create a production build:

   .. code-block:: bash

      pnpm typecheck
      pnpm build

   Then run the Lighthouse audits against the build, and check the main storefront workflows in a staging environment (see :ref:`Testing <dev-doc-headless-storefront-nuxt-storefront-testing>`).

#. Deploy the new build (see :ref:`Build and Deployment <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment>`). Keep the previous build and its package versions until the new build works in production, so that you can deploy the previous build again.

.. _dev-doc-headless-storefront-nuxt-storefront-upgrading--sample-app:

Files of the Sample Storefront Application
------------------------------------------

The update of the packages does not change the files taken from the sample storefront application, such as the following:

* ``nuxt.config.ts``, ``package.json``, and ``pnpm-workspace.yaml``;
* ``app/assets/scss/app.scss`` and ``app/assets/scss/oro-config.scss``;
* ``env-example``, ``oroapi.config.mjs``, and ``lighthouse.config.mjs``;
* ``ecosystem.config.cjs``, ``Dockerfile``, ``compose.yaml``, ``vercel.json``, ``wrangler.jsonc``, and the ``deployment`` directory.

A new release can change these files too. Compare them with the files of the new version of the sample storefront application, and apply the changes needed in your project.

Upgrade of OroCommerce
----------------------

Before an upgrade of OroCommerce, check that the installed version of the headless storefront packages supports the new OroCommerce version (see :ref:`Version Compatibility <dev-doc-headless-storefront-reference-version-compatibility>`). If it does not, upgrade the storefront too.

After an upgrade of OroCommerce or a change of its storefront theme, do the following:

* build the storefront again, so that the build contains the new theme files of embedded pages (see :ref:`Compatibility and Updates <dev-doc-headless-storefront-architecture-rendering-and-caching--compatibility>`);
* if the Storefront API of your OroCommerce application has changed and your application uses a project-specific SDK, generate the SDK again from the new OpenAPI specification;
* check the API-based, embedded, and delegated pages.

When you upgrade both OroCommerce and the storefront, deploy them in an order that does not run an unsupported combination of versions. A previous storefront build can run with the upgraded OroCommerce application only if its package version supports the new OroCommerce version.

.. include:: /include/include-links-dev.rst
   :start-after: begin
