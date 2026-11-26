Migrating to Web Application
============================

Moving game data from the standalone editor, a Unity or Unreal Engine plugin, or any other local project to
the web application takes a backup in the current editor and a restore into an empty web project.
Schemas, documents, and project settings travel together.

----

Step 1. Back Up the Local Game Data
-----------------------------------

1. Open the game data in your current editor.
2. Open **Project Settings** → **Backup** and click **Backup**.
3. Choose **File** as the destination, then **JSON** as the format.
4. Save the file offered on the **Summary** step.

The wizard is described in detail in :doc:`Backup and Restore <../advanced/backup_restore>`.

----

Step 2. Restore It into a Web Project
-------------------------------------

1. Sign in to `charon.live <https://charon.live>`_ and create an empty project, as described in
   :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`.
2. Open the project and go to **Project Settings** → **Backup**.
3. Click **Restore**, choose **File**, and select the file saved in step 1.

.. warning::
   Restore replaces all content of the target project. Do it in a new project, or one whose data you no
   longer need.

Restoring requires the **Administrator** permission in the project; see
:doc:`Roles and Permissions <permission_and_roles>`.

----

Migrating from Unity
--------------------

A Unity project can also upload its data directly through the **Connect** button instead of a backup file.
See :doc:`Migrating to the Web Application from Unity <../unity/migrating_to_web>`.

----

See also
--------

- :doc:`Backup and Restore <../advanced/backup_restore>`
- :doc:`Web Application Overview <overview>`
- :doc:`CLI Access to Web Project <cli_access_to_web_project>`
- :doc:`Basic Navigation and User Interface Overview <../gamedata/basics>`
- :doc:`Frequently Asked Questions (FAQ) <../faq>`
