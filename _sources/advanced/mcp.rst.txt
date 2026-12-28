MCP Server (AI Assistant Integration)
======================================

Charon ships a built-in `Model Context Protocol (MCP) <https://modelcontextprotocol.io/>`_ server that
lets AI assistants - Claude, Cursor, GitHub Copilot, Windsurf, Cline, Zed, and others - read and write game data directly.
The server communicates over **stdio** using the standard JSON-RPC MCP transport, so no network port
is opened and no extra infrastructure is required.

With the MCP server running, an AI assistant can:

- Discover, inspect and change schemas (``schema_*`` tools, see :doc:`Schema Editing <commands/data_schema>`)
- Query, create, update, and delete game data documents
- Import and export data in multiple formats
- Generate typed source code (C#, TypeScript, Unreal C++, Haxe, Lua)
- Manage localization (XLIFF / JSON round-trips)
- Compare and patch game data between two sources
- Read project settings (languages, primary language)

.. contents:: On this page
   :local:
   :depth: 2

----

Prerequisites
-------------

Install the `.NET SDK 10 or later <https://dotnet.microsoft.com/en-us/download>`_. Nothing else is
required - ``dnx`` downloads and runs Charon on demand:

.. code-block:: bash

   dnx dotnet-charon -- VERSION

.. note::

   On **.NET SDK 8 or 9** ``dnx`` is unavailable. Install the tool globally instead:

   .. code-block:: bash

      dotnet tool install -g dotnet-charon
      charon VERSION

   Then in every client config below replace ``"command": "dnx"`` /
   ``"args": ["dotnet-charon", "--yes", "--", "MCP"]`` with ``"command": "charon"`` / ``"args": ["MCP"]``.
   See :ref:`Adding the global tool to PATH <CommandLine_Path>` if ``charon`` is not found.

----

Starting the MCP Server
-----------------------

Run the ``MCP`` verb with no additional arguments:

.. code-block:: bash

   dnx dotnet-charon --yes -- MCP

.. important::

   Keep the ``--yes`` flag in front of ``--``. On a first run ``dnx`` asks for a confirmation before it downloads
   the tool, and an AI client that launches the server has no terminal to answer it - the server never starts.
   ``--yes`` accepts the download. It belongs to ``dnx``, not to Charon, so it goes before ``--``.

The process stays running and communicates over **stdin / stdout**.
Do not write anything else to stdout while the server is active - the transport is
the raw MCP JSON-RPC stream and any extra output will corrupt the protocol.

All diagnostic logging should be going to a log file (see `Logging`_ below),
so it never interferes with the transport.

----

Logging
-------

Because stdout is reserved for the MCP transport, use the ``--log`` option to write
diagnostics to a file:

.. code-block:: bash

   dnx dotnet-charon --yes -- MCP --log /tmp/charon-mcp.log

Pass ``--verbose`` to include debug-level messages:

.. code-block:: bash

   dnx dotnet-charon --yes -- MCP --log /tmp/charon-mcp.log --verbose

Specifying ``--log con`` or ``--log out`` in MCP mode is silently ignored to protect
the transport.

----

Configuring AI Clients
-----------------------

Claude Desktop
^^^^^^^^^^^^^^

Add the following entry to your ``claude_desktop_config.json``
(usually at ``~/Library/Application Support/Claude/claude_desktop_config.json`` on macOS
or ``%APPDATA%\Claude\claude_desktop_config.json`` on Windows):

.. code-block:: json

   {
     "mcpServers": {
       "charon": {
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"]
       }
     }
   }

Restart Claude Desktop after editing the file.

Claude Code (CLI)
^^^^^^^^^^^^^^^^^

.. code-block:: bash

   claude mcp add --transport stdio charon -- dnx dotnet-charon --yes -- MCP

Cursor
^^^^^^

Open **Settings → MCP → Add MCP Server** and fill in:

- **Command**: ``dnx``
- **Arguments**: ``dotnet-charon --yes -- MCP``

VS Code (GitHub Copilot)
^^^^^^^^^^^^^^^^^^^^^^^^

Add to your workspace ``.vscode/mcp.json``:

.. code-block:: json

   {
     "servers": {
       "charon": {
         "type": "stdio",
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"]
       }
     }
   }

Windsurf
^^^^^^^^

Add to ``~/.codeium/windsurf/mcp_config.json``
(or open **Windsurf Settings → Cascade → Model Context Protocol**):

.. code-block:: json

   {
     "mcpServers": {
       "charon": {
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"]
       }
     }
   }

JetBrains IDEs (Rider, IntelliJ IDEA, WebStorm, etc.)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Open **Settings → Tools → AI Assistant → Model Context Protocol (MCP)**, click **Add**,
and paste the following configuration:

.. code-block:: json

   {
     "mcpServers": {
       "charon": {
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"]
       }
     }
   }

.. note::
   MCP client support requires JetBrains AI Assistant plugin and IDE version 2025.1 or later.

Cline (VS Code Extension)
^^^^^^^^^^^^^^^^^^^^^^^^^^

Open the **MCP Servers** panel in Cline, click **Configure**, then **Configure MCP Servers**,
and add the following to ``cline_mcp_settings.json``:

.. code-block:: json

   {
     "mcpServers": {
       "charon": {
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"]
       }
     }
   }

Zed
^^^

Add to your Zed settings file (open with **Zed → Settings → Open Settings** or :kbd:`Cmd+,`):

.. code-block:: json

   {
     "context_servers": {
       "charon": {
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"]
       }
     }
   }

----

Authentication for Remote Sources
----------------------------------

When a tool's ``dataBase`` parameter points to a remote Charon service URL
(e.g. ``https://charon.live/view/data/MyGame/main``), set the ``CHARON_API_KEY``
environment variable before starting the server:

.. code-block:: bash

   export CHARON_API_KEY=your_api_key_here
   dnx dotnet-charon --yes -- MCP

In client configuration files you can pass the variable directly.
Most clients (Claude Desktop, Windsurf, Cursor, Cline, JetBrains) use the same ``env`` block:

.. code-block:: json

   {
     "mcpServers": {
       "charon": {
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"],
         "env": {
           "CHARON_API_KEY": "your_api_key_here"
         }
       }
     }
   }

For **VS Code (GitHub Copilot)**, add the ``env`` field inside the server entry in ``.vscode/mcp.json``:

.. code-block:: json

   {
     "servers": {
       "charon": {
         "type": "stdio",
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"],
         "env": {
           "CHARON_API_KEY": "your_api_key_here"
         }
       }
     }
   }

For **Zed**, add the ``env`` field inside your ``context_servers`` entry:

.. code-block:: json

   {
     "context_servers": {
       "charon": {
         "command": "dnx",
         "args": ["dotnet-charon", "--yes", "--", "MCP"],
         "env": {
           "CHARON_API_KEY": "your_api_key_here"
         }
       }
     }
   }

Local file sources do not require an API key.

----

Available Tools
---------------

Tools are named ``<area>_<action>``. Tools that move whole documents or files come in two variants: the plain one
returns the content inline, and the ``_to_file`` / ``_from_file`` one reads or writes a local file, which is what
you need for binary formats such as ``.xlsx`` and ``.msgpack``.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Area
     - Tools
   * - Documents
     - ``data_list``, ``data_find_by_id``, ``data_search``, ``data_find_files``, ``data_create``, ``data_update``,
       ``data_delete``
   * - Import and export
     - ``data_import``, ``data_import_from_file``, ``data_export``, ``data_export_to_file``
   * - Backup and restore
     - ``data_backup``, ``data_backup_to_file``, ``data_restore``, ``data_restore_from_file``
   * - Patches
     - ``data_create_patch``, ``data_create_patch_to_file``, ``data_apply_patch``, ``data_apply_patch_from_file``
   * - Validation and inspection
     - ``data_validate``, ``data_examine``, ``data_get_metadata``, ``data_get_project_settings``,
       ``data_get_schema_as_json_schema``
   * - Schemas
     - ``schema_get``, ``schema_relations``, ``schema_create``, ``schema_rename``, ``schema_update``,
       ``schema_update_specification``, ``schema_delete``
   * - Schema properties
     - ``schema_property_get``, ``schema_property_add``, ``schema_property_rename``, ``schema_property_update``,
       ``schema_property_update_specification``, ``schema_property_update_picklist``,
       ``schema_property_change_type``, ``schema_property_remove``
   * - Source code
     - ``generate_csharp_code``, ``generate_typescript_code``, ``generate_uecpp_code``, ``generate_haxe_code``,
       ``generate_lua_code``

The ``schema_*`` tools are the counterparts of the ``DATA SCHEMA`` command; see
:doc:`Schema Editing <commands/data_schema>`.

Prompts and Resources
^^^^^^^^^^^^^^^^^^^^^

The server also offers workflow prompts that guide an assistant through common tasks: ``getting_started``,
``creating_documents``, ``creating_documents_multiple``, ``editing_documents``, ``editing_documents_multiple``,
``importing_documents``, ``replacing_whole_document_collection``, ``deleting_documents_multiple``,
``localization``, ``code_generation``, ``schema_editing``, and ``database_parameter``.

Reference lists are exposed as resources: ``charon://languages`` and the enumerations under ``charon://enums/``
(``data-type``, ``import-mode``, ``export-mode``, ``validation-options``, ``schema-type``, ``id-generator-type``,
and ``bulk-change-status``).

To inspect everything the server offers, run the MCP inspector:

.. code-block:: sh

    npx @modelcontextprotocol/inspector dnx dotnet-charon --yes -- MCP

----

Limitations and Remote-Only Use Case
--------------------------------------

The built-in MCP server works with **local files** and with **remote Charon service URLs** that
are reachable from the machine running the Charon process. The game data file is loaded
locally by the CLI tool.

If you need a **fully-remote** MCP setup where Charon itself runs as a cloud service and the
CLI is not installed on the AI client's machine, the MCP server cannot be used directly.
As a fallback, ``charon.live`` exposes its full API through an OpenAPI 3 specification:

.. code-block:: text

   https://charon.live/api/v1/open.api.server.yml

AI clients that support OpenAPI-based tool use (such as those using function-calling from
an OpenAPI schema) can configure that URL as an API tool source. Authentication is done
with a bearer token equal to your ``CHARON_API_KEY`` value.

----

See also
--------

- :doc:`REST API <../web/rest>` - the API of the ``charon.live`` service
- :doc:`Command Line Interface <command_line>` - all ``DATA`` and ``GENERATE`` verbs
- :doc:`Schema Editing <commands/data_schema>`
- :doc:`CI/CD Integration <cicd>`
