Your First Game Data
====================

This walkthrough takes one small piece of game data - weapons with a name and a damage value - from an empty
file to code that loads it in your game. Every step has two forms: what you do in the editor, with a link to the
page that explains it, and the equivalent command, so the same steps can be scripted. The commands use
``dnx``; see :doc:`Command Line Interface <../advanced/command_line>` if you installed Charon another way.

.. contents:: On this page
   :local:
   :depth: 2

----

1. Create a Game Data File
--------------------------

Start the editor for your edition - :doc:`standalone <../standalone/overview>`, :doc:`Unity <../unity/overview>`,
:doc:`Unreal Engine <../unreal_engine/overview>`, or :doc:`web <../web/overview>` - and create a new game data file or
project. In the standalone edition this is a file:

.. code-block:: bash

   dnx dotnet-charon -- INIT ./gamedata.json
   dnx dotnet-charon -- ./gamedata.json

The second command opens the editor in your browser. The tour of what you see is
:doc:`Basic Navigation and User Interface Overview <basics>`.

----

2. Create a Schema
------------------

A :doc:`schema <schemas/schema>` describes one kind of document. In the editor use **New Schema** on the dashboard
(see :doc:`Creating a Schema <creating_schema>`) and name it ``Item`` - a singular noun.

.. code-block:: bash

   dnx dotnet-charon -- DATA SCHEMA CREATE \
     --dataBase gamedata.json --name Item --idGenerator None

``--idGenerator None`` means you type the ``Id`` of every document yourself; the other generators create it for you,
see :doc:`Id Property <properties/id_property>`.

----

3. Add Properties
-----------------

A :doc:`property <properties/property>` is one field of the schema, with a :doc:`data type <datatypes/list>`.
Add a name that can be translated and a number:

.. code-block:: bash

   dnx dotnet-charon -- DATA SCHEMA PROPERTY ADD \
     --dataBase gamedata.json --schema Item --name Name --type LocalizedText

   dnx dotnet-charon -- DATA SCHEMA PROPERTY ADD \
     --dataBase gamedata.json --schema Item --name Damage --type Integer

Use :doc:`Localized Text <datatypes/all/localized_text>` for what players read and
:doc:`Text <datatypes/all/text>` for ids and technical names.

----

4. Fill In Documents
--------------------

Open the ``Item`` collection and create documents, as described in :doc:`Filling Documents <filling_documents>`.
From a file, import them:

.. code-block:: bash

   echo '[{"Id":"Sword","Name":{"en-US":"Sword"},"Damage":10},
          {"Id":"Dagger","Name":{"en-US":"Dagger"},"Damage":4}]' > items.json

   dnx dotnet-charon -- DATA IMPORT \
     --dataBase gamedata.json --schemas Item \
     --input items.json --inputFormat json --mode create

The language keys come from the project's languages, with ``en-US`` as the default primary language; see
:doc:`Internationalization <../advanced/internationalization>`.

----

5. Validate
-----------

Charon lets you save incomplete data while you work, so check it before you ship. In the editor the
:doc:`publication wizard <publication>` reviews every collection; on the command line:

.. code-block:: bash

   dnx dotnet-charon -- DATA VALIDATE --dataBase gamedata.json --output err

The command exits with ``1`` when the report contains errors. See :doc:`Validation <../advanced/validation>`.

----

6. Publish
----------

Publication writes the game-ready file the generated code loads, without the parts the game does not need:

.. code-block:: bash

   dnx dotnet-charon -- DATA EXPORT \
     --dataBase gamedata.json --mode publication \
     --output ./gamedata_pub.json --outputFormat json

In the editor this is the **Publish** wizard; see :doc:`Publishing Game Data <publication>`.

----

7. Generate Source Code
-----------------------

Charon turns the schemas into typed classes, so ``Item`` becomes a class with a ``Damage`` member:

.. code-block:: bash

   dnx dotnet-charon -- GENERATE CSHARPCODE \
     --dataBase gamedata.json --outputDirectory ./Generated --namespace MyGame

In the editor use **Generate Source Code**; the Unity and Unreal Engine plugins do this when you synchronize.
Other languages have their own ``GENERATE`` commands. See :doc:`Generating Source Code <generating_source_code>`.

----

8. Load the Data in the Game
----------------------------

Load the published file with the generated ``GameData`` class and read documents through typed collections. The page
for your language shows how:

- :doc:`C# <working_with_csharp_code_7_3>`
- :doc:`TypeScript <working_with_type_script_code>`
- :doc:`Unreal Engine C++ <working_with_uecpp_code>`
- :doc:`Haxe <working_with_haxe_code>`
- :doc:`Lua <working_with_lua_code>`

----

Where to Go Next
----------------

- :doc:`Inheritance and shared data <inheritance>`
- :doc:`Schema types <schemas/schema_types>` - components, settings, and unions
- :doc:`Import and export <../advanced/import_export>` and :doc:`localization <../advanced/internationalization>`
- :doc:`Automating it all in CI/CD <../advanced/cicd>`
