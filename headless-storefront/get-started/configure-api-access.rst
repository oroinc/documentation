:title: Configure API Access | OroCommerce Headless Storefront

.. meta::
   :description: Create a headless application for the Nuxt reference storefront in the OroCommerce back-office, and choose the OAuth applications and the CORS configuration for other Storefront API clients

.. _dev-doc-headless-storefront-get-started-configure-api-access:

Configure API Access
====================

The Nuxt reference storefront connects to OroCommerce as a :ref:`headless application <back-office--integrations--headless-applications>`. Other clients of the Storefront API can use OAuth applications created for customer users.

.. _dev-doc-headless-storefront-get-started-configure-api-access--headless-application:

Create a Headless Application for the Nuxt Reference Storefront
---------------------------------------------------------------

Create the headless application in the back-office under **System > Integrations > Headless Applications**, as described in :ref:`Create a Headless Application <back-office--integrations--headless-applications--create>`.

Select the **Type** and the **Website** first. A change of either field reloads the form, and a change of the **Website** clears the values entered in the other fields.

For the Nuxt reference storefront that runs locally at ``http://localhost:3000``, use the following values:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Field
     - Value
   * - **Type**
     - **General Storefront**.
   * - **Website**
     - The OroCommerce website of the storefront. OroCommerce denies the Storefront API requests of the application on other websites. If you do not select a website, the application can work with all websites.
   * - **Session Transfer Allowed**
     - Selected. The Nuxt reference storefront opens OroCommerce storefront sessions through :ref:`Session Transfer <bundle-docs-platform-oauth2-server-bundle--session-transfer>` for the embedded pages and for checkout.
   * - **Redirect URLs**
     - ``http://localhost:3000/auth/callback``. Set the same URL in the ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI`` environment variable of the storefront.
   * - **Enable Logout**
     - Selected.
   * - **Post-Logout URLs**
     - ``http://localhost:3000/``. The storefront builds the post-logout URL from the origin of the redirect URL and the path in the ``NUXT_PUBLIC_ORO_OAUTH_POST_LOGOUT_REDIRECT_PATH`` environment variable (``/`` by default).
   * - **Skip User Consent**
     - Optional. Without this option, OroCommerce shows a page after the sign-in that asks the customer user to grant the application access to their account. Select this option only for your own applications, such as your storefront.
   * - **Application URL**
     - ``http://localhost:3000``.
   * - **Checkout Return URL**
     - Optional. The **Back to shopping** link and the logo of the delegated checkout open this URL. If it is empty, they open the **Application URL**.
   * - **Order View URL**
     - ``http://localhost:3000/customer/order/view/{id}``. The order confirmation page of the checkout links to this URL.
   * - **Enable Guest Storefront API**
     - Selected. The Nuxt reference storefront sends the Storefront API requests of guests without an access token.
   * - **Enable Contact Request Form**
     - Optional. Select it to show the contact form on the **Contact Us** page of the storefront. The **Contact Request Form ID** of the saved application is the value of the ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_HASH`` environment variable.

The **Enable Guest Shopping List** and **Enable Guest Checkout** options also apply to the built-in storefront of the same website. Select them if guests must be able to create shopping lists and to check out.

After you save the application, its page shows the **Client ID** and the **Client Secret**. Copy both values for the configuration of the storefront (see :ref:`Run the Reference Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront>`).

.. warning:: OroCommerce shows the Client Secret only once, right after you create the application. If you lose it, delete the application and create a new one.

For a deployed storefront, use the URLs of the deployment instead of ``http://localhost:3000``. A headless application accepts several redirect URLs and post-logout URLs, so one application can serve both a local and a deployed storefront.

.. _dev-doc-headless-storefront-get-started-configure-api-access--other-clients:

Access for Other API Clients
----------------------------

A custom storefront can also connect as a headless application. The OAuth 2.0 client of a headless application supports only the Authorization Code grant type.

Other clients of the Storefront API, such as mobile applications, can use an :ref:`OAuth application created for a customer user <customer-user-oauth-app>`. OAuth applications for customer users support the Authorization Code, Client Credentials, and Password grant types. For the token requests and the rules for Storefront API access tokens, see :ref:`Authentication <web-services-api--authentication>` and :ref:`Storefront API <web-services-api--storefront-api>`.

The Storefront API accepts requests without an access token only for the API resources available to guests, and only when the **Enable Guest Storefront API** option is selected (see :ref:`Make Your First API Request <dev-doc-headless-storefront-get-started-first-api-request>`).

.. _dev-doc-headless-storefront-get-started-configure-api-access--cors:

Cross-Origin Requests
---------------------

A CORS configuration is needed only for Storefront API requests sent from a browser, when the page origin differs from the origin of OroCommerce. The Nuxt reference storefront sends the Storefront API requests from its server, so it does not need a CORS configuration. For the configuration of the Storefront API, see :ref:`CORS Configuration <api-cors-config>`.
