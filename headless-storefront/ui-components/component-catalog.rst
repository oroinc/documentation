:title: Component Catalog | OroCommerce Headless Storefront

.. meta::
   :description: The Vue 3 components, composables, and directives of the UI component library, grouped by purpose, with a short description of each

.. _dev-doc-headless-storefront-ui-components-component-catalog:

Component Catalog
=================

This page lists the Vue 3 components, composables, and directives exported from ``@oroinc/commerce-ui-vue``. Import them by name, for example, ``import { Button } from '@oroinc/commerce-ui-vue'``. In a Nuxt application with the ``@oroinc-enterprise/commerce-ui-nuxt`` module, use the components with the ``Oro`` prefix, for example, ``<OroButton>``, without an import (see :ref:`Framework Integration <dev-doc-headless-storefront-ui-components-framework-integration>`).

For the props of a component, see its TypeScript type in ``@oroinc/commerce-ui/types``. The slots and events are defined in the component file.

Forms
-----

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Purpose
   * - ``Form``
     - Validates a ``state`` object with a ``schema`` and submits it (see `Form Validation`_)
   * - ``Field``
     - Binds one path of the form state to a control and shows its errors
   * - ``FormErrors``
     - Renders the error messages of a form or of a field
   * - ``FormActions``
     - Container for the action buttons of a form
   * - ``Input``
     - Styled native input that accepts all native attributes and events
   * - ``Label``
     - Native ``<label>`` element
   * - ``Checkbox``
     - Styled native checkbox bound to a boolean or an array ``v-model``
   * - ``Radio``
     - Styled native radio button bound to the ``v-model`` of its group
   * - ``Switcher``
     - Checkbox styled as a switch
   * - ``Select``
     - Styled single-value select: a button that opens a listbox
   * - ``Button``
     - Button with variants, sizes, an optional icon, and a busy state
   * - ``ButtonGroup``
     - Row of buttons shown as one control

Shopping
--------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Purpose
   * - ``QuantitySelector``, ``QuantitySelectorField``, ``QuantitySelectorButton``
     - Quantity field with decrease and increase buttons, and its parts
   * - ``UnitControl``
     - Unit selection of a quantity field: a label for one unit, a toggle for two units, and a select for more units
   * - ``QuantityUnitSelector``
     - Quantity selector combined with a unit control
   * - ``NoPrice``
     - Muted text shown instead of the price of a product without a price

Navigation and Menus
--------------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Purpose
   * - ``NavigationRoot``, ``Navigation``, ``NavigationMenu``, ``NavigationMenuVertical``, ``NavigationStack``, ``NavigationPopup``, ``NavMenu``, ``NavBreadcrumbs``
     - Site navigation menu built from nested lists of links, for desktop and mobile layouts
   * - ``ListMenu``, ``MegaMenu``, ``ColumnMenu``, ``StackMenu``
     - Menu layouts: a list, a mega menu, columns, and a stack of levels
   * - ``NavItem``, ``NavLink``, ``NavAction``, ``SubMenu``, ``FloatingSubMenu``, ``MegaSubMenu``, ``HeadNavLink``
     - Items, links, submenu triggers, and submenus of a menu
   * - ``Breadcrumbs``
     - Breadcrumb trail as an ordered list inside a ``nav`` landmark
   * - ``Pagination``
     - Page buttons with previous and next arrows
   * - ``SkipTo``
     - Panel for keyboard users to skip the repeated parts of a page and move to a landmark

Search
------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Purpose
   * - ``SearchWidget``
     - Search form with the query field, the reset button, and the cancel button
   * - ``SearchContainer``
     - Wrapper for the search widget and its suggestions
   * - ``SearchAutocomplete``, ``SearchAutocompleteList``, ``SearchAutocompleteItem``, ``SearchAutocompleteBlock``, ``SearchAutocompleteNoFound``
     - Autocomplete suggestions under the search widget, and the message for a search without results

Overlays
--------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Purpose
   * - ``Dialog``
     - Modal dialog with a backdrop, a focus trap, and closing with Escape
   * - ``Backdrop``
     - Dimmed overlay behind a dialog or another overlay
   * - ``Dropdown``, ``DropdownTrigger``, ``DropdownMenu``, ``DropdownModalMenu``, ``DropdownItem``, ``DropdownItems``, ``DropdownDivider``, ``DropdownHeader``, ``DropdownSearch``
     - Panel attached to a trigger, and its parts: menus, items, dividers, headers, and a search field
   * - ``TeleportOnMounted``
     - Renders its content in place on the server and in the first client render, and moves the content to the ``to`` target after the component is mounted

Notifications
-------------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Purpose
   * - ``Notification``
     - Static message with an icon and a label
   * - ``NotificationFlash``
     - Flash message with an accent bar, an icon, a label, and optional actions
   * - ``Toast``
     - Floating container of flash messages that closes each message when its timer ends. Add messages with the ``useToast()`` composable

Media
-----

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Purpose
   * - ``Icon``
     - Icon from the SVG sprite of the library
   * - ``Picture``
     - Image in a ``<picture>`` element, with optional ``<source>`` elements
   * - ``NoImage``
     - Placeholder image for a product without an image
   * - ``Gallery``
     - Carousel of product images with thumbnails and a full-size preview
   * - ``Carousel``
     - Slider built on Embla Carousel, with optional arrows, dots, and thumbnails
   * - ``Sticker``
     - Label in a corner of a product image or card
   * - ``StatusLabel``
     - Label that shows the status of an element or emphasizes one of its characteristics, such as a sale

Layout
------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Component
     - Purpose
   * - ``Grid``, ``GridCol``
     - CSS grid container and its cells
   * - ``LayoutContainerQuery``
     - Wrapper that makes its content area a size container for ``@container`` queries
   * - ``LayoutStickyContainer``
     - Wrapper that sticks to the block-start edge of its scroll container
   * - ``DataGridToolbar``, ``DataGridToolbarItem``
     - Toolbar with start, center, and end areas, and its items
   * - ``Table``
     - Data table with column headers, an optional caption, and a row header column
   * - ``AccordionItem``
     - Section that shows and hides its content
   * - ``Toggle``, ``ToggleOption``
     - Radio group shown as one toggle control, and its options
   * - ``StyledScrollbar``
     - Scrollable wrapper with a slim scrollbar in the theme colors
   * - ``Skeleton``, ``SkeletonGroup``, ``SkeletonRow``, ``SkeletonBody``, ``SkeletonItem``
     - Loading placeholder that keeps the space of the content until the content is loaded, with preset layouts for product items

Component Parts
---------------

The following component parts are not exported from ``@oroinc/commerce-ui-vue``:

* the ``Dialog`` parts, such as ``DialogHeader``, ``DialogBody``, and ``DialogFooter``;
* the ``Carousel`` parts, such as ``CarouselArrows``, ``CarouselDots``, and ``CarouselThumbnails``;
* ``GalleryPopup``;
* the skeleton presets for product items.

Import these parts from their files:

.. code-block:: ts

   import DialogHeader from '@oroinc/commerce-ui-vue/components/dialog/DialogHeader.vue';

The Nuxt module registers these parts as well, for example, as ``<OroDialogHeader>``.

Composables
-----------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Composable
     - Purpose
   * - ``useOroForm``
     - Form state, validation, and submission without the ``Form`` component
   * - ``useToast``
     - Adds, updates, and removes toast messages
   * - ``useFocusTrap``
     - Keeps the keyboard focus inside a container
   * - ``useReducedMotion``
     - Read-only ref that is ``true`` when the browser asks for reduced motion
   * - ``useRepeatOnHold``
     - Repeats an action while a pointer holds a control pressed
   * - ``useUniqueId``
     - Returns an element ID that is unique on the page
   * - ``useUIAttrs``
     - Merges the default class names of a component with the class names passed in its ``attrs`` prop (see :ref:`Extending Components <dev-doc-headless-storefront-ui-components-extending-components>`)

Directives
----------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Directive
     - Purpose
   * - ``vTooltip``
     - Shows a styled tooltip with the text of the ``title`` attribute of the element
   * - ``vPlacement``
     - Measures an element against its anchor element and writes the result into CSS custom properties
   * - ``vScrollShadow``
     - Sets classes that show a shadow at each edge with hidden scrolled content

.. _dev-doc-headless-storefront-ui-components-component-catalog--validation:

Form Validation
---------------

The ``Form`` component and the ``useOroForm`` composable validate the form values with the ``schema`` option. The option accepts one of the following values:

* any |Standard Schema|, for example, a Zod or Valibot object, or ``fields({ name: [notBlank(), length({ max: 255 })] })`` from ``@oroinc/validation``;
* a validate function that checks all values and returns the errors;
* a list of schemas and validate functions.

The library does not include validation rules or error messages for them, and it does not depend on a validator. The validation library (``@oroinc/validation``) provides constraints for the server-side validation rules of OroCommerce.

Error Messages
^^^^^^^^^^^^^^

``FormErrors`` reads the text of each error from the resolver provided under the ``formErrorTextKey`` injection key, for example, a resolver that reads messages from the locale catalog of your application. Without a resolver, the ``toMessageText`` function fills in the placeholders of the message template returned by the schema.

The library adds the following errors of its own:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Error code
     - Condition
   * - ``schema_failed``
     - A schema or a validate function throws an exception. The ``Form`` component and the ``useOroForm`` composable add this error
   * - ``submit_failed``
     - The submit handler of the form throws an error, and ``toFormErrors`` does not return errors for it. Only the ``Form`` component adds this error. In a form built with ``useOroForm`` alone, the ``submit()`` method throws the error again

The ``formMessages`` export contains the English templates of these errors. Their keys start with the ``oro.form.`` prefix (``formMessageKeyPrefix``), so an application that uses another validator can translate them too.

.. include:: /include/include-links-dev.rst
   :start-after: begin
