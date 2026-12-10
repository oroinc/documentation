:title: Customizing the OroCommerce AI Development Platform

.. meta::
   :description: Learn how to change the behavior of the OroCommerce AI Development Platform plugins in your project without forking them.

.. _ai-development-platform--reference--customizing:

Customizing the AI Development Platform
=======================================

The AI Development Platform provides extension points that change how the plugins behave in your project without forking them. Every customization on this page survives a plugin update because you do not edit the installed plugin files.

Choose the Right Extension Point
--------------------------------

.. csv-table::
   :header: "Goal", "Use"
   :widths: 50, 50

   "Change a number or a switch, such as retries, phases, or blocking severities.", "``.oro-ai/config.json``. See :ref:`Configuration <ai-development-platform--reference--configuration>`."
   "State a rule that needs judgment, such as an exception for one folder.", "``CLAUDE_project.md`` or ``.claude/rules/*.md``."
   "Follow your own coding conventions where they differ from Oro conventions.", "``CLAUDE_project.md``. See `Conventions That Conflict`_."
   "Replace how one subagent works.", "An agent file in ``.claude/agents/``."
   "Change the stack, commands, or constraints of an orchestrator run.", "A profile overlay in ``.oro-ai/profiles/``."
   "Keep your own preferences out of the files of the team.", "``CLAUDE.local.md``."
   "Load fewer plugins.", "``workspace/plugins.exclude.local``. See :ref:`Configuration <ai-development-platform--reference--configuration>`."

Settings apply in the following order, from the lowest to the highest precedence: the built-in defaults, the ``.oro-ai/config.json`` file, and the prose files. Among the prose files, the more specific or later-loaded file takes precedence.

Conventions That Conflict
-------------------------

Put a convention that differs from an Oro convention in the ``CLAUDE_project.md`` file. ``CLAUDE.md`` imports this file last, so it takes precedence where it conflicts with an Oro convention. The ``/orocommerce-foundation:setup`` skill does not overwrite ``CLAUDE_project.md``, even with the ``--force`` option.

Write the rule with its scope and its exception. A switch in ``.oro-ai/config.json`` cannot express a scope or an exception. For example, write the following rule:

.. code-block:: text

   Treat SQL string concatenation as a blocker, except in src/legacy/**.

For a rule that applies only to some files, use a ``.claude/rules/<name>.md`` file with ``paths:`` frontmatter instead. Replace ``<name>`` with the name of the rule file.

Claude Code loads these files into the main session and into every plugin subagent. No configuration and no explicit read instruction is required.

Override a Subagent
-------------------

To override a plugin subagent, create the ``.claude/agents/<name>.md`` file in your project. Replace ``<name>`` with the name of the subagent. The file replaces the subagent because it uses the same name.

Commit the file so your team gets the same behavior.

Overlay a Profile
-----------------

A profile names the conventions file whose Area facts table provides the stack, commands, and application URL of an orchestrator run. The profile also contains the constraints that apply only to a run. The profiles of the plugin are the base, and they keep receiving updates.

To overlay a profile, add the ``.oro-ai/profiles/<name>.md`` file to your project. Replace ``<name>`` with the name of the profile:

* With the name of a bundled profile, the file is read on top of the base profile.
* With a new name, the file stands alone.

Select the profile with ``orchestrator.profile`` in ``.oro-ai/config.json``. To select it for one run only, add the ``profile=<name>`` token to the request.

The bundled profiles are ``project``, ``nuxt-storefront``, and ``field-sales``. The ``project`` profile is the default for any customer implementation on OroCommerce. The ``nuxt-storefront`` and ``field-sales`` profiles are for the monorepo of Oro.

What Not to Do
--------------

* Do not edit the installed plugin files. Use the extension points on this page, which survive an update.
* Do not put team settings in ``CLAUDE.local.md``, which git ignores. Team-shared behavior belongs in the committed ``.oro-ai/config.json`` file or in ``CLAUDE_project.md``.
* Do not edit the env files or the compose settings that ``ws`` renders. The ``ws`` command writes them again, and your edit is lost. Use the files that ``ws`` does not overwrite, which are listed in :ref:`Configuration <ai-development-platform--reference--configuration>`.
