:title: orocommerce-orchestrator Plugin for End-to-End Change Runs

.. meta::
   :description: Learn how the orocommerce-orchestrator plugin takes an OroCommerce change from a request to verified code in one run, and how to choose its modes and profiles.

.. _ai-development-platform--reference--plugins--orocommerce-orchestrator:

orocommerce-orchestrator
========================

``orocommerce-orchestrator`` is an AI Development Platform plugin that takes an OroCommerce change from a request to verified code in one run. The run has the following stages: Plan, plan review, Execute, code review, and Verify. The plugin coordinates the other plugins as its roles. It does not write, review, or verify code itself.

When to Use It
--------------

Use the plugin in the following cases:

* A ticket should go from plan to verified change, and you want to decide only at the gates.
* A ticket already has a complete plan from ``create-development-plan`` and needs building.
* The findings of a frontend audit need fixing in measured waves.

Do not use the plugin for a one-line edit. Make that change directly. To plan without building, run ``/orocommerce-discovery:create-development-plan`` on its own.

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-orchestrator@ai-dev-platform
   /reload-plugins

The plugin depends on ``orocommerce-foundation``, ``orocommerce-discovery``, ``orocommerce-development``, ``orocommerce-testing``, ``orocommerce-review``, and ``orocommerce-maintenance``. The marketplace installs them with it.

Run ``/orocommerce-foundation:setup`` in the project first. The run reads its build and test commands and its application URL from the Area facts table that ``setup`` scaffolds.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-orchestrator:run``", "Runs the whole loop for one ticket. The run survives an interruption or a context reset. Run the skill again on the same ticket, and it continues from its state file. The skill starts only when you type it. Claude does not start it on its own."
   "``/orocommerce-orchestrator:watch``", "Opens a local, read-only dashboard of the phases, gates, tasks, and subagents of a run. The dashboard shows the time, tokens, and model that each one costs. It works on a running or finished run. Start it from a second session."

Roles
-----

The orchestrator coordinates the following roles:

.. csv-table::
   :header: "Role", "Done by"
   :widths: 25, 75

   "Planner", "``/orocommerce-discovery:create-development-plan``"
   "Plan reviewers", "Security, performance, and UX reviewers that the planner dispatches at standard and full effort. Each reviewer reads the vendor source behind the plan."
   "Designer", "``/orocommerce-discovery:create-design-plan``, through the planner, for a ticket with a design source."
   "Coder", "``/orocommerce-development:develop``, with one dispatch for each task."
   "Code reviewers", "The architecture, security, and best-practices reviewers of ``orocommerce-review``, plus the frontend reviewer when the diff touches frontend files. Each blocking finding then goes to a refuter on a model that did not raise it. The refuter tries to disprove the finding."
   "Tester", "``/orocommerce-testing:test-in-browser`` and the test command of the project."
   "Preflight", "``/orocommerce-foundation:preflight``, before Plan, for a ticket with a design source or an environment prerequisite."

Modes
-----

Put mode tokens before your request and follow them with a colon. The following commands show the available forms:

.. code-block:: bash

   /orocommerce-orchestrator:run <request>
   /orocommerce-orchestrator:run standard: <request>
   /orocommerce-orchestrator:run auto: <request>
   /orocommerce-orchestrator:run quick: <request>
   /orocommerce-orchestrator:run careful: <request>

Replace ``<request>`` with the description of the work or the ticket.

.. csv-table::
   :header: "Token", "Interaction", "Effort"
   :widths: 30, 20, 50

   "None, or ``manual:``", "Manual", "Sized from the request, and you confirm it."
   "``standard:``", "Manual", "Standard, with no sizing question."
   "``auto:``", "Auto", "Sized from the request."
   "``quick:``", "Auto", "Minimal."
   "``careful:``", "Manual", "Full."

Two settings combine in a mode. You can name both, for example ``minimal manual:``.

* **Interaction** --- The default, manual, stops at the gates and asks. Auto does not ask. It records open questions as assumptions and ends blocked on a real blocker.
* **Effort** --- Effort is minimal, standard, or full. Unless you name one, the run sizes the request and recommends standard or minimal. It does not pick full on its own. Full raises the planning budgets to twice their defaults and builds tasks one at a time. Minimal skips plan review but keeps the code checks, code review, and Verify.

Two more tokens combine with any of the modes above:

* ``inherit`` --- Runs every role on the model and reasoning level of your session instead of the per-role models.
* ``profile=<name>`` --- Selects a profile for this run only. Replace ``<name>`` with the profile name.

An unknown token stops the run. The run does not read it as part of the request.

Profiles
--------

A profile names the conventions file whose Area facts the run uses.

.. csv-table::
   :header: "Profile", "Description"
   :widths: 25, 75

   "``project``", "Is the default, for any customer implementation on OroCommerce. Reads ``CLAUDE_project.md``."
   "``nuxt-storefront``", "Applies to the headless Nuxt storefront of Oro and its ``commerce-ui`` library. Reads ``CLAUDE_nuxt_storefront.md``."
   "``field-sales``", "Applies to the Field Sales progressive web application (PWA) of Oro. Reads ``CLAUDE_field_sales.md``."

The ``nuxt-storefront`` and ``field-sales`` profiles apply only inside the Oro monorepo. They apply only when you select them with ``orchestrator.profile`` in the ``.oro-ai/config.json`` file or with a ``profile=<name>`` token. A project can extend a profile with its own file under ``.oro-ai/profiles/``.

Entry Paths
-----------

A run can start in one of the following ways:

* **From a plan** --- A ticket whose plan from ``create-development-plan`` passed its gates goes straight to Execute. Every code gate remains.
* **Independent** --- A raw request runs the whole loop.
* **From an audit** --- An ``audit-frontend`` baseline becomes gated waves of fixes, closed with a re-score.

Where You Decide
----------------

* In manual mode, the run asks you to confirm its effort recommendation. It also questions you on the assumptions of the plan and asks you to confirm the plan before Execute.
* When the App URL in the Area facts is still a placeholder, a manual run asks you to fill it in. An auto run continues and reports what it could not verify.
* A blocker, a change that escapes the declared scope of the ticket, and an exhausted retry limit stop the run in every mode. An auto run ends blocked and states what is missing.
* The run commits each task locally. It does not push.

What It Produces
----------------

The plan and the ``state.json`` file of the run are under ``.oro-ai/task/<TICKET>/``, where ``<TICKET>`` is the ticket key.

On the AI Development Platform, the ``ws watch <workspace> --orchestrator`` command opens the same dashboard as ``watch``. Replace ``<workspace>`` with the name of the workspace.

Related
-------

* :ref:`Configuration <ai-development-platform--reference--configuration>` --- Describes the ``orchestrator.*`` settings.
