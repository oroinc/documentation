:title: Upgrade a Project with the OroCommerce AI Development Platform

.. meta::
   :description: Learn how to upgrade a customer's OroCommerce project to the next Oro version and rebuild its storefront theme with the orocommerce-upgrade plugin.

.. _ai-development-platform--setup-and-usage--project-upgrade:

Upgrade a Project
=================

This guide describes how to upgrade a customer's OroCommerce project to the next Oro version with the ``orocommerce-upgrade`` plugin. The upgrade is done when the upgrade branch builds, passes the smoke tests against the old application, and has its merge requests open for review.

A project upgrade can also rebuild the storefront theme from scratch on the new parent theme. The rebuild runs as the last phases of the same run, so this guide covers both.

Before You Start
----------------

Make sure that the following conditions are met:

* The AI Development Platform is set up. See :ref:`Get Started <ai-development-platform--setup-and-usage--get-started>`.
* You have the git URL of the project and the branch or tag that runs in production.
* For a private repository or private Composer packages, the token of the host is stored. To see which hosts still need a token, run ``ws credentials list`` on your machine. To add a token, run ``ws credentials add <host>``. Replace ``<host>`` with the host name. Do not paste a token into a session.
* Optional: a dump of the customer's database. Without a dump, the run installs the source version with no customer data.

Complete the steps in the order in which the following sections appear.

Make the Working Directory
--------------------------

An upgrade runs in a working directory. A working directory is a workspace with no git at its root. It contains the state of the run, the clones, and the dumps. To make a working directory named after the ticket, run the following command on your machine:

.. code-block:: bash

   ws workspace create UP-12 --dir ~/upgrades/UP-12

The ``--dir`` option works as follows:

* With a path after ``--dir``, the directory is on your machine and opens in your editor.
* With ``--dir`` alone, the directory stays inside the platform.
* Without ``--dir``, ``ws`` makes an ordinary workspace, where the upgrade refuses to start.

The first time you mount a new directory, ``ws`` restarts the container once. The restart ends every running Claude session. For this reason, ``ws`` says how many sessions are running and asks for confirmation first.

Bring In the Database
---------------------

To copy the dump of the customer into the working directory, run the following command on your machine:

.. code-block:: bash

   ws dump put ~/Downloads/customer.dump UP-12

Here, ``UP-12`` is the name of the working directory, not the name of the repository. The run restores the dump from there.

A dump that ``ws`` did not take may contain personal data, so the run asks you to confirm before it restores the dump. Confirm only with the consent of the data owner.

Start the Run
-------------

To open Claude in the working directory, run the following command on your machine:

.. code-block:: bash

   ws claude UP-12

Then start the upgrade in the Claude session:

.. code-block:: bash

   /orocommerce-upgrade:start-upgrade

The skill asks whether you upgrade a project or a package, and whether you want the assessment, the upgrade, or a theme rebuild. Then the start phase asks for the settings of the run:

* **Project** --- The git URL with the branch or tag, such as ``https://git.example.com/acme/shop.git 6.1.4``. You do not add the repository with ``ws repo add``. The run finds the official Oro application repository from the ``composer.json`` file of the project. The run asks for the repository only when it cannot tell.
* **Target version** --- An upgrade across two major versions or more needs an exact target.
* **Mode** --- Autonomous or interactive. For details, see `Autonomous or Interactive`_.
* **Theme** --- Rebuild, skip, or ask. The default is ask. With ask, the theme analysis estimates the page count, the slice count, and the hours. Your answer decides the next step. An interactive run stops there to ask. An autonomous run continues through the smoke and test phases and stops before the rebuild.

A missing token stops the start phase. The phase prints the ``ws credentials add`` command to run on your machine. Run the command there, then start again.

Assess First
------------

To scan the project before you commit to the upgrade, choose the assessment at the first question. The assessment works on its own branch, ``assessment/<workspace>``. Here, ``<workspace>`` is the name of the working directory.

The assessment commits the forward-compatible fixes that it can make on the current version to a local branch, ``forward-compat/<version>``. It also writes the ``pre-upgrade-report.md`` file. The report contains a go or no-go verdict and an estimate as a person-day range and a size. The estimate is a prior from past runs, not a quote.

When the verdict is go, push the ``forward-compat`` branch. Then start the upgrade in the same working directory. The upgrade starts from those commits.

What the Run Does
-----------------

The upgrade runs as a chain of phases. Each phase records its result, so a run survives a closed session. The chain includes the following phases:

.. csv-table::
   :header: "Phase", "Description"
   :widths: 20, 80

   "start", "Asks for the settings described above. Clones nothing."
   "baseline", "Clones the project, restores the dump or installs, takes a snapshot, and runs the old application."
   "merge", "Brings the code of the customer onto the target release."
   "composer", "Resolves and installs the packages of the target, then audits them."
   "patches", "Sorts the patches of the customer and rewrites the patches that no longer apply."
   "toolkit", "Runs the upgrade rules and static checks of Oro, and fixes what they find."
   "build", "Warms the cache, runs the migrations, and checks the schema."
   "assets", "Migrates the theme and builds the assets."
   "theme-analyze", "Inventories the old theme and estimates a rebuild."
   "smoke", "Runs the new application and walks the storefront and the back-office against the old application."
   "test", "Runs the static checks and the test suites of the customer, and writes the hand-off summary."
   "theme-foundation", "Plans the rebuild and, in interactive mode, asks you to sign off the plan. Then builds the design tokens and the page frame, which includes the header, footer, and menus."
   "theme-slices", "Builds the storefront area by area, with one reviewed and verified commit per slice."
   "theme-close", "Runs the performance audit and the accessibility audit for Web Content Accessibility Guidelines (WCAG) 2.1 AA. Then switches the storefront to the new theme."

The ``theme-foundation``, ``theme-slices``, and ``theme-close`` phases run only when the theme decision is rebuild. With skip, ``theme-analyze`` ends as not applicable too. All four phases end as not applicable when the project has no storefront or no customized theme.

To watch a run from your machine without reading its transcript, run the following command:

.. code-block:: bash

   ws watch UP-12 --upgrade

The command opens a read-only dashboard in your browser. The dashboard shows each phase with its status, time, and cost.

Autonomous or Interactive
-------------------------

The run works in one of the following modes:

* **Autonomous (recommended)** --- When a phase meets a decision, it tries to fix the problem. Then it asks a separate reviewer agent to decide by the preservation rules of Oro. The phase writes the decision in the ``run-progress.md`` file and continues. The run stops only for a question that it cannot settle, or for a question that is always yours.
* **Interactive** --- Every decision stops the run and waits for you.

Some decisions are yours in both modes. These decisions are the consent to restore personal data and a theme decision that is left open. In interactive mode, you also sign off the plan of the theme rebuild. An autonomous run goes on once the plan passes its checks. The run summary names the ``plan.md`` file for you to read.

A failure, such as a build that cannot be fixed, stops the run in both modes.

When the Run Ends
-----------------

The run commits locally and pushes nothing. You find the following results:

* The upgrade on the ``upgrade/<target>`` branch, in the ``target/<project>`` directory inside the working directory
* Each theme slice as its own commit
* The summaries in the ``.ai-upgrade/upgrade-project/`` directory: ``UPGRADE-REPORT.md``, ``pr-summary.md``, and, after a rebuild, ``theme/summary.md``

Review the results. Then turn the run into merge requests:

.. code-block:: bash

   /orocommerce-upgrade:publish

The skill makes one merge request per phase commit and one per theme entry, such as a foundation part or a slice. Each merge request is based on the one before it, so a reviewer reads the upgrade in order. The ``--group`` option joins neighbors into one request. The skill shows the plan first and pushes nothing until you choose **Publish**. It does not merge. Claude does not start the skill on its own.

Rebuild a Theme Without Upgrading
---------------------------------

To rebuild a customized storefront theme on the default theme of the version that the project already runs, choose the theme rebuild at the first question of ``start-upgrade``. The rebuild runs the same theme phases in its own working directory. Start with the steps in `Make the Working Directory`_. The rebuild ends the same way, with ``publish``.

Hand Over or Report a Problem
-----------------------------

The following commands build a local zip file and send nothing. Both zip files stay in the ``.ai-upgrade/handoff/`` directory, so copy them out before you remove the working directory.

* ``/orocommerce-upgrade:transfer`` --- Packs the reports, open items, and cost of the run for the developer who takes it over.
* ``/orocommerce-upgrade:feedback`` --- Packs the plugin defects that the run logged, with sensitive values masked, for Oro.

To start over, remove the working directory with ``ws workspace remove UP-12``. Push anything that you want to keep first.
