:title: Build and Run the Storefront | OroCommerce Headless Storefront

.. meta::
   :description: Create the production build of the Nuxt reference storefront with the build-time settings, run it with Node.js or PM2, and build and run the Docker image of the sample storefront application

.. _dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-build:

Build and Run the Storefront
============================

This page describes how to build the Nuxt reference storefront with its default ``node-server`` preset, and how to run the build with Node.js, with PM2, or in a Docker container. With this preset, the build is a Node.js server in the ``.output`` directory of the application. For the hosting platforms that use other presets, see :ref:`Deploy to Vercel <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-vercel>` and :ref:`Deploy to Cloudflare Workers <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-cloudflare>`.

.. _dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-build--environment:

Prepare the Build Environment
-----------------------------

Before the build, install the dependencies of the application with access to the Oro package registry (see :ref:`Prerequisites <dev-doc-headless-storefront-get-started-prerequisites>`). If your application uses a project-specific SDK, generate it first (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

The build writes the values of some environment variables into the build output (see :ref:`Build-Time Settings <dev-doc-headless-storefront-architecture-deployment--build-time>`). Set the following variables in the environment of the build, or in the ``.env`` file of the application (``nuxt build`` loads this file):

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Variable
     - Value
   * - ``NUXT_CSRF_SECRET``
     - Required. A random value of 32 characters, generated with ``openssl rand -hex 16``. Without this variable, the CSRF module of the storefront turns itself off in the production build (see :ref:`CSRF Secret <dev-doc-headless-storefront-nuxt-storefront-configuration--csrf>`).
   * - ``NUXT_SESSION_DRIVER``
     - ``redis`` or ``upstash`` for a deployment with several server processes or instances. The default is ``memory``.
   * - ``NUXT_SESSION_REDIS_*``
     - The connection to the Redis server. Required for the ``redis`` driver.
   * - ``NUXT_PUBLIC_ORO_API_URI``
     - The URL of OroCommerce. With this variable, the build downloads the theme files of embedded pages from OroCommerce (see :ref:`Theme Files in the Build Output <dev-doc-headless-storefront-architecture-rendering-and-caching--theme-files>`).
   * - ``NUXT_APP_BASE_URL``
     - The path of the storefront, if it is not ``/``.

The build output contains the values of these variables and the downloaded theme files. So one build can run in several environments only if they use the same session storage, the same storefront path, and compatible OroCommerce theme files (see :ref:`Compatibility and Updates <dev-doc-headless-storefront-architecture-rendering-and-caching--compatibility>`). Only the CSRF secret can be changed when the server starts, with ``NUXT_CSRF_ENCRYPT_SECRET``. For all variables, see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`.

Create the Build
----------------

In the root directory of the application, run the following command:

.. code-block:: bash

   pnpm build

The command runs ``nuxt build``, which creates the build in the ``.output`` directory. The server is ``.output/server/index.mjs``, and the static files are in ``.output/public``. Deploy the whole ``.output`` directory.

If the theme files of embedded pages were downloaded, the build log shows ``theme dump: wrote <number> files``, and the build output contains them. Otherwise, the log shows a ``theme dump`` warning, and the storefront server forwards the requests for these files to OroCommerce. After a change of the OroCommerce theme, build the storefront again (see :ref:`Theme Files in the Build Output <dev-doc-headless-storefront-architecture-rendering-and-caching--theme-files>`).

To start the build locally, run ``pnpm preview``. This command does not rebuild the application, so run ``pnpm build`` again after each code change. For development, use ``pnpm dev`` instead.

.. _dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-build--run:

Run the Production Server
-------------------------

Install a supported Node.js version on the server (see :ref:`Prerequisites <dev-doc-headless-storefront-get-started-prerequisites>`). Copy the ``.output`` directory to the server, set the runtime variables, and start the storefront with Node.js:

.. code-block:: bash

   PORT=3000 HOST=0.0.0.0 node .output/server/index.mjs

The server does not load the ``.env`` file. Set the runtime variables, such as ``NUXT_PUBLIC_ORO_OAUTH_CLIENT_ID``, ``NUXT_ORO_OAUTH_CLIENT_SECRET``, and ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI``, in the environment of the server process.

For the health checks of a load balancer, use the ``/health`` endpoint. It returns ``{"status": "OK", ...}`` when the server process responds. It does not check the connection to OroCommerce, Redis, or other services.

For HTTPS, the load balancer, and the paths to forward to the storefront server, see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`.

Run with PM2
^^^^^^^^^^^^

The ``ecosystem.config.cjs`` file of the sample storefront application starts the server with `PM2 <https://pm2.keymetrics.io/>`__ in cluster mode, with one process for each CPU core, on port 3000. Copy this file to the server together with the ``.output`` directory, set the runtime variables, and run the following command in the directory of the file:

.. code-block:: bash

   pm2 start ecosystem.config.cjs

.. important:: The processes of PM2 cluster mode do not share the sessions of the default ``memory`` driver. Build the storefront with ``NUXT_SESSION_DRIVER`` set to ``redis`` or ``upstash`` before you use this file, or change the file to start one process.

.. _dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-build--docker:

Build the Docker Image
----------------------

The ``Dockerfile`` of the sample storefront application has the following targets:

* ``runtime`` --- The image of the storefront, which runs ``node .output/server/index.mjs`` on port 3000;
* ``generate-sdk`` --- The image that generates a project-specific SDK from ``specification.yml`` (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

Both images run ``pnpm install`` during the build, so they need access to the Oro package registry. The build reads an ``.npmrc`` file from the ``npmrc`` build secret, and the Dockerfile does not pass the ``ORO_NPM_TOKEN`` variable to the build. So create a separate ``.npmrc`` file with the access key itself, keep it out of version control, allow only your user to read it (for example, with ``chmod 600``), and set its path in the ``ORO_NPMRC`` variable:

.. code-block:: ini
   :caption: ~/.npmrc.oro

   @oroinc:registry=https://packages.oro.cloud/npm/npm-vetted/
   @oroinc-enterprise:registry=https://packages.oro.cloud/npm/npm-vetted/
   //packages.oro.cloud/npm/:_authToken=<ORO_PACKAGE_REGISTRY_KEY>

You can build the image in one of the following ways:

* with Docker Compose, for the image of the ``compose.yaml`` file of the sample storefront application;
* with ``docker build``, for an image with your own build arguments;
* with Docker Bake, for an image with the tags and labels for a container registry.

To build the storefront image with Docker Compose, run:

.. code-block:: bash

   ORO_NPMRC=~/.npmrc.oro docker compose build storefront

The ``compose.yaml`` file passes ``NUXT_PUBLIC_ORO_API_URI`` from the ``.env`` file or the environment as a build argument, so the build can download the theme files. The Dockerfile also has the ``NUXT_SESSION_DRIVER`` and ``NUXT_SESSION_REDIS_*`` build arguments, but ``compose.yaml`` does not pass them. To build an image with the ``redis`` driver, pass them to ``docker build``:

.. code-block:: bash

   docker build . --target runtime --tag acme-storefront \
       --secret id=npmrc,src="$HOME/.npmrc.oro" \
       --build-arg NUXT_PUBLIC_ORO_API_URI=https://commerce.example.com \
       --build-arg NUXT_SESSION_DRIVER=redis \
       --build-arg NUXT_SESSION_REDIS_HOST=redis \
       --build-arg NUXT_SESSION_REDIS_PASSWORD

A build argument without a value takes the value of the environment variable with the same name, so the password does not appear in the command line.

.. warning:: The build output, and so the image, contains the Redis connection settings, including the password. Docker also does not treat build arguments as secrets and can record their values in the build metadata. Restrict access to the image and to the build cache, keep the image in a private container registry, do not use an image with production credentials in other environments, and build the image again after a change of the password.

To run this image, set ``image: acme-storefront`` for the ``storefront`` service in your Compose file, or start it with ``docker run`` and the runtime variables.

If your application uses a project-specific SDK, run ``pnpm generate-sdk`` before you build the image. The build copies the ``.orosdk`` directory from the build context, and the server bundle in the image uses this SDK.

To build an image for a container registry, use Docker Bake. It applies the image tags and the OCI labels set in ``docker-bake.hcl``:

.. code-block:: bash

   ORO_PROJECT=registry.example.com/acme/ ORO_NPMRC=~/.npmrc.oro docker buildx bake runtime

Set ``ORO_PROJECT`` to the path of your container registry, with a slash at the end. The image name is the value of ``ORO_PROJECT`` followed by ``frontend-storefront-nuxt``, and the tag is the value of ``ORO_SERVICE_IMAGE_TAG``, ``latest`` by default. The command only builds and tags the image. To push it to the registry, add the ``--push`` option. If the ``.npmrc`` file is outside the application directory, allow Buildx to read it with the ``--allow=fs.read=<directory>`` option.

Run the Container
^^^^^^^^^^^^^^^^^

.. important:: The image contains the placeholder CSRF secret of its build. Always set a generated secret in the ``NUXT_CSRF_ENCRYPT_SECRET`` variable of the container. The container does not check it and starts with the placeholder value.

To start the storefront container with Docker Compose, run the following command:

.. code-block:: bash

   docker compose up storefront

The ``storefront`` service of the ``compose.yaml`` file reads the ``.env`` file with ``env_file`` and passes the listed variables of your environment to the container. It also sets ``NUXT_CSRF_ENCRYPT_SECRET`` to the value of ``NUXT_CSRF_SECRET``, so the container uses your CSRF secret. Without ``NUXT_CSRF_SECRET``, it sets the public value ``THIS_IS_NOT_A_SECRET_32_BYTE_VAL``. The container listens on port 3000.

The ``ORO_API_HOST`` variable adds a host name to the ``/etc/hosts`` file of the running container for an OroCommerce application on the host machine, for example:

.. code-block:: bash

   NUXT_PUBLIC_ORO_API_URI=http://commerce.local ORO_API_HOST=commerce.local docker compose up storefront

This host name does not apply to the image build, which downloads the theme files, or to the browser, which opens the sign-in pages on ``NUXT_PUBLIC_ORO_API_URI``. Both must also resolve the host name.

The ``healthcheck`` script of the image requests the home page of the storefront. The home page needs data from OroCommerce, so the check can fail when OroCommerce does not respond. To check only the storefront process, request ``/health`` instead, as the example stack below does.

The Session Driver in the Container
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The session driver and the Redis connection of the image come from its build. A ``NUXT_SESSION_DRIVER`` value in the container environment does not change them. With the ``upstash`` driver, set ``UPSTASH_REDIS_REST_URL`` and ``UPSTASH_REDIS_REST_TOKEN`` in the container environment, because the driver reads them when the server starts.

Example Docker Compose Stack
----------------------------

The ``deployment/on-premises/infrastructure`` directory of the sample storefront application contains an example stack for your own server: nginx in front of the storefront, and Redis for the sessions.

.. image:: /img/headless-storefront/docker-compose-stack.png
   :alt: In the example Docker Compose stack, the browser sends its requests over HTTPS to nginx, which sets X-Forwarded-Proto, limits the rate of the /api and /auth requests, and forwards all requests to the storefront server on port 3000. nginx and the storefront server are on the public-net network. The storefront server keeps the sessions in Redis on port 6379, on the internal private-net network, so the browser cannot reach Redis. The storefront server sends the Storefront API, token, Session Transfer, fragment, and proxied requests to OroCommerce, and the browser connects to OroCommerce directly for the sign-in, the sign-out, the consume URL, checkout, and images.

To run it locally, follow these steps in this directory:

#. Create the configuration files. The script creates ``.env.storefront`` with a random CSRF secret, the ``redis/users.acl`` file with random Redis passwords, and a self-signed certificate for ``storefront.localhost``. It does not overwrite existing files. Keep these files out of version control, because they contain secrets:

   .. code-block:: bash

      ./setup.sh

#. Fill in the values marked ``<...>`` in ``.env.storefront``, such as the URL of OroCommerce and the client credentials of the headless application.

#. Build the image with the ``redis`` driver and the Redis connection of the stack. The script reads the ``.npmrc`` file from the ``ORO_NPMRC`` variable, or the ``.npmrc`` file of the application:

   .. code-block:: bash

      ./build-image.sh

#. Start the stack, and check that all three services are ``running`` and ``healthy``:

   .. code-block:: bash

      docker compose up -d
      docker compose ps

#. Open ``https://storefront.localhost:8443/``. To check the services, the network isolation, the Redis access, and the HTTP responses of the stack, run ``./check.sh``.

The stack is an example. To run it on a server, set your host name and certificate in ``nginx/default.conf``, publish ports 80 and 443 in ``compose.yaml``, and set ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI`` in ``.env.storefront`` to the callback URL on your host. Also check the URLs of the headless application, the renewal of the certificate, the network access to Redis, and the logging and monitoring of the services (see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`).

The nginx configuration of the example sets the ``X-Forwarded-Proto`` header, limits the rate of the ``/api`` and ``/auth`` requests, and adds security headers. The storefront container checks its health with the ``/health`` endpoint.

.. include:: /include/include-links-dev.rst
   :start-after: begin
