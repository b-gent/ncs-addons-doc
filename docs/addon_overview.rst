.. _addon_overview:

Add-on overview
###############

.. contents::
   :local:
   :depth: 1

The following table lists all add-ons developed and maintained by Nordic Semiconductor, together with their latest releases.
Select an add-on name to see its details and the full list of its releases.

.. addon-catalog:: overview

The supported SoCs listed for each add-on reflect the latest state of the add-on.
For the board targets supported by a specific release, see the documentation of that release.

.. _addons_choosing_version:

Choosing an add-on version
**************************

Each add-on section on this page starts with a short description of the add-on.
Click :guilabel:`Show details and releases` to see the details of the add-on, including its status, and the list of all its available versions.

.. _addons_versions:

Add-on versions
===============

The list of releases of each add-on contains the following versions:

Latest release
  The release with the highest version number, marked with :addon-badge:`latest`.
  Use it for new development.

Earlier releases
  Use an earlier release if you need to stay on an older |NCS| version, or to maintain a product that is based on that release.

Preview releases
  Releases marked with :addon-badge:`preview` give early access to upcoming features and new devices.
  Use them only for evaluation, not for production.

Development version
  The ``main`` branch of the add-on repository, marked with :addon-badge:`development`.
  It contains the latest changes that are not yet released, and it can change at any time.

.. _addons_status:

Add-on status
=============

The **Status** row of each add-on shows one of the following values:

:addon-badge:`supported`
  The add-on is suitable for product development.
  Individual features of the add-on can still have a different `software maturity level <Software maturity levels_>`_.
  Where the add-on documents the maturity of its features, the **Status** row links to that page.

:addon-badge:`experimental`
  The add-on is available for development and evaluation, but it is not recommended for production.
  Its interfaces and behavior can change between releases.

:addon-badge:`maintenance`
  The add-on only receives critical bug fixes and security updates.
  Do not use it for new designs.

.. addon-catalog:: sections
