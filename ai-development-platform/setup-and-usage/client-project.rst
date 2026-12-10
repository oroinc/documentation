:title: Work on a Client Project with the OroCommerce AI Development Platform

.. meta::
   :description: Learn how a developer works on a customer's OroCommerce project with the AI Development Platform, from restoring a dump to opening a merge request.

.. _ai-development-platform--setup-and-usage--client-project:

Work on a Client Project
========================

This guide describes how a developer works on a customer's OroCommerce project with the OroCommerce AI Development Platform. The work can be a feature, a fix, or a spike, with the customer's data when you need it. The work is done when the change is pushed for review and checked against the running application where it matters.

The guide assumes that you have completed :ref:`Get Started <ai-development-platform--setup-and-usage--get-started>`. Complete the steps in the order in which the sections appear.

Put the Dump In
---------------

Claude runs in the container and cannot see your Downloads directory. Copy the dump into the platform first. To copy the dump, run the following command on your machine:

.. code-block:: bash

   ws dump put ~/Downloads/customer.dump acme-shop

Here, ``acme-shop`` is the name of the repository, as ``ws repo list`` shows it. The dump goes to the dumps of the repository. Every workspace on that repository can restore the dump by name. The dump stays after the workspace is removed.

Open Claude and Install
-----------------------

To open Claude on a workspace, run the following command on your machine:

.. code-block:: bash

   ws claude ACME-482

The ``ws`` launcher offers to create the workspace. If the project does not have a ``CLAUDE.md`` file from the AI Development Platform yet, run ``/orocommerce-foundation:setup`` in the Claude session first, as in :ref:`Get Started <ai-development-platform--setup-and-usage--get-started>`. Then fill in the ``CLAUDE_project.md`` file.

The setup keeps its files out of git, so each developer runs it once. To share the files with the team instead, run the setup with the ``--track-scaffold`` option and commit the files.

Then ask Claude to install the application from the dump:

.. code-block:: text

   Install ACME-482 from customer.dump

Claude installs the dependencies, restores the dump, updates the database to the code, reindexes, and starts the application. At the end, Claude prints the address of the application.

A dump that ``ws`` did not take may contain personal data, so Claude asks for your consent before it restores the dump. Give the consent only with the consent of the data owner. The consent is recorded once per file.

To install without Claude, run the following command on your machine:

.. code-block:: bash

   ws workspace install ACME-482 --dump ~/Downloads/customer.dump

The command copies the dump in itself, so it does not need ``ws dump put``. It asks for the consent in your terminal.

Do the Work
-----------

Describe the work in plain words, or call the skill for the job and give it a ticket key, a URL, or a description. Use the following skills:

.. csv-table::
   :header: "Job", "Run"
   :widths: 40, 60

   "Turn rough notes into a ticket", "``/orocommerce-discovery:create-ticket-requirements <notes>``"
   "Plan a ticket first", "``/orocommerce-discovery:create-development-plan <ticket>``"
   "Implement a change", "``/orocommerce-development:develop <what to change>``"
   "Take a ticket from plan to verified change in one run", "``/orocommerce-orchestrator:run <ticket>``"
   "Review a diff", "``/orocommerce-review:review-changes local``"
   "Check a change in a browser", "``/orocommerce-testing:test-in-browser <what to check>``"
   "Investigate an error or a bug", "``/orocommerce-maintenance:investigate <the error>``"
   "Investigate a slow page", "``/orocommerce-maintenance:analyze-performance <the page>``"

In these commands, replace each placeholder in angle brackets with your own value, such as the notes, the ticket, or the error message.

The ``/orocommerce-orchestrator:run`` skill starts only when you type it. Claude does not start it on its own.

Take a snapshot of the database before a risky step, such as a migration or a Behat run, so that you can put the data back. Use the following requests:

.. code-block:: text

   Keep a snapshot of the database as before-migration

.. code-block:: text

   Restore before-migration

Snapshots belong to the repository and outlive the workspace. To list the snapshots, run ``ws -C ACME-482 app snapshots`` on your machine.

Finish
------

Ask Claude to open the merge request:

.. code-block:: bash

   /orocommerce-workspace:open-merge-request

The skill shows a dry run first and pushes only after you agree. If you stored a write token for the host with ``ws credentials add <host> --write``, the skill opens the merge request, or a pull request on GitHub. Without a write token, the skill pushes the branch and prints a link. The link opens the request in your browser.

When the work has merged, remove the workspace with ``ws workspace remove ACME-482``.
