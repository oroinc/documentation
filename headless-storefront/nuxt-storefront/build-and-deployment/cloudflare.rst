:title: Deploy to Cloudflare Workers | OroCommerce Headless Storefront

.. meta::
   :description: Build a storefront application based on the Nuxt reference storefront for Cloudflare Workers and deploy it with Wrangler, with Upstash Redis sessions

.. _dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-cloudflare:

Deploy to Cloudflare Workers
============================

The sample storefront application contains the settings for a deployment to `Cloudflare Workers <https://developers.cloudflare.com/workers/>`__ with the ``cloudflare_module`` preset of Nitro. This page describes how to configure the Worker, connect it to OroCommerce, store the sessions in Upstash Redis, and deploy the storefront with Wrangler.

This page uses ``https://storefront-nuxt.<ACCOUNT_SUBDOMAIN>.workers.dev`` as the storefront URL, where ``<ACCOUNT_SUBDOMAIN>`` is the ``workers.dev`` subdomain of your Cloudflare account. The Cloudflare dashboard shows this subdomain on the **Workers & Pages** page, as **Your subdomain**. If the Worker has a custom domain, use the custom domain for the URLs of the headless application and for ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI``.

Cloudflare Settings of the Application
--------------------------------------

The following files of the sample storefront application configure the Cloudflare deployment:

* ``wrangler.jsonc`` sets the name of the Worker, ``storefront-nuxt``, and turns on its observability;
* ``nuxt.config.ts`` sets the ``deployConfig`` and ``nodeCompat`` options of the Nitro ``cloudflare`` presets.

The build command sets the ``NITRO_PRESET`` variable to ``cloudflare_module``, which replaces the ``node-server`` preset of the reference storefront layer.

The name of the Worker is part of its URL. To use another name, change the ``name`` property in ``wrangler.jsonc`` before the first deployment. After a change of the name, the next deployment creates another Worker with another URL, and the variables of the previous Worker are not copied to it. So add the variables again, and change the URLs of the headless application and ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI``.

Before You Start
----------------

You need the following:

* a Cloudflare account with the Workers Paid plan for a production storefront, or the Workers Free plan for a test;
* an OroCommerce application that is available over HTTPS from Cloudflare and from the browsers of the users;
* the storefront application installed as described in :ref:`Run the Reference Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront>`, with access to the Oro package registry;
* an `Upstash Redis <https://upstash.com/docs/redis>`__ database for the sessions;
* the project-specific SDK, generated before the build, if your application uses one (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`);
* Wrangler, signed in to your account:

  .. code-block:: bash

     npx wrangler login

Configure OroCommerce
---------------------

#. Create a :ref:`headless application <back-office--integrations--headless-applications--create>` with the URLs of the storefront, as described in :ref:`URLs of the Headless Application <dev-doc-headless-storefront-architecture-deployment--headless-app-urls>`. For example, the redirect URL is ``https://storefront-nuxt.<ACCOUNT_SUBDOMAIN>.workers.dev/auth/callback``.
#. If OroCommerce runs in OroCloud, allow the requests of the storefront server in the web application firewall (see :ref:`Connect to OroCommerce in OroCloud <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-orocloud>`).

Add the Runtime Variables
-------------------------

Store the runtime variables of the storefront as secrets of the Worker. Each command asks for the value:

.. code-block:: bash

   npx wrangler secret put NUXT_PUBLIC_ORO_API_URI
   npx wrangler secret put NUXT_PUBLIC_ORO_OAUTH_CLIENT_ID
   npx wrangler secret put NUXT_ORO_OAUTH_CLIENT_SECRET
   npx wrangler secret put NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI

If the headless application has a contact request form, also add ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_HASH`` and ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_SCRIPT_URL``. For the values, see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`. To list the secrets, run ``npx wrangler secret list``.

Before the first deployment, the Worker does not exist yet. So the first ``wrangler secret put`` command asks whether to create a Worker with the name from ``wrangler.jsonc``. Answer yes: Wrangler creates the Worker with an empty placeholder script, and ``wrangler deploy`` replaces this script with the storefront later.

Configure Shared Session Storage
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Cloudflare can handle the requests of one storefront in several Worker instances. The default ``memory`` driver keeps the sessions in the memory of one instance, so it does not work there. Use the ``upstash`` session driver, which connects to an Upstash Redis database over HTTPS. The deployment guide of the sample storefront application uses only this driver on Cloudflare Workers. To store the sessions in Upstash Redis, follow these steps:

#. Create a Redis database in the Upstash console, and copy its REST URL and REST token.
#. Add them as secrets of the Worker. The driver reads them at runtime, not during the build:

   .. code-block:: bash

      npx wrangler secret put UPSTASH_REDIS_REST_URL
      npx wrangler secret put UPSTASH_REDIS_REST_TOKEN

The build selects the driver (see the next section).

Build and Deploy
----------------

The secrets of the Worker are not available to the build on your computer. The build reads the build-time variables from its environment and from the ``.env`` file of the application.

#. Generate the CSRF secret with the following command, and set it as ``NUXT_CSRF_SECRET`` in the ``.env`` file of the application, so that it does not appear in the command history:

   .. code-block:: bash

      openssl rand -hex 16

   Keep this value. Each later build must use the same value, or the existing session cookies become invalid.

#. Build the storefront with the other build-time variables. Replace ``https://commerce.example.com`` with the URL of OroCommerce:

   .. code-block:: bash

      NITRO_PRESET=cloudflare_module \
      NUXT_APP_BASE_URL=/ \
      NUXT_PUBLIC_ORO_API_URI=https://commerce.example.com \
      NUXT_SESSION_DRIVER=upstash \
      pnpm run build

   Without ``NUXT_SESSION_DRIVER=upstash``, the build uses the ``memory`` driver, and the sessions are lost between requests.

#. Upload the build:

   .. code-block:: bash

      npx wrangler deploy

   Wrangler prints the URL of the storefront.

To deploy a change of the storefront, repeat the build and the upload with the same CSRF secret. The secrets of the Worker stay, so you do not add them again.

Check the Storefront
--------------------

Open the URL of the storefront and check the following:

* the home page, the search, and a product page;
* the sign-in and the sign-out;
* the signed-in state on several pages after the sign-in, which shows that the session storage works;
* an embedded page, such as ``/customer/order``, with its forms, grids, and styles;
* the shopping list and the checkout, including the return to the storefront;
* the **Contact Us** page, if the headless application has a contact request form.

For the full list of checks, see :ref:`Check the Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront--check>`. To follow the logs of the Worker during the check, run ``npx wrangler tail``.

.. include:: /include/include-links-dev.rst
   :start-after: begin
