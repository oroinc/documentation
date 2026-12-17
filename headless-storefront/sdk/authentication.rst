:title: Authentication | OroCommerce Headless Storefront

.. meta::
   :description: OAuth 2.0 support in the Storefront JavaScript SDK: token requests, authorization URLs for customer users and guests, OAuthMiddleware with token refresh, and Session Transfer URLs

.. _dev-doc-headless-storefront-sdk-authentication:

Authentication
==============

The Storefront API uses OAuth 2.0 to authenticate requests. With the **Enable Guest Storefront API** option, guests can also access the API resources available to them without an access token (see :ref:`Storefront API <web-services-api--storefront-api>`). The Storefront JavaScript SDK provides the following classes and functions for OAuth 2.0 and Session Transfer:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Class or function
     - Purpose
   * - ``OauthApi``
     - Requests tokens from the OAuth 2.0 token endpoint of OroCommerce.
   * - ``getAuthLoginLink()``, ``getAuthVisitorLink()``, ``getAuthLogoutLink()``, ``extractAuthorizationCode()``
     - Build the authorization and logout URLs of OroCommerce, and read the authorization code from a redirect URL.
   * - ``OAuthMiddleware``
     - Adds the access token to API requests and refreshes the access token.
   * - ``TokenStore``, ``InMemoryTokenStore``
     - The interface and the in-memory implementation of the token store used by ``OAuthMiddleware``.
   * - ``SessionTransferApi``
     - Requests a Session Transfer token and builds the URL that opens an OroCommerce storefront session.

The SDK does not manage sessions and does not run the whole authorization flow. Your application starts the authorization, checks the callback, keeps the tokens for each session, and defines the operations that need an access token or a signed-in customer user. For the implementation in the Nuxt reference storefront, see :ref:`Authentication and Sessions <dev-doc-headless-storefront-architecture-authentication-and-sessions>`.

For the OAuth 2.0 grant types and the token rules of the Storefront API, see :ref:`Storefront API <web-services-api--storefront-api>` and :ref:`Authentication <web-services-api--authentication>`.

.. _dev-doc-headless-storefront-sdk-authentication--access-tokens:

Request Access Tokens
---------------------

.. important:: The examples on this page use a confidential OAuth application, as the Nuxt reference storefront does, so they must run on a server. Do not put the client secret into code that runs in the browser or in a mobile application (see :ref:`Architecture Overview <dev-doc-headless-storefront-overview-architecture-overview>`).

To request an access token, call the ``oauthtokenPost()`` method of the ``OauthApi`` class. The callback route of the Nuxt reference storefront exchanges the authorization code for the tokens of a customer user as follows:

.. code-block:: typescript

    import { Configuration, OauthApi, OauthTokenRequestModelGrantTypeEnum } from '@oroinc-enterprise/storefront-json-api-sdk';

    const oauth = new OauthApi(new Configuration({ basePath }));

    const tokenResponse = await oauth.oauthtokenPost({
        oauthTokenRequestModel: {
            grantType: OauthTokenRequestModelGrantTypeEnum.AuthorizationCode,
            clientId,
            clientSecret,
            redirectUri,
            code,
        },
    });

Before this request, the callback route compares the ``state`` parameter of the callback with the value saved when the sign-in started (see :ref:`Authorization and Logout URLs <dev-doc-headless-storefront-sdk-authentication--urls>`).

The response has the following properties:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Property
     - Description
   * - ``accessToken``
     - The access token for Storefront API requests.
   * - ``refreshToken``
     - The refresh token, when OroCommerce returns one.
   * - ``expiresIn``
     - The validity period of the access token, in seconds.
   * - ``tokenType``
     - The token type, ``Bearer``.

A storefront that runs in the browser or in a mobile application uses a public OAuth application with the PKCE extension (see :ref:`Authorization Code Grant Type <web-services-api--authentication--oauth-authorization-code>`). A public OAuth application sends the code verifier in the ``codeVerifier`` property of the token request, without a client secret. A confidential OAuth application can use PKCE in addition to its client secret.

.. _dev-doc-headless-storefront-sdk-authentication--urls:

Authorization and Logout URLs
-----------------------------

The ``@oroinc-enterprise/storefront-json-api-sdk/utils`` entry point provides the following functions for the :ref:`authorization code grant type <web-services-api--authentication--oauth-authorization-code>`:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Function
     - Returns
   * - ``getAuthLoginLink()``
     - The URL of the OroCommerce authorization page for a customer user, ``/oauth2-token/authorize`` by default, with the ``client_id``, ``redirect_uri``, and ``response_type`` parameters, and the optional ``state`` and ``visitor_access_token`` parameters.
   * - ``getAuthVisitorLink()``
     - The URL that issues an authorization code for a guest, ``/oauth2-token/authorize-visitor`` by default, with the ``client_id``, ``redirect_uri``, and ``response_type`` parameters.
   * - ``getAuthLogoutLink()``
     - The URL of the OroCommerce logout page, ``/oauth2-token/logout`` by default, with the ``client_id`` and ``post_logout_redirect_uri`` parameters.
   * - ``extractAuthorizationCode()``
     - The value of the ``code`` parameter of a URL, for example, of the ``Location`` header of a redirect response. Returns ``null`` when the URL does not contain the parameter.

The URL functions take an object with the following properties:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Property
     - Description
   * - ``clientId``
     - Required. The client ID of the OAuth application.
   * - ``redirectUri``
     - Required. The redirect URI. For ``getAuthLogoutLink()``, the URL opened after the logout, sent as ``post_logout_redirect_uri``.
   * - ``baseUrl``
     - The URL of OroCommerce. The default value is the server URL from the OpenAPI specification.
   * - ``authUrlPart``
     - The path of the page. The default values are listed in the table above.
   * - ``response_type``
     - ``getAuthLoginLink()`` and ``getAuthVisitorLink()`` only. The default value is ``code``.
   * - ``state``
     - ``getAuthLoginLink()`` only. The ``state`` parameter of the authorization request.
   * - ``visitorAccessToken``
     - ``getAuthLoginLink()`` only. The access token of a guest, sent as ``visitor_access_token``.

The functions resolve the path against ``baseUrl`` as an absolute path, so the path of ``baseUrl`` is not kept. For example, with ``baseUrl`` set to ``https://acme.example.com/shop``, ``getAuthLoginLink()`` returns ``https://acme.example.com/oauth2-token/authorize?...``. For an OroCommerce application under a subpath, set ``authUrlPart`` to the full path, such as ``/shop/oauth2-token/authorize``. The ``createSessionTransferUrl()`` method keeps the path of its base URL (see `Create Session Transfer URLs`_).

``getAuthLoginLink()`` takes the default authorization path from the ``accessCode`` OAuth 2.0 flow of the OpenAPI specification, if the specification defines it.

``getAuthLoginLink()`` adds the ``state`` value to the URL, but does not create it. ``extractAuthorizationCode()`` reads the code, but does not check the ``state`` parameter of the callback. Your application creates a random ``state`` value for each authorization request, keeps it with the session that started the request, and compares it with the ``state`` parameter of the callback. Reject the callback when the parameter is missing or does not match, and do not accept the same value twice.

``getAuthLoginLink()`` does not add the PKCE parameters to the URL. To use PKCE, create a code verifier and keep it until the token request. Create the code challenge from it with the ``S256`` method, add the ``code_challenge`` and ``code_challenge_method=S256`` parameters to the URL, and send the code verifier with the token request.

To keep the shopping list of a guest after the sign-in, pass the access token of the guest in the ``visitorAccessToken`` property of ``getAuthLoginLink()``. OroCommerce then transfers the first shopping list of the guest to the customer user.

The function adds the access token of the guest to the authorization URL as the ``visitor_access_token`` query parameter of OroCommerce, so this access token is part of the URL opened by the browser.

The login route of the Nuxt reference storefront redirects the browser to the following URL:

.. code-block:: typescript

    import { getAuthLoginLink } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const loginUrl = getAuthLoginLink({
        clientId,
        redirectUri,
        baseUrl,
        response_type: 'code',
        state,
        visitorAccessToken,
    });

.. _dev-doc-headless-storefront-sdk-authentication--guest:

Request Tokens for a Guest
--------------------------

The access token of a guest identifies the customer visitor, for example, for a guest shopping list or for Session Transfer. The Nuxt reference storefront requests the tokens of a guest from its server, without a redirect of the browser. To request the tokens in the same way on a server:

#. Send a request to the URL from ``getAuthVisitorLink()`` with the ``redirect: 'manual'`` option of ``fetch``.
#. Get the authorization code from the ``Location`` header of the response with ``extractAuthorizationCode()``.
#. Exchange the authorization code for the tokens with ``oauthtokenPost()``.

.. code-block:: typescript

    import { extractAuthorizationCode, getAuthVisitorLink } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const authorizeResponse = await fetch(
        getAuthVisitorLink({ clientId, redirectUri, baseUrl }),
        { redirect: 'manual' },
    );

    const code = extractAuthorizationCode(authorizeResponse.headers.get('location') ?? '');

    if (!code) {
        throw new Error('OroCommerce did not return an authorization code for the guest');
    }

    const tokenResponse = await oauth.oauthtokenPost({
        oauthTokenRequestModel: {
            grantType: OauthTokenRequestModelGrantTypeEnum.AuthorizationCode,
            clientId,
            clientSecret,
            redirectUri,
            code,
        },
    });

In a browser, ``fetch`` with ``redirect: 'manual'`` does not give access to the ``Location`` header, so these steps work only on a server.

Add Access Tokens to API Requests
---------------------------------

``OAuthMiddleware`` from the ``@oroinc-enterprise/storefront-json-api-sdk/middleware`` entry point adds the ``Authorization: Bearer <access token>`` header to API requests. The middleware reads the tokens from a token store:

.. code-block:: typescript

    import { Configuration, ProductsApi } from '@oroinc-enterprise/storefront-json-api-sdk';
    import { InMemoryTokenStore, OAuthMiddleware } from '@oroinc-enterprise/storefront-json-api-sdk/middleware';

    const tokenStore = new InMemoryTokenStore({
        accessToken: tokenResponse.accessToken,
        refreshToken: tokenResponse.refreshToken,
        expiresAt: tokenResponse.expiresIn !== undefined ? Date.now() + tokenResponse.expiresIn * 1000 : undefined,
    });

    const oauthMiddleware = new OAuthMiddleware({
        tokenStore,
        tokenEndpoint: 'https://acme.example.com/oauth2-token',
        clientId,
        clientSecret,
    });

    const config = new Configuration({ basePath, headers: { Accept: 'application/vnd.api+json' } });
    const productsApi = new ProductsApi(config).withMiddleware(oauthMiddleware);

    const products = await productsApi.productsGet({ pageSize: 25 });

When the token store is empty, ``OAuthMiddleware`` sends the request without the ``Authorization`` header. The middleware does not check whether an operation needs an access token. Your application defines the operations that need an access token and the operations that need a signed-in customer user.

.. _dev-doc-headless-storefront-sdk-authentication--token-store:

Token Store
^^^^^^^^^^^

The ``TokenStore`` interface has the following methods:

* ``getTokens()`` --- Returns the tokens, or ``null``.
* ``setTokens(tokens)`` --- Saves the tokens.
* ``clearTokens()`` --- Removes the tokens.

The methods are synchronous. With an asynchronous storage, such as Redis, load the tokens before you create the token store, and save the changes in the callbacks of the middleware. ``InMemoryTokenStore`` keeps the tokens in memory. Create a separate token store for each customer user or guest, and do not share one token store between the sessions of different visitors.

The Nuxt reference storefront reads the tokens from the storefront application session when a request starts, and creates an ``InMemoryTokenStore`` with them for this request. After a refresh, its ``onTokenRefreshed`` callback saves the new tokens in the session storage, and its ``onTokensCleared`` callback deletes the session.

The ``TokenData`` type of the tokens in a token store has the following properties:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Property
     - Description
   * - ``accessToken``
     - Required. The access token.
   * - ``refreshToken``
     - The refresh token. Without it, the middleware cannot refresh the access token.
   * - ``expiresAt``
     - The expiration time of the access token, in milliseconds since the Unix epoch. Calculate it from ``expiresIn``, which is in seconds, as shown in the example above. Without ``expiresAt``, the middleware does not refresh the access token before a request.
   * - ``expiresIn``, ``tokenType``
     - The values from the token response. The middleware sets them after a refresh and does not use them.

Middleware Options
^^^^^^^^^^^^^^^^^^

The ``OAuthMiddleware`` constructor takes the following options:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Option
     - Description
   * - ``tokenStore``
     - Required. The token store.
   * - ``tokenEndpoint``
     - Required. The full URL of the OAuth 2.0 token endpoint.
   * - ``clientId``
     - Required. The client ID of the OAuth application.
   * - ``clientSecret``
     - The client secret of a confidential OAuth application.
   * - ``refreshBufferSeconds``
     - The middleware refreshes the access token this number of seconds before its expiration. The default value is ``30``.
   * - ``fetchApi``
     - The ``fetch`` function for the refresh requests of the middleware. The default value is the global ``fetch`` function. The ``fetchApi`` option of the ``Configuration`` object does not apply to these requests.
   * - ``refreshCoalescer``
     - An object that shares one refresh request between several middleware objects (see :ref:`Concurrent Refresh Requests <dev-doc-headless-storefront-sdk-authentication--coalescing>`).

Callbacks
^^^^^^^^^

The middleware also accepts the following callbacks. The middleware waits for the promise of an asynchronous callback.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Callback
     - Called
   * - ``onBeforeRefresh(reason)``
     - Before a refresh, with the reason ``expiring`` or ``unauthorized``.
   * - ``onTokenRefreshed(tokens)``
     - After the middleware saves the new tokens in the token store.
   * - ``onRefreshError(error, context)``
     - When the token endpoint returns an error status or the refresh request fails. ``context`` contains ``tokenEndpoint`` and ``hadRefreshToken``.
   * - ``onTokensCleared()``
     - After the middleware removes the tokens from the token store because a refresh failed.
   * - ``onRequestAuthenticated(url, method)``
     - After the middleware adds the ``Authorization`` header to a request.
   * - ``onBeforePerformRefreshTokens()``
     - Before the middleware sends a refresh request. The callback returns ``TokenData``, or ``null`` or ``undefined`` when it does not have newer tokens. If it returns tokens that do not expire within ``refreshBufferSeconds``, the middleware saves these tokens in the token store and does not send the refresh request.

When several middleware objects share one refresh request, the middleware that sends the request calls ``onTokenRefreshed`` or ``onRefreshError``. Each middleware object calls its own ``onBeforeRefresh`` and ``onTokensCleared``.

An error thrown by ``onTokenRefreshed`` counts as a failed refresh: the middleware calls ``onRefreshError`` and then removes the tokens from the token store. An error thrown by ``onBeforeRefresh`` or ``onRequestAuthenticated`` before a request is thrown by the API method.

The middleware does not compare the tokens returned by ``onBeforePerformRefreshTokens`` with the access token rejected by a ``401`` response. So return tokens from this callback only when their access token differs from the one in the token store. The Nuxt reference storefront returns the tokens of the session only when their access token differs from the one read at the start of the request.

Get a Valid Access Token
^^^^^^^^^^^^^^^^^^^^^^^^

To get an access token without an API request, for example, for Session Transfer, call the ``getValidAccessToken()`` method of the middleware:

.. code-block:: typescript

    const accessToken = await oauthMiddleware.getValidAccessToken({ clearOnRefreshFailure: false });

The method refreshes the access token when it expires within ``refreshBufferSeconds``, and returns the access token. It returns ``null`` when the token store is empty or the refresh fails. By default, the method removes the tokens from the token store when the refresh fails. With ``{ clearOnRefreshFailure: false }``, the tokens stay in the token store, so the application can try the refresh again later. The method checks the access token only by its ``expiresAt`` value and does not send a request to OroCommerce, so it can return an access token that OroCommerce has revoked.

.. _dev-doc-headless-storefront-sdk-authentication--refresh:

Refresh Access Tokens
---------------------

``OAuthMiddleware`` refreshes the access token with the refresh token grant type in the following cases:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - When
     - Middleware action
   * - Before a request, when the access token expires within ``refreshBufferSeconds``
     - Refreshes the access token and sends the request with the new access token. The middleware checks the expiration time only when ``expiresAt`` is set.
   * - After a ``401`` response, when the token store contains a refresh token
     - Refreshes the access token and sends the request again, once, with the new access token and the ``X-OAuth-Retry: 1`` header. When the second response is ``401`` too, the middleware sees this header and does not refresh the token again.

The middleware sends the request again with the same method, URL, and body, for ``POST``, ``PATCH``, and ``DELETE`` requests too. The second request runs through all middleware again.

After a successful refresh, the middleware saves the new tokens in the token store. If the token endpoint does not return a new refresh token, the middleware keeps the previous refresh token. If the token endpoint does not return ``expires_in``, the new tokens do not have ``expiresAt``, so the middleware does not refresh them before a request.

Refresh Failures
^^^^^^^^^^^^^^^^

A refresh fails when the token store does not contain a refresh token, when the token endpoint returns an error status or does not respond, for example, after a network error, and when ``onTokenRefreshed`` throws an error. The middleware handles all these failures in the same way:

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Refresh
     - When the refresh fails
   * - Before a request
     - The middleware removes the tokens from the token store, calls ``onTokensCleared``, and sends the request without the ``Authorization`` header.
   * - After a ``401`` response
     - The middleware removes the tokens from the token store, calls ``onTokensCleared``, and the API method receives the original ``401`` response. Without a refresh token, the middleware does not start a refresh and keeps the tokens.
   * - ``getValidAccessToken()``
     - The method removes the tokens from the token store, calls ``onTokensCleared``, and returns ``null``.
   * - ``getValidAccessToken({ clearOnRefreshFailure: false })``
     - The tokens stay in the token store, and the method returns ``null``.

So after a failed refresh before a request, a request of a signed-in customer user continues as a request without an access token, and the API method does not throw an error for the failed refresh. To update the authentication state of your application, use the ``onTokensCleared`` callback.

.. _dev-doc-headless-storefront-sdk-authentication--refresh-middleware:

Refresh and Error-Handling Middleware
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``OAuthMiddleware`` sends the request again after a ``401`` response in its ``post`` method. The SDK runs the ``onError`` methods of all middleware before the ``post`` methods (see :ref:`Handle Errors in Middleware <dev-doc-headless-storefront-sdk-errors-pagination-caching--middleware-errors>`). So when an ``onError`` method throws an error for a ``401`` response, the middleware does not refresh the access token, and the request is not sent again. To use the refresh after a ``401`` response, return nothing from ``onError`` for this response.

The ``ApiErrorMiddleware`` of the Nuxt reference storefront throws an error in its ``onError`` method for every error status, ``401`` included. So the Nuxt reference storefront refreshes the access token only before a request, and does not send a request again after a ``401`` response.

.. _dev-doc-headless-storefront-sdk-authentication--coalescing:

Concurrent Refresh Requests
---------------------------

Several requests can need a refresh of the same tokens at the same time:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Requests
     - Refresh coordination
   * - Requests of the same ``OAuthMiddleware`` object
     - The middleware sends one refresh request, and all requests use its result.
   * - Requests of several ``OAuthMiddleware`` objects in one process, for example, one object for each incoming request
     - Pass a ``PendingRefreshCoalescer`` object in the ``refreshCoalescer`` option.
   * - Requests in several processes
     - The SDK does not prevent two processes from refreshing the same tokens at the same time. The ``onBeforePerformRefreshTokens`` option lets a process reuse the tokens saved by another process.

``PendingRefreshCoalescer`` keeps the pending refresh requests in a ``Map`` under a key, such as the session ID. Create the ``Map`` once for the process, and create the middleware for each request:

.. code-block:: typescript

    import { OAuthMiddleware, PendingRefreshCoalescer } from '@oroinc-enterprise/storefront-json-api-sdk/middleware';
    import type { TokenData } from '@oroinc-enterprise/storefront-json-api-sdk/middleware';

    // Once for the process
    const activeRefreshes = new Map<string, Promise<TokenData | null>>();

    // For each request associated with a session
    const oauthMiddleware = new OAuthMiddleware({
        tokenStore,
        tokenEndpoint,
        clientId,
        clientSecret,
        refreshCoalescer: new PendingRefreshCoalescer(activeRefreshes, sessionId),
        onTokenRefreshed: async (tokens) => {
            await saveTokensToSession(sessionId, tokens);
        },
    });

The key must be different for each session. The ``RefreshCoalescer`` interface keeps a promise of the refresh, so it works only within one process.

When the storefront application runs in several processes, the Nuxt reference storefront reads the session from the session storage again in the ``onBeforePerformRefreshTokens`` callback. If another process has already saved a new access token, the callback returns the new tokens, and the middleware does not send the refresh request. When two processes start a refresh at the same time, both send a refresh request with the same refresh token. The SDK does not coordinate refreshes between processes. To coordinate them, implement this coordination in your application.

.. _dev-doc-headless-storefront-sdk-authentication--session-transfer:

Create Session Transfer URLs
----------------------------

:ref:`Session Transfer <bundle-docs-platform-oauth2-server-bundle--session-transfer>` opens an OroCommerce storefront session for a customer user or a guest with an OAuth 2.0 access token. The ``SessionTransferApi`` class from the ``@oroinc-enterprise/storefront-json-api-sdk/utils`` entry point requests a Session Transfer token and builds the consume URL:

.. code-block:: typescript

    import { Configuration } from '@oroinc-enterprise/storefront-json-api-sdk';
    import { SessionTransferApi } from '@oroinc-enterprise/storefront-json-api-sdk/utils';

    const sessionTransfer = new SessionTransferApi(new Configuration({ basePath }));

    const subjectToken = await oauthMiddleware.getValidAccessToken({ clearOnRefreshFailure: false });
    if (!subjectToken) {
        throw new Error('The access token is not available');
    }

    const consumeUrl = await sessionTransfer.createSessionTransferUrl({
        clientId,
        subjectToken,
        route: 'oro_checkout_frontend_checkout',
        routeParameters: { id: checkoutId },
        targetBaseUrl: 'https://acme.example.com',
    });

The ``createSessionTransferUrl()`` method takes the following parameters:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Parameter
     - Description
   * - ``clientId``
     - The client ID of the OAuth application.
   * - ``subjectToken``
     - The access token of the customer user or the guest.
   * - ``route``
     - The name of the OroCommerce storefront route to open.
   * - ``routeParameters``
     - Optional. The parameters of the route. The default value is an empty object.
   * - ``targetBaseUrl``
     - The URL of the OroCommerce application that opens the storefront session. The path of this URL is kept, so an OroCommerce application under a subpath, such as ``https://acme.example.com/shop``, is supported. The ``basePath`` of the ``Configuration`` object is used for the token request.

All parameters except ``routeParameters`` are required. The method sends a token request with the ``session_transfer`` grant type of OroCommerce. The headless application must have the **Session Transfer Allowed** option (see :ref:`Headless Applications <back-office--integrations--headless-applications>`). The method returns the ``/oauth2/session-transfer/consume`` URL under ``targetBaseUrl``, with the Session Transfer token in the ``token`` parameter. The OroCommerce storefront session opens when the consume URL is requested:

* for a delegated page, redirect the browser to the consume URL (see :ref:`Session Transfer for Delegated Pages <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-delegated>`);
* for an embedded page, request the consume URL from the storefront server and keep the session cookie of the response (see :ref:`Session Transfer for Embedded Pages <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-embedded>`).

.. warning:: The consume URL contains a one-time credential. The first client that requests an unused consume URL, a browser or a server, gets the OroCommerce storefront session of the customer user or the guest. Do not log, cache, or share consume URLs.

The Nuxt reference storefront uses the ``oro_checkout_frontend_checkout`` route with the checkout ID to open the checkout page in OroCommerce. For the requirements for the target route, see :ref:`Session Transfer <bundle-docs-platform-oauth2-server-bundle--session-transfer>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
