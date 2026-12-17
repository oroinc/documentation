:title: Testing | OroCommerce Headless Storefront

.. meta::
   :description: Check the types of a storefront application based on the Nuxt reference storefront, and audit its pages with Lighthouse against score thresholds

.. _dev-doc-headless-storefront-nuxt-storefront-testing:

Testing
=======

The sample storefront application provides a TypeScript type check and Lighthouse audits of its pages. The type check finds type errors in your code and in the code of the layer. The Lighthouse audits find problems with the performance, accessibility, best practices, and SEO of the pages.

These checks do not test the behavior of your storefront. The sample storefront application does not contain a configuration for unit tests or end-to-end tests, so choose the test tools for your own code. In a Nuxt application, a common choice is `Vitest <https://vitest.dev>`__ with `@nuxt/test-utils <https://nuxt.com/docs/getting-started/testing>`__ for unit and component tests, and `Playwright <https://playwright.dev>`__ for end-to-end tests. The reference storefront layer runs its own unit tests with Vitest. These tests are not included in its npm package.

Type Check
----------

To check the types of your application, including the code of the layer, without starting a server, run the following command in the root directory of the application:

.. code-block:: bash

   pnpm typecheck

The layer sets the ``typescript.typeCheck`` option of Nuxt to ``true``, so Nuxt also checks the types during ``nuxt dev`` and ``nuxt build``. The type check uses ``vue-tsc``, which is a development dependency of the sample storefront application.

If your application uses a project-specific SDK, generate it before the type check, for example, in a CI pipeline. The ``.gitignore`` file of the sample storefront application excludes the ``.orosdk`` directory with the generated SDK, so a new checkout of the repository does not contain it (see :ref:`Generating a Project-Specific SDK <dev-doc-headless-storefront-sdk-extending>`).

Lighthouse Audits
-----------------

The ``@oroinc-enterprise/nuxt-lighthouse`` package audits the pages of a running storefront with `Lighthouse <https://developer.chrome.com/docs/lighthouse>`__. It compares the scores of the performance, accessibility, best practices, and SEO categories with their thresholds, and fails if a score is below its threshold. The sample storefront application installs it as a development dependency. The audit does not build or start the storefront.

Lighthouse starts Chrome in headless mode. It uses the Chrome or Chromium browser installed on the computer, so install one in a container or on a CI agent. If Lighthouse does not find the browser, set the ``CHROME_PATH`` variable to its executable file.

A Lighthouse score shows only the results of automated checks. For example, an accessibility score of ``100`` does not mean that the page meets all accessibility requirements.

To audit the production build locally, follow these steps:

#. Build and start the storefront:

   .. code-block:: bash

      pnpm build
      pnpm preview

#. In another terminal, run the audit in the root directory of the application:

   .. code-block:: bash

      pnpm exec nuxt-lighthouse --output=html --quiet

The storefront must be connected to OroCommerce, and the audited pages must open without errors.

The command audits the storefront at the URL in the ``LIGHTHOUSE_BASE_URL`` variable, ``http://localhost:3000`` by default. The command uses only the origin of this URL and ignores its path. For example, to audit a storefront on another port, run:

.. code-block:: bash

   LIGHTHOUSE_BASE_URL=http://localhost:3001 pnpm exec nuxt-lighthouse --output=html --quiet

The command uses only the scheme, the host, and the port of ``LIGHTHOUSE_BASE_URL``. So it cannot audit a storefront with a base path, such as ``/shop/``: each page redirects to its path under the base path, and the run fails.

The command writes the reports to the ``lighthouse-reports`` directory, and adds the HTML reports with ``--output=html``. The ``--list`` option prints the audited pages and the reason why each other route is skipped. The command passes the other options to the Lighthouse CLI.

The command exits with one of the following codes:

* ``0`` --- The audits of all pages completed, and all scores met their thresholds;
* ``1`` --- A page scored below a threshold, redirected to another path, or failed to audit;
* ``2`` --- The audit could not run, for example, because ``LIGHTHOUSE_BASE_URL`` is not available.

A CI pipeline can use these exit codes to fail a step on a low score.

By default, the command audits each page twice: with the mobile profile of Lighthouse, which simulates a slow network and CPU, and with the desktop profile. To audit with one profile only, pass ``--form-factor=mobile`` or ``--preset=desktop``. The scores depend on the build, the profile, the throttling, and the computer that runs the audit. So compare the scores only with audits of production builds with the same settings in the same environment.

Select the Pages and Thresholds
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The audit reads the ``lighthouse.config.mjs`` file of your application and of the layer, and combines them with the defaults:

* the lists, such as ``exclude`` and ``formFactors``, are joined, so you cannot remove an item of the layer or a default item. For example, ``formFactors: ['mobile']`` still audits both profiles;
* ``thresholds`` and ``params`` are merged key by key, and your values take precedence;
* your other values replace the values of the layer.

The ``lighthouse.config.mjs`` file of the sample storefront application has the following example values. Change the thresholds, the IDs, and the routes for your project:

.. code-block:: javascript
   :caption: lighthouse.config.mjs

   export default {
       thresholds: { 'performance': 50, 'accessibility': 100, 'best-practices': 85, 'seo': 85 },
       params: { id: '1', entityId: '1' },
       pinned: ['/', '/about', '/product/view/:id()'],
   };

.. list-table::
   :header-rows: 1
   :widths: 25 20 55

   * - Option
     - Default
     - Description
   * - ``thresholds``
     - None
     - The minimum score of each category, from ``0`` to ``100``.
   * - ``formFactors``
     - ``['mobile', 'desktop']``
     - The Lighthouse profiles of each audit.
   * - ``samplePerComponent``
     - ``1``
     - The maximum number of audited pages for each page component. ``0`` audits all pages.
   * - ``skipMiddleware``
     - ``['auth']``
     - Skips the pages with these named route middleware, such as the pages of signed-in customer users.
   * - ``exclude``
     - ``[]``
     - The route paths to skip. ``*`` matches one path segment, and ``**`` matches any number of segments.
   * - ``params``
     - ``{}``
     - The values of dynamic route segments. For example, ``id: '1'`` turns the ``/product/view/:id()`` route into the ``/product/view/1`` path. Use the IDs of entities of your OroCommerce application visible to guests.
   * - ``pinned``
     - ``[]``
     - The routes to audit in every run, as route patterns, such as ``/product/view/:id()``. The audit fails if a pinned route does not exist.

Several routes can use one page component, for example, the product listings defined in the menu files. The command sorts the routes and audits the first routes of each component, so every run selects the same pages. The pinned routes come first, and they are audited even if the limit of their component is reached. The ``exclude`` and ``skipMiddleware`` options also apply to the pinned routes.

The layer excludes the checkout and invoice payment pages, because these routes redirect to OroCommerce. With the ``auth`` middleware skipped by default, the audit covers mainly the pages available to guests. The audit does not sign in, so it does not show the quality of the customer account pages.

The command also reads these options from the ``oroLighthouse`` key of the ``nuxt.config.ts`` file. The layer does not add the module to the ``modules`` option, so the type check of Nuxt reports this key as an error. Set the options in ``lighthouse.config.mjs`` instead. A value in ``lighthouse.config.mjs`` replaces a single value of the ``oroLighthouse`` key, and the lists of both are combined.

Manual Checks
-------------

To check the connection to OroCommerce, the sign-in, embedded pages, and delegated checkout, follow the steps in :ref:`Check the Storefront <dev-doc-headless-storefront-get-started-run-reference-storefront--check>`.

After a customization or an upgrade, also check the following areas:

* the product listings, the search, the filters, the product page, and the prices;
* the sign-in, the sign-out, and the pages of signed-in customer users;
* the shopping lists, including the guest shopping list if it is enabled;
* the embedded pages, with their forms, grids, and styles;
* the checkout and the invoice payment, including the return to the storefront;
* your own pages, components, styles, and server routes;
* the pages on mobile and desktop screen sizes.

.. include:: /include/include-links-dev.rst
   :start-after: begin
