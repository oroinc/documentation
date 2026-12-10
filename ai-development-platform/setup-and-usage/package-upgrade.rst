:title: Upgrade a Package with the OroCommerce AI Development Platform

.. meta::
   :description: Learn how to move an Oro package to the next Oro version with the orocommerce-upgrade plugin in the OroCommerce AI Development Platform.

.. _ai-development-platform--setup-and-usage--package-upgrade:

Upgrade a Package
=================

This guide describes how to move an Oro package, also called a bundle, to the next Oro version with the ``orocommerce-upgrade`` plugin. The upgrade is done when the run reports all phases complete. The ``upgrade/<target>`` branch then contains the bundle on the new version, installed in an application of that version, with its tests and storefront smoke checks passing.

A package upgrade has two pipelines. Run them in the following order:

* **Pre-upgrade package** --- Makes the bundle ready on the version that it runs now. The pipeline covers Composer, continuous integration (CI), tests, code style, storefront smoke checks, and the README file. The pipeline runs nine phases.
* **Upgrade package** --- Moves the bundle to the next version and installs it into an application of that version. The pipeline runs ten phases. It reuses the settings of a finished pre-upgrade. It can also run on its own and ask for the settings.

Before You Start
----------------

Make sure that the following conditions are met:

* The AI Development Platform is set up. See :ref:`Get Started <ai-development-platform--setup-and-usage--get-started>`.
* You have the git URL of the package and its base branch, such as ``maintenance/6.1``.
* For a private repository or private Composer packages, the token of the host is stored. To see which hosts still need a token, run ``ws credentials list`` on your machine.

Complete the steps in the order in which the following sections appear.

Make the Working Directory
--------------------------

A package upgrade runs in a working directory. A working directory is a workspace with no git at its root. To make a working directory, run the following command on your machine:

.. code-block:: bash

   ws workspace create acme-custom-extension --dir ~/upgrades/acme-custom-extension

With a path after ``--dir``, the directory is on your machine and opens in your editor. The first time you mount a new directory, ``ws`` restarts the container once. The restart ends every running Claude session. For this reason, ``ws`` asks for confirmation first.

Run the Pre-Upgrade
-------------------

To open Claude in the working directory, run the following command on your machine:

.. code-block:: bash

   ws claude acme-custom-extension

Then start the upgrade in the Claude session:

.. code-block:: bash

   /orocommerce-upgrade:start-upgrade

Choose **package**, then choose the assessment. The first phase asks every question that the run needs. The later phases ask nothing. The first phase asks for the following information:

* The repository URL and the base branch of the package, such as ``https://github.com/acme/countries-config maintenance/6.1``
* The host application and its version
* The mode, autonomous or interactive, as in :ref:`Upgrade a Project <ai-development-platform--setup-and-usage--project-upgrade>`
* The work branch, the commit author, and whether to run CI

Then the run completes the remaining phases on its own. The phases are ``init``, ``manifest``, ``baseline``, ``unit-test``, ``functional-test``, ``code-style``, ``smoke``, and ``docs``.

Run the Upgrade
---------------

In the same Claude session, or in a new session in the same working directory, run ``/orocommerce-upgrade:start-upgrade`` again. Choose **package**, then choose the upgrade. After a finished pre-upgrade, the skill asks only for the target version and the target branch. The default target branch is ``upgrade/<target>``.

The upgrade runs the following phases: ``start``, ``baseline``, ``manifest``, ``toolkit``, ``theme``, ``code-style``, ``provision``, ``test``, ``smoke``, and ``docs``.

To watch either run from your machine, run the following command:

.. code-block:: bash

   ws watch

The command asks which workspace to use, then opens the dashboard of its newest run. If the workspace also has a later orchestrator run, add the ``--upgrade`` option to see the upgrade.

When the Run Ends
-----------------

The run ends with the following message:

.. code-block:: text

   all complete: review upgrade/<target>

Review the branch and push it yourself when it is ready. The ``/orocommerce-upgrade:publish`` skill does not apply to a package run.

Where the Run Keeps Its Files
-----------------------------

The run stores its files in the working directory:

.. csv-table::
   :header: "Path", "Contents"
   :widths: 25, 75

   "``.ai-upgrade/``", "The state and the reports of the run."
   "``source/``", "The package and its host application, cloned at the current version."
   "``target/``", "A worktree of each clone, becoming the new version."
   "``dumps/``", "The test-database snapshots of the run. A package run installs with the sample data and does not take a customer dump."

A missing token stops the phase that needs it. The phase prints the ``ws credentials add <host>`` command to run on your machine. Replace ``<host>`` with the host name.

To hand the run over or report a plugin defect, see :ref:`Upgrade a Project <ai-development-platform--setup-and-usage--project-upgrade>`.
