:title: orocommerce-upgrade Plugin for the AI Development Platform

.. meta::
   :description: Learn how the orocommerce-upgrade plugin upgrades an Oro package or project to the next Oro version and rebuilds a storefront theme.

.. _ai-development-platform--reference--plugins--orocommerce-upgrade:

orocommerce-upgrade
===================

``orocommerce-upgrade`` is a plugin of the AI Development Platform that upgrades an Oro package or project to the next Oro version. The plugin also rebuilds the storefront theme of a project.

The plugin has five pipelines. The four upgrade pipelines share one backward-compatibility corpus and one set of merge rules. All five pipelines share one set of quality gates. Each pipeline is a chain of phases. An orchestrator runs the chain and resumes it after an interruption. The run keeps its state in its working directory, which makes the resume possible.

When to Use It
--------------

Use the plugin in the following cases:

* A project needs an estimate and a go or no-go decision before an upgrade
* A project or a bundle must move to the next Oro version
* The customized storefront theme of a project should be rebuilt on the parent theme of the new version, after an upgrade or with no version change

Where It Runs
-------------

The plugin runs only inside the AI Development Platform, where ``ws claude`` loads it. Do not use the plugin in a Claude Code session on your machine.

Every environment step runs a recipe of ``orocommerce-workspace``. The plugin depends on the following plugins, which the platform loads with it:

* ``orocommerce-foundation``
* ``orocommerce-design``
* ``orocommerce-development``
* ``orocommerce-review``
* ``orocommerce-workspace``

Every pipeline runs in a working directory. A working directory is a workspace with no git at its root. The working directory contains the following items:

* ``.ai-upgrade/`` --- The state of the run.
* ``source/`` and ``target/`` --- The clones.
* ``dumps/`` --- The database dumps.

The container cannot write keys or read files on your machine. A token that you paste into a session reaches the model. For these reasons, the following steps stay on your machine. When a step is missing, the phase that needs it stops and prints the command to run:

.. csv-table::
   :header: "Command", "Description"
   :widths: 35, 65

   "``ws workspace create <name> --dir [<path>]``", "Creates the working directory of a run once. With a path, the folder is on your machine. Without a path, the folder stays inside the platform."
   "``ws dump put <file> <name>``", "Copies a customer database dump into the ``dumps/`` folder of the working directory ``<name>``, where the run restores it."
   "``ws credentials add <host>``", "Stores the token of a host that ``ws credentials list`` lists as missing."

Skills
------

The skills in the following table are the skills that you type. Invoke each skill as ``/orocommerce-upgrade:<skill>``.

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``start-upgrade``", "Asks whether you upgrade a project or a package. It also asks whether you want the assessment, the upgrade, or a theme rebuild. The skill checks that the session runs in the platform and that the working directory exists. Then it hands over to the orchestrator of the pipeline."
   "``pre-upgrade-package-all``, ``upgrade-package-all``, ``pre-upgrade-project-all``, ``upgrade-project-all``, ``rebuild-theme-all``", "Run the orchestrators. Each orchestrator runs the phases of its pipeline in order. It skips a completed phase, stops at the first failed or blocked phase, and resumes after an interruption."
   "``publish``", "Turns a finished ``upgrade-project`` or ``rebuild-theme`` run into stacked merge requests. The skill creates one merge request for each phase commit and one for each theme entry. Each merge request targets the branch before it. The ``--group`` option joins neighboring merge requests into one request. The skill shows the plan and pushes nothing until you choose Publish. It does not merge."
   "``transfer``", "Packs a paused or finished run for the developer who takes it over. The pack contains the reports, tests, parked items, and cost of the run, plus the continuous integration (CI) pin changes of the version hop. The skill checks the pack for secrets and saves it in one local zip file. It sends nothing."
   "``feedback``", "Packs what the plugin got wrong in a run, with the defect log and the metrics. The skill checks the pack for secrets and saves it in one local zip file for the maintainers of the plugin. It sends nothing."
   "``watch``", "Opens a read-only dashboard of a running or finished run from a second session. The dashboard shows phases, status, time, tests, commits, and the health of both sides. The ``ws watch <workspace> --upgrade`` command on your machine opens the same dashboard."

Claude starts ``start-upgrade``, the orchestrators, and ``watch`` on its own. When you ask Claude in plain words to upgrade, assess, or rebuild a theme, Claude starts ``start-upgrade``. Claude does not start ``publish``, ``transfer``, or ``feedback`` on its own. You type these skills.

Phase Skills
^^^^^^^^^^^^

Every phase of every pipeline is a skill of its own, such as ``upgrade-project-merge`` or ``rebuild-theme-slices``. Claude does not start a phase skill on its own. An orchestrator runs the phase skills in order. You can also type a phase skill to run that phase alone.

The first phase of each pipeline is its entry skill, such as ``upgrade-project-start``. Type the entry skill to skip the questions of ``start-upgrade``. The entry skill asks every question of the run and records the answers. Then it stops and names the next phase. Run the orchestrator for the rest of the chain.

The :ref:`Skill Catalog <ai-development-platform--reference--skill-catalog>` lists every phase skill.

Pipelines and Phases
--------------------

.. csv-table::
   :header: "Pipeline", "Description", "Phases"
   :widths: 18, 47, 35

   "Pre-upgrade package", "Brings a bundle to readiness on its current version. The work covers Composer, CI, tests, code style, storefront smoke checks, and the README file.", "``start``, ``init``, ``manifest``, ``baseline``, ``unit-test``, ``functional-test``, ``code-style``, ``smoke``, ``docs``"
   "Upgrade package", "Moves a bundle to the next version and installs it into an application of that version.", "``start``, ``baseline``, ``manifest``, ``toolkit``, ``theme``, ``code-style``, ``provision``, ``test``, ``smoke``, ``docs``"
   "Pre-upgrade project", "Scans a project and commits the forward-compatible fixes that it can make on the current version to a local branch, ``forward-compat/<version>``. The pipeline produces a banded estimate and a go or no-go decision. It builds no target.", "``start``, ``baseline``, ``analyze``, ``forward-compat``, ``report``"
   "Upgrade project", "Merges the code of the customer onto the target release and builds it. The pipeline smoke-tests the result against the old application. It can also rebuild the storefront theme.", "``start``, ``baseline``, ``merge``, ``composer``, ``patches``, ``toolkit``, ``build``, ``assets``, ``theme-analyze``, ``smoke``, ``test``, ``theme-foundation``, ``theme-slices``, ``theme-close``"
   "Rebuild theme", "Rebuilds a customized storefront theme on the default theme of the version that the project already runs.", "``start``, ``baseline``, ``analyze``, ``foundation``, ``slices``, ``close``"

The ``theme`` phase of the package upgrade ports the storefront files of the bundle. The phase is not a theme rebuild, because a package has no theme rebuild.

For walkthroughs, see :ref:`Upgrade a Project <ai-development-platform--setup-and-usage--project-upgrade>` and :ref:`Upgrade a Package <ai-development-platform--setup-and-usage--package-upgrade>`.

The Theme Rebuild
-----------------

A project upgrade moves the customized storefront theme of the customer to the new version. The same run can then rebuild that theme from scratch on the new parent theme. The old application keeps running as the specification, and the rebuild is measured against it.

The ``rebuild-theme`` pipeline runs the same work with no version change. Both sides run one version. The new theme is built on the ``rebuild-theme/<theme>`` branch.

.. csv-table::
   :header: "Phase", "Description"
   :widths: 25, 75

   "``theme-analyze``", "Runs after ``assets``, without a browser. The phase inventories the customizations of the old theme and the pages of the storefront. It builds the queue of entries, which contains a lint entry, the foundation parts (tokens and frame), the slices, and the closing entries. The phase also estimates the hours and records the decision."
   "``theme-foundation``", "Runs after ``test``. The phase reads both storefronts in a browser, completes the plan, and takes the sign-off for the plan. Then it makes the project code pass its linters, builds the design tokens and the page frame (header, footer, and menus), passes the exit gate, and calibrates."
   "``theme-slices``", "Builds one queue entry in each pass. A pass contains rulings, the build, the gates, the verifier, and the review gate with the frontend lens. The phase stays in progress across sessions until every entry is done."
   "``theme-close``", "Captures every page again and runs the Web Content Accessibility Guidelines (WCAG) 2.1 AA audit and the performance audit. The phase fixes what the audits find and switches the storefront to the new theme. Then it writes the ``theme/summary.md`` file."

In the ``rebuild-theme`` pipeline, the same phases are named ``analyze``, ``foundation``, ``slices``, and ``close``.

Every queue entry ends as one local commit on the branch of the run. The commit has the tag ``ai-upgrade/<root-key>/theme/<id>``. An entry that needs a change to a shared file parks itself. It adds an amendment to the part that owns the file.

By default, one entry is limited to 1500 changed lines and 60 files, because each entry becomes one merge request at publish. Nothing is pushed until you run ``publish``.

The Theme Policy
^^^^^^^^^^^^^^^^

The theme policy of the run decides whether the theme phases run:

.. csv-table::
   :header: "Value", "Result"
   :widths: 25, 75

   "``rebuild``", "The theme phases run."
   "``skip``", "The theme phases end as not applicable."
   "``ask`` (the default)", "The ``theme-analyze`` phase reports the page count, the slice count, and the hours. In an interactive run, the run stops, and your answer sets the policy. In an autonomous run, the phase records the decision as undecided. The ``smoke`` and ``test`` phases still run, and ``theme-foundation`` stops until you set the policy."

The theme phases also end as not applicable in the following cases:

* The project has no storefront.
* The source and target versions are the same in a project upgrade.

When the old theme has no customization, ``theme-analyze`` completes. The other three theme phases end as not applicable.

The Verifier
^^^^^^^^^^^^

Before an entry is completed, the ``theme-verifier`` agent compares the new storefront with the old storefront. The agent did not write the code of the entry, and it fixes nothing. The agent performs the following checks:

* Measures every page of the entry families against the tolerances of the preset of the run
* Sweeps both storefronts between breakpoints
* Compares the hover, focus, and active states
* Walks the controls of the old page on the new page
* Runs axe

The agent has no verdict for "close enough". It gives every failing group one of the following results, with the reading behind it:

* ``fail``
* ``data``
* ``ruling``
* ``deferred``
* ``finding``
* ``cleared``

The ``review.html`` file beside the report of the agent shows the screenshots of each finding side by side.

A missing ``axe-core`` package is reported as a skipped check, not as a pass.

Autonomous or Interactive
-------------------------

The ``start`` phase of each run asks for the mode and freezes the mode for the run.

* **Interactive** --- A decision stops the phase and waits for you. In ``theme-slices``, Claude gives you the path to the ``rulings.html`` file and asks for the rulings of each entry, up to four at a time. The entry waits until every expected ruling is answered. The sign-off for the theme plan is a question to you.
* **Autonomous** --- A phase first tries to fix the problem. Then it hands the decision to the ``adjudicator`` agent, which applies the preservation policy of the plugin. The verdict is written to the progress log of the run, and the run continues. In ``theme-slices``, the precedence of the preset decides the rulings, and the run marks them as automatic. When the preset cannot settle a question, the run uses the behavior of the new version. The description of each entry lists these rulings, so you can overturn them before you publish. ``publish`` gives the description to the merge request of the entry. The theme plan continues once its gate passes.

Both modes commit locally only. Merge requests come only from ``publish``, which you start. ``publish`` pushes nothing until you agree to its plan. The mode of the run does not apply to ``publish``.

Where You Decide
----------------

* The assessment ends in a banded estimate and a go or no-go decision. You decide whether to start the upgrade.
* Restoring a customer dump that ``ws`` did not take needs your acknowledgement that the dump may contain personal data. This applies in both modes. Give the acknowledgement only with the consent of the data owner.
* A theme decision left at ``ask`` in an autonomous run waits for you before ``theme-foundation``.
* Some decisions also stop an autonomous run:

  * A question that the ``adjudicator`` agent cannot settle
  * A decision in a class that you listed under ``policies.alwaysAsk``
  * A security risk about credentials, permissions, personal data, or injection that survives its refutation
  * A finding against a live endpoint
  * A blocker that survives the last review round
  * A job that is still running at its time ceiling
  * Running a destructive phase again

* Read the ``UPGRADE-REPORT.md`` file in ``.ai-upgrade/<pipeline>/`` and decide when to publish. For a package run, push the branch yourself, because ``publish`` does not apply.

Related
-------

* :ref:`Upgrade a Project <ai-development-platform--setup-and-usage--project-upgrade>`
* :ref:`Upgrade a Package <ai-development-platform--setup-and-usage--package-upgrade>`
