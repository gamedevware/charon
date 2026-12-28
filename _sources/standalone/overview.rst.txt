Standalone & CLI Overview
=========================

The standalone edition runs Charon on your own machine, outside any game engine. It is one cross-platform
**.NET tool** that works two ways: as a headless command-line tool for data manipulation and code generation, and
as a local HTTP server that opens the same visual editor in your browser, with no internet connection needed.

.. image:: https://raw.githubusercontent.com/gamedevware/charon/main/docs/assets/editor_screenshot.png
  :width: 800
  :alt: Charon editor UI

.. contents:: On this page
   :local:
   :depth: 2

----

When to Use It
--------------

The engine plugins suit everyday work inside Unity or Unreal Engine. Choose the standalone edition when you need:

- **Custom pipeline integration** - game data validation and code generation inside your own build scripts or tools.
- **CI/CD automation** - integrity checks and source code generation on a build server such as GitHub Actions or
  Jenkins. See :doc:`CI/CD Integration <../advanced/cicd>`.
- **Modding toolsets** - a lightweight, engine-agnostic tool you ship to players so they can edit game content. See
  :doc:`Modding <../advanced/modding>`.
- **Engine-agnostic work** - game data for a custom engine, or for C#, TypeScript, or Haxe projects without Unity or
  Unreal Engine.

It is aimed at tools engineers, technical designers, and build engineers who are comfortable in a terminal.

----

Prerequisites
-------------

Standalone Charon is the `dotnet-charon <https://www.nuget.org/packages/dotnet-charon>`_ tool. Install the
`.NET SDK 10 or later <https://dotnet.microsoft.com/en-us/download>`_: it provides ``dnx``, which runs Charon without
installing anything. The .NET SDK 8 and 9 also work, but need an explicit install, see
:ref:`Installation <CommandLine_Installation>`.

Charon also needs write access to its data directory:

.. tab-set::

   .. tab-item:: Windows

      ``%PROGRAMDATA%/Charon``

   .. tab-item:: MacOS

      ``/Users/<username>/.config/Charon``. Make sure ``dotnet`` is available from ``$PATH``.

   .. tab-item:: Linux

      ``/home/<username>/.config/Charon``. Make sure ``dotnet`` is available from ``$PATH``.

Check which SDKs are installed:

.. code-block:: bash

    dotnet --list-sdks
    #> 8.0.404 [C:\Program Files\dotnet\sdk]   # supported, no dnx
    #> 10.0.100 [C:\Program Files\dotnet\sdk]  # <- this one is what you want

----

Quick Start
-----------

With ``dnx`` there is nothing to install:

.. code-block:: bash

  # make an empty game data file
  dnx dotnet-charon -- INIT ./gamedata.json

  # run the editor
  dnx dotnet-charon -- ./gamedata.json

The tool is cached by NuGet after the first run, so later starts are quick. The editor opens in your browser; stop it
with :kbd:`Ctrl+C` or by closing the terminal window.

.. youtube:: TOBmJEkNb2U
   :width: 640
   :height: 480

Other ways to install - a global ``charon`` command, a pinned version in a tool manifest, or a bootstrap script
(``RunCharon.bat`` / ``RunCharon.sh``) - are described in :doc:`Command Line Interface <../advanced/command_line>`.

----

Creating and Editing Game Data
------------------------------

Any empty **gamedata.json** file can be the starting point; the editor fills it with the initial data on first launch.
Instead of creating the file first, pass ``--createIfNotExists`` to have a missing file created for you:

.. code-block:: bash

  dnx dotnet-charon -- ./gamedata.json --createIfNotExists

With a global install the same command is ``charon ./gamedata.json --createIfNotExists``.

From here the work is the same as in every edition: :doc:`create a schema <../gamedata/creating_schema>`,
:doc:`fill documents <../gamedata/filling_documents>`, :doc:`publish <../gamedata/publication>`, and
:doc:`generate source code <../gamedata/generating_source_code>`.

----

See also
--------

- :doc:`Command Line Interface <../advanced/command_line>`
- :doc:`Basic Navigation and User Interface Overview <../gamedata/basics>`
- :doc:`Creating a Schema <../gamedata/creating_schema>`
- :doc:`Filling Documents <../gamedata/filling_documents>`
- :doc:`Publishing Game Data <../gamedata/publication>`
- :doc:`Generating Source Code <../gamedata/generating_source_code>`
- :doc:`Frequently Asked Questions (FAQ) <../faq>`
- :doc:`Glossary <../glossary>`
- `NuGet Package <https://www.nuget.org/packages/dotnet-charon>`_
