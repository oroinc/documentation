:title: Error Handling | OroCommerce Headless Storefront

.. meta::
   :description: How the errors of Storefront API requests, embedded fragment requests, proxied AJAX requests, and Session Transfer reach the user and the server log in the Nuxt reference storefront

.. _dev-doc-headless-storefront-architecture-error-handling:

Error Handling
==============

This page describes how the Nuxt reference storefront handles errors of OroCommerce, failed connections to OroCommerce, and authentication errors. For each kind of request, it shows the original failure, the response of the storefront server, and the result for the user.

.. _dev-doc-headless-storefront-architecture-error-handling--api:

Storefront API Errors
---------------------

Errors on the Storefront Server
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

On the storefront server, the ``ApiErrorMiddleware`` of the reference storefront layer handles the errors of the SDK:

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Failure
     - Response of the server route
   * - The Storefront API returns an error response
     - An error with the same status code. The JSON body of the OroCommerce response is in the ``data`` property of the error, and Nitro includes this property in the JSON error response to the browser.
   * - The request to OroCommerce fails without a response, for example, because of a DNS error, a refused connection, a TLS error, or a timeout
     - ``502 Bad Gateway``.

The ``data`` property contains the OroCommerce response unchanged, such as the validation errors of a JSON:API error document. For an example of reading it, see :ref:`Handle API Errors <dev-doc-headless-storefront-how-to-handle-api-errors>`.

``401 Unauthorized``
^^^^^^^^^^^^^^^^^^^^

A ``401 Unauthorized`` response of a server route means that the request does not have the authentication required for the operation:

* OroCommerce rejects the access token, for example, because it was revoked;
* a server route with the ``protected: true`` route rule receives a request without a session of a customer user (see :ref:`Route Rules <dev-doc-headless-storefront-architecture-authentication-and-sessions--route-rules>`).

A ``403 Forbidden`` response means that the request is authenticated, but the customer user or the guest does not have access to the operation.

The storefront server refreshes the access token before it expires (see :ref:`Token Refresh <dev-doc-headless-storefront-architecture-authentication-and-sessions--token-refresh>`). It does not refresh the token after a ``401 Unauthorized`` response, and it keeps the storefront application session with the rejected token.

Errors in Pages and Components
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``useOroFetch()`` handles the error responses of the server routes, during server-side rendering and in the browser:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Status code
     - Result
   * - ``401 Unauthorized``
     - Removes the ``oro_authenticated`` cookie, so the page shows the signed-out state. On a page with the ``auth`` route middleware, it opens the home page.
   * - Other status codes
     - Shows the Nuxt error page with the status code and a translated message. During server-side rendering, the page response has this status code.

The message of the error page comes from the ``oro.exception.status_text.<status code>`` translation key, or from ``oro.exception.default`` if this key does not exist.

Removing the ``oro_authenticated`` cookie changes only the signed-in state shown in the browser. It does not delete the storefront application session or the tokens on the storefront server, so the next requests still send the rejected access token. The session stays until a sign-out, a new sign-in, a failed token refresh, or the end of its lifetime (see :ref:`Authentication and Sessions <dev-doc-headless-storefront-architecture-authentication-and-sessions>`).

``useOroRequest()`` handles ``401 Unauthorized`` in the same way. It does not show the error page for other errors, because a failed user action does not have to replace the whole page. The caller handles these errors. For example, if a shopping list request fails, the shopping list code shows a toast message.

A caller of ``useOroFetch()`` can pass its own ``onResponseError`` hook. The hook replaces the default handling, including the handling of ``401 Unauthorized``, so the caller must handle the authentication errors too. The error stays in the ``error`` value returned by ``useOroFetch()``.

For examples, see :ref:`Handle API Errors <dev-doc-headless-storefront-how-to-handle-api-errors>`.

Authentication Errors
---------------------

The server routes of the sign-in and of guest access return the following errors:

.. list-table::
   :header-rows: 1
   :widths: 30 25 45

   * - Request
     - Response
     - Cause
   * - Sign-in callback (``/auth/callback``)
     - ``400 Bad Request``
     - The request does not have an authorization code, or its ``state`` value is missing, differs from the stored value, or the stored value has expired or was already used.
   * - Exchange of the authorization code
     - The status code of OroCommerce
     - OroCommerce rejects the authorization code. The error message is the ``error_description`` of the OroCommerce response, if it exists. It is not translated.
   * - A request to a route with the ``guest: true`` route rule
     - ``403 Forbidden``
     - OroCommerce rejects the authorization of a guest, so the storefront server cannot open a guest session. The server log has the reason.

For a failed token refresh, see :ref:`Token Refresh <dev-doc-headless-storefront-architecture-authentication-and-sessions--token-refresh>`.

.. _dev-doc-headless-storefront-architecture-error-handling--embedded:

Embedded Fragment Errors
------------------------

Fragment Requests
^^^^^^^^^^^^^^^^^

The ``/oro-embedded-fragment/<fragment name>`` server route turns the result of the fragment request into the following responses:

.. list-table::
   :header-rows: 1
   :widths: 40 30 30

   * - Result of the fragment request
     - Response of the server route
     - Result for the user
   * - OroCommerce responds with ``400 Bad Request``, for example, for an invalid route parameter
     - ``400 Bad Request``
     - The error page with ``404``
   * - OroCommerce responds with ``403 Forbidden``, for example, for a guest on a customer account page
     - ``403 Forbidden``
     - The error page with ``403``
   * - The storefront server cannot open an OroCommerce storefront session
     - ``403 Forbidden``
     - The error page with ``403``
   * - OroCommerce responds with ``404 Not Found``, for example, for a fragment that is not configured
     - ``404 Not Found``
     - The error page with ``404``
   * - OroCommerce redirects, and the storefront server cannot open a new OroCommerce storefront session
     - ``502 Bad Gateway``
     - An error message on the page
   * - OroCommerce redirects to an OroCommerce page
     - A JSON response with the storefront path of that page in ``redirectTo``
     - The storefront opens the page at that path
   * - OroCommerce redirects to another site
     - ``502 Bad Gateway``
     - An error message on the page
   * - OroCommerce responds with another status code, or without the JSON of the fragment
     - ``502 Bad Gateway``
     - An error message on the page
   * - The request to OroCommerce fails without a response
     - ``502 Bad Gateway``
     - An error message on the page

An invalid route parameter usually comes from a storefront URL that does not match any OroCommerce record, so the storefront shows the error page with ``404``. During server-side rendering, the page response has the status code of the error page.

Before the server route handles a redirect, it opens a new OroCommerce session once and sends the fragment request again (see :ref:`Session Transfer for Embedded Pages <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer-embedded>`). It does this for any redirect, not only for an expired session.

Display Errors
^^^^^^^^^^^^^^

The error message on the page uses the ``oro.exception.default`` translation key. The browser console shows the details in the ``[oro-embedded-fragment] Block "<fragment name>" failed: <reason>.`` format.

The page shows the same error message in the following cases:

* The JavaScript runtime cannot be loaded or cannot start. The error message appears above the fragment markup, which stays on the page, but the page components of the fragment do not start.
* The stylesheets cannot be loaded. The fragment stays on the page without styles, and its page components work.

The flash messages of OroCommerce, such as success messages and errors, are part of the fragment response. The storefront passes them to the JavaScript runtime, and the runtime shows them on the page.

Proxy Errors
^^^^^^^^^^^^

The proxy of the storefront server returns the error responses of OroCommerce to the page components with their status codes and bodies. The proxy itself returns the following errors:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Status code
     - Cause
   * - ``403 Forbidden``
     - The request has the ``Sec-Fetch-Site: cross-site`` header, for both proxy paths. Or a request under ``/__oro`` needs an OroCommerce session, and the storefront server cannot open one.
   * - ``404 Not Found``
     - The path is not under ``/__oro`` or under ``/build``.
   * - ``502 Bad Gateway``
     - The request to OroCommerce fails without a response.

For the security checks of the proxy, see :ref:`Security <dev-doc-headless-storefront-architecture-embedded-pages--security>` on Embedded Storefront Pages.

Session Transfer Errors
-----------------------

Delegated Pages
^^^^^^^^^^^^^^^

For a delegated page, the route middleware of the storefront page requests the consume URL from ``/api/auth/session-transfer``:

* If the request fails, the storefront shows the error page with the status code of the failed request.
* If the response does not have a consume URL, the storefront shows the error page with ``502``.

In both cases, the storefront does not remove the ``oro_authenticated`` cookie and does not change the storefront application session. After the browser opens the consume URL, it works with OroCommerce directly, so OroCommerce handles the errors of the delegated page.

Embedded Pages
^^^^^^^^^^^^^^

If Session Transfer fails for an embedded page, the fragment request returns ``403 Forbidden``. The response is the same for every cause, including a refused token request and a connection error. The server log has a warning with the step that failed:

* the token request was refused;
* the consume URL could not be reached;
* the consume URL did not respond with ``303 See Other``;
* the ``303 See Other`` response did not have a session cookie.

The warning shows the consume URL without the token.

Error Logging
-------------

A Nitro plugin writes each error of a server route to the server log at the error level, with the request path and the error message. This includes client errors, such as ``400 Bad Request``. The Session Transfer warnings above are separate log entries. For embedded pages, the browser console also shows the details of each failed fragment.

For the solutions to common problems, see :ref:`Troubleshooting <dev-doc-headless-storefront-reference-troubleshooting>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
