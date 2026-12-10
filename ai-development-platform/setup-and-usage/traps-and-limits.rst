:title: Traps and Limits of the OroCommerce AI Development Platform

.. meta::
   :description: Find fixes for the most common problems with the OroCommerce AI Development Platform and learn the known limits of the platform.

.. _ai-development-platform--setup-and-usage--traps-and-limits:

Traps and Limits
================

This page lists the problems that new users of the OroCommerce AI Development Platform hit most often, with their fixes. It also lists the known limits of the platform.

Symptoms and Fixes
------------------

Run the ``ws`` commands in the following table on your machine, not in a Claude session.

.. csv-table::
   :header: "Symptom", "Fix"
   :widths: 30, 70

   "The browser warns about the certificate.", "Run ``ws setup`` again and answer yes to trusting the certificate authority (CA). On Linux, install the ``libnss3-tools`` package first."
   "The address does not open.", "Make sure that the application runs. To start it, run ``ws workspace start <workspace>``. Safari does not resolve ``*.localhost`` names. Use another browser, or use the ``.wip`` suffix with the proxy setting."
   "A port is already in use.", "Run ``ws setup`` again. The command moves a busy port to the next free port."
   "The clone or Composer is refused.", "A token is missing for that host. Run ``ws credentials add <host>`` on your machine. Do not run it in a session. The ``ws credentials list`` command shows which hosts still need a token."
   "GitLab answers ``404 Project Not Found``.", "The cause is the same. GitLab hides a project from a request with no token. Run ``ws credentials add <host>``."
   "Claude cannot see your dump.", "The file is outside the platform. Install from the file with ``ws workspace install <workspace> --dump <file>``, or copy the file in with ``ws dump put``."
   "An install stopped.", "The log of the install is in the ``var/logs/`` directory of the application. It is named ``ws-install-<env>-<time>.log``, and ``ws status`` names it. Run the install again. The install offers to continue from the step that stopped."
   "The image has no ``php 8.x`` or ``node NN``.", "The image has PHP 8.1 to 8.5 and Node 16 to 24. Check the ``.php-version`` and ``.nvmrc`` files of the project."
   "Claude still runs Docker steps.", "The ``CLAUDE*.md`` files of the repository contain the old instructions. Run ``/orocommerce-foundation:setup`` in a platform session."
   "Two pieces of work blur together.", "Use one workspace per session. Open the second piece with its own ``ws claude <workspace>`` command."
   "Claude asks you to sign in again.", "The home volume of Claude was removed. Sign in once more."
   "The disk is filling up.", "Run ``ws disk`` to see what takes the space. Run ``ws tidy`` to free the space. The command asks first."
   "A plugin did something wrong.", "Run ``/orocommerce-foundation:report-feedback`` in the Claude session. The skill shows you everything that it would send before it sends anything."

In the commands, replace each placeholder in angle brackets with your own value, such as the workspace, the host, or the file.

When none of these fixes applies, collect the following information:

* The command that you ran
* What the command printed
* The log that the command names on its last line
* The output of ``ws status``

If you can open issues on the ``oroinc/ai-dev-platform`` repository, open an issue with ``ws`` in the title. Otherwise, send the information to your Oro contact.

Known Limits
------------

The AI Development Platform has the following limits:

* The first image build runs on your machine and takes tens of minutes. The platform has no prebuilt images.
* Only the catalog services of the platform run, and PostgreSQL is the only database. The extra services of a project, such as ngrok, do not run.
* Every Claude session can read every workspace, dump, and database on the platform. Separate names keep applications from colliding by mistake. They do not keep one session out of the data of another session.
* No command removes old dumps and snapshots. Delete the dumps and snapshots that you no longer need yourself.
* On macOS, the default storage keeps the code inside Docker, where your editor cannot open it. Reach the code with ``ws shell``, or switch with ``ws setup --storage hostfs``. The switch makes installs slower. The two storage options keep separate copies.
* A full project upgrade runs for many hours, and longer with the theme rebuild. Watch the upgrade with ``ws watch <workspace> --upgrade``.
