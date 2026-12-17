:title: Customize a Component | OroCommerce Headless Storefront

.. meta::
   :description: Replace or wrap a component of the reference storefront layer in an application based on the Nuxt reference storefront

.. _dev-doc-headless-storefront-how-to-customize-component:

Customize a Component
=====================

This page shows how to replace or wrap a component of the reference storefront layer in your application, without changing the layer package. The examples change the ``OroProductCardSku`` component, which shows the SKU on the product cards of product listings.

To change only the appearance of the components, use the design tokens and the style overrides instead (see :ref:`Design Tokens and Styling <dev-doc-headless-storefront-ui-components-design-tokens-and-styling>`).

How a Component Is Replaced
---------------------------

The components of the reference storefront layer are in the ``app/components/Oro`` directory of the ``@oroinc-enterprise/nuxt-storefront`` package. Nuxt registers each component under a name built from its path. For example, the ``app/components/Oro/Product/ProductCardSku.vue`` file is registered as ``OroProductCardSku``.

Nuxt gives the components of the application a higher priority than the components of its layers. So a component of your application replaces the component of the layer with the same name wherever Nuxt resolves the component by this name, including the pages and components of the layer.

The following limits apply:

* a file of the layer that imports a component by its file path, instead of using its name, still uses the component of the layer; for example, ``useShoppingListToast()`` imports ``components/Oro/Shopping/List/ToastMessage.vue`` this way;
* the pages and components of the layer pass props and slots to the component and listen to its events, so the replacement must accept the same props, slots, and events; for example, the product cards pass the SKU in the ``sku`` prop of ``OroProductCardSku``;
* the replacement does not receive the changes of the component in later versions of the layer (see :ref:`Upgrading the Reference Storefront <dev-doc-headless-storefront-nuxt-storefront-upgrading>`).

This page covers the components of the reference storefront layer. The components of the UI component library, such as ``OroButton``, are replaced in the same way (see :ref:`Replace a Component in a Nuxt Application <dev-doc-headless-storefront-ui-components-extending-components>` on Extending Components).

Find the Component
------------------

#. Find the file of the page to change in the reference storefront layer, in the ``app/pages`` or ``app/resources`` directory of ``node_modules/@oroinc-enterprise/nuxt-storefront``. Follow the components in its template to the component that renders the part to change. If you know the component name, skip this step.
#. Find the component file in ``node_modules/@oroinc-enterprise/nuxt-storefront/app/components/Oro/``, and read its props, events, slots, markup, and styles. For example, ``OroProductCardSku`` is in ``Product/ProductCardSku.vue``.

Replace a Component
-------------------

Replace a component when you need to change its markup. Create a file at the same path in the ``app/components`` directory of your application, so that Nuxt registers it under the same name. For ``OroProductCardSku``, create the ``app/components/Oro/Product/ProductCardSku.vue`` file in your application:

.. code-block:: html

   <script setup lang="ts">
   defineProps<{
       sku?: string
   }>();
   </script>

   <template>
       <div class="product-card-sku">
           <span class="product-card-sku__value">{{ sku }}</span>
       </div>
   </template>

   <style scoped>
   .product-card-sku {
       font-size: var(--theme-font-size-s);
       color: var(--theme-text-secondary);
       word-break: break-all;
   }
   </style>

This replacement shows the SKU without the "SKU:" label. It keeps the ``sku`` prop of the original component, because the product cards of the layer pass the SKU in this prop. The scoped styles of the original component apply only to the markup of the original component, so the replacement has its own copy of these styles.

Wrap a Component
----------------

Wrap a component when you keep its markup and change only the condition for showing it or its props. The wrapper is a replacement that renders the original component. As an alternative to the replacement above, put the following content into the ``app/components/Oro/Product/ProductCardSku.vue`` file of your application. It hides the SKU line when the product does not have a SKU:

.. code-block:: html

   <script setup lang="ts">
   import OroProductCardSkuSource from '@layers/core/components/Oro/Product/ProductCardSku.vue';

   defineProps<{
       sku?: string
   }>();
   </script>

   <template>
       <OroProductCardSkuSource
           v-if="sku"
           :sku
       />
   </template>

Import the original component by its file path from the ``@layers/core`` alias, which points to the ``app`` directory of the layer, and give it another name, as in the example. The ``OroProductCardSku`` name refers to your wrapper, so a wrapper that renders ``OroProductCardSku`` renders itself.

Vue passes the attributes and the event listeners not declared as props or events of the wrapper to its root element, here the original component (see `Fallthrough Attributes <https://vuejs.org/guide/components/attrs.html>`__). Vue does not pass the slots, so when you wrap a component with slots, pass the slots used by the pages and components of the layer.

The wrapper renders the original component of the installed layer version, so it receives the changes of this component in new layer versions. A change of the props or slots of the original component can still need a change of the wrapper.

Check the Result
----------------

Open a product listing, and check that the product cards show your component, for example, the SKU without the "SKU:" label for the replacement above. A replacement applies to all pages that use the component. To find these pages, search the files of the layer for the component name, and check them too.

For the other customizations of the reference storefront, see :ref:`Customization <dev-doc-headless-storefront-nuxt-storefront-customization>`.

.. include:: /include/include-links-dev.rst
   :start-after: begin
