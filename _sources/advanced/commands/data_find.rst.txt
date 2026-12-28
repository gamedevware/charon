Find Document
===============

Seaches for a document.

- :ref:`CLI Installation <CommandLine_Installation>`
- :ref:`Commands Reference <CommandLine_Commands>`
- :doc:`Universal Parameters <universal_parameters>`
- :doc:`URL-based Input/Output <remote_input_output>`

---------------
 Command
---------------

.. code-block:: bash

  # local game data (windows)
  dnx dotnet-charon -- DATA FIND \
    --dataBase "c:\my app\gamedata.json" \
    --schema Character \
    --id John \
    --output "c:\my app\character.json"

  # remote game data
  dnx dotnet-charon -- DATA FIND \
    --dataBase "https://charon.live/view/data/My_Game/develop/" \
    --schema Character \
    --id John \
    --output out \
    --credentials "<API-Key>"
  
---------------
 Parameters
---------------

--dataBase
   Absolute or relative path to game data. Use quotation marks if your path contains spaces.

   .. code-block:: bash
   
     # local file
     --dataBase "c:\my app\gamedata.json"
     
     # remote server
     --dataBase "https://charon.live/view/data/My_Game/develop/"

--credentials
   The API key used to access remote server in case of *--dataBase* being URL.

--schema
   Name or identifier of the type (schema) of document.
     
   .. code-block:: bash

     # name
     --schema Item
     
     # id
     --schema 55a4f32faca22e191098f3d9
     
--id
   Identifier of document. 

   .. code-block:: bash

     # text
     --id Sword
     
     # number
     --id 101

--output
   Path to a found document file. If the file exists, it will be overwritten. The directory must already exist. 
   Alternatively, you can output to `Standard Error <https://en.wikipedia.org/wiki/Standard_streams#Standard_error_(stderr)>`_, 
   `Standard Output <https://en.wikipedia.org/wiki/Standard_streams#Standard_output_(stdout)>`_, 
   `/dev/null <https://en.wikipedia.org/wiki/Null_device>`_, or a :doc:`URL <remote_input_output>`.
  
   .. code-block:: bash

     # standard output (default)
     --output out
     --output con

     # standard error
     --output err
     
     # null device
     --output null
     
     # absolute path (windows)
     --output "c:\my app\document.json"
     
     # absolute path (unix)
     --output /user/data/document.json
     
     # relative path (universal)
     --output "./document.json"
     
     # remote location (HTTP)
     --output "http://example.com/document.json"
     
     # remote location with authentication (FTP)
     --output "ftp://user:password@example.com/document.json"
     
--outputFormat
   Format of exported data.
   
   .. code-block:: bash
    
     # JSON (default)
     --outputFormat json
     
     # BSON
     --outputFormat bson
     
     # Message Pack
     --outputFormat msgpack
     
     # XML (removed in 2025.1.1) 
     --outputFormat xml

--outputFormattingOptions
   Additional options for specified format.

--select
   Projection of the fields to include in the output, which reduces its size. Use the property name, or a JSON
   Pointer for deeper paths.

   .. code-block:: bash

     # only Name and Id
     --select Name Id

     # nested property (JSON Pointer)
     --select /Item/Name

This command supports :doc:`universal parameters <universal_parameters>`.

------------------
 Output
------------------

Outputs the found document.

.. code-block:: json
  
  {
    "Id": "John"
    
    /* rest of properties of found document */
  }

See also
--------

- :doc:`DATA LIST <data_list>`
- :doc:`DATA SEARCH <data_search>`
- :doc:`DATA CREATE <data_create>`
- :doc:`DATA UPDATE <data_update>`
- :doc:`DATA DELETE <data_delete>`
- :doc:`DATA PROJECTSETTINGS <data_project_settings>`
