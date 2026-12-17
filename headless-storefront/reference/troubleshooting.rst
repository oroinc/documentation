:title: Troubleshooting | OroCommerce Headless Storefront

.. meta::
   :description: Causes and solutions of common errors of the Nuxt reference storefront, its sign-in, sessions, embedded pages, delegated pages, and contact form, and of the SDK generation

.. _dev-doc-headless-storefront-reference-troubleshooting:

Troubleshooting
===============

This page lists the error messages of the Nuxt reference storefront and of the SDK generation, with their causes and solutions. For how the storefront handles errors and what the user sees, see :ref:`Error Handling <dev-doc-headless-storefront-architecture-error-handling>`.

The storefront server writes each error of a server route to its log in the ``[<path>] <message>`` format. For some errors of embedded pages, the browser console also shows the reason (see `Embedded Pages`_).

Storefront Server Configuration
-------------------------------

The storefront server fails with one of the following errors when a session variable has an invalid value:

``Invalid session TTL "<value>" — expected a positive integer (seconds).``
   ``NUXT_SESSION_TTL`` or ``NUXT_VISITOR_SESSION_TTL`` is not a positive whole number. Set the lifetime in seconds, or remove the variable to use the default value.

``NUXT_SESSION_COOKIE_SAME_SITE=strict breaks the OAuth callback redirect — expected 'lax' or 'none'.``
   With ``SameSite=Strict``, the browser does not send the session cookie with the redirect from the OroCommerce sign-in page, so the storefront server does not accept this value. Set ``lax``, the default value, or ``none``.

``Invalid NUXT_SESSION_COOKIE_SAME_SITE="<value>" — expected 'lax' or 'none'.``
   Set ``lax`` or ``none``.

Build Messages
--------------

``"NUXT_CSRF_SECRET" is required in production for secure CSRF protection. The CSRF module is disabled.``
   Set ``NUXT_CSRF_SECRET`` in the build environment and build the application again before you deploy it. The message means that ``NODE_ENV`` is ``production`` and ``NUXT_CSRF_SECRET`` is not set when Nuxt loads the modules, so the ``@oroinc-enterprise/nuxt-csrf`` module does not add the CSRF protection to the build (see :ref:`Build-Time Settings <dev-doc-headless-storefront-architecture-deployment--build-time>`).

A warning that starts with ``theme dump:``
   The build could not download the theme files from OroCommerce, so the build output does not contain them, and the storefront server forwards the theme file requests to OroCommerce instead. If your deployment needs the theme files in the build output, make OroCommerce available to the build environment and build again (see :ref:`Theme Files in the Build Output <dev-doc-headless-storefront-architecture-rendering-and-caching--theme-files>`).

Connection to OroCommerce
-------------------------

The server routes return ``502 Bad Gateway``, and the pages show the error page.
   The storefront server does not get a response to its Storefront API requests. Check that the ``NUXT_PUBLIC_ORO_API_URI`` URL is reachable from the storefront server, including the DNS name, the port, and the TLS certificate.

The server log has ``Localizations are failed to load from Oro Api`` or ``Oro Api returned no default localization`` after the start.
   The storefront server loads the default localization of OroCommerce once, when it starts. If the request fails, or OroCommerce does not return a default localization, the storefront server sends the Storefront API requests without the ``X-Localization-ID`` header. Check that the storefront server can reach OroCommerce and that OroCommerce has a default localization, and then restart the storefront server.

For the URLs and the network connections of a deployment, see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`.

Sign-In and Guest Access
------------------------

.. rst-class:: simple

The ``/auth/callback`` request returns ``400 Bad Request`` with ``Invalid OAuth state``.
   Start the sign-in again at ``/auth/login``. If the error repeats, check that the ``/auth/callback`` request sends the ``oro_session`` cookie, and, when the storefront server runs several processes, that the processes share the session storage.

   The storefront server stores the ``state`` value of a sign-in for 10 minutes under the ID of the storefront application session, and deletes it when the callback reads it. The callback fails in the following cases:

   * the browser does not send the ``oro_session`` cookie with the callback request, for example, because the host of ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI`` differs from the host of the storefront;
   * the sign-in took more than 10 minutes;
   * the callback URL was opened a second time;
   * the storefront server runs several processes with the ``memory`` session storage driver, and another process received the callback (see `Sessions With Several Server Processes`_).

The ``/auth/callback`` request returns ``400 Bad Request`` with ``Missing authorization code``.
   The request does not have the ``code`` query parameter. Start the sign-in at ``/auth/login``.

The ``/auth/callback`` request returns another error status with a message from OroCommerce.
   OroCommerce refused to exchange the authorization code for tokens. The message is the ``error_description`` of the OroCommerce response. Check that ``NUXT_PUBLIC_ORO_OAUTH_CLIENT_ID``, ``NUXT_ORO_OAUTH_CLIENT_SECRET``, and ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI`` match the client ID, the client secret, and one of the redirect URLs of the headless application.

The pages for guests return ``403 Forbidden`` with ``Guest session unavailable``.
   OroCommerce refused the authorization of a guest, so the storefront server could not open a guest session. The server log has an ``oro:guest`` entry with ``Visitor authorization failed (status: <status>)``, ``Visitor authorization returned no authorization code``, or ``Failed to create a guest session``. Check that ``NUXT_PUBLIC_ORO_OAUTH_CLIENT_ID``, ``NUXT_ORO_OAUTH_CLIENT_SECRET``, and ``NUXT_PUBLIC_ORO_OAUTH_REDIRECT_URI`` match the headless application.

A customer user is signed out, and the server log has ``OAuth token refresh failed``.
   The token endpoint returned an error status or did not respond, so the storefront server deleted the storefront application session. The log entry shows the token endpoint and the error. For an error status such as ``400`` or ``401``, the refresh token has probably expired or was revoked, and the customer user signs in again. For a connection error, check the connection from the storefront server to the token endpoint. The ``hadRefreshToken`` value of the entry is always ``true``. Without a refresh token, the storefront server deletes the session without this entry (see :ref:`Token Refresh <dev-doc-headless-storefront-architecture-authentication-and-sessions--token-refresh>`).

Sessions With Several Server Processes
--------------------------------------

Sign-ins fail with ``Invalid OAuth state``, or customer users are signed out at random, when the storefront server runs several processes with the ``memory`` session storage driver, such as in PM2 cluster mode. With this driver, each process keeps its own sessions, and the other processes do not find them.

To solve the problem, check the following settings:

* ``NUXT_SESSION_DRIVER`` is ``redis`` or ``upstash`` in the build environment, because ``nuxt.config.ts`` reads this variable at build time and uses the ``memory`` driver for any other value without a message;
* all processes use the same ``NUXT_CSRF_SECRET`` value, because this secret also signs the session cookie.

For details, see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`.

Embedded Pages
--------------

Fragment Requests
^^^^^^^^^^^^^^^^^

When a fragment request fails, the ``/oro-embedded-fragment/<fragment name>`` server route returns one of the status codes and messages below, and the server log has the message. For ``400`` and ``403``, the storefront shows the error page (see :ref:`Embedded Fragment Errors <dev-doc-headless-storefront-architecture-error-handling--embedded>`). For ``502``, the page shows an error message, and the browser console shows the reason in the following format:

.. code-block:: text

   [oro-embedded-fragment] Block "<fragment name>" failed: the server answered <status> <message>. The server log has the cause.

``403`` ``No Oro session available for "<fragment name>"``
   The storefront server could not open an OroCommerce storefront session. For a guest, check that the page has the ``guest: true`` route rule (see :ref:`Embedded Storefront Pages <dev-doc-headless-storefront-architecture-embedded-pages>`). Otherwise, the server log has an ``oro:session-transfer`` warning (see `Session Transfer Warnings`_).

``502`` ``Oro redirected block "<fragment name>" and would not open a new session for it``
   OroCommerce redirected the fragment request, and the storefront server could not open a new OroCommerce storefront session. The server log has an ``oro:session-transfer`` warning.

``502`` ``Oro sent block "<fragment name>" off-site, to "<URL>"``
   OroCommerce redirected the fragment request to a URL whose scheme, host, or port differs from the OroCommerce URL of the storefront. Check that ``NUXT_PUBLIC_ORO_API_URI``, or the ``oroBaseUrl`` option of the embedded fragment module, has the scheme and the host of the OroCommerce website.

``502`` ``Oro returned a non-JSON response for "<fragment name>"``
   OroCommerce responded with ``200 OK``, but the response body is not JSON. Find the source of this response, for example, a sign-in page of OroCommerce or an error page of a proxy in front of OroCommerce, in the OroCommerce log and in the logs of the proxies.

``502`` ``Embed block "<fragment name>" is not defined on its Oro page``
   The OroCommerce response does not contain this fragment. Check the definition of the fragment in OroCommerce (see :ref:`Create an Embedded Fragment <bundle-docs-commerce-storefront-embedded-bundle--embedded-fragment>`).

``502`` ``Oro returned <status> for "<fragment name>"``
   OroCommerce responded with a status code other than ``200``, ``400``, ``403``, ``404``, or a redirect. Find the request in the OroCommerce log.

``502`` ``Upstream Oro request failed for "<fragment name>"``
   The fragment request failed without a response, or OroCommerce did not respond within 30 seconds. Check the connection from the storefront server to OroCommerce.

``400`` ``Invalid embed block "<fragment name>"``
   The fragment name does not start with ``embedded_`` or contains characters other than letters, digits, and underscores. Check the ``block`` prop of the ``OroEmbeddedFragment`` component.

The server route also returns ``400``, ``403``, and ``404`` when OroCommerce responds with these status codes, for example, for an invalid route parameter or for a guest on a customer account page. The storefront then shows the error page.

Stylesheets
^^^^^^^^^^^

If the browser console shows ``its styles could not be loaded`` as the reason, open the ``/oro-embedded-fragment/styles?src=...`` URL of the page stylesheet in the browser:

* ``400`` with ``No embedded stylesheet paths requested`` means that the requested paths do not have the ``/build/<theme>/css/<file>.css`` form;
* ``502`` with ``Oro did not serve the requested embedded stylesheets`` means that OroCommerce did not return one of the stylesheets, for example, because the theme is not built.

To build the theme, run ``php bin/console oro:assets:build <theme>`` in OroCommerce.

In production, the storefront server caches the stylesheets for one hour, so a change of the theme can appear later (see :ref:`Embedded Pages <dev-doc-headless-storefront-architecture-rendering-and-caching--embedded>` in Rendering and Caching).

Forms and Actions
^^^^^^^^^^^^^^^^^

If OroCommerce rejects the AJAX requests and the form submissions of embedded pages because of the CSRF token, check the ``X-Forwarded-Proto`` header. The storefront server names the CSRF cookie of OroCommerce ``_csrf`` on an HTTP page and ``https-_csrf`` on an HTTPS page, and it reads the protocol from this header. So a load balancer that terminates HTTPS must set ``X-Forwarded-Proto: https`` (see :ref:`Deployment Architecture <dev-doc-headless-storefront-architecture-deployment>`). On the page, ``document.cookie`` must contain the cookie with the name for its protocol.

Session Transfer
----------------

Session Transfer has two stages: the storefront server requests a Session Transfer token from OroCommerce, and then the consume URL with this token is requested (see :ref:`Session Transfer <dev-doc-headless-storefront-architecture-authentication-and-sessions--session-transfer>`).

Session Transfer Warnings
^^^^^^^^^^^^^^^^^^^^^^^^^


For embedded pages, the storefront server requests the Session Transfer token and requests the consume URL itself. When it cannot open an OroCommerce storefront session, it writes one of the following warnings to its log with the ``oro:session-transfer`` tag. The first warning is about the token request, and the others are about the consume URL:

``Session transfer token refused for route "oro_storefront_embedded_session": status <status>, <message>.``
   OroCommerce refused the Session Transfer token request. Check that the headless application is active and has **Session Transfer Allowed** selected. The message of OroCommerce names other causes, such as an expired or revoked access token.

``Session transfer consume unreachable: <URL> (<cause>).``
   The storefront server could not connect to the consume URL. The cause shows the error, such as a DNS, connection, or TLS certificate error.

``Session transfer consume <URL> answered <status> (...), expected 303 with a session cookie.``
   The consume URL responded with a status other than ``303 See Other``. A redirect status can come from the web server in front of OroCommerce, for example, a redirect from HTTP to HTTPS: check that the OroCommerce URL of the storefront has the right scheme and host. For a ``4xx`` or ``5xx`` status, find the request in the OroCommerce log.

``Session transfer consume <URL> answered 303 without a session cookie.``
   The ``303 See Other`` response does not have the session cookie of OroCommerce, for example, because a proxy in front of OroCommerce removes the ``Set-Cookie`` headers.

The warnings show the consume URL without the Session Transfer token.

Delegated Pages
^^^^^^^^^^^^^^^


For a delegated page, such as checkout, the storefront server requests the Session Transfer token, and the browser requests the consume URL. Before the browser opens the delegated page, the storefront requests the consume URL from ``/api/auth/session-transfer``. If this request fails, the storefront shows the error page with the status code returned by ``/api/auth/session-transfer``:

``401``
   The storefront application session does not have a valid access token, so the storefront server cannot request a Session Transfer token.

Another status code of OroCommerce
   OroCommerce refused the Session Transfer token request. The server log has the path and the message. Check that the headless application is active and has **Session Transfer Allowed** selected.

``502``
   OroCommerce did not respond to the Session Transfer token request, or the response of ``/api/auth/session-transfer`` does not contain a consume URL.

Contact Us Page
---------------

The page fails with ``Embedded form hash or script URL is not provided``.
   The **Contact Us** page requires both ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_HASH`` and ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_SCRIPT_URL``. Set them (see :ref:`Run the Reference Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront>`).

The contact form does not appear, and the browser console shows ``Failed to load Oro Embed Form``.
   The browser could not load ``<NUXT_PUBLIC_ORO_EMBEDDED_FORM_SCRIPT_URL>/bundles/oroembeddedform/js/embed.form.js``. Set the base URL of OroCommerce in ``NUXT_PUBLIC_ORO_EMBEDDED_FORM_SCRIPT_URL``, not the URL of the script.

OroCommerce does not accept the submitted form.
   The contact request form accepts requests only from the host of the **Application URL** of the headless application. Check that this URL has the host of the storefront.

SDK Generation
--------------

The ``oro-storefront-generate-external-api`` command of the SDK package reads ``oroapi.config.mjs`` in the directory where it runs, and fails if this file does not exist. It runs ``oro-generate-api`` with its own temporary configuration file, so the Java, specification, and generation errors below also apply to it.

The ``oro-generate-api`` command reads ``oroapi.config.js``, ``oroapi.config.mjs``, or ``oroapi.config.cjs`` in the directory where it runs, and stops with the following errors. The messages below are quoted as the command prints them:

``Java is not installed or not in PATH``
   Install Java 11 or later, and add the ``java`` command to the ``PATH`` environment variable.

``The "oroapi.config" file is not found in <directory>. The supported extensions: .js, .mjs, and .cjs``
   Run the command in the directory with the configuration file.

``The option "input" in required in the "<file>" file``, and the same message for ``output``
   Add the option to the configuration file.

``The output directory "<output>" must be empty.``
   Set ``output`` to a new, empty directory. Set ``cleanOutputDir`` to ``true`` only when the files in the output directory can be deleted.

``The specification file <input> in not valid!``
   OpenAPI Generator found errors in the specification. The output above the message lists them.

``The SDK generation failed!``
   OpenAPI Generator could not generate the client. The output above the message shows the reason (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

.. include:: /include/include-links-dev.rst
   :start-after: begin
