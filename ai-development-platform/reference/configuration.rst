:title: Configuration Settings for the OroCommerce AI Development Platform

.. meta::
   :description: Learn which settings you can change in the OroCommerce AI Development Platform, including loaded plugins, tokens, application addresses, platform ports, and plugin behavior.

.. _ai-development-platform--reference--configuration:

Configuration
=============

The AI Development Platform configuration consists of the settings that you can change without editing the plugins or the platform. Every setting is optional. Without any setting, everything runs on its built-in defaults.

Which Plugins Load
------------------

The ``ws claude`` command loads every plugin except the plugins named in the ``workspace/plugins.exclude`` file. Write one plugin name per line.

To change the list for yourself, copy the file to ``workspace/plugins.exclude.local`` and edit the copy. When the copy exists, ``ws claude`` reads it instead of the original file. Git ignores the copy.

To load an excluded plugin, keep its name as a comment instead of deleting the line.

To load one more plugin in one session only, pass the plugin directory. On your machine, run:

.. code-block:: bash

   ws claude <workspace> -- --plugin-dir <directory>

Replace ``<workspace>`` with the name of the workspace. Replace ``<directory>`` with the path to the plugin directory.

Tokens
------

Tokens are stored in the ``~/.config/oro-ws/keys/`` folder on your machine. The ``auth.json`` file in this folder contains one entry per host:

* ``github-oauth`` for github.com
* ``gitlab-token`` for a GitLab host
* ``http-basic`` for any other host

Manage the file with the ``ws credentials`` commands.

The ``ports.json`` and ``private.json`` files in the same folder contain the extra ports and private addresses that ``ws gate`` opens.

Only the gate container mounts this folder. The gate is a proxy that adds the token of each host to requests on their way out. As a result, Claude cannot read any token.

The clients in the toolchain container contain placeholders instead of tokens:

* ``gh`` and ``glab`` use the token ``orowsproxy`` for each host that has a credential.
* Composer receives an ``auth.json`` file of the same shape, with ``orowsproxy`` as every secret.
* Git has no credential helper.

Claude can still clone, push, and call the API of a forge through the gate. Claude cannot read a token, create a new token, or send a token to any host other than the host the token belongs to.

Scope each token to the repositories that the work needs. Composer tokens from your machine reach ``auth.json`` only when you answer ``y`` at the ``ws setup`` prompt or run ``ws credentials import``.

Addresses
---------

An application address has the format ``https://<workspace>-<label>.<suffix>``. The address is in lowercase. The platform removes the dots from the label and converts underscores to hyphens.

The label is the ref that the worktree started from, unless ``ws workspace create --label`` names another label. For example, workspace ``BB-12345`` on ref ``7.0`` opens at ``https://bb-12345-70.localhost``.

When a second application shares a workspace and a label, the address of the second application adds the application name:

.. code-block:: text

   https://bb-12345-70-<application>.localhost

If that address is also taken, the platform adds the name of the repository and then the path of the application. If a name is longer than 63 characters, the address keeps the first 54 characters, followed by a dash and an 8-character hash.

The ``ws workspace list`` command prints every address.

To choose your own name, pass ``--domain <name>`` to ``ws workspace create`` or ``ws workspace install``. For example, with ``--domain shop``, the application is available at ``https://shop.localhost``. A name contains letters, digits, and hyphens. No other application may use the same name.

The platform names the databases and search indexes after the part of the address before the suffix. For this reason, this part is fixed after you install the application. To rename an installed application, run the following commands:

#. Drop the databases of the application:

   .. code-block:: bash

      ws -C <workspace> app teardown

#. Install the application again with the new name:

   .. code-block:: bash

      ws workspace install <workspace> --domain <name>

The suffix of one application can change at any time. For example, the following command moves ``shop.wip`` to ``shop.localhost``:

.. code-block:: bash

   ws -C <workspace> app initialize --domain shop.localhost

The following table compares the two suffixes:

.. csv-table::
   :header: "Aspect", ".localhost (default)", ".wip (option)"
   :widths: 20, 40, 40

   "Turn on", "No action is required.", "Set ``DOMAIN_SUFFIX=wip`` in ``workspace/docker/.env``. Applications created after the change use the new suffix. An existing application keeps its suffix until you move it with the command above."
   "Browser setting", "None.", "Proxy auto-configuration, which ``ws setup`` offers to set."
   "Browsers", "Chrome, Firefox, and Edge.", "All browsers, including Safari."
   "Port on your machine", "443, or the next free port. A port other than 443 becomes part of every address.", "7080, or the next free port."

Both suffixes listen on ``127.0.0.1`` only. When a default port, such as the PostgreSQL port 5432, is taken on your machine, ``ws setup`` moves it to the next free port. The command writes the new port to ``workspace/docker/.env``. The applications need no change.

Platform Settings
-----------------

The ``ws setup`` command writes the ``workspace/docker/.env`` file from your answers. When you run the command again, it changes only what you change and keeps any key that it does not manage.

To change a setting manually, edit the file and run ``ws recreate``. The command replaces the containers from the current settings.

The following table lists the settings that you are most likely to change:

.. csv-table::
   :header: "Key", "Default", "Description"
   :widths: 20, 20, 60

   "``DOMAIN_SUFFIX``", "``localhost``", "Sets the suffix of the domain of a new application, ``localhost`` or ``wip``. See `Addresses`_."
   "``WS_HTTPS_PORT``", "``443``", "Sets the port that provides the ``*.localhost`` names. Any other port becomes part of the URL of each application."
   "``WS_PROXY_PORT``", "``7080``", "Sets the port of the proxy that provides the ``*.wip`` names."
   "``WS_PORT_<KEY>_<PORT>``", "The port of the service itself.", "Sets the port on your machine for one service port, such as ``WS_PORT_POSTGRES18_5432``."
   "``PORT_MIN`` / ``PORT_MAX``", "``8000`` / ``8100``", "Set the range from which the web server of an application takes a free port."
   "``WATCH_PORT_MIN`` / ``WATCH_PORT_MAX``", "``8787`` / ``8796``", "Set the ports of the run dashboards, one port per running dashboard. The ``ws setup`` command does not move these ports. If a port in the range is taken, the container does not start."
   "``WEBSOCKET_PORT_MIN`` / ``WEBSOCKET_PORT_MAX``", "``17000`` / ``17030``", "Set the WebSocket ports of the browser. The ``ws setup`` command does not move these ports either."
   "``DB_PREFIX``", "``oro``", "Sets the prefix of the database and search index names of every application."
   "``WS_IDLE_PAUSE``", "``14400``", "Stops an application that is in use but unused for this many seconds, in the same way as ``ws workspace stop``. The platform keeps the data. The value ``0`` turns this feature off."
   "``WS_PRUNE_INTERVAL``", "``600``", "Sets the interval, in seconds, at which the container stops the services that no application in use needs. The platform keeps the data. The value ``0`` turns this feature off. It also turns off the stop of idle applications."
   "``GIT_USER_NAME`` / ``GIT_USER_EMAIL``", "The git identity of your machine.", "Set the committer inside the container. The ``ws setup --git-name`` and ``--git-email`` options set these values."
   "``ORO_PROFILES_DIR`` / ``ORO_CREDENTIALS_DIR``", "``~/.config/oro-ws/profiles`` / ``~/.config/oro-ws/keys``", "Set the folders of the repository profiles and of the tokens. The ``ws setup --profiles-dir`` and ``--keys-dir`` options move these folders."

Files That ws Does Not Overwrite
--------------------------------

The ``ws`` command renders the env files of an application and the compose settings of the containers. It renders them again when they change, so a manual edit in these files is lost.

Put your own values in the following files instead. The ``ws`` command adds these files last, so their values take precedence. The command does not write to these files.

.. csv-table::
   :header: "File", "Applies to", "Apply a change with"
   :widths: 30, 35, 35

   "``<repo>.env`` in the profiles folder, such as ``~/.config/oro-ws/profiles/shop.env``", "Every environment of every application of the repository, in every workspace.", "``ws -C <workspace> config env``, then ``ws -C <workspace> bin clear-cache``"
   "``<repo>.<env>.env`` in the profiles folder, such as ``shop.test.env``", "One environment, after the file above.", "``ws -C <workspace> config env --env <env>``, then ``ws -C <workspace> bin clear-cache``"
   "``workspace/docker/compose.override.yaml``", "The containers of the platform, for example, an environment variable or a mount for the toolchain container.", "``ws recreate``"

Each line of an env file is a ``KEY=value`` pair, a comment, or a blank line. If a file sets a key that ``ws`` renders, such as ``ORO_DB_URL``, your value takes precedence.

Oro 5.0 reads ``config/parameters.yml`` instead of env files, so these files do not reach a 5.0 application. The service containers, such as PostgreSQL and Elasticsearch, do not use an override file.

Claude Session Settings
-----------------------

The ``ws claude`` command does not pass an environment of its own. To set a variable for every session, add it to the ``env`` block of the ``~/.claude/settings.json`` file in the container, for example, from ``ws shell``. Claude Code gives this block to every session and to the hooks that the session runs. The block applies until you remove the variable.

.. csv-table::
   :header: "Variable", "Default", "Description"
   :widths: 25, 25, 50

   "``WS_GUARDRAIL``", "Unset. The guardrail is on.", "The value ``0`` turns off the hook that refuses ``oro:install --drop-database``, a raw ``drop database`` statement, ``dropdb``, and a command that deletes, moves, or empties a dump."
   "``WS_NODE_BINDINGS``", "Unset. The step is on.", "The value ``off`` stops ``ws tools exec`` and ``ws tools composer`` from adding the native Node packages that the lock file of an application left out for the container."

Plugin Behavior
---------------

The ``.oro-ai/config.json`` file is an optional, version-controlled file in your project. The ``/orocommerce-foundation:setup`` skill creates the ``.oro-ai/`` folder but no configuration file in it.

The file is checked against its schema. Malformed JSON is an error. An unknown key, a wrong type, or an out-of-range value is a warning.

The following example raises the retry limit per task and turns off the Verify phase:

.. code-block:: json

   {
     "orchestrator": {
       "retries": { "perTask": 4 },
       "phases": { "verify": false }
     }
   }

The following table lists the settings that most projects change:

.. csv-table::
   :header: "Key", "Default", "Description"
   :widths: 30, 20, 50

   "``orchestrator.mode``", "``manual``", "Sets the default interaction, ``manual`` or ``auto``. A token in the request takes precedence."
   "``orchestrator.effort``", "``triage``", "Sets the default effort. The allowed values are ``triage``, ``minimal``, ``standard``, and ``full``. The value ``triage`` picks the effort for each request. Set one of the other three values to pin the effort."
   "``orchestrator.phases.<name>``", "``true``", "Turns an optional phase on or off. The optional phases are ``plan-review``, ``spec``, ``code-review``, and ``verify``. The Execute phase always runs."
   "``orchestrator.retries.perTask``", "``3``", "Sets the maximum number of retries for one task in the Execute phase."
   "``orchestrator.profile``", "``project``", "Selects the run profile. See :ref:`Customizing the AI Development Platform <ai-development-platform--reference--customizing>`."
   "``artifacts.dir``", "``.oro-ai/task``", "Sets the folder for plans and run state."
   "``review.block-on``", "``[""Blocker"",""Risk""]``", "Lists the severities that fail the code-review gate."
   "``verification.frontend.require-running-env``", "``true``", "When set to ``false``, a storefront change does not wait for a running application."
   "``verification.frontend.auth-mode``", "``local``", "Sets how the agent signs in. With ``local``, the agent logs in with the declared test credentials. With ``production``, the agent does not type a password."
   "``debug.enabled``", "``true``", "The value ``false`` turns off the self-diagnostic recorder. The ``ORO_DEBUG=0`` variable turns it off for one run. Any other non-empty value turns it on."

The ``config-schema.json`` file in the :ref:`orocommerce-foundation <ai-development-platform--reference--plugins--orocommerce-foundation>` plugin is the schema. It lists every setting with its type, allowed values, and default.

Project Instructions
--------------------

Prose instructions go in the memory files that Claude Code loads into the main session and into every plugin subagent:

.. csv-table::
   :header: "File", "Committed", "Use for"
   :widths: 30, 15, 55

   "``CLAUDE_project.md``", "Yes", "Domain rules, team conventions, and deliberate deviations. ``CLAUDE.md`` imports this file last, so its rules take precedence."
   "``CLAUDE.local.md``", "No", "Your own preferences on your machine."
   "``.claude/rules/*.md`` with ``paths:``", "Yes", "Rules for matching files only."

To override a plugin subagent or a profile, see :ref:`Customizing the AI Development Platform <ai-development-platform--reference--customizing>`.
