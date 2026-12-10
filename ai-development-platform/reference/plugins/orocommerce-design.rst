:title: orocommerce-design Plugin for Storefront Theme Design

.. meta::
   :description: Learn how the orocommerce-design plugin scaffolds a storefront child theme and applies a brand's colors, logo, and icons to it.

.. _ai-development-platform--reference--plugins--orocommerce-design:

orocommerce-design
==================

``orocommerce-design`` is an AI Development Platform plugin for storefront design work. It scaffolds a child theme that extends a parent theme. It also brands a theme from a design source with a color palette, a header logo, the no-image placeholder, and a favicon set.

When to Use It
--------------

Use the plugin in the following cases:

* You need a new storefront theme that extends a parent theme.
* You need to apply a brand's colors, logo, or icons to a new or existing theme, from Figma or from mockup images.

Use ``orocommerce-development`` instead for theme changes that are not branding, such as layouts, templates, components, and behavior. The ``apply-palette`` skill writes colors only. It lists typography, spacing, radii, and shadows as open items and leaves them to ``orocommerce-development``.

Install
-------

In the AI Development Platform, the plugin is already loaded. On your machine, run the following commands in a Claude Code session:

.. code-block:: bash

   /plugin marketplace add oroinc/ai-dev-platform
   /plugin install orocommerce-design@ai-dev-platform
   /reload-plugins

The plugin depends on ``orocommerce-foundation``, ``orocommerce-discovery``, ``orocommerce-development``, and ``orocommerce-testing``. The marketplace installs them with it.

Skills
------

.. csv-table::
   :header: "Skill", "Description"
   :widths: 30, 70

   "``/orocommerce-design:scaffold-theme``", "Creates an empty child theme with a ``theme.yml`` file that names its parent, an ``assets.yml`` file, and the SCSS entry structure. The theme is created in an existing custom bundle or in a minimal new one. The parent defaults to the active storefront theme of the project. The skill registers the theme for the build. On request, it adds a fixture that makes the theme visible in the back-office theme picker."
   "``/orocommerce-design:apply-palette``", "Derives a palette from the design and maps each color role to the color variables of the theme. The skill writes the overrides and rebuilds the theme. When the storefront runs, it checks the rendered colors in a browser."
   "``/orocommerce-design:apply-logo``", "Connects the header logo and the no-image placeholder for products and categories. It replaces ""OroCommerce"" with the brand name in two translation keys and a meta tag. It also fixes an SVG logo that has no width or height and would render at zero width."
   "``/orocommerce-design:create-favicon``", "Generates the favicon and app-icon set from one brand mark. The skill places the set in the ``favicons/`` folder of the theme and connects it in ``theme.yml``. It also checks that the application provides each icon file."

The skills read Figma when you give a Figma reference and a Figma Model Context Protocol (MCP) server is connected. Otherwise, they read mockup images.

To get exact colors from images, the ``apply-palette`` skill needs ImageMagick or Python 3 with Pillow. Without either, the skill reports approximate values.

Where You Decide
----------------

* ``apply-palette`` shows a mapping table and waits for one approval before it writes. In auto mode, it applies the mapping without this stop.
* ``scaffold-theme`` asks whether to copy the theme configuration of the parent, whether the brand has its own fonts, and whether to add the back-office fixture. It registers the theme but does not activate it.
* ``apply-logo`` asks whether the no-image placeholder stays scoped to the theme or also replaces the site-wide fallback.
* When you give a Figma reference but no Figma MCP server answers, the skills ask before they fall back to approximate values from an image.

Related
-------

* :ref:`orocommerce-discovery <ai-development-platform--reference--plugins--orocommerce-discovery>` --- Provides the ``create-design-plan`` skill, which turns a full design into a build-ready plan.
* :ref:`orocommerce-development <ai-development-platform--reference--plugins--orocommerce-development>` --- Implements theme changes beyond branding.
* :ref:`orocommerce-upgrade <ai-development-platform--reference--plugins--orocommerce-upgrade>` --- Calls ``scaffold-theme``, ``apply-logo``, and ``create-favicon`` in its storefront theme rebuild phases.
