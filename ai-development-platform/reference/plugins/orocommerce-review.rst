:title: orocommerce-review Plugin for the AI Development Platform

.. meta::
   :description: Learn how the orocommerce-review plugin reviews OroCommerce code changes through several lenses and explains a change before review.

.. _ai-development-platform--reference--plugins--orocommerce-review:

orocommerce-review
==================

``orocommerce-review`` is a plugin of the AI Development Platform that reads OroCommerce code changes. One skill reviews a change through three lenses. A fourth lens, frontend, joins them when the diff touches storefront files. The skill merges the findings of the lenses into one report with a severity on each finding. The other skill explains a change in about 150 words before anyone reviews it.

When to Use It
--------------

Use the plugin in the following cases:

* Before a change merges, on your local changes, a commit range, or a pull request
* To triage the comments that reviewers already left on a pull request
* To review a change again after fixes
* To understand a branch or a pull request before you review, merge, port, or take it over

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-review@ai-dev-platform
   /reload-plugins

The plugin depends on ``orocommerce-foundation``. The marketplace installs ``orocommerce-foundation`` with the plugin.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-review:review-changes``", "Reviews a pull request (GitHub or GitLab), your local changes, or a ``base...head`` range. The architecture, security, and best-practices lenses read every diff. A frontend lens joins them when the diff touches storefront or theme files. The ``comments`` argument triages the review comments that already exist on a GitHub pull request. The ``rereview`` argument checks each earlier finding against the current code and reviews the commits added since."
   "``/orocommerce-review:explain-change``", "Explains a pull request, a merge request, a branch, or the current branch in about 150 words. The explanation states why the change exists, what it does now, how it works, and which Oro risk areas to read first. Risk areas include migrations, the public API, access control lists (ACLs), datagrids, search mappings, and configuration. The skill reads the commits, the description, and the ticket before the diff. It raises no findings and does not check anything out."

To run a review on your local changes, run the following command in a Claude Code session:

.. code-block:: bash

   /orocommerce-review:review-changes local

Claude starts either skill on its own when you ask in plain words for a review or for an explanation of a change.

How Deep It Reads
-----------------

By default, each lens reads the diff once, on one model. A second reading runs every lens on every model in the ``review.finder-models`` pool. The pool has two models by default.

A second reading starts in the following cases:

* You add ``deep`` to the arguments, for example, ``/orocommerce-review:review-changes deep local``
* The diff touches a security surface, such as an authorization check, a raw query, a ``|raw`` filter, an ACL annotation, or a secret

The ``quick`` argument forces one reading, even on a security diff. The report states that the review used one reading.

A model different from the one that raised a blocking finding tries to refute the finding. The size of the diff does not change the depth of the review.

What It Produces
----------------

The merged report is saved to ``.oro-ai/review-latest.md``, even when the report has no findings. A finding that the refuting model breaks stays in the report as an advisory. The advisory includes the reason and the name of the model that refuted the finding. The finding no longer blocks.

The ``explain-change`` skill writes nothing. It prints the briefing.

Where You Decide
----------------

The review itself does not edit anything. After the skill presents the report, it may offer to post the report to the pull request or the merge request. It may also offer to apply the fixes that follow directly from a finding. Both actions wait for your explicit approval. Approving the report is not consent to fix. You pick each fix.

The ``explain-change`` skill only reads. It does not edit, commit, push, or post.

Make the Review a Gate
----------------------

The ``scripts/check-review-gate.sh`` script in the plugin fails when the report contains a finding at a blocking severity. The severities Blocker and Risk block by default. To change the blocking severities, set ``review.block-on`` in the ``.oro-ai/config.json`` file.

Run the script in continuous integration (CI) after the review, or from a git pre-push hook. Inside a session, the gate is advisory.

Related
-------

* :ref:`Configuration <ai-development-platform--reference--configuration>`, for the ``review.*`` settings
