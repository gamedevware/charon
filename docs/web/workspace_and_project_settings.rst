Workspace and Project Settings
==============================

Settings in the web application live at two levels: the **workspace**, which owns the subscription and the billing, and
each **project**, which owns its data and the people working on it. This page is a map of both - what each tab holds
and where it is explained.

.. contents:: On this page
   :local:
   :depth: 2

----

Workspace Settings
------------------

Open the settings of a workspace from its card on the home page. A workspace is the organizational unit of a company:
a team, a department, or a whole studio.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Tab
     - What it holds
   * - **General**
     - The workspace name (2-64 characters, letters, numbers and emoji) and a picture (128x128 px, ``.png`` or
       ``.jpg``).
   * - **Members**
     - The people in the workspace. Workspace owners and administrators are members of every project in it; see
       :doc:`Roles and Permissions <permission_and_roles>`.
   * - **Projects**
     - The projects of the workspace, including archived ones. See
       :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`.
   * - **Billing**
     - The subscription of the workspace and its limits. Which features need which plan is shown next to the feature
       itself with a plan badge.
   * - **External API Keys**
     - Your own provider keys, see below.

External API Keys
^^^^^^^^^^^^^^^^^

By default the AI assistance and machine translation use the built-in provider, and project backups use the built-in
storage. **Add Key...** lets you bring your own account instead. A key is added for one provider:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Purpose
     - Providers
   * - AI assistance
     - OpenAI, Claude, DeepSeek. OpenRouter and Gemini are planned.
   * - Machine translation
     - DeepL, Google Translate
   * - Backup storage
     - S3, FTPS

A key can be enabled or disabled, and one key can be marked as primary. A backup schedule uses a storage key
when its destination is **External Storage**; see :doc:`Backup and Restore <../advanced/backup_restore>`.

----

Project Settings
----------------

Open **Project Settings** from the side navigation of a project; it is the last entry of the side navigation.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Tab
     - What it holds
   * - **General**
     - The project name (2-64 characters), tags that describe your game - used to direct the AI assistance - a
       copyright text (up to 512 characters), and a picture. The menu on this tab has **Transfer Project** and
       **Delete Project**, available to workspace administrators.
   * - **Members**
     - Who can open the project and with which role. See :doc:`Roles and Permissions <permission_and_roles>`.
   * - **Branches**
     - Create, push, rename, and delete branches. See
       :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`.
   * - **Backup**
     - Manual backup and restore, and the backup schedule. See :doc:`Backup and Restore <../advanced/backup_restore>`.
   * - **Internationalization**
     - The languages of the project and the translation workflow. See
       :doc:`Internationalization <../advanced/internationalization>`.
   * - **Publication**
     - The version of the game data. See :doc:`Publishing Game Data <../gamedata/publication>`.
   * - **Source Code**
     - The code generation settings. See :doc:`Generating Source Code <../gamedata/generating_source_code>`.
   * - **Extensions**
     - The UI extensions installed in the project. See :doc:`Extensions <../advanced/extensions/overview>`.
   * - **Features**
     - Switches for project-wide capabilities, see below.

Features
^^^^^^^^

An administrator can switch capabilities off for the whole project, for example to align it with internal policies by
removing the AI-powered features. The changes apply to every user of the project.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Feature
     - What it controls
   * - **UI Extension Support**
     - Whether custom UI extensions can change the editing interface. Disabled, the editor uses the standard field
       editors.
   * - **AI Assistance**
     - The LLM-driven functionality: content generation, predictive selection, and contextual documentation help.
   * - **Machine Translation**
     - The use of external machine translation APIs to translate project content into other languages.

Some features need a subscription plan that includes them; those carry a plan badge.

----

See also
--------

- :doc:`Web Application Overview <overview>`
- :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`
- :doc:`Roles and Permissions <permission_and_roles>`
