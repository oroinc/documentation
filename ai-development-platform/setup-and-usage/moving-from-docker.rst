:title: Move from the Docker Setup to the OroCommerce AI Development Platform

.. meta::
   :description: Learn how to move a repository and its database from the earlier per-repository Docker setup to the OroCommerce AI Development Platform.

.. _ai-development-platform--setup-and-usage--moving-from-docker:

Move from the Docker Setup
==========================

Until release 0.9.0, the OroCommerce AI Development Platform installed a Docker setup into each repository. The setup consisted of compose files, a Makefile, and two image build contexts, with one stack per repository. Release 0.9.0 replaced this setup with one platform for every repository. One container runs any number of Oro applications side by side. Each application has its own address, database, and mailbox. A separate gate container stores the forge tokens, so Claude does not see them.

.. image:: /img/ai-development-platform/docker_setup_replacement.png
   :alt: Diagram that compares the Docker setup before release 0.9.0 with the AI Development Platform from release 0.9.0. Before 0.9.0, each repository contains its own copy of PHP, PostgreSQL, Elasticsearch, and Redis, so there is one copy each, one at a time, set up by hand. From 0.9.0, one AI Development Platform runs every application and version side by side, together with Claude Code and the plugins. Shared services use one container per version and one database per application, and are set up once.
   :align: center

This page describes how to move one repository and its database from the old setup to the platform. Nothing is automated, so repeat the steps for each repository. Complete the steps in the order in which the following sections appear.

Before You Start
----------------

Set up the platform with ``ws setup``, as described in :ref:`Get Started <ai-development-platform--setup-and-usage--get-started>`. Press Enter to skip the offer to add a repository. Keep the old setup running until you dump the database.

Dump the Database
-----------------

In the repository, with the old setup running, run the following command:

.. code-block:: bash

   make backup

The command writes the dump to the ``backups/oro_db-<date>-<time>.dump`` file.

Add the Repository by Its Path
------------------------------

To add the repository, run the following command on your machine:

.. code-block:: bash

   ws repo add my-shop ~/projects/shop

Here, ``my-shop`` is the name of the repository in the platform, and ``~/projects/shop`` is the path of your checkout. The platform mounts the repository where it is, and nothing is copied. You keep working in the same checkout.

Install from the Dump
---------------------

To create a workspace for the repository, run the following command on your machine:

.. code-block:: bash

   ws workspace create LOCAL-1 --repo my-shop

Take the defaults. When the command asks ``Install the application now?``, answer ``n``. Then install the application from your dump instead of a clean database:

.. code-block:: bash

   ws workspace install LOCAL-1 --dump ~/projects/shop/backups/oro_db-<date>-<time>.dump --acknowledge-pii

Replace ``<date>-<time>`` with the date and time in the name of your dump file.

The command prints its plan first. Then it copies the dump in, restores it, updates the database to the code, clears the cache, reindexes, and starts the application.

The ``--acknowledge-pii`` option confirms that the dump may contain personally identifiable information (PII). Give the confirmation only with the consent of the data owner. The consent is recorded once per file.

To print the address of the application, run ``ws workspace list``.

Remove the Old Setup
--------------------

In the repository, remove the old containers and volumes:

.. code-block:: bash

   docker compose --file docker-compose-app.yml down --volumes

Then stop the old proxy. The ``docker ps --filter publish=443`` command names the proxy, and ``docker stop <name>`` stops it. Replace ``<name>`` with the name that the first command prints.

Finally, delete the files that the old installer copied into the repository.

Update the Instructions of Claude
---------------------------------

The ``CLAUDE*.md`` files of the repository still tell Claude to use the Docker setup. To rewrite them, open a session and run the setup:

.. code-block:: bash

   ws claude LOCAL-1

.. code-block:: bash

   /orocommerce-foundation:setup

The setup shows the change as a diff before it writes.

Command Equivalents
-------------------

The following table maps the commands of the Docker setup to the commands of the AI Development Platform:

.. csv-table::
   :header: "Docker Setup", "AI Development Platform"
   :widths: 30, 70

   "``make up``", "``ws start`` starts the platform. Then ``ws workspace start <workspace>`` starts the application."
   "``make down``", "``ws workspace stop <workspace>`` stops one workspace. ``ws stop`` stops everything. Nothing is deleted."
   "``make claude``, ``make claude-lite``", "``ws claude <workspace>``"
   "``make bash``", "``ws shell``"
   "``make build``", "``ws rebuild`` builds the image and replaces the running container."
   "``make backup``", "``ws -C <workspace> app snapshot <name>``"
   "``make restore FILE=...``", "``ws workspace restore <workspace> --dump <file>``"
   "``make worktree TICKET=...``", "``ws workspace create <name> --repo <repo> --ref <ref> --branch <branch>``"
   "``make worktree-remove``", "``ws workspace remove <name>``"
   "``make set-domain``", "Each application has its own address. ``ws workspace list`` prints the address, and the ``--domain`` option sets your own."
   "MailCatcher per setup", "One page for the mail of every application: ``http://127.0.0.1:1080/``."

In the commands, replace each placeholder in angle brackets with your own value.

What Does Not Move
------------------------

The following items do not move from the Docker setup:

* Services from the compose file of the project, such as ngrok. Only the catalog services of the platform run. PostgreSQL is the only database.
* The environment variables of the application from ``docker-compose.override.yml``. These variables move to the ``<repo>.env`` and ``<repo>.<env>.env`` files next to the repository profile. Container settings go in the ``workspace/docker/compose.override.yaml`` file.
* The ``behat.yml`` file of the installer. The platform writes its own ``behat.ws.yml`` file and does not use ``behat.yml``.
* Prebuilt images. The platform has no prebuilt images. The old setup built its images locally by default too, but it also offered prebuilt images from the registry of Oro.
