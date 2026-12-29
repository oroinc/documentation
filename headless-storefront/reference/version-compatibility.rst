:title: Version Compatibility | OroCommerce Headless Storefront

.. meta::
   :description: The versions of the headless storefront npm packages and of the OroCommerce Composer packages for headless storefronts, the Nuxt, Vue, and Vue Router versions required by the npm packages, and what to update after an OroCommerce upgrade

.. _dev-doc-headless-storefront-reference-version-compatibility:

Version Compatibility
=====================

The OroCommerce Composer packages for headless storefronts have the same major and minor version as OroCommerce. The npm packages of the headless storefront have their own version numbers, separate from the OroCommerce versions. Use the same version of all these packages in your application (see :ref:`Upgrading the Reference Storefront <dev-doc-headless-storefront-nuxt-storefront-upgrading>`).

OroCommerce Versions
--------------------

The ``oro/headless`` and ``oro/headless-storefront`` Composer packages have the same major and minor version as OroCommerce, and require the Oro packages of this version. For example, ``oro/headless-storefront`` 7.1 requires the ``7.1.*`` versions of the Oro packages. For the packages, see :ref:`Package Reference <dev-doc-headless-storefront-reference-package-reference>`.

The API client of a project-specific SDK is generated from the OpenAPI specification of your OroCommerce application, so its API classes and models match the Storefront API of your OroCommerce version (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

Framework Versions
------------------

The packages declare the versions of Nuxt, Vue, and Vue Router that they work with. Your application installs Vue and Vue Router itself, in the versions that the packages declare as peer dependencies. The reference storefront layer depends on one exact Nuxt version, so an application that extends the layer uses this Nuxt version. The Nuxt module of the UI component library declares a Nuxt version range in its module compatibility setting, and Nuxt checks this range when it loads the module.

The ``dependencies`` and ``peerDependencies`` fields of the ``package.json`` file of each package list these versions, and the ``meta.compatibility`` option of the Nuxt module sets the module compatibility range. For example, version 0.1.1 of the packages declares the following versions:

.. list-table::
   :header-rows: 1
   :widths: 40 30 30

   * - Package
     - Dependency
     - Version
   * - ``@oroinc/commerce-ui-vue``, for a Vue application
     - Vue (peer dependency)
     - ``3.5.44``
   * - ``@oroinc/commerce-ui-vue``, for a Vue application
     - Vue Router (peer dependency)
     - ``5.4.0``
   * - ``@oroinc-enterprise/commerce-ui-nuxt``, for a Nuxt application
     - Nuxt (module compatibility setting)
     - ``^4.0.0``
   * - ``@oroinc-enterprise/nuxt-storefront``, the reference storefront layer
     - Nuxt (exact dependency)
     - ``4.6.1``
   * - ``@oroinc-enterprise/nuxt-storefront``, the reference storefront layer
     - Vue and Vue Router (peer dependencies)
     - ``3.5.44`` and ``5.4.0``
   * - ``@oroinc-enterprise/nuxt-lighthouse``
     - Nuxt and Vue Router (peer dependencies)
     - ``>=4.6.1 <5`` and ``^5.4.0``

The sample storefront application uses the same Nuxt, Vue, and Vue Router versions as the reference storefront layer. For the Node.js versions, see :ref:`Browser and Runtime Support <dev-doc-headless-storefront-reference-browser-and-runtime-support>`.

After an OroCommerce Upgrade
----------------------------

After an upgrade of OroCommerce, update the following parts of the storefront:

* the project-specific SDK, if your storefront uses one: generate it again from the OpenAPI specification of the upgraded application (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`);
* the Nuxt reference storefront, if its build output contains the theme files of OroCommerce: build the storefront again, because the build copies the theme files of the OroCommerce version available at the build time (see :ref:`Compatibility and Updates <dev-doc-headless-storefront-architecture-rendering-and-caching--compatibility>` in Rendering and Caching).

Then test the storefront with the upgraded OroCommerce application in a test environment, before the upgrade of the production environment. A new OroCommerce version can change the Storefront API resources, the embedded pages, and the checkout pages, so test the pages and the purchase flow that use them (see :ref:`Functional Checks <dev-doc-headless-storefront-build-your-own-production-readiness--functional-checks>` and :ref:`Testing <dev-doc-headless-storefront-nuxt-storefront-testing>`).

To update the packages of the Nuxt reference storefront, see :ref:`Upgrading the Reference Storefront <dev-doc-headless-storefront-nuxt-storefront-upgrading>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
