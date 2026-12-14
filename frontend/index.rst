:title: Oro Application Frontend Developer Documentation

.. meta::
   :description: Instructions in the storefront and back-office themes customization for the frontend developers

.. _dev-doc-frontend:

Frontend Developer Guide
========================

This documentation provides instruction on how to customize OroPlatform-based applications look and feel with themes.

There are two types of themes:

 - :ref:`Storefront themes <dev-doc-frontend-storefront>` used for OroCommerce storefront
 - :ref:`Back-Office themes <dev-doc-frontend-back-office-theming>` used for Oro application back-office

.. hint:: Back-office themes cannot be used in the storefront and vice-versa.

:ref:`Storefront Design: Style Guide <frontend--storefront-design>` guides you on how to create and customize OroCommerce storefront theme using Figma.

All the themes use the same :ref:`Javascript Architecture <dev-doc-frontend-javascript>` except for the way the JS modules are registered.

:ref:`Right to Left UI Support <frontend--rtl-support>` guides you on how to enable "Right to Left" text direction UI.

:ref:`Accessibility <frontend--accessibility>` explains how to build storefront components that screen reader users can perceive and operate, for example, how to announce dynamic changes with ARIA live regions.

.. admonition:: Business Tip

    Planning to invest in a digital commerce solution? Read our platform comparison guide to explore and review the |top B2B eCommerce platforms|.



.. toctree::
    :titlesonly:
    :hidden:
    :maxdepth: 1

    Storefront Design <storefront-style-guide/index>
    storefront/index
    javascript/index
    back-office/index
    pnpm-package-manager
    rtl-support
    accessibility/index
    Incompatibilities in 7.0 LTS <frontend-incompatibility/index>

.. include:: /include/include-links-seo.rst
   :start-after: begin
