:title: orocommerce-workspace Plugin for the AI Development Platform

.. meta::
   :description: Learn how the orocommerce-workspace plugin gives Claude the skills to set up and run Oro applications on the AI Development Platform.

.. _ai-development-platform--reference--plugins--orocommerce-workspace:

orocommerce-workspace
=====================

``orocommerce-workspace`` is a plugin of the AI Development Platform that contains the skills Claude uses to set up and run Oro applications on the platform. The skills cover the following areas:

* Repositories and workspaces
* The services that each application needs
* Installation and running of applications
* Database snapshots
* Tests
* The commands, paths, and runtimes behind these areas

Most skills run a ``just`` recipe of the platform. Three skills run ``bin/console`` or ``psql`` directly, with the PHP binary and the connection that the platform resolves. These skills are ``build-assets``, ``run-migrations``, and ``query-database``.

When to Use It
--------------

You rarely call the skills of the plugin by name. Ask Claude in plain words, such as "install the application" or "run the Behat suite for this bundle". Claude picks the skill.

Where It Runs
-------------

The plugin runs only inside the AI Development Platform, where ``ws claude`` loads it. The plugin needs the recipes and the service controller of the platform. For this reason, the plugin does not work in a Claude Code session on your machine. Outside the platform, the hooks of the plugin print nothing and refuse nothing.

At the start of each session, a hook tells Claude that it runs in the container of the platform, which has no Docker socket. The hook also lists the repositories, services, and workspaces.

Before each shell command, a guardrail refuses the commands that break the rules of the platform for databases and dumps. The guardrail refuses the following commands:

* ``oro:install --drop-database``
* A raw ``drop database`` through ``psql``, or ``dropdb``
* A command that deletes, moves, or empties a dump in the dumps directory

The refusal names the recipe to use instead, such as ``just tools db --action reset|remove`` or ``just app snapshot <name> --force``. The guardrail applies in every permission mode.

To turn off the guardrail, set ``WS_GUARDRAIL=0`` in the ``env`` block of the ``~/.claude/settings.json`` file in the container. The guardrail then stays off for every session until you remove the setting.

Skills
------

.. csv-table::
   :header: "Area", "Skills"
   :widths: 30, 70

   "Commands and locations", "``discover-commands``, ``resolve-paths``, ``resolve-php``, ``resolve-node``, ``reach-app-url``"
   "Repositories and workspaces", "``manage-repositories``, ``navigate-monorepo``, ``navigate-single-app``, ``create-workspace``, ``list-workspaces``, ``locate-workspace``, ``remove-workspace``, ``open-merge-request``"
   "Services", "``look-up-services``, ``start-services``, ``read-test-mail``"
   "Application setup", "``initialize-app``, ``install-app``, ``install-dependencies``, ``render-app-config``, ``build-assets``, ``run-migrations``, ``serve-app``"
   "Running application", "``clear-cache``, ``lint-container``, ``run-consumers``, ``reindex-search``, ``query-database``, ``dump-database``"
   "Tests", "``prepare-test-env``, ``run-phpunit``, ``run-behat``"
   "Work files and versions", "``use-scratch-dir``, ``resolve-version-ref``"

Invoke each skill as ``/orocommerce-workspace:<skill>``. Claude starts any of these skills on its own when a request needs it. The :ref:`Skill Catalog <ai-development-platform--reference--skill-catalog>` has one line for each skill.

The ``lint-container`` skill checks the service container of the application after a change to services, constructors, or their configuration. The skill runs ``just bin lint-container``. It does not run a bare ``bin/console lint:container``, because the bare command stops on a Redis adapter error in an application that reads its Redis cache settings from environment variables. The recipe lints with the Redis caches off. As a result, the Redis services themselves are not checked.

Where You Decide
----------------

* ``remove-workspace`` stops every server, drops every data store of every application, and removes every worktree. The branches stay. A worktree with uncommitted changes, untracked files, or a lock keeps the whole workspace, and Claude shows you the list. The skill does not commit, stash, or discard to get past the list. It stashes or discards only when you pick that action for the workspace.
* ``open-merge-request`` first runs a dry run and shows you the branch, its target, the push, the title, and the description. The skill pushes and opens the merge request only after you agree.
* ``dump-database`` restores a dump that ``ws`` did not take only with ``--acknowledge-pii``. Give this option only with the consent of the data owner. The option confirms that the dump may contain personally identifiable information (PII).

Related
-------

* :ref:`Architecture Overview <ai-development-platform--concepts--architecture>`
* :ref:`ws Command Reference <ai-development-platform--reference--ws-commands>`
