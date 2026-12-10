:title: Glossary of the OroCommerce AI Development Platform

.. meta::
   :description: Learn the terms that the OroCommerce AI Development Platform documentation uses for the environment, the plugins, and upgrades.

.. _ai-development-platform--concepts--glossary:

Glossary
========

The glossary defines the terms that the OroCommerce AI Development Platform documentation uses. The plugins and the ``ws`` launcher use the terms with the same meaning.

Names
-----

.. csv-table::
   :header: "Term", "Meaning"
   :widths: 25, 75

   "OroCommerce AI Development Platform", "The product, which consists of the Claude Code plugins and the environment that they run in. The short form is *AI Development Platform*. Its repository is ``oroinc/ai-dev-platform``."
   "OroMomentum", "Oro's AI program for OroCommerce delivery. You join it to get access to the AI Development Platform."
   "AI Upgrade", "The upgrade capability of the AI Development Platform. The ``orocommerce-upgrade`` plugin delivers it."
   "Claude Code", "Anthropic's AI coding assistant. The plugins extend it with Oro knowledge."

The Environment
---------------

.. csv-table::
   :header: "Term", "Meaning"
   :widths: 25, 75

   "ws", "The command-line launcher. It sets up the environment once, then creates and manages workspaces. Run it on your machine as ``./ws`` from the ``workspace/`` folder, or as ``ws`` after the setup puts it on your ``PATH``."
   "project", "A customer's OroCommerce application. Its code is stored in one or more repositories."
   "repository", "A git repository that you add to the platform once with ``ws repo add``. The platform either clones the repository or mounts it in place from a folder on your machine."
   "repository profile", "The record of where a repository comes from. It contains the git address of the repository and the token to use."
   "workspace", "One named unit of work, such as an implementation, a fix, or an upgrade. A workspace is usually named after its ticket. It contains one worktree for each repository and ref that the work needs."
   "worktree", "One repository at one ref inside a workspace, on its own branch."
   "application", "An Oro application inside a worktree. It has its own databases, search indexes, queues, mailbox, and web address."
   "snapshot", "A database dump that ``ws`` takes and keeps for each repository. A snapshot outlives the workspace in which it was taken."
   "dump", "A database export that you bring in from outside the platform with ``ws dump put``, for example, a customer's database."
   "run", "One orchestrator or upgrade run inside a workspace. ``ws watch`` shows a run as a live dashboard."
   "forge token", "A token for a git or package host, such as GitHub, GitLab, or a private Composer repository. The gate stores the forge tokens of the platform."
   "toolchain", "The container where you, Claude Code, and the applications run. It contains PHP, Node, database clients, browsers, and the plugins. It contains no forge token."
   "gate", "The container that stores your forge tokens. It is the only way out of the platform to the internet. It adds a token to a request on its way to the host that the token belongs to. It logs every host that the platform connects to."
   "controller", "The container that starts and stops the shared services. It is the only container with access to Docker."
   "shared services", "PostgreSQL, Elasticsearch, Redis, MongoDB, RabbitMQ, mail, and Portable Document Format (PDF) services. Each version runs in one container, which starts when an application needs it. Each application keeps its own database and indexes on these services."
   "dev mode", "The default way to run Claude. Claude runs in the toolchain with every plugin loaded, for development, upgrades, and theme rebuilds."

The Plugins
-----------

.. csv-table::
   :header: "Term", "Meaning"
   :widths: 25, 75

   "plugin", "A package of skills, agents, and reference files for Claude Code. Each AI Development Platform plugin covers one kind of work, such as review or upgrades."
   "skill", "The instructions and scripts for one job, such as reviewing a diff. Claude uses a skill when your request matches it. You can also call a skill by name, such as ``/orocommerce-review:review-changes``."
   "agent", "A subagent that a skill dispatches for one focused job, such as a review lens or a verifier."
   "marketplace", "The catalog from which Claude Code installs plugins. The AI Development Platform marketplace is named ``ai-dev-platform``."
   "orchestrator", "The ``/orocommerce-orchestrator:run`` skill. It takes one ticket through Plan, plan review, Execute, code review, and Verify, and it uses the other plugins as its roles."
   "run profile", "A set of conventions and constraints for one area that an orchestrator run follows, such as ``project`` or ``nuxt-storefront``. You select it with ``orchestrator.profile`` in the ``.oro-ai/config.json`` file."
   "human gate", "A point where a run stops for your decision, such as a plan sign-off, a fix to accept, a push, or a merge request to open."
   "project conventions", "The ``CLAUDE_*.md`` files that ``/orocommerce-foundation:setup`` writes into a project. ``CLAUDE_project.md`` is the file that you edit manually."
   ".oro-ai/config.json", "An optional file in your project that tunes plugin behavior, such as retries or the phases that run, without editing the plugins."

Upgrades
--------

.. csv-table::
   :header: "Term", "Meaning"
   :widths: 25, 75

   "pre-upgrade", "The first pipeline. For a project, it is a read-only scan that ends in an estimate and a go or no-go decision. For a package, it is the work that makes the package ready on its current Oro version."
   "project upgrade", "The pipeline that merges a customer's code onto the target Oro release, builds it, and smoke-tests it against the old application. It can then rebuild the storefront theme of the project."
   "package upgrade", "The pipeline that moves a bundle to the next Oro version and installs it into a target application."
   "source and target", "The application on the version that you upgrade from, and the application that becomes the new version. They run side by side in one workspace."
   "phase", "One step of a pipeline, such as merge, build, or smoke. A run records each phase when it ends, so the run can stop and resume."
   "theme rebuild", "A storefront theme that is built again from scratch on the new parent theme, with the old application as the specification."
   "slice", "One area of a theme rebuild, such as the product page or checkout, built and verified on its own."
   "publish", "The ``/orocommerce-upgrade:publish`` skill. It turns the commits of a finished run into stacked merge requests, one for each phase and one for each slice. Only you start it, and it pushes nothing until you agree."
   "working directory", "A workspace with no git at its root. A package upgrade uses a working directory to store its state, its clones, and its dumps."
