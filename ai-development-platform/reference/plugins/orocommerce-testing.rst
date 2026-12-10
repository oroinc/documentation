:title: orocommerce-testing Plugin for the AI Development Platform

.. meta::
   :description: Learn how the orocommerce-testing plugin checks a running OroCommerce application in a real browser and proves that a frontend refactor changed no rendering.

.. _ai-development-platform--reference--plugins--orocommerce-testing:

orocommerce-testing
===================

``orocommerce-testing`` is a plugin of the AI Development Platform that checks a running OroCommerce application in a real browser. The plugin loads pages, clicks, fills in forms, reads the console and the network, and takes screenshots. It also proves that a frontend refactor changed no rendering.

When to Use It
--------------

Use the plugin in the following cases:

* A change needs checking in the storefront or the back-office
* The quality assurance (QA) spec of a design plan needs running against the application
* A refactor must not change what users see, such as moving Sass (SCSS) styles to theme variables or increasing the version of a dependency

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-testing@ai-dev-platform
   /reload-plugins

The plugin depends on ``orocommerce-foundation``. The ``test-in-browser`` skill reads the authentication mode from the ``.oro-ai/config.json`` file. It also reads the browser sign-in section of the ``CLAUDE_project.md`` file.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-testing:test-in-browser``", "Finds the working browser tool and drives it. The skill uses ``playwright-cli`` first and installs it when it is missing. If ``playwright-cli`` cannot run, the skill uses Claude Preview. Invoke this skill before you pick a browser tool yourself."
   "``/orocommerce-testing:verify-ui-unchanged``", "Compares the compiled CSS and a Playwright screenshot baseline before and after a refactor. The skill writes both under ``.oro-ai/audit/<label>/``. It refuses to compare CSS when a project bundle under ``public/bundles`` was copied instead of symlinked, because webpack then builds stale files. Do not use this skill for intended UI changes."

Claude starts both skills on its own when a request matches them.

Design QA
---------

The ``scripts/verify-design-qa.sh`` script runs the QA spec of a ``design-plan.json`` file against the running application. The script runs the spec at each viewport and in each hover, focus, and active state. It writes a PASS, FAIL, or UNRESOLVED verdict for each row to the ``qa/design-qa-results.json`` file.

The script exits with one of the following codes:

* ``0`` --- Every row passed.
* ``1`` --- A row failed or stayed unresolved.
* ``2`` --- The script could not run.

The ``scripts/verify-pixel-fidelity.sh`` script takes a screenshot of a page or of one element. The script compares the screenshot with a design export. It reports the regions that differ for a person to classify. It does not report a percentage verdict.

Limits
------

* A missing browser tool fails fast with installation guidance.
* Under the production authentication mode, the agent does not type a password. The agent loads only a session that a person saved. A surface without a saved session is reported as UNVERIFIED, and the agent asks a person to refresh the session.
* Under the local authentication mode, the agent signs in as the declared test user. The agent signs in only on a local host, or on the ``.wip`` or ``.localhost`` domain of the application on the platform. Every other host counts as production.

Related
-------

* :ref:`orocommerce-discovery <ai-development-platform--reference--plugins--orocommerce-discovery>`, for design plans
