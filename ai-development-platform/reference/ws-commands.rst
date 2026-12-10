:title: ws Command Reference for the OroCommerce AI Development Platform

.. meta::
   :description: Look up the commands of the ws launcher that sets up the OroCommerce AI Development Platform, manages its workspaces, services, and Claude sessions, and runs the toolkit commands.

.. _ai-development-platform--reference--ws-commands:

ws Command Reference
====================

``ws`` is the command-line launcher of the OroCommerce AI Development Platform. You run it on your machine from the ``workspace/`` folder. After ``ws setup`` links it into the ``~/.local/bin`` directory, you can run it as ``ws`` from any folder.

The launcher manages the containers itself. It also runs the toolkit commands inside the container. The toolkit commands do the work on repositories, workspaces, and applications.

The ``ws help`` command prints every command in the groups below. The ``ws`` command with no arguments prints the same list. The ``ws help <command>`` and ``ws <command> --help`` commands print the card of one command. A card describes the options of the command, what the command changes, and the questions it asks with their defaults. A card also describes what the ``--yes`` option does and what happens when no terminal is available. In these commands, ``<command>`` is the name of the command whose card you want to read.

Each command ends with a ``▶ Next`` block. The block names the commands to run next.

A command that takes a path on your machine accepts ``~/``, ``./``, and ``../`` paths. A relative path starts in the directory where you run ``ws``. A plain word with no ``/`` is a name or a number, not a path.


Get Started Commands
--------------------

.. csv-table::
   :header: "Command", "Description"
   :widths: 40, 60

   "``ws setup [--storage volumes|hostfs] [--no-trust] [--profiles-dir <dir>] [--keys-dir <dir>] [--git-name <name>] [--git-email <email>] [--host-dir <dir>] [--yes]``", "Writes the ``workspace/docker/.env`` file. Builds the image when it is missing. Starts the platform. Creates and trusts the certificate authority (CA) of the platform. Moves a default port that your machine already uses. Offers to put ``ws`` on your ``PATH``. Is safe to run again."
   "``ws credentials list``", "Lists each host that a repository or the ``auth.json`` file uses. Masks each token to its first and last 4 characters and checks the token against the host. Reports each token as read, write, unchecked, or the reason it fails. Then lists the hosts that still need a token."
   "``ws credentials add [<host>] [--write] [--yes]``", "Checks a token for the host and stores it in the ``auth.json`` file in the keys folder. The ``--write`` option asks for a token that can push and comment on merge requests. Run the command in a terminal, because the ``--yes`` option stores nothing."
   "``ws credentials import [<file>]``", "Adds the hosts of a Composer ``auth.json`` file that the platform ``auth.json`` file lacks. Uses the ``auth.json`` file of your machine by default."
   "``ws credentials remove <host> [--yes]``", "Removes the entry of the host from the ``auth.json`` file and keeps the other hosts. Asks for confirmation first."
   "``ws gate add <host>[:<port>] [--private]``", "Opens a port of the host in the gate beyond ports 443 and 80. With the ``--private`` option, lets the host resolve to a private address, such as an address behind a virtual private network (VPN). The gate reads the change at its next connection."
   "``ws gate list``", "Lists each host that the gate opens beyond its defaults. Shows the extra ports of the host and whether the host may reach a private address. Marks a port that comes from the key of a host in the ``auth.json`` file with ``(auth.json)``."
   "``ws gate remove <host>[:<port>] [--yes]``", "Closes one port of the host. With no port, closes every port and the private address that ``ws gate add`` opened for the host. Asks for confirmation first."
   "``ws completion bash|zsh|fish``", "Prints the script that makes the Tab key complete ``ws`` commands, their options, and their values, such as workspace and repository names. ``ws setup`` offers to load the script."
   "``ws help [<command>]``", "Prints every command with one line on each. With a command name, prints the card of that command."


Workspace Commands
------------------

.. csv-table::
   :header: "Command", "Description"
   :widths: 40, 60

   "``ws repo add [<name>] [<source>] [--yes]``", "Adds a repository from an HTTPS git URL or from a path on your machine. Links a path on your machine in place. Writes the profile of the repository and clones the repository. Refuses an SSH URL."
   "``ws repo remove [<name>...] [--yes]``", "Removes the clone of each repository and its profile. For a repository on your machine, removes only the link. Asks for confirmation first. Refuses to run while a workspace has a worktree of the repository, or while the profile of a package names the repository as its host."
   "``ws repo list``", "Lists every repository with its clone state, git URL, and applications."
   "``ws workspace create [<name>] [--repo <repo>] [--ref <ref>] [--branch <branch>] [--label <label>] [--host-ref <ref>] [--host-branch <branch>] [--demo | --no-demo] [--domain <name>] [--yes]``", "Creates a workspace with a worktree of the repository at the ref, on the branch. In a terminal, asks for what you leave out and then offers to install the application. A name has up to 24 letters, digits, and ``-`` characters. The name starts with a letter and does not end with ``-``."
   "``ws workspace create <name> --dir [<path>]``", "Creates a working directory. A working directory is an empty directory with no git at its root, where an upgrade can start. Without a path, the directory is inside the platform. With a path, the directory is on your machine and is mounted into the container at the same path. When the container has not mounted the path yet, the command restarts the container once. The restart ends every running Claude session, and ``ws`` states how many sessions run and asks for confirmation."
   "``ws workspace install [<name>] [--repo <repo>] [--dump <dump> | --demo | --no-demo] [--domain <name>] [--skip reindex,snapshot] [--acknowledge-pii] [--yes]``", "Installs the application of a workspace from a clean database, a snapshot, or a dump, in numbered steps. An install that stopped continues at the step that stopped. A dump of a customer needs consent once."
   "``ws workspace restore [<name>] [--repo <repo>] [--dump <dump>] [--skip reindex,snapshot] [--acknowledge-pii] [--yes]``", "Loads another database into an installed application without installing the application again. Updates the database to the code and starts the application."
   "``ws workspace start [<name>... | --all] [--repo <repo>] [--yes]``", "Starts every configured application of each named workspace with its services. Starts each application as it ran before, with the same environment, debug mode, and number of workers."
   "``ws workspace stop [<name>... | --all] [--repo <repo>] [--yes]``", "Stops the applications of each named workspace. Then stops the services that no application in use needs. A stopped workspace stays stopped after a restart of your machine."
   "``ws workspace remove [<name>...] [--stash | --discard] [--yes]``", "Stops the applications, drops their databases, and removes the worktrees, after one question for each workspace. Keeps the branches, and keeps the dumps and snapshots of the repository. Keeps a workspace that has uncommitted changes, unless you choose to stash or discard the changes. Also keeps a workspace that has a locked worktree or a command under way, such as an install. Removes a working directory inside the platform completely, with its gits, their branches, and its ``dumps/`` folder, and lists them before the question. For a working directory on your machine, removes only its link. In that case, ``ws`` names the ``rm -r`` command that deletes the directory."
   "``ws workspace trust <name> [--check] [--yes]``", "Trusts the directories of the workspace for Claude Code, so a session there starts without the trust question. Lists the directories and asks for confirmation first, because a trusted directory loads the ``.claude/`` settings, the hooks, and the ``.mcp.json`` servers of the repository. The ``--check`` option only lists the directories."
   "``ws workspace list``", "Lists every application of every workspace with its worktree, repository, base, URL, and directory."
   "``ws dump put <file> <name>``", "Copies a database dump from your machine into the dumps of the repository ``<name>`` or of a working directory, where a restore finds the dump."


Claude Commands
---------------

.. csv-table::
   :header: "Command", "Description"
   :widths: 40, 60

   "``ws claude [<workspace> | --no-workspace] [--yes] [-- <claude arguments>...]``", "Starts the workspace as ``ws workspace start`` does. Then resumes the Claude session of the workspace or starts a new session. When the name does not exist yet, offers to create the workspace. Passes the arguments after ``--`` to Claude, such as ``-c`` or ``-r``."
   "``ws watch [<workspace>] [--upgrade | --orchestrator] [--no-open] [--yes]``", "Starts the run dashboard of the workspace, or reuses the running dashboard, and opens it at ``http://127.0.0.1:<port>/``. Each dashboard takes its own port from 8787 to 8796. Without a flag, shows the kind of the newest run. The dashboard is read only."
   "``ws watch stop [<workspace> | --all] [--upgrade | --orchestrator]``", "Stops the dashboards of the workspace, one kind of them, or every dashboard with the ``--all`` option."


Platform Commands
-----------------

.. csv-table::
   :header: "Command", "Description"
   :widths: 40, 60

   "``ws start``", "Starts the container, the controller, and the gate. Starts no application and no service. Use ``ws workspace start <name>`` or ``ws claude <name>`` to start a workspace."
   "``ws stop [--yes]``", "Stops every application in use. Then stops the container, the controller, the gate, the run dashboards, and every service container. Deletes nothing. Asks for confirmation first while Claude sessions run."
   "``ws status``", "Shows where the profiles, keys, and settings are. Also shows the moved ports, the image, the running containers, the repositories, every application with its state and URL, and the running dashboards."
   "``ws build``", "Builds a new image. The running container keeps the old image until ``ws recreate`` runs."
   "``ws recreate [--yes]``", "Replaces the containers with new containers from the current image and settings. Stops each application in use first. ``ws workspace start`` starts each application again as it ran before."
   "``ws rebuild [--yes]``", "Builds the image and then replaces the containers as ``ws recreate`` does."
   "``ws shell``", "Opens a bash shell in the container, where the toolkit commands run as ``just`` recipes."
   "``ws dev [on|off] [--yes]``", "Shows whether the container reads the toolkit and the plugins from your checkout or from the image. With ``on`` or ``off``, switches the source and recreates the container. Use this command to work on the platform itself."
   "``ws disk``", "Shows what the platform takes on disk and deletes nothing. Lists workspaces with their size and last use, clones, caches, databases, search indexes, and volumes. Marks what no application claims and names what frees each item."
   "``ws tidy [--yes]``", "Lists what you can free, numbered, with what each item deletes and keeps. Frees the numbers you pick after one more question. Without a terminal, only lists the items."


Service Commands
----------------

.. csv-table::
   :header: "Command", "Description"
   :widths: 40, 60

   "``ws services ps``", "Lists the running services with the address to open from your machine, the applications that use each service, and the memory and CPU use of each container."
   "``ws services stop [<service>... | --all] [--yes]``", "Stops the named services, or every running service with the ``--all`` option, and keeps their data. The next command that needs a service starts it again."
   "``ws services drop [<service>/<store>... | --orphans] [--yes]``", "Drops data of the running services, named as ``ws disk`` lists it. The data can be a database, the search indexes of an application, or its media. The ``--orphans`` option takes all data that no application claims. Asks for confirmation first."
   "``ws services wipe [<service>...] [--yes]``", "Removes service containers and wipes their data volumes. With no name, wipes the databases, indexes, and media of every application. Needs a terminal, and the ``--yes`` option does not answer for the terminal. Refuses a service that an installed application needs."


Commands to Free Memory and Disk
--------------------------------

The ``ws help`` command lists the following commands again in one group:

* ``ws tidy``
* ``ws disk``
* ``ws services wipe``
* ``ws services ps``
* ``ws -C <workspace> app teardown --env test|behat``

The last command drops the test data or the Behat data of an application and keeps the ``prod`` data. In this command, ``<workspace>`` is the name of the workspace.


Toolkit Commands
----------------

The toolkit commands run in the container. The group is part of the command name, as in ``app install``. The ``ws help <group>`` command lists the commands of a group. The ``ws help <group> <command>`` command prints the usage of one command.

.. csv-table::
   :header: "Command", "Description"
   :widths: 40, 60

   "``ws -C <workspace>[/<repo>|/<label>/<repo>/<app>] <group> <command> [<arguments>...]``", "Runs a toolkit command in the application directory of the workspace, for example ``ws -C ACME-1 bin clear-cache``. The repository, or ``<label>/<repo>/<app>``, picks one application when the workspace has several applications. In a terminal, ``ws`` asks for the application otherwise."
   "``ws <group> <command> [<arguments>...]``", "Runs a toolkit command in the container. For the ``app``, ``bin``, ``config``, ``tools``, and ``meta`` groups, asks for the workspace and the application in a terminal. Without a terminal, asks for the ``-C`` option."

The main groups are:

.. csv-table::
   :header: "Group", "Description"
   :widths: 20, 80

   "``app``", "Install, start, stop, and restore the application."
   "``bin``", "Run the tests, the cache commands, and the consumers of the application."
   "``config``", "Write the configuration files of the application."
   "``tools``", "Run Composer, the database, the web server, and other tools."
   "``meta``", "Print the URL, the ports, and the database names of the application."
   "``utils``", "Print the paths of the PHP and Node versions of the image."

The toolkit also has the ``repo``, ``workspace``, ``services``, and ``watch`` groups. The ``ws`` commands above run most of these groups for you.

Use the ``-C <workspace>`` option with the commands that you run most often:

.. csv-table::
   :header: "Command", "Description"
   :widths: 40, 60

   "``app initialize [--domain <name>]``", "Writes the ``.ws-app.yml`` file of the application with its services. The ``--domain`` option gives the application a name of its own."
   "``app install [--env prod] [--demo] [--continue]``", "Installs the application end to end and starts its web server and workers. The ``--continue`` option starts again at the step that failed."
   "``app snapshot <name> [--force]``", "Dumps the database as a snapshot in the dumps folder of the repository."
   "``app restore <source> [--acknowledge-pii]``", "Restores the database from a snapshot name or a dump file. Refuses a dump that ``ws`` did not take until the ``--acknowledge-pii`` option records consent for that file. The option confirms that the dump may contain personally identifiable information (PII)."
   "``app snapshots``", "Lists the snapshots and the dump files of the repository. These are the names that ``app restore`` takes."
   "``app start``", "Starts the services, the web server, and the workers of the application. Also resumes the application after ``app pause``."
   "``app pause``", "Stops the web server and the workers of the application. Then stops the services that no application in use needs."
   "``app install-test``", "Installs the test database from scratch. Functional tests need the test database first."
   "``app install-behat [--env behat_prod]``", "Installs the Behat environment on data of its own. ``bin behat`` needs the Behat environment first."
   "``app teardown [--env test|behat]``", "Drops the ``prod``, test, and Behat data of the application and keeps the code. With the ``--env`` option, drops the data of that environment only."
   "``bin clear-cache [--env prod]``", "Runs ``cache:clear``."
   "``bin reindex-search [--env prod]``", "Reindexes both search indexes and then counts the documents."
   "``bin phpunit <target>``", "Runs unit or functional tests from a path or a file name."
   "``bin behat [<feature>] [--suite <name>]``", "Runs a Behat feature or suite in the installed Behat environment."
   "``bin lint-container``", "Runs ``lint:container`` in an environment with the Redis caches off. As a result, the command does not stop early on Redis settings that come from environment variables."
   "``tools composer [--no-scripts]``", "Installs the dependencies of the application. The gate adds the real tokens."
   "``tools serve [--action start|stop]``", "Starts the web server on its URL, or stops the web server."


Deprecated Forms
----------------

The following older forms still work. Each form prints a warning that names the form that replaces it. The platform removes these forms in release 0.12.0.

.. csv-table::
   :header: "Deprecated Form", "Replacement"
   :widths: 50, 50

   "``ws build --mode``", "``ws build``"
   "``ws build --mode dev``", "``ws build``"
   "``ws start --mode``", "``ws claude``"
   "``ws start --mode dev``", "``ws start``"
   "``ws stop all``", "``ws stop``"
   "``ws credentials``", "``ws credentials list``"
   "``--noscripts`` on ``app install`` and ``tools composer``", "``--no-scripts``"
