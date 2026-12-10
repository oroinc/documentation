:title: Architecture of the OroCommerce AI Development Platform

.. meta::
   :description: Learn what runs where in the OroCommerce AI Development Platform, where your files are stored, what Claude can reach, and which actions need your approval.

.. _ai-development-platform--concepts--architecture:

Architecture Overview
=====================

The AI Development Platform runs Claude Code and your Oro applications in one set of containers on your machine. You install it once, outside your repositories. It runs every repository and every Oro version side by side on shared services.

This page explains what runs where, what Claude can reach, and which actions come back to you for a decision.

What Runs Where
---------------

The platform has three containers and a set of shared services.

Your machine contains the browser, the ``ws`` launcher, your folders, and your tokens. The gate stores the tokens and is the only way out. The toolchain runs Claude Code, the plugins, and the applications. The controller starts the shared services.

.. image:: /img/ai-development-platform/architecture_overview.png
   :alt: Architecture diagram. Your machine contains the browser, the tokens, the ws launcher, and the folders. The gate, the toolchain, and the controller containers run in the AI Development Platform above the shared services PostgreSQL, Elasticsearch, Redis, MongoDB, RabbitMQ, mail, and Gotenberg.
   :align: center

The platform consists of the following parts:

* **Toolchain** --- The container where you, Claude Code, and the Oro applications run. It contains PHP, Node, database clients, browsers for testing, and the plugins. It contains no forge token and has no access to Docker.
* **Gate** --- The only way out to the internet. It stores your tokens (for example, git and Composer tokens) and adds a token to a request on its way to the host that the token belongs to. It logs every host that the platform connects to. It blocks no public host. It refuses addresses on your private network unless you open one with ``ws gate add``.
* **Controller** --- The only container with access to Docker. It starts and stops services from a fixed catalog when an application needs one. It accepts no other requests.
* **Shared services** --- PostgreSQL, Elasticsearch, Redis, MongoDB, RabbitMQ, a test mail server, and Gotenberg for Portable Document Format (PDF) files. Each version runs in one container. Each application keeps its own databases, indexes, queues, and mailbox on these services.

You drive the platform with the ``ws`` launcher on your machine, or by asking Claude in a session. Both run the same commands.

Where Your Files Are Stored
---------------------------

The platform sees only the folders that it is given. It keeps code and data in three of them, connected as follows:

.. code-block:: text

   /opt/oro/
   ├── repos/
   │   ├── acme-shop/                 # one clone per repository, added once with ws repo add
   │   └── commerce-ce/
   ├── workspaces/
   │   ├── ACME-482/
   │   │   └── develop/acme-shop/     # a git worktree of repos/acme-shop, on its own branch
   │   └── ACME-490/
   │       ├── develop/acme-shop/     # a second worktree of the same clone
   │       └── 7.0/commerce-ce/       # a worktree of another repository, at another ref
   └── data/
       └── dumps/
           ├── acme-shop/             # dumps and snapshots of acme-shop, for every workspace that uses it
           └── commerce-ce/

The folders contain the following content:

* **Repositories** --- Each repository is cloned once, however many workspaces use it. A repository that you add by its path on your machine is mounted where it is, instead of cloned.
* **Workspaces** --- A workspace contains a git worktree of each repository that it needs, in a folder named after the ref that the worktree started from. Each worktree has its own folder and its own branch, and it shares history with the clone. A branch committed in one workspace is visible from every other workspace of that repository. Git allows a branch to be checked out in only one worktree at a time.
* **Data** --- Dumps and snapshots are kept for each repository, not for each workspace. Twenty workspaces on one repository share one folder of dumps. A snapshot that an install takes is named after its workspace and ref, such as ``ACME-482-develop``. The working directory of a package upgrade keeps its dumps in its own ``dumps/`` folder instead. These dumps go with the working directory.

The databases, search indexes, and queues of running applications are not stored in these folders. They are stored in the shared services, one set for each application. The ``ws workspace remove`` command drops them.

The dumps and snapshots stay when a workspace is removed. No command removes them, so delete the ones that you no longer need yourself. Claude is refused when it tries to delete them.

.. caution:: Every session runs in the same toolchain. For this reason, Claude can read every workspace and every dump, not only the workspace that the session was opened on. Separate names keep applications from colliding by mistake. They do not keep one session out of the files or databases of another workspace.

On Linux and WSL2, these folders are at the same path on your machine and inside the toolchain. You can open a workspace in your editor. A path in an error message, a debugger, or a git link works on both sides.

On macOS, the setup asks where to keep the folders. The default keeps them in Docker's own storage, because a container reads folders that are shared from macOS slowly. You reach them with ``ws shell``. The other choice keeps them under ``/opt/oro`` on your machine, where your editor opens them. With this choice, installs and builds are slower.

To switch later, run ``ws setup --storage hostfs`` for the folders under ``/opt/oro``, or ``ws setup --storage volumes`` for Docker's own storage. The two choices keep separate copies, and switching moves nothing.

Your tokens stay in ``~/.config/oro-ws/keys/`` on your machine, and only the gate reads them. Your home folder, Downloads, and Desktop are not shared. A file in Downloads is invisible to Claude until you bring it in, for example, with ``ws dump put``.

How You Reach an Application
----------------------------

Each application gets its own address, ``https://<workspace>-<ref>.localhost``. The address is in lowercase, and the dots are removed from the ref. In the address, ``<workspace>`` is the name of the workspace and ``<ref>`` is the ref that the worktree started from.

For example, workspace ``BB-12345`` on ref ``7.0`` opens at ``https://bb-12345-70.localhost``. On ``develop``, it opens at ``https://bb-12345-develop.localhost``.

When a second application shares the same workspace and ref, the address includes the application name, as in ``https://<workspace>-<ref>-<application>.localhost``. Replace ``<application>`` with the name of the application.

The ``ws workspace list`` command prints every address. To set your own address, use ``--domain <name>`` when you install the application.

The address needs no browser setting in Chrome, Firefox, or Edge. The ``ws setup`` command offers to trust the certificate of the platform once, so the browser shows no warning.

Safari does not resolve ``*.localhost``. In Safari, use the ``.wip`` suffix with a proxy setting, which ``ws setup`` also offers.

The platform publishes its ports on ``127.0.0.1`` only, so another computer on your network cannot reach them. Test mail for every application is on one page, ``http://127.0.0.1:1080/``, with a mailbox for each application.

What Needs Your Approval
------------------------

The container is the boundary. Inside it, Claude works without asking. Anything that leaves the container or cannot be undone comes back to you.

Managed settings define these rules, and your own settings cannot lift them.

.. csv-table::
   :header: "Action", "How It Is Handled"
   :widths: 35, 65

   "Edit files, run shell commands", "Runs without asking. Claude Code starts in auto mode. Before an action that no other rule in this table covers, Claude Code checks the action and stops it if the action looks risky. Press Shift+Tab to switch to a mode that asks first."
   "``git push``", "Asks first."
   "Opening the merge requests of an upgrade", "Only you start it, with ``/orocommerce-upgrade:publish``. The skill shows the plan and pushes nothing until you agree."
   "``ws workspace remove``", "Lists what it removes and asks."
   "Git commands that discard work: ``git reset --hard``, ``git clean``, ``git branch -D``, ``git commit --amend``, and a push that rewrites or deletes the remote", "Refused. Run these commands yourself in ``ws shell`` when you intend to use them."
   "Dropping a database or deleting a dump", "Refused. Claude is told the command to use instead."
   "Connecting to a host on the internet", "Allowed through the gate, which logs the host."
   "Forge tokens", "Not reachable. A token that you paste into a session reaches the model, so run token steps on your machine."
   "Docker, and folders that are not mounted", "Not reachable."

What Leaves Your Machine
------------------------

The following data leaves your machine:

* Your prompts, and the code, files, and command output that Claude reads, go to Anthropic as model context. The terms of your claude.ai plan cover that data.
* Your forge tokens leave only inside requests to the host that each token belongs to. The gate adds the tokens to the requests.
* A pushed branch or an opened merge request goes to your git host after you approve it.

Run the Plugins on Your Machine Instead
---------------------------------------

You can also install the plugins into Claude Code on your own machine, without the platform. The ``orocommerce-workspace`` and ``orocommerce-upgrade`` plugins need the platform and do not work there.

.. caution:: On your machine, Claude Code runs with your full user rights, and none of the boundaries described on this page apply. For this reason, keep the permission prompts on and do not run Claude Code with ``--dangerously-skip-permissions``.

For a comparison of the two ways to run the plugins, see :ref:`OroCommerce AI Development Platform <ai-development-platform>`. For more information about the security of Claude Code and its permission modes, see the |Claude Code security documentation| and the |Claude Code permission modes documentation|.

Related
-------

For more information, see:

* :ref:`Glossary <ai-development-platform--concepts--glossary>`
* :ref:`Get Started <ai-development-platform--setup-and-usage--get-started>`
* :ref:`ws Command Reference <ai-development-platform--reference--ws-commands>`
* :ref:`Move from the Docker Setup <ai-development-platform--setup-and-usage--moving-from-docker>`, for the per-repository Docker setup that this platform replaced

.. include:: /include/include-links-dev.rst
   :start-after: begin
