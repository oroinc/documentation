:title: Generating a Project-Specific SDK | OroCommerce Headless Storefront

.. meta::
   :description: Generate a project-specific Storefront JavaScript SDK from the OpenAPI specification of your OroCommerce application to use custom or extended API resources

.. _dev-doc-headless-storefront-sdk-extending:

Generating a Project-Specific SDK
=================================

The API client of the Storefront JavaScript SDK package has only the API classes of the Storefront API resources used by the Nuxt reference storefront (see `OpenAPI Specification Requirements`_). If your storefront uses other resources, or custom resources, fields, or relationships of your OroCommerce application, generate a project-specific SDK from the OpenAPI specification of your application.

The API classes, methods, and models of the project-specific SDK include the resources and fields of the specification.

A project-specific SDK consists of the following parts:

* the API client generated from the OpenAPI specification of your application;
* a copy of the utilities and the middleware of the installed SDK package.

Requirements
------------

The ``oro-storefront-generate-external-api`` command of the SDK package generates the project-specific SDK. It runs OpenAPI Generator, which needs Java 11 or later. For the Node.js and pnpm versions, see :ref:`Browser and Runtime Support <dev-doc-headless-storefront-reference-browser-and-runtime-support>`.

Generate the SDK
----------------

#. Install the SDK package in your project (see :ref:`Installation and Configuration <dev-doc-headless-storefront-sdk-installation-and-configuration>`).

#. Get the OpenAPI specification of the Storefront API of your OroCommerce application in one of the following ways:

   * In the back-office, create and download the specification in **System > Integrations > OpenAPI Specifications** (see :ref:`OpenAPI Specifications Management <admin-openapi-specifications>`).
   * In the OroCommerce application directory, run the :ref:`oro:api:doc:open-api:dump <oroapidocopenapidump-command>` command:

     .. code-block:: bash

         php bin/console oro:api:doc:open-api:dump --view=frontend_rest_json_api --format=yaml > specification.yml

     The server URL of the specification becomes the default ``basePath`` of the generated client (see :ref:`Base URL <dev-doc-headless-storefront-sdk-installation-and-configuration--base-url>`). To set this URL, add the ``--server-url`` option, for example, ``--server-url=https://acme.example.com``.

   Put the specification file into the root directory of your project.

#. Create the ``oroapi.config.mjs`` file in the root directory of your project:

   .. code-block:: javascript

       export default {
           input: 'specification.yml',
           output: '.orosdk',
       };

   ``input`` is the path to the specification file, and ``output`` is the path to the directory of the project-specific SDK. The command reads only these two options. It reads ``oroapi.config.mjs`` in the current directory, and resolves both paths against this directory.

   .. important:: The command deletes the output directory and creates it again on each run. Use a separate directory for the generated SDK, and do not keep any other files in it, such as the specification file or your own code.

#. Add a script to the ``package.json`` file of your project:

   .. code-block:: json

       {
           "scripts": {
               "generate-sdk": "pnpm oro-storefront-generate-external-api"
           }
       }

#. Run the script in the root directory of your project:

   .. code-block:: bash

       pnpm generate-sdk

The command generates the API client from the specification, copies the utilities and the middleware from the installed SDK package, and compiles the project-specific SDK into the ``dist`` subdirectory of the output directory. It creates the following entry points, as ES modules with TypeScript declarations:

.. list-table::
   :header-rows: 1
   :widths: 45 55

   * - File
     - Replaces
   * - ``<output>/dist/generated/index.js``
     - ``@oroinc-enterprise/storefront-json-api-sdk``
   * - ``<output>/dist/middleware/index.js``
     - ``@oroinc-enterprise/storefront-json-api-sdk/middleware``
   * - ``<output>/dist/utils/index.js``
     - ``@oroinc-enterprise/storefront-json-api-sdk/utils``

The project-specific SDK has only ES modules, while the SDK package has ES modules and CommonJS modules. Import the SDK from these files instead of the SDK package, with paths relative to the importing file, or with aliases of your build tool:

.. code-block:: typescript

    import { Configuration, ProductsApi } from './.orosdk/dist/generated/index.js';
    import { OAuthMiddleware } from './.orosdk/dist/middleware/index.js';
    import { getProductUnits } from './.orosdk/dist/utils/index.js';

For a Nuxt application based on the reference storefront layer, see `Use a Project-Specific SDK in Nuxt`_.

.. _dev-doc-headless-storefront-sdk-extending--specification:

OpenAPI Specification Requirements
----------------------------------

Generate a project-specific SDK from an OpenAPI specification with the resources used by your storefront. The :ref:`oro:api:doc:open-api:dump <oroapidocopenapidump-command>` command includes all resources of the API unless you limit them with the ``--entity`` option. The option takes the name of an API resource, such as ``products``. The specification always includes the OAuth 2.0 token endpoint.

The SDK package has the API classes of the following resources:

* ``products``, ``productimages``, ``localizations``, ``shoppinglists``, and ``shoppinglistitems``, used by the utilities and the Session Transfer class of the SDK;
* ``productunits``, ``productsearch``, ``landingpages``, ``customerusers``, ``menus``, ``checkouts``, and ``orders``, used by the Nuxt reference storefront layer.

A limited specification must include the resources used by the utilities. For an application based on the Nuxt reference storefront, it must include all these resources.

The following command recreates the specification with the resources of the SDK package:

.. code-block:: bash

   php bin/console oro:api:doc:open-api:dump --view=frontend_rest_json_api --format=yaml \
       --entity=products --entity=productimages --entity=localizations \
       --entity=shoppinglists --entity=shoppinglistitems \
       --entity=productunits --entity=productsearch --entity=landingpages \
       --entity=customerusers --entity=menus --entity=checkouts --entity=orders \
       > specification.yml

For an application based on the Nuxt reference storefront (or a storefront of your own that replicates its functionality) with a custom ``acmewarranties`` resource, add this resource to the command:

.. code-block:: bash

   php bin/console oro:api:doc:open-api:dump --view=frontend_rest_json_api --format=yaml \
       --entity=products --entity=productimages --entity=localizations \
       --entity=shoppinglists --entity=shoppinglistitems \
       --entity=productunits --entity=productsearch --entity=landingpages \
       --entity=customerusers --entity=menus --entity=checkouts --entity=orders \
       --entity=acmewarranties \
       > specification.yml

If the specification does not include a resource used by the utilities or the layer, the generation and the build of the SDK still finish. The build output shows TypeScript errors for the missing models, but the build does not stop. Then the ``nuxt typecheck`` and ``nuxt build`` commands of an application based on the Nuxt reference storefront fail, for example, with ``Module '"@orosdk"' has no exported member 'LandingpagesApi'``. The layer imports the API classes of all its server routes in one file, so a missing resource stops the build of the whole storefront server, not only of one route.

.. _dev-doc-headless-storefront-sdk-extending--regenerate:

Regenerate the SDK
------------------

The project-specific SDK reflects the specification and the installed SDK package at the time of the generation. Generate it again in the following cases:

.. list-table::
   :header-rows: 1
   :widths: 50 50

   * - Change
     - What to do
   * - The Storefront API of your application changes, for example, after you add an API resource or a field, or after an upgrade of OroCommerce
     - Get the new specification and generate the SDK again.
   * - You update the SDK package
     - Generate the SDK again. The command uses the generator of the installed SDK package and copies its utilities and middleware.
   * - You change ``oroapi.config.mjs``
     - Generate the SDK again.

Use the same version for the SDK package and the other headless storefront packages (see :ref:`Development Tools and Compatibility <dev-doc-headless-storefront-overview-development-tools>`).

The ``.gitignore`` file of the sample storefront application lists ``.orosdk`` and ``specification.yml``, so Git does not track them. In this case, every development and build environment generates the SDK itself before the type check and the build. Make the specification available to these environments, and keep the changes of the specification file in a script, so that you can apply them again to a new specification.

.. _dev-doc-headless-storefront-sdk-extending--nuxt:

Use a Project-Specific SDK in Nuxt
----------------------------------

The reference storefront layer imports the SDK only through the ``@orosdk``, ``@orosdk/middleware``, and ``@orosdk/utils`` aliases. The ``@oroinc-enterprise/nuxt-oroapi-sdk-resolver`` Nuxt module of the layer defines these aliases when Nuxt prepares or builds the application:

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * - Alias
     - Without a project-specific SDK
     - With a project-specific SDK
   * - ``@orosdk``
     - ``@oroinc-enterprise/storefront-json-api-sdk``
     - ``<output>/dist/generated``
   * - ``@orosdk/middleware``
     - ``@oroinc-enterprise/storefront-json-api-sdk/middleware``
     - ``<output>/dist/middleware``
   * - ``@orosdk/utils``
     - ``@oroinc-enterprise/storefront-json-api-sdk/utils``
     - ``<output>/dist/utils``

The module uses the project-specific SDK when the ``<output>/dist/generated/index.js`` file exists, and the SDK package otherwise. So when your application uses custom API resources or fields, generate the SDK before ``nuxt prepare`` and the build. Without the generated SDK, the aliases point to the SDK package, which does not have the custom API classes and types. The sample storefront application has a ``generate-sdk`` script that runs ``nuxt prepare`` after the generation:

.. code-block:: json

    {
        "scripts": {
            "generate-sdk": "pnpm oro-storefront-generate-external-api && nuxt prepare"
        }
    }

Keep ``oroapi.config.mjs`` in the root directory of the application, and keep ``.orosdk`` as the output directory. The generation command reads this file only in the current directory. The module reads ``oroapi.config.mjs``, ``oroapi.config.js``, or ``oroapi.config.cjs`` only in the source directory (``srcDir``) of each Nuxt layer, which is ``app/`` by default. So the module does not read the file in the root directory, and always uses the ``.orosdk`` directory in the root directory of the application, ignoring the ``output`` option. The module does not log its choice of SDK: to check it, look at the ``@orosdk`` paths in the ``.nuxt/tsconfig.json`` file after ``nuxt prepare``.

To use the SDK package again, delete the output directory and run ``nuxt prepare``.

To turn off the module, set ``oroSdkResolver.enabled`` to ``false`` in ``nuxt.config.ts``. In this case, define the aliases yourself.

For the configuration of the Nuxt reference storefront, see :ref:`Nuxt Reference Storefront <dev-doc-headless-storefront-nuxt-storefront>`.

Fix Code Generation Errors
--------------------------

If OpenAPI Generator fails to process a type of the specification, check the definition of this type in the specification file. Change the definition in the specification file before the generation, and keep the change in a script, so that you can apply it again to a new specification. Do not change the generated files, because the next generation deletes them.

Generate a Standalone API Client
--------------------------------

The ``@oroinc-enterprise/json-api-sdk-generator`` package provides the ``oro-generate-api`` command. The SDK package uses this command, and you can also use it alone, for example, for the back-office API:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Command
     - Result
   * - ``oro-storefront-generate-external-api``
     - The compiled project-specific Storefront JavaScript SDK, with the generated API client, the utilities, and the middleware.
   * - ``oro-generate-api``
     - The TypeScript source files of the API client generated from an OroCommerce JSON:API OpenAPI specification, without the SDK utilities and middleware. You compile them yourself.

To generate a standalone API client:

#. Install the generator package:

   .. code-block:: bash

       pnpm add -D @oroinc-enterprise/json-api-sdk-generator@<VERSION>

#. Create the ``oroapi.config.mjs`` file with the options listed below.

#. Run the command in the directory of this file:

   .. code-block:: bash

       pnpm exec oro-generate-api

The command reads the ``oroapi.config.js``, ``oroapi.config.mjs``, or ``oroapi.config.cjs`` file in the current directory, with the following options:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Option
     - Description
   * - ``input``
     - Required. The path to the OpenAPI specification file, in JSON or YAML format.
   * - ``output``
     - Required. The path to the directory for the generated files. The directory must be empty, unless ``cleanOutputDir`` is ``true``.
   * - ``cleanOutputDir``
     - With ``true``, the command deletes the files in the output directory before the generation. The default value is ``false``.
   * - ``additionalProperties``
     - The configuration options of the OpenAPI Generator ``typescript-fetch`` generator. The command sets ``supportsES6`` and ``withInterfaces`` to ``true`` by default.

The command validates the specification before it generates the files.

.. include:: /include/include-links-dev.rst
   :start-after: begin
