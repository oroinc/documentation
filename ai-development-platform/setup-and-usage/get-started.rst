:title: Get Started with the OroCommerce AI Development Platform

.. meta::
   :description: Set up the OroCommerce AI Development Platform once, open Claude on a workspace, and give it a first task.

.. _ai-development-platform--setup-and-usage--get-started:

Get Started
===========

This page describes how to set up the OroCommerce AI Development Platform and run a first piece of work with Claude. You set up the platform once, open Claude on a workspace, and give it a task. Allow about an hour of your own time. The first image build takes an additional tens of minutes and runs unattended.

Complete the steps in the order in which the sections appear.

Before You Start
----------------

You need the following:

* Linux or macOS, or Windows with Windows Subsystem for Linux 2 (WSL2). On Windows, run every command inside WSL2.
* Docker with the Compose and Buildx plugins, runnable without ``sudo``.
* Git and bash.
* About 15 GB of free disk space, and ``sudo`` rights.
* A paid claude.ai plan. A free account cannot sign in.
* Access to the ``oroinc/ai-dev-platform`` repository. For details, see :ref:`OroCommerce AI Development Platform <ai-development-platform>`.

Get the Code
------------

To get the code, clone the repository and go to its ``workspace/`` directory:

.. code-block:: bash

   git clone https://github.com/oroinc/ai-dev-platform.git
   cd ai-dev-platform/workspace

Run the Setup
-------------

To run the setup, run the following command in the ``workspace/`` directory:

.. code-block:: bash

   ./ws setup

Press Enter to take each default. Two questions before the build need your decision:

* **GitHub token** --- Paste a token if your application, or a package it installs, is private, as an Enterprise application is. Press Enter to skip the question.
* **Storage (hostfs or volumes)** --- This question appears on macOS only. The default, ``volumes``, keeps the code inside Docker, where installs and builds run fast. You reach the code with ``ws shell``. Choose ``hostfs`` to keep the code under ``/opt/oro`` on your Mac, where your editor opens it. This choice makes installs and builds slower. Linux and WSL2 keep the code under ``/opt/oro`` by default.

After the questions, the setup builds the image and starts the platform. The image build takes tens of minutes. The following line means that both steps are done:

.. code-block:: text

   ✓ Started the AI development platform.

The setup asks the last questions after this line, so return to the terminal:

* **Put ws on your PATH, and Tab completion** --- Answer yes, so you can type ``ws`` from any directory.
* **Trust the CA on this machine** --- Answer yes, so your browser opens the applications without a certificate warning. CA stands for certificate authority.
* **Repository** --- Paste the HTTPS git URL of your application, or type ``1`` for the public Community Edition.

Open a new terminal, so that the PATH change takes effect. From here on, this documentation writes ``ws`` instead of ``./ws``. It is safe to run the setup again.

Check the Platform
------------------

To check that the platform runs, run the following command on your machine:

.. code-block:: bash

   ws status

The output shows ``oro-ws``, ``oro-ws-controller``, and ``oro-ws-gate``, each marked ``Up``. It also shows your repository under **Repositories**.

If the output says ``No repository yet``, add a repository with ``ws repo add <git-url>``. Replace ``<git-url>`` with the HTTPS git URL of your application.

If the git host refuses the clone, store a token for the host with ``ws credentials add <host>``, for example, ``ws credentials add github.com``. Replace ``<host>`` with the host name. Then run ``ws repo add`` again.

Start Claude on a Workspace
---------------------------

A workspace contains one piece of work. Name the workspace after your ticket. In this example, the ticket is BB-12345. To start Claude on the workspace, run the following command on your machine:

.. code-block:: bash

   ws claude BB-12345

The ``ws`` launcher offers to create the workspace and asks a few questions:

* **Create the workspace, Repository, Start from** --- Press Enter to take the defaults.
* **Work on <branch> as it is?** --- Answer ``n`` and press Enter, so that the work gets its own branch named after the workspace. If you answer ``y`` on the default branch, you have no branch of your own.

Then Claude Code starts and asks the following questions:

* **Sign in** --- Choose the claude.ai subscription login, open the URL that Claude prints in a browser on your machine, and paste the code back. You sign in once. The login survives restarts.
* **Trust this folder** --- Answer yes for a repository you know. Trust lets Claude load the Claude settings, hooks, and instructions of the repository.

Claude starts in the directory of the application. The next ``ws claude BB-12345`` command resumes this session where you left off.

Set Up the Conventions of the Project
-------------------------------------

Once per project, run the conventions setup in the Claude session:

.. code-block:: bash

   /orocommerce-foundation:setup

The setup writes the ``CLAUDE.md`` file and its ``CLAUDE_*.md`` layers into the directory of the application. These files contain Oro's conventions for the type and version of the project. On the platform, the setup keeps these files out of git.

Open the ``CLAUDE_project.md`` file afterward and add what Claude cannot learn from the code, such as domain rules, team conventions, and deliberate deviations.

Give Claude the Work
--------------------

Describe the work in plain words, for example:

.. code-block:: text

   Find why the product grid ignores the sort order, and propose a fix

.. code-block:: text

   Write unit tests for the change, and run them

Most work does not need an installed application. Code questions, a task breakdown, a fix, unit tests, and a review all run on the code alone.

To see the application run, ask Claude to install it, or run the following command on your machine:

.. code-block:: bash

   ws workspace install BB-12345

An install takes tens of minutes and ends with the address of the application:

.. code-block:: text

   ✓ Started BB-12345 at https://bb-12345-<ref>.localhost.

Here, ``<ref>`` is the branch or tag from which the workspace started, without its dots. The back-office is at the ``/admin`` path. A clean install signs in as ``admin`` with the password ``admin``.

Claude reads Jira, Confluence, and your other tools through the claude.ai connectors that your organization set up. The connectors come with your login.

To leave the session, type ``/exit``.

Push Your Work
--------------

Pushing needs a token that can write to your git host. On GitHub, a classic token with the ``repo`` scope can read and push. On GitLab, store a token that can write. This token also lets Claude open merge requests. To store the token, run the following command on your machine:

.. code-block:: bash

   ws credentials add gitlab.example.com --write

Replace ``gitlab.example.com`` with the host name of your GitLab.

Then ask Claude to push the branch or open a merge request. The ``git push`` command asks for your approval first. If Claude cannot open the merge request through the API of the host, it pushes the branch and prints a link. The link opens the request in your browser.

Clean Up
--------

Use the following commands on your machine to clean up after the work:

* ``ws workspace stop BB-12345`` --- Stops the application and keeps everything.
* ``ws workspace remove BB-12345`` --- Lists what it removes and asks for confirmation. The command drops the databases, indexes, and queues, and removes the code. The branch stays in the clone of the repository, so push first if you want to keep the work. Dumps and snapshots stay as well.

The ``ws tidy`` command lists what you can free, such as workspaces unused for a week. It asks before it removes anything.

What You Repeat for Each Ticket
-------------------------------

You set up the platform once per machine and add each repository once. For each ticket, complete the following steps:

#. Run ``ws claude <ticket>`` to create the workspace or resume it. Replace ``<ticket>`` with the name of the workspace.
#. Work with Claude. Install the application only when you need to see it run.
#. Check the result with the tests, the browser, and ``ws watch <ticket>``. For a long orchestrator or upgrade run, ``ws watch`` opens a live dashboard in your browser.
#. Push the work. The ``git push`` command asks for approval first.
#. Run ``ws workspace remove <ticket>`` when the work has merged.

Run one Claude session per workspace. Two pieces of work in one session blur into each other, so open the second piece with its own ``ws claude <workspace>`` command. Workspaces run side by side. For example, you can run the same fix on 6.1, 7.0, and master, each with its own database and address.

Next Steps
----------

* Pick the guide for your job: :ref:`Work on a Client Project <ai-development-platform--setup-and-usage--client-project>`, :ref:`Upgrade a Project <ai-development-platform--setup-and-usage--project-upgrade>`, or :ref:`Upgrade a Package <ai-development-platform--setup-and-usage--package-upgrade>`.
* If you come from the per-repository Docker setup, see :ref:`Move from the Docker Setup <ai-development-platform--setup-and-usage--moving-from-docker>`.
* If something goes wrong, see :ref:`Traps and Limits <ai-development-platform--setup-and-usage--traps-and-limits>`.
