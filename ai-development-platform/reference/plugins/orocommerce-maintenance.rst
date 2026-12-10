:title: orocommerce-maintenance Plugin for Error and Performance Analysis

.. meta::
   :description: Learn how the orocommerce-maintenance plugin investigates errors, analyzes root causes and performance, and scores a frontend before and after a cleanup.

.. _ai-development-platform--reference--plugins--orocommerce-maintenance:

orocommerce-maintenance
=======================

``orocommerce-maintenance`` is an AI Development Platform plugin that finds out why an OroCommerce application is broken or slow. It also scores a frontend, so you can measure a cleanup before and after.

When to Use It
--------------

Use the plugin in the following cases:

* A live, reproducible error needs tracing and fixing. Use ``investigate``.
* You have log files and need to analyze a failure or slowness. Use ``analyze-root-cause`` for failures and ``analyze-performance`` for slowness.
* A frontend cleanup needs a baseline score and a re-score. Use ``audit-frontend``.

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-maintenance@ai-dev-platform
   /reload-plugins

The plugin depends on ``orocommerce-foundation``, ``orocommerce-review``, and ``orocommerce-testing``. The marketplace installs them with it.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-maintenance:investigate``", "Investigates runtime errors, Doctrine exceptions, container compilation failures, and integration and queue failures. The skill reproduces the problem, traces the cause, applies a fix, and verifies it."
   "``/orocommerce-maintenance:analyze-root-cause``", "Finds the root cause of failures in the logs that you give it. The skill separates core ownership from customization ownership and recommends fix options with their risk and effort. It does not change code."
   "``/orocommerce-maintenance:analyze-performance``", "Computes response-time statistics from the logs that you give it. The skill finds slow queries and other bottlenecks and recommends fixes. It does not fetch logs itself."
   "``/orocommerce-maintenance:audit-frontend``", "Scores the frontend from 1 to 10 on a fixed rubric. The rubric covers lint, theme variables, SCSS, Twig and layout, core overrides, JavaScript, runtime cleanliness, Lighthouse, and axe. Runtime cleanliness means console errors, uncaught exceptions, and failed requests. Two audits give a before-and-after delta."

The ``audit-frontend`` skill needs the following:

* A running application with representative content
* The Lighthouse command-line interface (CLI)
* axe-core
* ``playwright-cli``

What It Produces
----------------

The ``investigate`` skill writes ``investigation.md`` under ``.oro-ai/task/<TICKET>/``, where ``<TICKET>`` is the ticket key.

The ``audit-frontend`` skill writes the following files for each audit under ``.oro-ai/audit/<label>/``, where ``<label>`` is the label of the audit:

* ``inputs.json``
* ``scorecard.json``
* The raw Lighthouse, axe, and console results
* ``delta.json``, on a re-audit
* ``report.md``, with the reasoning

The skill copies the rubric to ``.oro-ai/audit/rubric.json`` once. For this reason, a plugin update cannot change the scale between a baseline and a re-audit.

A re-audit fails when a page shows a console error, an uncaught exception, or a failed request that the baseline did not have.

The orchestrator can take an audit as its starting point and close the run with a re-score.

Related
-------

* :ref:`orocommerce-orchestrator <ai-development-platform--reference--plugins--orocommerce-orchestrator>` --- Provides the from-audit entry path.
* :ref:`orocommerce-testing <ai-development-platform--reference--plugins--orocommerce-testing>` --- Its ``verify-ui-unchanged`` skill shares the page set of the audit.
