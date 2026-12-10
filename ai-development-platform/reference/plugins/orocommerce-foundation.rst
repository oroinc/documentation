:title: orocommerce-foundation Plugin for Project Conventions and Preflight Checks

.. meta::
   :description: Learn how the orocommerce-foundation plugin sets up project conventions, checks whether the environment is ready, and sends plugin feedback to the maintainers.

.. _ai-development-platform--reference--plugins--orocommerce-foundation:

orocommerce-foundation
======================

``orocommerce-foundation`` is an AI Development Platform plugin that sets up the conventions of a project for the other plugins. It also checks whether your environment is ready and sends feedback on the plugins to their maintainers. Most of the other OroCommerce plugins depend on it, so it is usually installed for you.

When to Use It
--------------

Use the plugin in the following cases:

* Once for each project, before you use any other plugin.
* When an orchestrated run fails on a missing tool or an application that is down.
* When a plugin produced a wrong result and you want the maintainers to know.

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-foundation@ai-dev-platform
   /reload-plugins

The plugin has no dependencies. You rarely install it on its own, because installing ``orocommerce-orchestrator`` or any other plugin that depends on it also installs it. The ``orocommerce-utility`` and ``orocommerce-workspace`` plugins do not need it.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-foundation:setup``", "Writes the convention files of the project and a ``CLAUDE.md`` file that imports them. For Codex, it also writes an ``AGENTS.md`` file and the ``.codex/`` configuration. Run it once for each project. Run it again on the AI Development Platform to rewrite instructions that were written for the old Docker setup."
   "``/orocommerce-foundation:preflight``", "Reports which tools, application endpoints, and configuration prerequisites are available. The report ends in READY or BLOCKED. The skill is read-only and does not install, clear, rebuild, or start anything."
   "``/orocommerce-foundation:report-feedback``", "Turns the debug logs of the plugins, the run manifests, and the session transcript into a ranked report and sends it to the maintainers. The ``preview`` option only shows the report."

What Setup Writes
-----------------

The ``setup`` skill probes the repository first. It states what it found, and you confirm the result. The repository is one of the following:

* A services project, which is built on top of Oro and has code in the ``src/`` directory
* Core OroCommerce development, which has code in the ``package/`` directory

The target OroCommerce version is 7.0 unless you name another version. The version layers cover 5.1, 6.0, 6.1, and 7.0. For a core project, the skill also asks which core areas the work covers, such as the Nuxt storefront or Field Sales.

The skill writes the following files:

.. csv-table::
   :header: "File", "Description"
   :widths: 35, 65

   "``CLAUDE_base.md``", "Contains the generic conventions of Oro."
   "``CLAUDE_<type>.md``, ``CLAUDE_<version>.md``", "Contain the project-type layer and the version layer."
   "``CLAUDE_<area>.md``", "Contains one layer for each core area that you selected, with the facts of that area. An example is ``CLAUDE_nuxt_storefront.md``."
   "``CLAUDE_project.md``", "Contains the notes of your project and its Area facts table, which lists commands, the application URL, and the source of credentials. This is the only file that you edit manually. The skill does not overwrite it."
   "``CLAUDE.md``", "Imports the layers above, with ``CLAUDE_project.md`` last, so that it takes precedence."
   "``CLAUDE_debug.md``", "Contains the protocol of the debug recorder. No other file imports it."
   "``AGENTS.md``, ``.codex/config.toml``, ``.codex/agents/``", "Are written for Codex only. They contain the imported files joined into one, the settings that a Codex run needs, and the role files of the installed plugins."

The skill also adds ``.oro-ai/debug*``, ``.oro-ai/auth/``, ``CLAUDE.local.md``, and ``oro-documentation/`` to ``.gitignore``. If the tracked ignore rules of the project already exclude agent instruction files such as ``AGENTS.md`` or ``.cursorrules``, the skill also ignores the scaffolded ``CLAUDE_*.md`` files. It prints the rule that it matched. With the ``--track-scaffold`` option, the skill writes no ignore entries for the scaffolded files.

Outside the platform, a hand-written ``AGENTS.md`` file becomes ``CLAUDE_project.md``. On the AI Development Platform, the project has a ``.ws-app.yml`` file. In this case, the skill writes no tracked file. It writes the ignore entries to the ``.git/info/exclude`` file of the clone instead of ``.gitignore``. It also excludes untracked scaffolded files there. A tracked ``AGENTS.md`` file stays where it is.

You can run ``setup`` again safely. It skips existing managed files unless you pass the ``--force`` option. On a repeated run, it adds a missing Area facts table to ``CLAUDE_project.md`` and does not change the rest.

Where You Decide
----------------

* ``setup`` asks you to confirm the project shape before it writes. On a core project, it also asks you to confirm the core areas.
* On the platform, ``setup`` shows the Docker-era instructions that it wants to rewrite as a diff. It edits them only after you agree. It does not touch the files of the old installer.
* ``report-feedback`` shows you the exact issue text and the file list first. It sends nothing without your explicit yes. If you can reach the issue tracker of the maintainers, the skill files an issue. Otherwise, it uploads the same bundle as a secret gist and gives you the link to pass to your Oro contact.

Feedback the Plugins Record
---------------------------

A self-diagnostic recorder is on by default. Every skill and subagent appends the friction that it met to the ``.oro-ai/debug/`` directory in your project. Examples of friction are an instruction that it could not follow or a correction that you made. The recorder also writes one manifest for each run.

Recording does not change, block, or slow the task. Nothing leaves your machine until you run ``report-feedback`` and approve it.

To turn off the recorder for the project, set ``debug.enabled`` to ``false`` in the ``.oro-ai/config.json`` file. To turn it off for one run, start Claude Code with ``ORO_DEBUG=0``.

Related
-------

* :ref:`Configuration <ai-development-platform--reference--configuration>`
* :ref:`Customizing the AI Development Platform <ai-development-platform--reference--customizing>`
