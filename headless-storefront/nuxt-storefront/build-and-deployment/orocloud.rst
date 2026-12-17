:title: Connect to OroCommerce in OroCloud | OroCommerce Headless Storefront

.. meta::
   :description: Allow the requests of the Nuxt reference storefront in the web application firewall of an OroCommerce application that runs in OroCloud

.. _dev-doc-headless-storefront-nuxt-storefront-build-and-deployment-orocloud:

Connect to OroCommerce in OroCloud
==================================

This page describes how to connect a storefront to an OroCommerce application in OroCloud. The web application firewall (WAF) of OroCloud must allow the requests from the storefront server to OroCommerce. This configuration is the same for any hosting of the storefront server. This page does not describe how to host the storefront itself. To host the storefront server in OroCloud, contact the Oro Inc. Support Desk (see :ref:`OroCloud: Onboarding <cloud_onboarding>`).

Allow the Storefront Requests in the WAF
----------------------------------------

Besides the Storefront API and OAuth 2.0 requests, the storefront server requests the following OroCommerce paths for embedded pages:

* ``/oauth2/session-transfer/consume``, to open the OroCommerce storefront session of embedded pages;
* ``/embedded/``, for the fragments and the list of theme files;
* ``/build/``, for the theme files.

To allow these paths, follow these steps:

#. Add the paths to the ``uri`` rules of the ``access_policy`` section in the ``orocloud.yaml`` file of your OroCommerce repository:

   .. code-block:: yaml
      :caption: orocloud.yaml

      orocloud_options:
        webserver:
          access_policy:
            'uri':
              'allow':
                - '~(^/oauth2/session-transfer/consume(\?|$))'
                - '~(^/embedded/(.*))'
                - '~(^/build/(.*))'

   If the file already has an ``access_policy`` section, add the rules to it.

#. Check the file with the ``orocloud-cli config:validate`` command.

#. Wait until OroCloud applies the change. Valid changes are applied within 10 minutes or during the next deployment.

#. Check the storefront: the product pages with Storefront API data, the sign-in, the embedded pages with their forms, grids, and styles, and the checkout. A ``451`` response from OroCommerce means that the WAF has blocked the request.

.. important:: A ``uri`` rule allows all requests to the matching paths and overrides the rules for IP addresses, countries, and user agents of the ``access_policy`` section. It applies to every client, not only to the storefront server. Check these rules against the access policy of your project.

For the WAF rules, see the "OroCloud WAF Configuration" section in :ref:`Advanced Use <orocloud-maintenance-advanced-use>`.

For the configuration of the headless application and of the storefront, see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>` and :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
