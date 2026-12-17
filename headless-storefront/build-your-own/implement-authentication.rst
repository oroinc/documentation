:title: Implement Authentication | OroCommerce Headless Storefront

.. meta::
   :description: The server endpoints, the session storage, the token refresh, the sign-in and sign-out, the guest sessions, and Session Transfer that the storefront server of a storefront of your own implements

.. _dev-doc-headless-storefront-build-your-own-implement-authentication:

Implement Authentication
========================

The Storefront JavaScript SDK requests and refreshes the OAuth 2.0 tokens, but it does not manage sessions and does not run the whole authorization flow. This page describes the endpoints and the session handling needed on the storefront server for them, with the server code of the Nuxt reference storefront as the example. For the concepts, see :ref:`Authentication and Sessions <dev-doc-headless-storefront-architecture-authentication-and-sessions>`. For the SDK classes and functions, see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>` in the SDK section.

The storefront connects to OroCommerce as a headless application, a confidential OAuth 2.0 client. The client secret stays on the storefront server. To create the headless application, see :ref:`Configure API Access <dev-doc-headless-storefront-get-started-configure-api-access>`.

Server Endpoints
----------------

The storefront server of the Nuxt reference storefront has the following endpoints and checks for authentication. A storefront of your own needs endpoints and checks for the same tasks, at paths of your choice:

.. list-table::
   :header-rows: 1
   :widths: 25 50 25

   * - Endpoint in the reference storefront
     - Description
     - SDK
   * - ``GET /auth/login``
     - Starts the sign-in of a customer user and redirects the browser to the OroCommerce sign-in page (see `Sign-In`_).
     - ``getAuthLoginLink()``
   * - ``GET /auth/callback``
     - The redirect URI of the headless application. Checks the ``state`` value, exchanges the authorization code for the tokens, and stores them in a new session (see `Sign-In`_).
     - ``OauthApi``
   * - ``POST /api/auth/logout``
     - Deletes the session and returns the URL of the OroCommerce logout endpoint (see `Sign-Out`_).
     - ``getAuthLogoutLink()``
   * - ``POST /api/auth/session-transfer``
     - Returns a Session Transfer consume URL for a delegated page, such as checkout (see `Session Transfer`_).
     - ``SessionTransferApi``, ``OAuthMiddleware``
   * - A check of the routes that need an access token of a guest
     - Opens a guest session when the browser does not have a session (see `Guest Sessions`_).
     - ``getAuthVisitorLink()``, ``extractAuthorizationCode()``, ``OauthApi``
   * - A check of the routes for customer users
     - Returns ``401 Unauthorized`` for a request without a session of a customer user (see `Access Checks`_).
     - None

Storefront Application Session
------------------------------

The storefront server keeps the OAuth 2.0 tokens in the storefront application session. The browser receives the session ID in a cookie, but not the tokens. The only exception is the access token of a guest in the sign-in URL (see `Sign-In`_).

The Nuxt reference storefront stores the following data for each session:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Property
     - Description
   * - ``customerType``
     - ``user`` for a customer user, ``visitor`` for a guest.
   * - ``accessToken``, ``refreshToken``
     - The tokens from the token response.
   * - ``expiresAt``
     - The expiration time of the access token, in milliseconds, calculated from ``expiresIn`` of the token response. When the response does not have ``expiresIn``, the reference storefront uses 3600 seconds.
   * - ``sessionExpiresAt``
     - The end of the session lifetime: 30 days for a customer user and 48 hours for a guest by default. Each save of the session, after a sign-in or a token refresh, starts this lifetime again. The reference storefront deletes an expired session when it reads it.

``expiresAt`` tells the middleware when to refresh the access token. The session ends at ``sessionExpiresAt``, unless the storefront server saves it again before this time. Each token refresh sets a later ``sessionExpiresAt``, so the reference storefront does not limit the total lifetime of a session. If your storefront needs a maximum session lifetime, store the time of the sign-in in the session and check it when the session is read.

The session ID of the reference storefront is a random value from ``crypto.randomUUID()``. The session cookie is signed and ``HttpOnly``, and ``Secure`` on HTTPS. Its ``SameSite`` attribute is ``Lax`` by default, or ``None`` with the ``NUXT_SESSION_COOKIE_SAME_SITE`` variable. A cookie with ``SameSite=None`` is always ``Secure``. The browser must send the cookie with the redirect from the OroCommerce sign-in page to the callback, so the reference storefront rejects ``Strict`` at startup.

The session storage must be shared by all server processes and instances, and each entry expires with its session. The storage contains access tokens and refresh tokens, so restrict the access to the storage and to its backups.

The reference storefront also sets the ``oro_authenticated`` cookie for the client-side code, to show the signed-in state. This cookie is not an access check (see `Access Checks`_). For the storage locations and cookies of the reference storefront, see :ref:`Session Storage and Cookies <dev-doc-headless-storefront-architecture-authentication-and-sessions--storage>`.

Sign-In
-------

The sign-in uses the authorization code grant type. For the steps in the reference storefront, see :ref:`Customer User Sign-In <dev-doc-headless-storefront-architecture-authentication-and-sessions--sign-in>`. The endpoint that starts the sign-in does the following:

#. Creates a random ``state`` value and stores it under the session ID, for 10 minutes in the reference storefront. If the browser does not have a session ID yet, the endpoint creates one and sets the session cookie.
#. If the browser has a guest session, gets a valid access token of the guest, so that OroCommerce transfers the shopping list of the guest to the customer user. The reference storefront calls ``getValidAccessToken({ clearOnRefreshFailure: false })``, so a failed refresh does not stop the sign-in.
#. Redirects the browser to the URL from ``getAuthLoginLink()``, with the ``state`` value and the access token of the guest. The reference storefront adds the ``Referrer-Policy: no-referrer`` header to this redirect.

The callback endpoint does the following:

#. Returns ``400 Bad Request`` if the ``code`` parameter is missing.
#. Reads the stored ``state`` value and deletes it. If the ``state`` parameter is missing or differs from the stored value, or the stored value has expired, the endpoint returns ``400 Bad Request``.
#. Exchanges the authorization code for the tokens with ``oauthtokenPost()``, the client ID, the client secret, and the redirect URI (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>` in the SDK section).
#. Stores the tokens in a new session with a new session ID, and deletes the previous session. The new session ID prevents session fixation.
#. Redirects the browser to a page of the storefront.

The redirect URI must be one of the **Redirect URLs** of the headless application. The access token of the guest is part of the sign-in URL, so it can appear in the browser history and in the logs of OroCommerce and of the proxies. The ``Referrer-Policy`` header does not prevent this. If your proxies log the request URLs, remove the ``visitor_access_token`` parameter from the logged URLs.

The reference storefront reads the stored ``state`` value and then deletes it, in two storage operations. In a storefront of your own, read and delete the value in one atomic operation of the session storage, such as ``GETDEL`` in Redis, so that only one callback request can use a ``state`` value.

The callback endpoint of the reference storefront does not read the ``error`` parameter of an OAuth 2.0 error response. For such a response, it returns ``400 Bad Request`` with the ``Missing authorization code`` message.

The reference storefront does not use PKCE, and ``getAuthLoginLink()`` does not add the ``code_challenge`` parameter. OroCommerce accepts the ``code_challenge`` parameter from confidential clients too, and the token request model of the SDK has the ``codeVerifier`` property (see :ref:`Authorization Code Grant Type <web-services-api--authentication--oauth-authorization-code>`).

.. _dev-doc-headless-storefront-build-your-own-implement-authentication--guest-sessions:

Guest Sessions
--------------

A guest needs an access token of a customer visitor for a guest shopping list, for embedded pages, and for Session Transfer, including guest checkout. Catalog and content pages work without an access token if the **Enable Guest Storefront API** option is selected (see :ref:`Guest Access <dev-doc-headless-storefront-architecture-authentication-and-sessions--guest-access>`). So the reference storefront does not open a guest session for these pages.

The reference storefront opens a guest session on the routes that need an access token of a guest, when the browser does not have a session:

#. Sends a request to the URL from ``getAuthVisitorLink()`` with the ``redirect: 'manual'`` option of ``fetch``.
#. Gets the authorization code from the ``Location`` header with ``extractAuthorizationCode()``.
#. Exchanges the code for the tokens with ``oauthtokenPost()`` and stores them in a session with ``customerType`` set to ``visitor``.

For the code, see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>` in the SDK section. An existing session of a customer user or a guest is used as is. Concurrent requests with the same session ID share one guest session request in each server process. Concurrent requests without a session cookie each open their own guest session, and so do requests with the same session ID in different server processes. If OroCommerce does not return an authorization code or the tokens, the route returns ``403 Forbidden``.

Access Tokens in API Requests
-----------------------------

For each request with a session, the reference storefront creates an ``InMemoryTokenStore`` with the tokens of the session and an ``OAuthMiddleware`` object, and adds the middleware to the API objects with ``withMiddleware()``. The following example shows the callbacks that connect the middleware to the session storage, as the reference storefront uses them. ``loadSession()``, ``saveTokens()``, and ``deleteSession()`` stand for the functions of your session storage:

.. code-block:: typescript

    import { InMemoryTokenStore, OAuthMiddleware, PendingRefreshCoalescer } from '@oroinc-enterprise/storefront-json-api-sdk/middleware';
    import type { TokenData } from '@oroinc-enterprise/storefront-json-api-sdk/middleware';

    // Once for the process
    const activeRefreshes = new Map<string, Promise<TokenData | null>>();

    // For each request with a storefront application session
    export const createOAuthMiddleware = (sessionId: string, session: TokenData) => new OAuthMiddleware({
        tokenStore: new InMemoryTokenStore({
            accessToken: session.accessToken,
            refreshToken: session.refreshToken,
            expiresAt: session.expiresAt,
        }),
        tokenEndpoint: `${oroBaseUrl}/oauth2-token`,
        clientId,
        clientSecret,
        refreshCoalescer: new PendingRefreshCoalescer(activeRefreshes, sessionId),
        // Reuse the tokens if another server process has already refreshed them
        onBeforePerformRefreshTokens: async () => {
            const stored = await loadSession(sessionId);
            return stored && stored.accessToken !== session.accessToken ? stored : null;
        },
        onTokenRefreshed: async (tokens) => {
            await saveTokens(sessionId, tokens);
        },
        onTokensCleared: async () => {
            await deleteSession(sessionId);
        },
    });

A request without a session uses the API objects without the middleware, so its Storefront API requests do not have an access token.

``PendingRefreshCoalescer`` combines the refresh requests of one session only within one server process. The ``onBeforePerformRefreshTokens`` callback lets a process reuse the tokens saved by another process, but it does not prevent two processes from refreshing the same tokens at the same time.

When a refresh before a Storefront API request fails, the middleware removes the tokens and calls ``onTokensCleared``, and the request continues without an access token. A network error or a ``5xx`` response of the token endpoint also counts as a failed refresh. The reference storefront deletes the session in this callback, so the customer user continues as a guest without a session (see :ref:`Token Refresh <dev-doc-headless-storefront-architecture-authentication-and-sessions--token-refresh>`). A Storefront API request for the data of the customer user then does not have an access token, so OroCommerce does not return this data. For the refresh after a ``401 Unauthorized`` response, see :ref:`Refresh and Error-Handling Middleware <dev-doc-headless-storefront-sdk-authentication--refresh-middleware>`. For refreshes in several server processes, see :ref:`Concurrent Refresh Requests <dev-doc-headless-storefront-sdk-authentication--coalescing>`.

.. _dev-doc-headless-storefront-build-your-own-implement-authentication--sign-out:

Sign-Out
--------

The sign-out endpoint of the reference storefront is a ``POST`` endpoint with the CSRF check of the storefront (see `CSRF Protection`_). It does the following:

#. Deletes the stored OroCommerce session cookie of embedded pages and the storefront application session, and clears the session cookies.
#. Returns the URL from ``getAuthLogoutLink()``, with the post-logout URL in the ``redirectUri`` property.

The browser then opens this URL. OroCommerce ends the OroCommerce storefront session of the browser and redirects the browser to the post-logout URL. The headless application must have the **Enable Logout** option and the post-logout URL in its **Post-Logout URLs** (see :ref:`URLs of the Headless Application <dev-doc-headless-storefront-architecture-deployment--headless-app-urls>`).

The reference storefront does not revoke the access token and the refresh token in OroCommerce. They stay valid until they expire. OroCommerce does not have a token revocation endpoint: the ``/oauth2-token/logout`` endpoint signs the browser out of the OroCommerce storefront and redirects it to a post-logout URL, but it does not revoke tokens. The reference storefront also does not end the OroCommerce storefront session of embedded pages in OroCommerce: the storefront server deletes only its stored copy of the session cookie.

.. _dev-doc-headless-storefront-build-your-own-implement-authentication--session-transfer:

Session Transfer
----------------

Session Transfer opens an OroCommerce storefront session for the customer user or the guest of an access token. The storefront server requests the Session Transfer token with ``SessionTransferApi`` (see :ref:`Authentication <dev-doc-headless-storefront-sdk-authentication>` in the SDK section). The headless application must have the **Session Transfer Allowed** option.

For a delegated page, such as checkout, the Session Transfer endpoint of the reference storefront does the following:

#. Reads the target route and its route parameters from the request body, and returns ``400 Bad Request`` without a route.
#. Gets a valid access token of the session with ``getValidAccessToken({ clearOnRefreshFailure: false })``. Without a session or a valid access token, it returns ``401 Unauthorized``.
#. Calls ``createSessionTransferUrl()`` with the OroCommerce storefront URL as ``targetBaseUrl``.
#. Returns the consume URL with the ``Cache-Control: no-store`` header.

The client-side code then opens the consume URL in the browser. The endpoint needs an access token of a guest for a guest checkout, so the reference storefront opens a guest session for this endpoint (see `Guest Sessions`_).

The endpoint of the reference storefront accepts any route name and any route parameters from the browser. OroCommerce checks the target route (see :ref:`Session Transfer <bundle-docs-platform-oauth2-server-bundle--session-transfer>`), and the target page checks the permissions of the customer user or the guest. A storefront of your own can accept only the delegated pages supported by the storefront, such as the checkout, and select the target route on the server. Then the endpoint can also validate the route parameters of each page, such as the checkout ID.

The consume URL contains a one-time credential, so do not log, cache, or share it. For embedded pages, the storefront server opens the consume URL itself and keeps the session cookie (see :ref:`Session Transfer for Embedded Pages <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-embedded>`).

CSRF Protection
---------------

Protect the endpoints of the storefront server that change data or the session, such as the sign-out and Session Transfer, against cross-site request forgery. This also applies to the endpoints used with a guest session, such as the shopping list endpoints. The reference storefront checks a CSRF token in the ``x-csrf-token`` header of ``POST``, ``PUT``, ``PATCH``, and ``DELETE`` requests, so its ``GET`` endpoints must not change data, such as shopping lists. The callback endpoint is protected by the ``state`` value. For the rules of the reference storefront, see :ref:`CSRF Protection <dev-doc-headless-storefront-architecture-authentication-and-sessions--csrf>`.

Access Checks
-------------

OroCommerce checks the access token of each Storefront API request and the permissions of its customer user or guest. In addition, the storefront server checks the session before it sends a request. An endpoint for customer users only, such as the profile of the customer user, returns ``401 Unauthorized`` for a request without a session of a customer user, including a request with a guest session.

A cookie readable by the client-side code, such as ``oro_authenticated``, shows the signed-in state in the user interface. The browser can change this cookie, so the server does not use it for access checks. For the same reason, the server takes the customer user and the customer type from the storefront application session, not from the request parameters.

For the access checks of the reference storefront, see :ref:`Application Responsibilities <dev-doc-headless-storefront-architecture-responsibilities>` and :ref:`Route Rules <dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
