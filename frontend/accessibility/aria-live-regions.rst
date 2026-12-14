:title: Guide to ARIA Live Regions in the OroCommerce Storefront

.. meta::
   :description: Learn when and how to use ARIA live regions to announce storefront changes to screen reader users.

.. _frontend--accessibility--aria-live-regions:

Guide to ARIA Live Regions
==========================

An Accessible Rich Internet Applications (ARIA) live region is an area of a web page that enables screen readers to announce content changes without moving the focus (the page element the user is currently interacting with).

For example, a customer user increases the product quantity by clicking the plus button on the product details page. The quantity changes, but the focus remains on the button. Without an announcement or other accessible feedback, a screen reader user may not know that the quantity has changed.

OroCommerce provides a built-in live announcer that enables you to communicate such changes to screen reader users.

This guide explains when to announce changes and how to use the live announcer.

About ARIA Live Regions
-----------------------

An ARIA live region is a page element with the ``aria-live`` attribute. When the content of the element changes, the screen reader can announce the update without moving the focus to that element. An announcement does not replace visible feedback. Every announced change must also be visible on the page.

The ``aria-live`` attribute supports three values that determine when the screen reader announces a change:

* ``polite`` --- The default value. The screen reader waits until it finishes its current announcement. Use this value for most messages, such as a change in product quantity or the number of products in a product grid.
* ``assertive`` ---  The screen reader may interrupt its current announcement. Use this value only for messages that require immediate attention, such as the "Please add at least one item" error in the quick order form.
* ``off`` --- The screen reader announces a change only when the focus is in the element.

You can also use the following ARIA roles to create live regions:

* ``status`` --- Creates a polite live region.
* ``alert`` --- Creates an assertive live region.

Both roles tell screen readers to announce the entire content of the region, not only the part that has changed.

Storefront flash notifications already use ``role="alert"``. As a result, screen readers automatically announce these notifications, for example, when a customer user adds a product to a shopping list.

For more information, see the |WAI-ARIA specification| and |MDN ARIA live regions|.

Decide Whether to Announce a Change
-----------------------------------

Announce a change when the screen reader user needs to know about it but does not receive this information through other accessibility mechanisms.

Do not create an additional announcement in the following cases:

* The screen reader already announces the change. For example, the search autocomplete sets the ``aria-expanded`` attribute of the search field, so the screen reader reports that the suggestions are open.
* A flash notification already provides the same information.
* The change is visual only and does not provide additional information to the user, such as the disappearance of a datagrid loading mask.
* The user needs to interact with new content, such as a dialog. Move the focus to the new content instead.

When a large amount of content changes, announce a short summary instead of reading all the updated content. For example, when a product grid reloads, announce the number of products found.


Use the Global Live Announcer
-----------------------------

Every storefront and back-office page has one global live announcer provided by the ``oroui/js/app/views/live-announcer-view`` view.

Use the global announcer for changes that do not require a separate announcer. For example, announce a change in product quantity (increased or decreased) on the product details page or in the shopping list.

To announce a message, trigger the ``a11y:announce`` event through the ``oroui/js/mediator`` module.

The event accepts the following parameters:

* ``message`` --- The text to announce. An empty string clears the region of the message priority. The announcer ignores a payload without a ``message`` string.
* ``priority`` --- The urgency of the announcement. This parameter is optional and accepts either ``polite`` (the default) or ``assertive``.

The following example shows how to announce messages with different priorities (``polite`` or ``assertive``):

.. code-block:: javascript

    import mediator from 'oroui/js/mediator';

    mediator.trigger('a11y:announce', {message: 'Quantity 3'});

    mediator.trigger('a11y:announce', {message: 'Please add at least one item', priority: 'assertive'});


The announcer uses separate live regions for polite and assertive messages. As a result, messages with different priorities do not replace each other within the same region.

.. note:: If you create a :ref:`separate JavaScript build for a landing page <how-to-create-extra-js-build-for-landing-page>`, include the ``oroui/js/app/views/live-announcer-view`` module in the build. The page template uses this module to create the global announcer.


Create a Dedicated Live Announcer
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If multiple instances of the same component can appear on a page, create a separate announcer for each instance.

For example, a storefront page may contain two product sliders. Using a separate announcer for each slider prevents a message from one slider from replacing a message from the other.

Include the component name in each message to help the user identify which component has changed, for example, "Featured Products: 3 to 6 of 6 slides".

To make a dedicated announcer available to other components through the mediator, configure the ``eventBroker`` and ``eventNamespace`` options as follows:

.. code-block:: javascript

    import mediator from 'oroui/js/mediator';
    import LiveAnnouncerView from 'oroui/js/app/views/live-announcer-view';

    this.subview('liveAnnouncer', new LiveAnnouncerView({
        container: this.$el,
        containerMethod: 'after',
        eventBroker: 'mediator',
        eventNamespace: 'foo'
    }));

    mediator.trigger('a11y:announce:foo', {message: 'Products: table refreshed'});


If the announcer is required only within a specific view, create it as a subview (a view managed by the parent view) and trigger the ``announce`` event directly:

.. code-block:: javascript

    import LiveAnnouncerView from 'oroui/js/app/views/live-announcer-view';

    this.subview('liveAnnouncer', new LiveAnnouncerView({container: this.$el, containerMethod: 'after'}));

    this.subview('liveAnnouncer').trigger('announce', {message: 'foo'});

Create the announcer when the component is initialized or rendered. The live region must exist on the page before it receives its first message.

The live announcer view supports the following options:

* ``eventBroker`` --- ``mediator`` makes the view announce the ``a11y:announce`` mediator event. With the default ``null`` value, the view announces only its own ``announce`` event.
* ``eventNamespace`` --- With the ``mediator`` event broker, makes the view announce the ``a11y:announce:<eventNamespace>`` mediator event instead.
* ``liveRegions`` --- The list of ``aria-live`` values of all regions that the view renders. The supported values are ``polite``, ``assertive``, and ``off``. The default value is ``['polite']``.
* ``atomic`` --- The ``aria-atomic`` value of all rendered regions. The default value is ``true``.

The view disposes a subview together with itself.

Announce Datagrid Changes
^^^^^^^^^^^^^^^^^^^^^^^^^

Each datagrid has its own live announcer. To announce a change in a specific datagrid, trigger the ``a11y:announce:<grid name>`` mediator event. Replace ``<grid name>`` with the name of the datagrid.

Start each announcement with the entity hint (the label that identifies the records displayed in the datagrid). For example, use "Products: table refreshed" to help screen reader users identify which datagrid has changed.

If multiple datagrids on the same page display the same type of records, use a different entity hint for each datagrid. To specify an entity hint, configure the :ref:`entityHint <reference-format-datagrids>` option as follows:

.. code-block:: yaml

    datagrids:
        acme-demo-frontend-favorite-products-grid:
            options:
                entityHint: acme.demo.favorite_product.entity_plural_label

.. include:: /include/include-links-dev.rst
   :start-after: begin
