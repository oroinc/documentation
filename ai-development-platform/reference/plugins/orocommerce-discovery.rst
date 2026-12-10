:title: orocommerce-discovery Plugin for Tickets, Plans, and Specifications

.. meta::
   :description: Learn how the orocommerce-discovery plugin turns rough input into tickets, development plans, specifications, and design plans before implementation.

.. _ai-development-platform--reference--plugins--orocommerce-discovery:

orocommerce-discovery
=====================

``orocommerce-discovery`` is an AI Development Platform plugin that turns rough input into the documents that come before implementation. These documents are tickets, development plans, specifications, and design plans. The plugin also looks up OroCommerce documentation for the other plugins, checks a draft frontend estimate for completeness, and closes out a ticket after delivery.

When to Use It
--------------

Use the plugin in the following cases:

* Rough notes, a feature idea, or a bug description need to become a ticket.
* A ticket needs requirements, acceptance criteria, and a development plan before anyone builds it.
* A design in Figma or mockups needs to become a build-ready plan.
* A frontend estimate is about to leave the team.
* A ticket is delivered, and its modules need documentation and its run artifacts need retiring.

Use ``create-ticket-requirements`` to shape the work. Use ``create-development-plan`` when the ticket is ready to plan for implementation.

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-discovery@ai-dev-platform
   /reload-plugins

The plugin depends on ``orocommerce-foundation`` and ``orocommerce-testing``. The marketplace installs them with it.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-discovery:create-ticket-requirements``", "Turns notes into a ticket that does not depend on a tracker. The ticket contains user stories, acceptance criteria, and technical notes. The skill flags what needs an answer from a product owner. It is read-only, and the ticket comes back in the session."
   "``/orocommerce-discovery:create-development-plan``", "Turns a ticket or request into requirements, acceptance criteria, and a development plan, at standard or minimal effort. At standard effort, plan reviewers read the vendor source for security, performance, and UX gaps. A ticket with a design source also gets a design plan. The skill resumes after an interruption. The orchestrator uses it as its planner."
   "``/orocommerce-discovery:create-spec``", "Writes or updates a structured, self-contained specification that AI agents can read, in the ``/spec/`` directory."
   "``/orocommerce-discovery:create-design-plan``", "Turns a design into a ``design-plan.json`` file. The file binds every token to a theme variable and lists the components and states. It also contains a quality assurance (QA) spec that ``orocommerce-testing`` runs later. The skill also writes a ``design-notes.md`` file with the reasoning."
   "``/orocommerce-discovery:check-frontend-estimate``", "Returns PASS or FAIL for a draft frontend estimate or upgrade quote. Every line needs a number or a zero with a reason. Every storefront surface names the back-office enablement and the process that it implies. The skill does not write the estimate."
   "``/orocommerce-discovery:consult``", "Looks up OroCommerce documentation and returns targeted excerpts. Other skills call it."
   "``/orocommerce-discovery:close-out-ticket``", "Writes module documentation that is checked against the source after a ticket is delivered. The skill keeps the knowledge worth keeping and removes the run artifacts that you confirm."

What It Produces
----------------

By default, the planner writes into the ``.oro-ai/task/<TICKET>/`` directory, where ``<TICKET>`` is the ticket key. If you configure ``artifacts.dir``, the planner writes into that directory instead. The planner writes the following files:

* Requirements
* Acceptance criteria
* The development plan
* One file for each task under ``plan/``
* The design plan under ``design/``

A standalone ``create-design-plan`` run writes under ``.oro-ai/design/<scope>/design/``, where ``<scope>`` is the scope of the design.

The ``close-out-ticket`` skill writes documentation in the style of the repository. It removes files only with ``git rm``.

Where You Decide
----------------

* ``create-development-plan`` has no sign-off step. Its gates are mechanical checks of coverage, budget, and executability. When you run it on its own in manual interaction, it asks you about the assumptions that no client confirmed. In auto interaction, or when the orchestrator runs it, it marks these assumptions as assumed instead. The manual mode of the orchestrator confirms the plan before anything is built.
* In its default propose mode, ``create-design-plan`` shows its token and component mappings for one approval before it finalizes the registry. Keeping a stock Oro element or removing an element from the design needs your confirmation.
* ``close-out-ticket`` asks you to confirm the module map and the classification of every file before it writes. It also asks you to confirm the exact removal list before it deletes or moves anything. If you decline the removal, the result is documentation only. The skill does not commit, push, or open a pull request. Auto mode cannot skip its confirmations.
* A design plan covers discovery only. ``orocommerce-development`` implements it, and ``orocommerce-testing`` verifies it.

Related
-------

* :ref:`orocommerce-orchestrator <ai-development-platform--reference--plugins--orocommerce-orchestrator>` --- Runs ``create-development-plan`` as its planner.
* :ref:`orocommerce-development <ai-development-platform--reference--plugins--orocommerce-development>` --- Implements a design plan.
