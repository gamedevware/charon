Creating a Schema
=================

A **schema** is the blueprint for one kind of game data: it lists the properties every document of that kind has,
the way a table has columns. Before you can fill in a single item, quest, or enemy, you describe it with a schema.
This page covers how to plan schemas and the three ways to create one in the editor.

.. contents:: On this page
   :local:
   :depth: 2

----

Why Model with Schemas
----------------------

.. figure:: ./enemy_schema_example.png

- **Organization** - structure, properties, and relationships of game data are defined in one place.
- **Validation** - data types, allowed values, and requirements are checked for you, so errors surface in the
  editor instead of in the game. See :doc:`Validation <../advanced/validation>`.
- **Consistency** - every document of a schema has the same properties and naming.
- **Interoperability** - a well-defined schema is what localization tools, analytics, and asset pipelines read, and
  what the generated source code is built from. See :doc:`Generating Source Code <generating_source_code>`.

----

Planning Your Schemas
---------------------

Work from the game design to the data, in three steps.

1. Analyze the requirements
^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure:: ./general_design.png

Go through the game design document and list the features, gameplay mechanics, and data they need.

2. Identify schemas and relationships
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. figure:: ./design_entities.png

Each significant thing in the game - an item, a quest, a character, a location - is usually a schema. Note how they
connect: a quest *refers* to an item, an enemy *contains* its stats. Those become
:doc:`Reference <datatypes/all/reference>` and :doc:`Document <datatypes/all/document>` properties.

3. Define the properties
^^^^^^^^^^^^^^^^^^^^^^^^

.. figure:: ./define_schema_property.png

For each schema list the attributes it needs - name, description, stats - and pick a
:doc:`data type <datatypes/list>` for each. Several schemas often share a common part; see
:doc:`Implementing Inheritance <inheritance>`.

----

Creating a Schema in the Editor
-------------------------------

The **New Schema** button on the dashboard has a dropdown with the available methods; the side navigation also has
**Add new schema**. See :doc:`Basic Navigation and User Interface Overview <basics>`. The methods are:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Method
     - What it does
   * - **Create New Schema (Default)**
     - Defines a new schema using the standard form editor. You set the name, then add properties one by one.
   * - **Generate Schema with AI**
     - Opens a new chat with the Assistant. Describe the schema you need and refine it by chatting. An answer that
       contains a TypeScript interface carries a **Create schema...** button, which opens the import dialog with the
       interface already filled in.
   * - **Import from TS Interface**
     - Creates schemas from a TypeScript interface you paste into the wizard, so existing type definitions do not
       have to be modeled again.

When naming a schema use a singular noun, for example ``Quest``, ``Item``, or ``Enemy``. The name becomes the class
name in generated source code, so it must be a valid identifier; see :doc:`Schema <schemas/schema>`.

.. note::
   AI assistance can be switched off for a project in its settings, and a subscription can limit how much
   of it you use. Without it, use the default method or the TypeScript import.

Schemas can also be created and changed from the command line and by AI assistants; see
:doc:`DATA SCHEMA <../advanced/commands/data_schema>` and :doc:`MCP Server <../advanced/mcp>`.

----

Next Steps
----------

.. toctree::
   :caption: Defining Schemas
   :titlesonly:
   :glob:

   datatypes/*
   schemas/*
   properties/*

See also
--------

- :doc:`Schema <schemas/schema>`
- :doc:`Property <properties/property>`
- :doc:`Data Types <datatypes/list>`
- :doc:`Implementing Inheritance <inheritance>`
- :doc:`Filling Documents <filling_documents>`
- :doc:`Publishing Game Data <publication>`
- :doc:`Generating Source Code <generating_source_code>`
