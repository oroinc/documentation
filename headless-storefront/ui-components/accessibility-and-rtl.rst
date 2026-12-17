:title: Accessibility and Right-to-Left Support | OroCommerce Headless Storefront

.. meta::
   :description: The support of the UI component library for keyboard users, screen readers, reduced motion, and right-to-left layouts, and the accessibility tests of the library

.. _dev-doc-headless-storefront-ui-components-accessibility-and-rtl:

Accessibility and Right-to-Left Support
=======================================

This page describes the accessibility and right-to-left features of the UI component library. Your storefront is responsible for the accessibility of its own pages, for example, for the headings, the landmarks, the alternative texts of images, and the text direction.

Accessibility Testing
---------------------

The library has a Storybook story for each component. The tests of the library render every story in Chromium and check it with |axe-core|, through the Storybook accessibility addon. A violation of the following rule sets fails the test:

* WCAG 2.0, 2.1, and 2.2 at levels A and AA;
* the axe-core best practices.

The ESLint configuration of the library also includes rules of ``eslint-plugin-vuejs-accessibility``.

Component Behavior
------------------

The components set the ARIA roles and states, and handle the keyboard, as follows:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Component
     - Behavior
   * - ``Dialog``
     - Renders an element with the ``dialog`` role and ``aria-modal="true"``. With a ``title``, the dialog is named through ``aria-labelledby``. Opening the dialog moves the focus to its first focusable element. Tab and Shift+Tab move the focus only inside the dialog. Escape closes the topmost dialog. Closing the dialog returns the focus to the element that had it before.
   * - ``Dropdown``
     - The trigger has ``aria-expanded`` and, while the panel is open, ``aria-controls``. Escape, a press outside the panel, and a press on an item close the panel. In a panel opened by a press, Tab moves the focus only inside the panel.
   * - ``Select``
     - Renders a button with ``aria-haspopup`` and ``aria-expanded`` and a list with the ``listbox`` and ``option`` roles. The arrow keys, Home, and End move between the options.
   * - Navigation components
     - A menu item with a submenu renders a button with ``aria-haspopup`` and ``aria-expanded``. Enter or Space opens and closes the submenu, also in a menu that opens on hover. Escape closes the submenu and returns the focus to its trigger.
   * - ``Carousel``
     - Has ``aria-roledescription="carousel"``, and each slide has ``aria-roledescription="slide"``. Slides outside the visible area get the ``inert`` attribute. The dots and the thumbnails are tab lists, in which the arrow keys, Home, and End select a slide.
   * - ``AccordionItem``
     - The header button has ``aria-expanded`` and ``aria-controls``. The content is a region labeled by the header.
   * - ``Breadcrumbs``, ``Pagination``
     - Mark the current page with ``aria-current="page"``. ``Breadcrumbs`` renders a ``nav`` landmark.
   * - ``Field``, ``Form``, ``FormErrors``
     - ``Field`` sets ``aria-invalid`` on the control when the field has errors, ``aria-required`` for a required field, and ``aria-describedby`` for the description and the errors. After a submission with errors, ``Form`` moves the focus to the first invalid control. ``FormErrors`` can announce the errors as an assertive live region.
   * - ``Notification``, ``NotificationFlash``, ``Toast``
     - ``Notification`` has the ``alert`` role. ``NotificationFlash`` has the ``alert`` role for errors and the ``status`` role for other messages. ``Toast`` renders a region labeled by its ``ariaLabel`` setting.
   * - ``Button``
     - Uses ``aria-disabled`` instead of ``disabled`` for elements without a native ``disabled`` attribute, such as links, and removes such a disabled element from the tab order. A busy button has ``aria-busy="true"`` and ignores clicks.
   * - ``Switcher``, ``Toggle``
     - ``Switcher`` is a checkbox with the ``switch`` role. ``Toggle`` is a group of radio buttons with the ``radiogroup`` role.
   * - ``Table``
     - Renders column headers with ``scope="col"``, an optional ``<caption>``, and optional row headers.
   * - ``Icon``
     - Is hidden from assistive technologies unless it has an ``ariaLabel``.
   * - ``SkipTo``
     - Moves the focus to a target element, so keyboard users can skip the repeated parts of a page.

The components take their visible and accessible texts from props, for example, ``ariaLabel`` and ``closeAriaLabel``. The library does not translate these texts, so pass translated values from your application.

Accessibility Helpers
---------------------

The library also provides helpers for your own components:

* the ``useFocusTrap`` composable, which keeps the focus inside a container;
* the ``useUniqueId`` composable, which returns a unique element ID for ARIA attributes, such as ``aria-describedby``;
* the focusable element functions in ``@oroinc/commerce-ui/core``, such as ``visibleFocusableElements()``, ``addDescribedBy()``, and ``removeDescribedBy()``;
* the ``visually-hidden`` and ``visually-hidden-focusable`` utility classes and mixins;
* the ``theme-focus-visible-outline`` and ``theme-focus-visible-outline-offset`` design tokens for the focus outline.

Reduced Motion
--------------

When the browser or the operating system asks for reduced motion (``prefers-reduced-motion: reduce``), the library reduces the animations:

* the ``scss/theme`` stylesheet sets all ``--theme-motion-*`` custom properties to ``0s``, so the transitions based on these tokens end at once;
* the ``Carousel`` component turns off autoplay and auto-scroll, and jumps to a slide instead of scrolling;
* the pulse animation of the ``Skeleton`` component stops.

The ``useReducedMotion()`` composable returns a read-only ref that is ``true`` when reduced motion is requested. On the server, its value is ``false``. In the browser, the composable reads the setting when it is called, before the component renders. So when reduced motion is requested, markup or inline styles based on this value cause a hydration mismatch. For CSS, use the ``--theme-motion-*`` tokens or the ``reduced-motion`` mixin from ``scss/mixins/reduced-motion``.

Right-to-Left Layouts
---------------------

The library does not set the text direction. Set the ``dir`` attribute in your application, for example, on the ``<html>`` element.

The component styles use logical CSS properties for most spacing and positioning, for example, ``margin-inline-start`` and ``padding-inline``. The browser maps these properties to the left or right side by the text direction. The ``text-start`` and ``text-end`` utility classes align text the same way. The ``v-placement`` directive reads the computed ``direction`` of the element and measures its position from the inline-start edge in a right-to-left layout.

The following parts of the library do not adapt to a right-to-left layout:

* the stylesheets of the navigation menus (``navigation/stack``, ``navigation/floating-submenu``, and ``navigation/nav-submenu``), of the flash notification, of the dialog, and of the ``v-scroll-shadow`` directive, which use physical properties, such as ``left`` and ``padding-right``, in some rules;
* the ``Carousel`` component, which does not pass the text direction to Embla Carousel and does not accept the ``direction`` option of Embla Carousel;
* the dot and thumbnail tab lists of the carousel, where ``ArrowLeft`` always selects the previous tab and ``ArrowRight`` the next tab, in both text directions.

Guidance for the Built-In Storefront
------------------------------------

The Frontend Developer Guide has general pages on :ref:`accessibility <frontend--accessibility>` and :ref:`right-to-left support <frontend--rtl-support>`. These pages describe the built-in storefront and its themes, not the UI component library.

.. include:: /include/include-links-dev.rst
   :start-after: begin
