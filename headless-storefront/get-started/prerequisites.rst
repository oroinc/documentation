:title: Prerequisites | OroCommerce Headless Storefront

.. meta::
   :description: The OroCommerce and development environment requirements for headless storefront development, and the configuration of access to the Oro package registry

.. _dev-doc-headless-storefront-get-started-prerequisites:

Prerequisites
=============

Before you configure API access or run the Nuxt reference storefront, make sure that your OroCommerce application and development environment meet the following requirements.

.. _dev-doc-headless-storefront-get-started-prerequisites--orocommerce:

OroCommerce
-----------

Required Packages
^^^^^^^^^^^^^^^^^

The Nuxt reference storefront requires an OroCommerce application with the following Composer packages:

* ``oro/headless`` --- Contains :ref:`OroHeadlessApplicationBundle <bundle-docs-platform-headless-application-bundle>`, which adds the **Headless Applications** page to the back-office.
* ``oro/headless-storefront`` --- Contains :ref:`OroHeadlessStorefrontBundle <bundle-docs-commerce-headless-storefront-bundle>`, which adds the **General Storefront** application type, and :ref:`OroStorefrontEmbeddedBundle <bundle-docs-commerce-storefront-embedded-bundle>`, which adds support for embedded storefront pages.

The ``oro/headless-storefront`` package requires ``oro/headless``, so Composer installs both packages.

If your OroCommerce application does not have these packages, add them in the application directory:

.. code-block:: bash

   composer require oro/headless-storefront --prefer-dist --update-no-dev

Then clear the cache and run the ``oro:platform:update`` command, as described in :ref:`Install Extension from the Oro Extensions Store <cookbook-extensions-composer>`.

The developer preview packages require OroCommerce 7.0 or later. For the OroCommerce versions supported by each version of the headless storefront packages, see :ref:`Version Compatibility <dev-doc-headless-storefront-reference-version-compatibility>`.

OAuth 2.0 Keys
^^^^^^^^^^^^^^

The OAuth 2.0 server of OroCommerce requires a private and a public RSA key. The ``oro:oauth-server:generate-keys`` command generates them. This command runs after ``composer install`` and ``composer update``, and it does not change existing keys.

If the keys are missing, run the command in the OroCommerce application directory:

.. code-block:: bash

   php bin/console oro:oauth-server:generate-keys

For the key locations, see the :ref:`configuration of OroOAuth2ServerBundle <bundle-docs-platform-oauth2-server-bundle--configuration>`.

Storefront API
^^^^^^^^^^^^^^

The Storefront API must be enabled for the website used by the headless storefront.

When ``oro/headless-storefront`` is installed, OroCommerce enables the Storefront API at the global level. An organization-level or website-level value of the **Enable Storefront API** option takes precedence. So check that the option is selected for the website of the headless storefront (see :ref:`Storefront API <web-services-api--storefront-api>`).

Development Environment
-----------------------

To run the Nuxt reference storefront, install the following tools:

* |Node.js| 24.15.0 or a later 24.x version, or Node.js 26.0.0 or later;
* `pnpm <https://pnpm.io/>`__ 10.16.1 or later.

Other Node.js versions are not supported. The sample storefront application lists the supported versions in the ``engines`` field of its ``package.json`` file. To check the installed versions, run ``node --version`` and ``pnpm --version``.

Java 11 or later is needed only to generate a project-specific SDK from the OpenAPI specification of your OroCommerce application (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

.. _dev-doc-headless-storefront-get-started-prerequisites--registry:

Access to the Oro Package Registry
----------------------------------

The headless storefront packages, under the ``@oroinc`` and ``@oroinc-enterprise`` scopes, are distributed through the Oro package registry, which requires an access key.

Map both scopes to the Oro package registry in the ``.npmrc`` file of your project:

.. code-block:: ini
   :caption: .npmrc

   @oroinc:registry=https://packages.oro.cloud/npm/npm-vetted/
   @oroinc-enterprise:registry=https://packages.oro.cloud/npm/npm-vetted/

Put the access key into the user configuration file of npm and pnpm, ``.npmrc`` in your home directory, and read the key from an environment variable:

.. code-block:: ini
   :caption: ~/.npmrc

   //packages.oro.cloud/npm/:_authToken=${ORO_NPM_TOKEN}

npm and pnpm replace ``${ORO_NPM_TOKEN}`` with the value of the environment variable. Set the variable before you run ``npm`` or ``pnpm`` commands, and replace ``<ORO_PACKAGE_REGISTRY_KEY>`` with your access key:

.. code-block:: bash

   export ORO_NPM_TOKEN="<ORO_PACKAGE_REGISTRY_KEY>"

Do not put the access key line into the ``.npmrc`` file of your project. pnpm 10.34.2 and later 10.x versions, and pnpm 11.5.3 and later, ignore access keys in this file, also when they are read from an environment variable, so the installation fails with the ``ERR_PNPM_FETCH_401`` error (see the "Environment variables in auth settings" section of the `pnpm .npmrc documentation <https://pnpm.io/npmrc>`__).

.. important:: Keep the access key private, and do not commit it to version control.

.. include:: /include/include-links-dev.rst
   :start-after: begin
