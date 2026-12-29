:title: Extending Components | OroCommerce Headless Storefront

.. meta::
   :description: Change the class names, the styles, and the markup of the UI library components, wrap a component in your own component, and replace a component in a Nuxt application

.. _dev-doc-headless-storefront-ui-components-extending-components:

Extending Components
====================

You can adapt the Vue 3 components of the UI component library without changing the library code:

* pass content into the slots of a component;
* change the class names of a component with the ``attrs`` prop;
* change the styles with CSS custom properties and cascade layers;
* wrap a component in your own component;
* build your own component with the composables and the helper functions of the library.

Slots
-----

Many components have named slots for parts of their markup. For example, the ``button-icon`` slot of ``Button`` replaces the icon, and the ``before`` and ``after`` slots of the dialog header add content around the title. For the slots of a component, see the ``<slot>`` elements in its file under ``@oroinc/commerce-ui/components/``.

Class Names
-----------

Components that use the ``useUIAttrs`` composable accept an ``attrs`` prop. Its keys are the class names of the component parts, for example, ``rootClass`` for the root element. The value of a key replaces the default class name. A value that starts with ``~`` adds the class names to the default class name:

.. code-block:: html

   <template>
       <!-- The root element gets the "dropdown" and "acme-price-hint" classes -->
       <OroDropdown :attrs="{ rootClass: '~acme-price-hint' }">
           ...
       </OroDropdown>

       <!-- The form element gets only the "acme-quote-form" class -->
       <OroForm :state="state" :schema="schema" :attrs="{ rootClass: 'acme-quote-form' }">
           ...
       </OroForm>
   </template>

Most components apply the ``attrs`` prop when the component is created, and do not apply later changes of the prop.

Styles
------

To change the appearance of a component, use the following options:

* set the ``--theme-*`` design tokens and the ``--oro-*`` custom properties of the component;
* add your rules to the ``overrides`` cascade layer, so they take precedence over the component styles.

For details, see :ref:`Design Tokens and Styling <dev-doc-headless-storefront-ui-components-design-tokens-and-styling>`.

Wrap a Component
----------------

To add behavior or default values to a component, create your own component that renders the library component. For example, the ``Breadcrumbs`` component of the Nuxt reference storefront reads the breadcrumb items from the current menu path when the parent component does not pass them:

.. code-block:: html

   <script setup lang="ts">
   import { Breadcrumbs as OroBreadcrumbsSource } from '@oroinc/commerce-ui-vue';
   import type { Breadcrumbs } from '@oroinc/commerce-ui/types';

   const props = defineProps<Partial<Breadcrumbs>>();

   const breadcrumbs = computed(() => {
       if (props.items) {
           return props.items;
       }

       const { items } = useMenuPaths();

       return items.value;
   });
   </script>

   <template>
       <OroBreadcrumbsSource
           class="breadcrumb-container"
           :items="breadcrumbs"
           :attrs="{ ariaLabel: $t('oro.breadcrumbs.aria_label'), ...attrs }"
       />
   </template>

Import the library component explicitly from ``@oroinc/commerce-ui-vue``, under another name, as in the example. In a Nuxt application, the ``<OroBreadcrumbs>`` tag in the wrapper would render the wrapper itself, because Nuxt registers the wrapper under this name (see `Replace a Component in a Nuxt Application`_).

Replace a Component in a Nuxt Application
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The ``@oroinc-enterprise/commerce-ui-nuxt`` module registers the library components with a lower priority than the components of the application and of its Nuxt layers. So a component of your application with the same name, for example, ``OroBreadcrumbs``, replaces the library component everywhere in the application, including the pages of the reference storefront layer. The wrapper in the example above is the ``components/Oro/Breadcrumbs/Breadcrumbs.vue`` file of the reference storefront layer, so Nuxt registers it as ``OroBreadcrumbs``.

For the customization of the reference storefront components, see :ref:`Customize a Component <dev-doc-headless-storefront-how-to-customize-component>`.

Build Your Own Component
------------------------

If a library component does not fit, build your own component with the parts of the library:

* the composables, such as ``useFocusTrap``, ``useUniqueId``, ``useRepeatOnHold``, and ``useUIAttrs``;
* the helper functions in ``@oroinc/commerce-ui/core``, for example, for focusable elements, placement, quantity values, and select options;
* the TypeScript types in ``@oroinc/commerce-ui/types``;
* the component stylesheets under ``@oroinc/commerce-ui/scss/components/``, with their class names.

For the accessibility helpers of the library, see :ref:`Accessibility and Right-to-Left Support <dev-doc-headless-storefront-ui-components-accessibility-and-rtl>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
