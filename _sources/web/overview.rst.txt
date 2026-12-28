Web Application Overview
========================

The web edition of Charon is the same editor as the standalone application, hosted at
`charon.live <https://charon.live/>`_ so that a whole team can work on one set of game data. On top of the editor it
adds accounts, shared projects with roles, branches, change requests, change history, and a REST API. It requires a
subscription; the offline CLI, standalone application, and engine plugins stay free.

.. image:: https://raw.githubusercontent.com/gamedevware/charon/main/docs/assets/editor_screenshot.png
  :width: 800
  :alt: Charon editor UI

.. contents:: On this page
   :local:
   :depth: 2

----

Core Concepts
-------------

Work in the web edition is organised in three levels:

- A **workspace** is where projects live. The subscription and all its limits belong to the workspace, so every
  project in it shares them.
- A **project** stores the game data, localization settings, backups, branches, and members of one game. Whoever
  creates a project becomes its owner and can invite other members.
- A **branch** is an independently editable copy of the project's game data, for parallel work.

See :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>` for the details.

----

Starting with a New Project
---------------------------

1. Visit `charon.live <https://charon.live/>`_ and click **Register** to create an account.
2. Fill out the registration form and create the account.
3. After signing in you land on the workspace page. A new account has no projects yet.
4. Click **Create Project** on the workspace card and choose a name.
5. The project opens on its dashboard, where you can start modelling game data.

From here the work is the same as in any other edition: :doc:`create a schema <../gamedata/creating_schema>`,
:doc:`fill documents <../gamedata/filling_documents>`, then
:doc:`publish <../gamedata/publication>` the data and :doc:`generate source code <../gamedata/generating_source_code>`.

----

What Is Specific to the Web Edition
-----------------------------------

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Topic
     - What it covers
   * - :doc:`Roles and Permissions <permission_and_roles>`
     - Who in a project can view, edit, or administer.
   * - :doc:`Change Requests <change_requests>`
     - Review and merge the changes of one branch into another.
   * - :doc:`Change History <change_history>`
     - See who changed what, compare revisions, and roll back.
   * - :doc:`CLI Access to Web Project <cli_access_to_web_project>`
     - Use API keys to run the CLI against a project from a build server.
   * - :doc:`REST API <rest>`
     - Integrate Charon into your own pipeline or tools.
   * - :doc:`Migrating to Web Application <migrating_to_web>`
     - Move game data from a local project into the web edition.

----

See also
--------

- :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`
- :doc:`Basic Navigation and User Interface Overview <../gamedata/basics>`
- :doc:`Frequently Asked Questions (FAQ) <../faq>`
- :doc:`Glossary <../glossary>`
- `Charon Website <https://gamedevware.com>`_
