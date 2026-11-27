.. _working_with_addons:

Working with add-ons
####################

.. contents::
   :local:
   :depth: 2

This page describes what the |NCS| add-ons are, how they relate to the |NCS|, and how to install them.
The installation steps are the same for all add-ons.
For add-on-specific requirements, always check the *Requirements and setup* page of the add-on, linked in its section on the :ref:`addon_overview` page.
To choose the right add-on version, see :ref:`addons_choosing_version`.

.. _addons_about:

About add-ons
*************

An add-on is a set of software components, such as libraries, protocol stacks, samples, and applications, that extends the |NCS|.
Add-ons are delivered outside of the |NCS| repositories, and each add-on has its own GitHub repository.

The repository of an add-on is also a `west <West_>`_ manifest repository.
Its :file:`west.yml` file defines the |NCS| revision and any other add-ons or modules that the add-on needs.
When you initialize a workspace from an add-on, west fetches the add-on together with all of these dependencies, so you get a complete and consistent development environment.

Add-ons have the following characteristics:

* Each add-on follows its own release cycle, independently of the |NCS| releases.
* Each add-on release is verified with one specific |NCS| version.
  See :ref:`ncs_compatibility` for an overview.
* Each add-on has its own documentation, published for every release.
* Some add-ons build on other add-ons.
  For example, the :ref:`Matter and Zigbee add-on <addon_ncs-matter-zigbee>` uses the :ref:`Zigbee R23 add-on <addon_ncs-zigbee>`.
  In such cases, the add-on manifest fetches the required add-ons for you.

.. _addons_installing:

Installing an add-on
********************

Installing an add-on creates a new workspace that contains the add-on and the compatible version of the |NCS|.

Before you start, complete the following steps:

1. Install the |NCS| prerequisites and toolchain as described in `Installing the nRF Connect SDK`_.
   Use the toolchain of the |NCS| version that is compatible with the add-on release you want to install.
#. Check the *Requirements and setup* page of the add-on for additional requirements, such as supported development kits, licenses, or additional tools.

Then, install the add-on using one of the following methods:

.. tabs::

   .. group-tab:: nRF Connect for VS Code

      To install an add-on using the |nRFVSC|, complete the following steps:

      1. Open the nRF Connect extension in Visual Studio Code by clicking its icon in the :guilabel:`Activity Bar`.
      #. In the extension's :guilabel:`Welcome View`, click :guilabel:`Create a new application`.
      #. Click :guilabel:`Browse nRF Connect SDK Add-on Index`.
         The list of available add-ons appears in the quick pick.
      #. Select the add-on that you want to install.
      #. Select the add-on version.

      The extension initializes the workspace and fetches the add-on together with the compatible version of the |NCS|.
      Depending on the speed of your internet connection, this might take some time.

      For more information, see the `nRF Connect for VS Code`_ documentation.

   .. group-tab:: Command line

      To install an add-on from the command line, complete the following steps:

      1. Start the toolchain environment of the compatible |NCS| version, for example v3.4.0:

         .. tabs::

            .. group-tab:: Windows

               .. code-block:: console

                  nrfutil sdk-manager toolchain launch --ncs-version v3.4.0 --terminal

            .. group-tab:: Linux

               .. code-block:: console

                  nrfutil sdk-manager toolchain launch --ncs-version v3.4.0 --shell

            .. group-tab:: macOS

               .. code-block:: console

                  nrfutil sdk-manager toolchain launch --ncs-version v3.4.0 --shell

      #. Create an empty directory for the workspace and navigate to it:

         .. code-block:: console

            mkdir my-workspace
            cd my-workspace

      #. Initialize the workspace from the add-on repository:

         .. parsed-literal::
            :class: highlight

            west init -m *repository_URL* --mr *release_tag*

         Replace *repository_URL* with the URL of the add-on repository and *release_tag* with the Git tag of the add-on release.
         You can find the repository URL and the release tags of each add-on on the :ref:`addon_overview` page, under :guilabel:`Show details and releases`.
         To use the development version, replace *release_tag* with ``main``.

         For example, to install the :ref:`Matter add-on <addon_ncs-matter>` v1.0.1:

         .. code-block:: console

            west init -m https://github.com/nrfconnect/ncs-matter --mr v1.0.1

      #. Fetch the add-on dependencies, including the |NCS|:

         .. code-block:: console

            west update

.. _addons_existing_workspace:

Adding an add-on to an existing workspace
=========================================

If you already have an |NCS| workspace, you can add an add-on to it by making the add-on repository the manifest repository of the workspace.

.. note::
   When you switch the manifest, west updates all repositories in the workspace to the revisions defined by the add-on.
   This also changes the |NCS| version of the workspace to the version that is compatible with the add-on.

To add an add-on to an existing workspace, complete the following steps:

1. Navigate to the root directory of the workspace, for example :file:`ncs`:

   .. code-block:: console

      cd ncs

#. Clone the add-on repository at the release tag that you want to use:

   .. parsed-literal::
      :class: highlight

      git clone --branch *release_tag* *repository_URL* *addon_directory*

   Replace *addon_directory* with the directory name used in the setup guide of the add-on, for example ``hid`` for the :ref:`HID add-on <addon_ncs-hid>`.
   If the setup guide does not specify a directory name, use the repository name.

#. Set the manifest path to the add-on directory:

   .. parsed-literal::
      :class: highlight

      west config manifest.path *addon_directory*

#. Update the workspace:

   .. code-block:: console

      west update

To go back to working with the |NCS| without the add-on, complete the following steps:

1. Set the manifest path back to the |NCS| directory:

   .. code-block:: console

      west config manifest.path nrf

#. Update the workspace:

   .. code-block:: console

      west update

#. Optionally, verify the manifest path:

   .. code-block:: console

      west config manifest.path

   The command returns ``nrf``.

.. _addons_building:

Building and running add-on samples
***********************************

After you install an add-on, you can build its samples and applications in the same way as any other |NCS| application, either using the |nRFVSC| or the ``west build`` command.
See `Building an application`_ and `Programming an application`_ in the |NCS| documentation.

The samples and applications of each add-on are described in the add-on documentation, together with the board targets that they support.

.. _addons_documentation:

Finding the right documentation
*******************************

The documentation of each add-on is published separately for every release, at the following location:

.. parsed-literal::
   :class: highlight

   https\://nrfconnectdocs.nordicsemi.com/addons/*addon*/*version*/

In this location, *version* is one of the following values:

* The release number, for example ``1.0.1``, for the documentation of a specific release.
* ``latest`` for the documentation of the development version from the ``main`` branch.

Always use the documentation that matches the add-on version that you work with.
In the add-on documentation, use the :guilabel:`Versions` menu in the page header to switch between versions.

.. _addons_support:

Getting help
************

If you have questions about an add-on or need technical support, use `DevZone`_, the Nordic Semiconductor community and support portal.
For courses about the |NCS| and related technologies, see the `Nordic Developer Academy`_.

To report a problem with this page, such as a missing add-on or a wrong link, create an issue in the `ncs-addons-doc repository`_.
