:title: Authentication and Sessions | OroCommerce Headless Storefront

.. meta::
   :description: Guest access, customer user sign-in and sign-out, token refresh, session storage and cookies, route rules, Session Transfer for embedded and delegated pages, and CSRF protection in a headless storefront with a storefront server

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions:

Authentication and Sessions
===========================

The Nuxt reference storefront authenticates customer users and guests with OAuth 2.0 and keeps the access tokens and refresh tokens on the storefront server. Besides its own storefront application sessions, it uses OroCommerce storefront sessions for embedded and delegated pages. This page describes these sessions, guest access, sign-in and sign-out, token refresh, session storage, route rules, Session Transfer, and CSRF protection.

For the OAuth 2.0 grant types of OroCommerce, see :ref:`Authentication <web-services-api--authentication>`. For the configuration of the OAuth 2.0 client in the back-office, see :ref:`Configure Headless Applications in the Back-Office <back-office--integrations--headless-applications>`.

Sessions and Tokens
-------------------

.. list-table::
   :header-rows: 1
   :widths: 22 26 26 26

   * - Session or credential
     - Kept by
     - Purpose
     - Lifetime in the Nuxt reference storefront
   * - Storefront application session
     - The storefront server keeps the session data. The browser keeps the session ID in a cookie.
     - Holds the OAuth 2.0 tokens of the customer user or the guest.
     - 30 days for a customer user (``NUXT_SESSION_TTL``), 48 hours for a guest (``NUXT_VISITOR_SESSION_TTL``). Each sign-in and each token refresh starts this lifetime again.
   * - OAuth 2.0 access token and refresh token
     - The storefront server, in the storefront application session.
     - Authenticate the Storefront API requests and the Session Transfer requests.
     - Set by OroCommerce. At each token refresh, OroCommerce issues a new refresh token with a full lifetime (``refresh_token_lifetime``, 30 days by default).
   * - OroCommerce storefront session for embedded pages
     - The storefront server keeps the OroCommerce session cookie.
     - Authenticates the fragment requests and the proxied requests of embedded pages.
     - The storefront server keeps the cookie for 30 minutes. The session in OroCommerce has its own lifetime.
   * - OroCommerce storefront session for delegated pages
     - The browser keeps the OroCommerce session cookie.
     - Authenticates the requests of delegated pages, such as checkout.
     - Set by OroCommerce.

A guest who opens only catalog and content pages does not have any of these sessions, because the storefront sends the Storefront API requests of these pages without an access token.

The browser does not receive the OAuth 2.0 tokens or the OroCommerce session cookie of embedded pages, with one exception: the sign-in URL of a guest has the access token of the guest (see `Customer User Sign-In`_).

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--guest-access:

Guest Access
------------

A guest can use the Storefront API in two ways:

.. list-table::
   :header-rows: 1
   :widths: 25 40 35

   * - Way
     - Description
     - Used in the Nuxt reference storefront for
   * - Without an access token
     - Possible if the **Enable Guest Storefront API** option is selected (see :ref:`Storefront API <web-services-api--storefront-api>`).
     - Product pages, product listings, and landing pages.
   * - With an access token of a customer visitor
     - The token is issued through the ``/oauth2-token/authorize-visitor`` endpoint (see :ref:`Authorization Code Grant Type <web-services-api--authentication--oauth-authorization-code>`), or through the password grant with ``guest`` as the username and the password. It represents the guest as a customer visitor, not as a signed-in customer user.
     - Guest shopping lists, embedded pages available to guests, and Session Transfer, including guest checkout.

OroCommerce stores the guest shopping list and the other data of a guest for its customer visitor, and Session Transfer needs an access token. So these features need an access token of a customer visitor.

The routes of these features have the ``guest: true`` route rule (see `Route Rules`_). For a request to such a route without a session of a customer user, the storefront server uses the existing storefront application session, or opens a guest session if the browser does not have one:

#. The storefront server sends ``GET /oauth2-token/authorize-visitor`` with the client ID and the redirect URI of the headless application. It does not follow the redirect of the response.
#. It extracts the authorization code from the ``Location`` header of the response.
#. It exchanges the authorization code for an access token and a refresh token at ``/oauth2-token`` with the authorization code grant type and the client secret.
#. It stores the tokens in a new storefront application session and sets the session cookie.

An existing guest session with an expired access token is used as is, and the token is refreshed before the next Storefront API request (see `Token Refresh`_). Concurrent requests that have the same session ID wait for one guest session in each server process. If OroCommerce refuses the visitor authorization, the route returns ``403 Forbidden``.

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--sign-in:

Customer User Sign-In
---------------------

The Nuxt reference storefront signs in customer users with the :ref:`authorization code grant type <web-services-api--authentication--oauth-authorization-code>`. It is a confidential OAuth 2.0 client: the storefront server keeps the client secret and exchanges the authorization code for the tokens. It does not use PKCE. A storefront that obtains the tokens in the browser is a public client, so it must use PKCE and must not have a client secret (see :ref:`Requests to the Storefront API <dev-doc-headless-storefront-overview-architecture-overview--api-requests>`).

The sign-in takes the following steps:

#. The browser opens ``/auth/login`` on the storefront server.
#. The storefront server generates a random ``state`` value and stores it for 10 minutes, under the ID of the storefront application session. If the browser does not have a session ID yet, the storefront server creates one.
#. The storefront server redirects the browser to ``/oauth2-token/authorize`` on OroCommerce, with the client ID, the redirect URI, ``response_type=code``, and the ``state`` value. If the browser has a guest session, the URL also has the ``visitor_access_token`` parameter with the access token of the guest. The redirect response has the ``Referrer-Policy: no-referrer`` header.
#. The customer user signs in on the OroCommerce page. OroCommerce redirects the browser to the redirect URI, ``/auth/callback``, with the authorization code and the ``state`` value.
#. The storefront server reads the stored ``state`` value and deletes it. If the ``state`` value of the request is missing or differs from the stored value, or the stored value has expired or does not exist, the callback returns ``400 Bad Request``.
#. The storefront server exchanges the authorization code for an access token and a refresh token at ``/oauth2-token``.
#. The storefront server stores the tokens in a new storefront application session with a new session ID, and deletes the previous session. The new session ID prevents session fixation. Then it redirects the browser to the path set in ``NUXT_PUBLIC_ORO_OAUTH_POST_LOGIN_REDIRECT_PATH``, ``/`` by default.

One session has one stored ``state`` value, so only the last sign-in started in a browser can complete. A second callback with the same ``state`` value returns ``400 Bad Request``, because the stored value is already deleted. The redirect URI must be one of the **Redirect URLs** of the headless application.

Guest Shopping List Transfer
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The ``visitor_access_token`` parameter identifies the customer visitor who signs in. OroCommerce then transfers the shopping list of this guest to the customer user. Because the parameter is in the URL, the access token of the guest can appear in the browser history and in the logs of OroCommerce and of the proxies between the browser and OroCommerce.

Sign-Out
--------

The Nuxt reference storefront signs out a customer user in the following steps:

#. The browser sends ``POST /api/auth/logout`` to the storefront server, with the CSRF token of the storefront (see `CSRF Protection`_).
#. The storefront server deletes the stored OroCommerce session cookie of embedded pages, deletes the storefront application session, and clears the session cookies of the browser.
#. The storefront server returns the URL of the ``/oauth2-token/logout`` endpoint of OroCommerce, with the client ID and the post-logout URL.
#. The browser opens this URL. OroCommerce ends the OroCommerce storefront session of the browser and redirects the browser to the post-logout URL.

The post-logout URL is the path set in ``NUXT_PUBLIC_ORO_OAUTH_POST_LOGOUT_REDIRECT_PATH`` on the origin of the redirect URI. The headless application must have the **Enable Logout** option and this URL in its **Post-Logout URLs**. Otherwise, OroCommerce rejects the sign-out with ``400 Bad Request``.

The storefront server deletes its copies of the credentials, but it does not revoke them in OroCommerce. The access token and the refresh token stay valid until they expire. The OroCommerce session of embedded pages is not ended in OroCommerce either. It expires there on its own.

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--token-refresh:

Token Refresh
-------------

The storefront server refreshes the access token with the refresh token. The Nuxt reference storefront uses the ``OAuthMiddleware`` of the SDK for this. Before each Storefront API request, the middleware checks whether the access token has expired or expires within ``NUXT_ORO_OAUTH_REFRESH_BUFFER_SECONDS`` (30 seconds by default). If so, it requests new tokens with the refresh token. The storefront server does not refresh the access token after a ``401 Unauthorized`` response from OroCommerce, because its ``ApiErrorMiddleware`` turns this response into an error before ``OAuthMiddleware`` can send the request again (see :ref:`Refresh and Error-Handling Middleware <dev-doc-headless-storefront-sdk-authentication--refresh-middleware>`).

After a successful refresh, the storefront server saves the new tokens in the storefront application session, and the lifetime of the session starts again.

A refresh fails when the token endpoint returns an error status or does not respond. The result depends on the operation that needs the token:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Operation
     - When the refresh fails
   * - A Storefront API request
     - The storefront server deletes the storefront application session. The request continues without an access token, so the user continues as a guest without a session. For example, the page shows the prices for guests, and the next request to a protected server route returns ``401 Unauthorized``.
   * - Session Transfer
     - The storefront server keeps the session, and the Session Transfer request returns ``401 Unauthorized``.
   * - The ``visitor_access_token`` parameter of a sign-in
     - The storefront server keeps the session, and the sign-in continues without the parameter. The shopping list of the guest is not transferred.

The storefront server deletes the session for a temporary failure too, such as a timeout of the token endpoint.

Concurrent requests of one session share one refresh in each server process. Before a refresh, the middleware reads the session again from the session storage. If another server process has already saved new tokens, the middleware uses them. The storefront server does not lock the session between server processes, so two processes can still send a refresh request for the same session at the same time.

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--storage:

Session Storage and Cookies
---------------------------

The ``NUXT_SESSION_DRIVER`` variable selects the storage driver of the storefront server. The build reads this variable, so set it when the build runs (see :ref:`Build-Time Settings <dev-doc-headless-storefront-architecture-deployment--build-time>`):

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Driver
     - Use
   * - ``memory``
     - The default driver. Keeps the data in the memory of the server process, so the data is lost when the process restarts and is not shared between processes. Use it for local development with one server process.
   * - ``redis``
     - Keeps the data on a Redis server shared by all server processes and instances.
   * - ``upstash``
     - Keeps the data in an Upstash Redis database and connects to it over HTTPS.

For a deployment with several server processes or instances, use ``redis`` or ``upstash`` (see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`). The storage contains access tokens, refresh tokens, and OroCommerce session cookies, so restrict the access to the storage server and protect the connection to it.

The storefront server keeps the following data in storage locations that use this driver:

.. list-table::
   :header-rows: 1
   :widths: 25 45 30

   * - Storage
     - Data
     - Lifetime
   * - ``oro:sessions``
     - The storefront application sessions with the OAuth 2.0 tokens of customer users and guests.
     - ``NUXT_SESSION_TTL`` for customer users (30 days by default) and ``NUXT_VISITOR_SESSION_TTL`` for guests (48 hours by default).
   * - ``oro:login-state``
     - The ``state`` value of the sign-in that is in progress.
     - 10 minutes after the sign-in starts. The callback deletes the value.
   * - ``oro:embedded-session``
     - The OroCommerce session cookies of embedded pages (see `Session Transfer for Embedded Pages`_).
     - 30 minutes after the storefront server stores the cookie. Reading the cookie does not extend this lifetime.

The browser receives the following cookies:

.. list-table::
   :header-rows: 1
   :widths: 25 35 40

   * - Cookie
     - Purpose
     - Attributes
   * - ``oro_session``
     - The ID of the storefront application session.
     - Signed, ``HttpOnly``, ``SameSite=Lax`` by default.
   * - ``oro_authenticated``
     - The expiration time of the session of a customer user. The client-side code reads it to show the signed-in state. It is set only for customer users.
     - Readable by the client-side code, so it is not an authentication check (see `Route Rules`_).

The signature of ``oro_session`` is an HMAC derived from ``NUXT_CSRF_SECRET``. So a change of this secret makes the existing session cookies invalid, and all users must sign in again.

The ``NUXT_SESSION_COOKIE_SAME_SITE`` variable sets the ``SameSite`` attribute of ``oro_session`` and ``oro_authenticated`` to ``lax`` or ``none``. The ``strict`` value is rejected at startup, because it breaks the redirect from the OroCommerce sign-in page. The cookies are ``Secure`` when the request uses HTTPS or when ``SameSite`` is ``None``. So with ``none``, serve the storefront over HTTPS, because a browser does not save a ``Secure`` cookie from an HTTP page. Chrome makes an exception for ``localhost``. Behind a load balancer that terminates HTTPS, the storefront server detects HTTPS by the ``X-Forwarded-Proto`` header.

For the variables, see :ref:`Configuration <dev-doc-headless-storefront-nuxt-storefront-configuration>`.

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules:

Route Rules
-----------

The Nuxt reference storefront sets the following route rules for server routes and pages in ``nuxt.config.ts``:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Route rule
     - Effect
   * - ``guest: true``
     - For a request without a session of a customer user, the storefront server makes sure that the browser has a storefront application session (see `Guest Access`_). The Nuxt reference storefront sets it for the guest shopping list routes, the fragment routes, ``/api/auth/session-transfer``, and ``/customer/shoppinglist/update``.
   * - ``protected: true``
     - For a request without a session of a customer user, the server route returns ``401 Unauthorized``. The Nuxt reference storefront sets it for the ``/api/customerusers/**`` routes.

For example:

.. code-block:: typescript

   export default defineNuxtConfig({
       routeRules: {
           '/api/shoppinglists/**': { guest: true },
           '/api/customerusers/**': { protected: true },
       },
   });

Nitro merges the route rules of all patterns that match a path. When several rules set the same option, the value of the rule with the more specific pattern is used: an exact path takes precedence over a ``**`` pattern, and a longer ``**`` pattern takes precedence over a shorter one. So a ``protected: false`` rule makes a path inside a protected group public:

.. code-block:: typescript

   export default defineNuxtConfig({
       routeRules: {
           '/api/acme/**': { protected: true },
           '/api/acme/catalog': { protected: false },
       },
   });

The ``guest: true`` rule does not give a guest access to the features of customer users. With both rules, a guest gets a guest session, and then the route returns ``401 Unauthorized``.

The ``auth`` route middleware of a page checks only the ``oro_authenticated`` cookie and redirects a guest to the home page. The browser can change this cookie, so this middleware only controls the navigation. The server-side checks are the ``protected: true`` rule and the access checks of OroCommerce (see :ref:`Access Checks <dev-doc-headless-storefront-architecture-responsibilities--access-checks>` in Application Responsibilities).

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer:

Session Transfer
----------------

:ref:`Session Transfer <bundle-docs-platform-oauth2-server-bundle--session-transfer>` opens an OroCommerce storefront session for the customer user or the customer visitor of an access token. The storefront server sends the access token to ``/oauth2-token`` with ``session_transfer``, a grant type of OroCommerce, and the target route. OroCommerce returns a one-time Session Transfer token, valid for 60 seconds by default. A request to the consume URL with this token opens the session and redirects to the target route with the ``303 See Other`` status code. OroCommerce marks the token as consumed, so a second request with the same token fails. For the requirements of the target route, see the Session Transfer documentation.

For a customer visitor, OroCommerce opens a session of the same guest. The headless application must have the **Session Transfer Allowed** option.

The Nuxt reference storefront requests the token with the ``SessionTransferApi`` of the SDK, with a valid access token of the session. If the browser does not have a session, the request fails with ``401 Unauthorized``.

The storefront uses Session Transfer in two ways:

.. list-table::
   :header-rows: 1
   :widths: 30 35 35

   * -
     - Embedded pages
     - Delegated pages
   * - Requests the Session Transfer token
     - Storefront server
     - Storefront server
   * - Opens the consume URL
     - Storefront server
     - Browser
   * - Keeps the OroCommerce session cookie
     - Storefront server
     - Browser
   * - Sends the later requests to OroCommerce
     - Storefront server
     - Browser
   * - Pages in the Nuxt reference storefront
     - Customer account pages and shopping lists
     - Checkout and invoice payment

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-embedded:

Session Transfer for Embedded Pages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The Nuxt reference storefront takes the following steps when a fragment request or a proxied AJAX request needs an OroCommerce session:

#. The storefront server looks up the OroCommerce session cookie in the ``oro:embedded-session`` storage. The storage key is the SHA-256 hash of the current access token.
#. If the cookie is not there, the storefront server requests a Session Transfer token with the ``oro_storefront_embedded_session`` route as the target route. The consume URL uses the ``oroBaseUrl`` option of the embedded fragment module. By default, this option has the value of ``NUXT_PUBLIC_ORO_API_URI``.
#. The storefront server sends ``GET`` to the consume URL with the ``X-Oro-Embedded`` header. It does not follow the redirect and does not retry the request.
#. If OroCommerce responds with ``303 See Other``, the storefront server stores the session cookies of the response for 30 minutes.
#. The storefront server sends the fragment request or the AJAX request with the OroCommerce session cookie.

If OroCommerce responds to a fragment request with any redirect, the storefront server opens a new session once and sends the fragment request again. If OroCommerce redirects the second request too, the storefront page redirects the browser to the same path in the storefront. The proxy does not retry AJAX requests. Concurrent requests of one visitor wait for one Session Transfer in each server process.

The storage key depends on the access token. So after a sign-in or a token refresh, the next request of an embedded page does not find a cookie for the new access token and opens a new OroCommerce session. The entry of the previous access token stays in the storage until its 30 minutes end, except on sign-out, when the storefront server deletes it.

The OroCommerce session cookie of embedded pages stays on the storefront server. The browser receives only the CSRF cookie of OroCommerce, because the client-side code of the embedded pages reads it. For the name and the attributes of this cookie, see :ref:`AJAX Requests <dev-doc-headless-storefront-architecture-request-flow--embedded>` in Request Flows.

An embedded page available to guests needs an access token of a customer visitor, so the page needs the ``guest: true`` route rule. Without an access token, the fragment request returns ``403 Forbidden``.

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-delegated:

Session Transfer for Delegated Pages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The Nuxt reference storefront takes the following steps:

#. The route middleware of the storefront page, ``redirectToOro()``, sends ``POST /api/auth/session-transfer`` with the target route and its route parameters.
#. The storefront server requests a Session Transfer token and returns the consume URL. The consume URL starts with the URL set in ``NUXT_PUBLIC_ORO_STOREFRONT_URL``, including its path, or with ``NUXT_PUBLIC_ORO_API_URI`` if the variable is empty. So this URL must be available to the browsers (see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`). The response has the ``Cache-Control: no-store`` and ``Referrer-Policy: no-referrer`` headers.
#. The browser opens the consume URL. OroCommerce opens the OroCommerce storefront session of the browser and redirects the browser to the target route.

The Nuxt reference storefront uses these steps for the checkout (``oro_checkout_frontend_checkout``) and for the invoice payment (``oro_invoice_payment_frontend_invoice_payment``). The ``/api/auth/session-transfer`` route has the ``guest: true`` route rule. So for a guest, the storefront server first opens a guest session with an access token of a customer visitor, and then requests the Session Transfer token for the guest checkout. A guest session does not give access to the pages of customer users: the invoice payment page of the storefront has the ``auth`` route middleware, and OroCommerce checks the permissions of the guest on the target route.

.. warning:: The consume URL contains a one-time credential. The first browser that opens an unused consume URL gets the OroCommerce session of the customer user or the guest. Do not log, cache, or share consume URLs, and use HTTPS for the storefront and for OroCommerce.

For the rules of Session Transfer, see :ref:`Session Transfer <bundle-docs-platform-oauth2-server-bundle--session-transfer>`. For the request flow of the checkout, see :ref:`Delegated Checkout <dev-doc-headless-storefront-architecture-request-flow--delegated>`.

.. _dev-doc-headless-storefront-architecture-authentication-and-sessions--csrf:

CSRF Protection
---------------

The two applications protect different requests:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Requests
     - Protection
   * - ``POST``, ``PUT``, ``PATCH``, and ``DELETE`` requests from the browser to the storefront server, such as ``POST /api/auth/logout``
     - The storefront server sets a random secret in an ``HttpOnly`` cookie and puts a token derived from it, encrypted with ``NUXT_CSRF_SECRET``, into a ``meta`` tag of the page. The client-side code sends the token in the ``x-csrf-token`` header. The storefront server checks the token only when the ``Sec-Fetch-Site`` header of the request is ``same-site`` or ``cross-site``, and rejects a request whose token does not match the secret. It does not check requests that have ``same-origin`` or ``none`` in this header, or do not have this header. A route can turn off the check with the ``csrf: false`` route rule.
   * - AJAX requests and form submissions of embedded pages through the ``/__oro`` proxy
     - OroCommerce checks its own CSRF token. The client-side code of OroCommerce reads this token from the CSRF cookie passed by the proxy. The proxy also refuses cross-site requests.
   * - Requests of delegated pages
     - OroCommerce checks its own CSRF token, as in the built-in storefront.
   * - The sign-in callback
     - The storefront server checks the ``state`` value (see `Customer User Sign-In`_).

Related Pages
-------------

* :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>` in the Storefront JavaScript SDK section
* :ref:`Implement Authentication <dev-doc-headless-storefront-build-your-own-implement-authentication>` in a storefront of your own

.. include:: /include/include-links-dev.rst
   :start-after: begin
