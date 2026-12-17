:title: Oro Application Frontend Developer Documentation

.. meta::
   :description: Instructions in the storefront and back-office themes customization for the frontend developers

.. _dev-doc-frontend:

Frontend Developer Guide
========================

This guide explains how to customize and extend the built-in storefront and the back-office UI of OroCommerce with the OroCommerce theme and layout system, Twig templates, stylesheets, and JavaScript.

This guide is intended for frontend developers who customize the built-in storefront and the back-office UI.

This guide assumes familiarity with Twig, SCSS, and JavaScript, and with basic OroCommerce concepts, such as bundles, products, customers, and orders.

.. note:: For information about building a headless storefront as a separate application with the Storefront API, see the :ref:`Headless Storefront Developer Guide <dev-doc-headless-storefront>`. To compare the built-in and headless storefront approaches, see :ref:`Choosing a Storefront Approach <dev-doc-choosing-storefront-approach>`.

The guide has the following sections:

* :ref:`Storefront Design: Style Guide <frontend--storefront-design>` --- Explore the Figma design resources for creating and customizing storefront user interfaces.
* :ref:`Storefront Customization <dev-doc-frontend-storefront>` --- Customize and extend the built-in storefront with themes, layout updates, Twig templates, stylesheets, and JavaScript.
* :ref:`JavaScript Architecture <dev-doc-frontend-javascript>` --- Learn how JavaScript modules and components are organized in the built-in storefront and the back-office UI.
* :ref:`Back-Office Customization <dev-doc-frontend-back-office-theming>` --- Customize the appearance and behavior of the back-office UI.
* :ref:`PNPM Package Manager <frontend--pnpm-package-manager>` --- Manage the JavaScript dependencies of the application with PNPM.
* :ref:`Right-to-Left UI Support <frontend--rtl-support>` --- Enable and develop user interfaces for languages written from right to left (RTL).
* :ref:`Accessibility <frontend--accessibility>` --- Make storefront components and interactions accessible to users of assistive technologies.
* :doc:`Incompatibilities in 7.0 LTS <frontend-incompatibility/index>` --- Update existing customizations for the frontend changes in OroCommerce 7.0.

To start with the built-in storefront, see the storefront :ref:`Quick Start <dev-doc-frontend-layouts-quick-start>`.

.. admonition:: Business Tip

    Planning to invest in a digital commerce solution? Read our platform comparison guide to explore and review the |top B2B eCommerce platforms|.



.. toctree::
    :titlesonly:
    :hidden:
    :maxdepth: 1

    choosing-a-storefront-approach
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
