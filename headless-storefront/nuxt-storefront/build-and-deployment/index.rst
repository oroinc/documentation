:title: Build and Deployment | OroCommerce Headless Storefront

.. meta::
   :description: Build the Nuxt reference storefront for production and deploy it to your own server, Docker, Vercel, or Cloudflare Workers

.. _dev-doc-headless-storefront-nuxt-storefront-build-and-deployment:

Build and Deployment
====================

This section describes how to build the Nuxt reference storefront and run it on a Node.js server, in a Docker container, on Vercel, or on Cloudflare Workers. For the parts of a deployment that do not depend on the platform, such as HTTPS, load balancers, session storage, and the URLs of the headless application, see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`.

Some settings are read when the build runs, and changing them requires a new build. Check them before you choose a deployment workflow (see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`).

* :ref:`Build and Run the Storefront <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-build>` --- Create the production build, run it with Node.js or PM2, and build the Docker image.
* :ref:`Deploy to Vercel <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-vercel>` --- Build the storefront with the Vercel preset and deploy it with the Vercel CLI or from a Git repository.
* :ref:`Deploy to Cloudflare Workers <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-cloudflare>` --- Build the storefront for Cloudflare Workers and deploy it with Wrangler.
* :ref:`Connect to OroCommerce in OroCloud <dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-orocloud>` --- Allow the requests of a storefront hosted elsewhere in the web application firewall of an OroCommerce application in OroCloud.

.. toctree::
   :hidden:
   :titlesonly:
   :maxdepth: 1

   build
   vercel
   cloudflare
   orocloud
