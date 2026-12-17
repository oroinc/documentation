:title: Deploy to Vercel | OroCommerce Headless Storefront

.. meta::
   :description: Deploy a storefront application based on the Nuxt reference storefront to Vercel with the Vercel CLI or from a Git repository, with the build-time variables and Redis sessions

.. _dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-vercel:

Deploy to Vercel
================

The sample storefront application contains the settings for a deployment to `Vercel <https://vercel.com/>`__ with the ``vercel`` preset of Nitro. This page describes two ways to deploy it:

* build the storefront on your computer and upload the build, if you need control over the build environment, for example, for the generation of a project-specific SDK;
* let Vercel build and deploy the storefront from the commits of a Git repository.

This page uses ``https://storefront.example.vercel.app`` as the storefront URL. Replace it with the production domain of your Vercel project.

Vercel Settings of the Application
----------------------------------

The following files of the sample storefront application configure the Vercel build:

* ``vercel.json`` sets the build command ``NITRO_PRESET=vercel pnpm run build``. The ``NITRO_PRESET`` variable replaces the ``node-server`` preset of the reference storefront layer with the ``vercel`` preset of Nitro;
* ``nuxt.config.ts`` sets the Node.js runtime of the Vercel functions to ``nodejs24.x`` and sets a separate compatibility date for the ``vercel`` preset.

Before You Start
----------------

You need the following:

* a Vercel account;
* an OroCommerce application that is available over HTTPS from Vercel and from the browsers of the users;
* the storefront application installed as described in :ref:`Run the Reference Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront>`;
* the Vercel CLI, signed in to your account:

  .. code-block:: bash

     npm install --global vercel@latest
     vercel login

Create the Vercel Project
-------------------------

In the root directory of the application, create the Vercel project:

.. code-block:: bash

   vercel link

The command asks whether to create a new project or to link the application to an existing project, and does not deploy anything. The production domain of the project is under **Settings > Domains** in the Vercel dashboard. You need it to configure OroCommerce.

Use the production domain for the URLs of the headless application, not the URL of a single deployment. The preview deployments of Vercel have other URLs, so the sign-in does not work there with the production configuration. A preview or staging environment needs its own variables and its own URLs in a headless application.

Configure OroCommerce
---------------------

#. Create a :ref:`headless application <back-office--integrations--headless-applications--create>` with the URLs of the storefront, as described in :ref:`URLs of the Headless Application <dev-doc-headless-storefront-architecture-deployment--headless-app-urls>`. For example, the redirect URL is ``https://storefront.example.vercel.app/auth/callback``.
#. If OroCommerce runs in OroCloud, allow the requests of the storefront server in the web application firewall (see :ref:`Connect to OroCommerce in OroCloud <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-orocloud>`).

Add the Environment Variables
-----------------------------

Add the variables of the storefront to the production environment of the project with ``vercel env add``. A command without a value asks for it. Vercel stores the variables of the production environment as Secret variables by default. Secret values are write-only after saving, so only Vercel deployments can read them. For example:

.. code-block:: bash

   vercel env add NUXT_PUBLIC_ORO_API_URI --environment production --yes
   vercel env add NUXT_PUBLIC_ORO_OAUTH_CLIENT_ID --environment production --yes
   vercel env add NUXT_ORO_OAUTH_CLIENT_SECRET --environment production --yes
   vercel env add NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI --environment production --yes

If the headless application has a contact request form, also add ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_HASH`` and ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_SCRIPT_URL``. For the values, see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`.

The build reads the CSRF secret, the base URL, and the session settings (see :ref:`Build-Time Settings <dev-doc-headless-storefront-architecture-deployment--build-time>`). For a build on your computer, ``vercel pull`` downloads the variables, and Secret values are write-only. So add the build-time variables as Config variables with ``--type config``. Config values stay readable for the members of the project, so do not put the real CSRF secret into ``NUXT_CSRF_SECRET``. Use a placeholder of 32 characters for the build, and add the real secret as the ``NUXT_CSRF_ENCRYPT_SECRET`` Secret variable, which replaces it when the server starts:

.. code-block:: bash

   vercel env add NUXT_CSRF_SECRET --environment production --type config --value "build_time_placeholder_32_chars_" --yes
   openssl rand -hex 16 | vercel env add NUXT_CSRF_ENCRYPT_SECRET --environment production --type secret --yes
   vercel env add NUXT_APP_BASE_URL --environment production --type config --value "/" --yes

Configure Shared Session Storage
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Vercel can handle the requests of one storefront in several function instances. The default ``memory`` driver keeps the sessions in the memory of one instance, so it does not work there (see :ref:`Several Server Processes <dev-doc-headless-storefront-architecture-deployment>` in Deployment Architecture). Select the ``upstash`` or the ``redis`` driver before the first deployment.

With the ``upstash`` driver, only the driver name is a build-time value. The driver reads the REST URL and the token of the Upstash Redis database when the server starts, so the token can be a Secret variable:

.. code-block:: bash

   vercel env add NUXT_SESSION_DRIVER --environment production --type config --value "upstash" --yes
   vercel env add UPSTASH_REDIS_REST_URL --environment production --yes
   vercel env add UPSTASH_REDIS_REST_TOKEN --environment production --type secret --yes

The ``redis`` driver reads all connection settings at build time, including the password, and connects without TLS. To use it, follow these steps:

#. In the **Storage** section of the Vercel dashboard, create a Redis database.
#. Copy the host, the port, and the password from the connection URL of the database. The URL must start with ``redis://``, because the driver does not support ``rediss://`` connections.
#. Add the session variables as Config variables, so that a build on your computer can read them. The password is then readable for the members of the project:

   .. code-block:: bash

      vercel env add NUXT_SESSION_DRIVER --environment production --type config --value "redis" --yes
      vercel env add NUXT_SESSION_REDIS_HOST --environment production --type config --yes
      vercel env add NUXT_SESSION_REDIS_PORT --environment production --type config --yes
      vercel env add NUXT_SESSION_REDIS_PASSWORD --environment production --type config --yes

``NUXT_SESSION_REDIS_USERNAME`` and ``NUXT_SESSION_REDIS_DB`` are optional.

To list the variables, run ``vercel env ls``. A changed value takes effect after the next deployment.

Deploy from Your Computer
-------------------------

Before the build, make sure that your computer has access to the Oro package registry (see :ref:`Prerequisites <dev-doc-headless-storefront-get-started-prerequisites>`). If your application uses a project-specific SDK, generate it first (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

To build the storefront on your computer and upload the build, run the following commands:

.. code-block:: bash

   vercel pull --yes --environment=production
   vercel build --prod
   vercel deploy --prebuilt --prod

The ``vercel pull`` command downloads the project settings and the variables, ``vercel build`` runs the build command from ``vercel.json`` and writes the build to the ``.vercel/output`` directory, and ``vercel deploy`` uploads the build. The last command prints the URL of the storefront. To deploy a change of the code or of a variable, run the three commands again.

The ``.vercel`` directory contains the downloaded variables. Do not commit it to version control.

Deploy from a Git Repository
----------------------------

To let Vercel build the storefront from the commits of a Git repository, follow these steps:

#. In the Vercel dashboard, import your Git repository as a new project. If the application is not in the root directory of the repository, set **Root Directory** to the directory of the application.
#. Add the ``ORO_NPM_TOKEN`` Secret variable with your access key for the Oro package registry, so that Vercel can install the ``@oroinc-enterprise`` packages. The ``.npmrc`` file of the application must contain the registry configuration described in :ref:`Access to the Oro Package Registry <dev-doc-headless-storefront-get-started-prerequisites--registry>`.
#. Link the local application to the project with ``vercel link``, configure OroCommerce, and add the environment variables as described above. A deployment from a Git repository does not read the local ``.env`` file. A build on Vercel can read Secret variables, so you can add the build-time variables, such as ``NUXT_SESSION_REDIS_PASSWORD``, as Secret variables if you never build on your computer.
#. Push a commit to the production branch. Vercel builds and deploys the storefront.

To deploy again without a new commit, for example, after a change of a variable, open the latest deployment in the Vercel dashboard and click **Redeploy**.

The commands above add the variables only to the production environment. If Vercel also deploys other branches as previews, add the variables to the preview environment too.

If your application uses a project-specific SDK, the build on Vercel needs it too. The ``.gitignore`` file of the sample storefront application excludes the ``.orosdk`` directory and the specification, so the repository does not contain them (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

Check the Storefront
--------------------

Open the URL of the storefront and check the following:

* the home page and the search;
* the sign-in and the sign-out;
* the signed-in state on several pages after the sign-in, which shows that the session storage works;
* an embedded page, such as ``/customer/order``, with its forms and grids;
* the shopping list and the checkout, including the return to the storefront;
* the **Contact Us** page, if the headless application has a contact request form.

For the full list of checks, see :ref:`Check the Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront--check>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
