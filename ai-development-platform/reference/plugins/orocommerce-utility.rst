:title: orocommerce-utility Plugin for the AI Development Platform

.. meta::
   :description: Learn how the orocommerce-utility plugin exports a Claude Code session to a readable Markdown file.

.. _ai-development-platform--reference--plugins--orocommerce-utility:

orocommerce-utility
===================

``orocommerce-utility`` is a plugin of the AI Development Platform that exports a Claude Code session to a readable Markdown file. The plugin needs no Oro knowledge and works in any project.

When to Use It
--------------

Use the plugin in the following cases:

* You want to keep, share, or archive what happened in a session
* You work in the Claude desktop app, where the built-in ``/export`` command is unavailable

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-utility@ai-dev-platform
   /reload-plugins

The plugin has no dependencies.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-utility:export-session``", "Exports the current session, or a past session with ``--session <id>``, to Markdown. The ``--list`` option finds session IDs by title and opening prompt. The ``--out <path>`` option chooses the file. By default, the file is saved in the current directory and is named after the title or the ID of the session."

Claude starts the skill on its own when you ask to export, save, or archive a session.

What the File Contains
----------------------

The file contains the following items:

* Your prompts as blockquotes, with slash commands shown in full
* The answers of Claude as prose, in order
* Every question that Claude asked you, with its options and the answer that you picked
* Skill calls inline, and other tool calls counted for each turn
* The prompt of each subagent and its own transcript, one level deep

The file leaves out the internal thinking of Claude and the raw input and output of tools. The file is a full transcript, not a summary.
