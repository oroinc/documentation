:title: orocommerce-development Plugin for Implementing OroCommerce Changes

.. meta::
   :description: Learn how the orocommerce-development plugin implements backend and frontend OroCommerce changes with Oro's rules for each layer.

.. _ai-development-platform--reference--plugins--orocommerce-development:

orocommerce-development
=======================

``orocommerce-development`` is an AI Development Platform plugin that implements and changes OroCommerce code, backend and frontend, with Oro's rules for each layer.

When to Use It
--------------

Use the plugin in the following cases:

* A planned change needs implementing.
* A change spans the backend and the frontend.
* A design plan from ``orocommerce-discovery`` needs building.

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-development@ai-dev-platform
   /reload-plugins

The plugin depends on ``orocommerce-foundation`` and ``orocommerce-discovery``. The marketplace installs them with it.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-development:develop``", "Implements or modifies OroCommerce code across layers. The skill routes the work by the path of the files that it changes."

The ``develop`` skill decides the area from the target files and reads only the rules for that area:

* **Backend** --- Symfony services, event listeners, Doctrine entities and migrations, message queue processors, console commands, integrations, and system configuration.
* **Frontend** --- Twig, JavaScript, SCSS and theme variables, layout XML, and datagrids.
* **Full stack** --- Both rule sets. The skill builds and validates the backend before the frontend that uses it.
* **Core areas of the Oro monorepo** --- Files under ``npm-package/nuxt-storefront/`` or ``npm-package/commerce-ui/`` follow the Nuxt and Vue rules. Files under ``frontend/field-sales/`` follow the Field Sales React rules. These rules replace the Twig and Backbone rules.

The routing depends on the path only. The ``/orocommerce-foundation:setup`` skill scaffolds the conventions file of an area, such as ``CLAUDE_nuxt_storefront.md``. The ``develop`` skill reads the commands and the application URL of the area from this file.

When a change adds or edits a test, ``develop`` also reads the PHPUnit or Behat rules. Given a ``design-plan.json`` file, the skill writes each token through its recorded theme-variable binding. It builds the components that the plan specifies and does not hardcode values.

Where You Decide
----------------

The ``develop`` skill edits files in your working tree. It has no commit or push step. It asks before it adds a kind of test that the project has no examples of.

Review the change with ``orocommerce-review`` before it merges.

Related
-------

* :ref:`orocommerce-review <ai-development-platform--reference--plugins--orocommerce-review>`
* :ref:`orocommerce-orchestrator <ai-development-platform--reference--plugins--orocommerce-orchestrator>` --- Its coder role runs ``develop`` once for each task.
