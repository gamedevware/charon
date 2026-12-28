Export Code Generation Templates (Obsolete)
===========================================

Exports `T4 <https://learn.microsoft.com/en-us/visualstudio/modeling/code-generation-and-t4-text-templates>`_ code generation templates to a specified directory. 
These templates can be used with Visual Studio, Rider, Visual Studio Code with plugin, ``dotnet`` `tool <https://www.nuget.org/packages/dotnet-t4>`_ or other tools to generate source code.

.. warning::
    This command will be removed in future versions.  
    Download templates directly from the `repository <https://github.com/gamedevware/charon/tree/main/code-generation-templates>`_.

- :ref:`CLI Installation <CommandLine_Installation>`
- :ref:`Commands Reference <CommandLine_Commands>`
- :doc:`Universal Parameters <universal_parameters>`
- :doc:`URL-based Input/Output <remote_input_output>`

---------------
 Command
---------------

.. code-block:: bash

  # Windows
   dnx dotnet-charon -- GENERATE TEMPLATES --outputDirectory "c:\templates"
  

---------------
 Parameters
---------------

--outputDirectory
   Specifies the path where the templates should be written. It can be either an absolute or relative path to a directory. The specified directory must already be present.

   .. code-block:: bash
   
     # Windows
     --outputDirectory "c:\templates"
     
     # Linux or OSX
     --outputDirectory "~/templates"
     
     # Relative path
     --outputDirectory "./templates"

See also
--------

- :doc:`Generating Source Code <../../gamedata/generating_source_code>`
- :doc:`GENERATE CSHARPCODE <generate_csharp_code>`
- :doc:`GENERATE TYPESCRIPTCODE <generate_typescript_code>`
- :doc:`GENERATE JSONSCHEMA <generate_json_schema>`
- :doc:`GENERATE UECPPCODE <generate_uecpp_code>`
- `T4 Text Templates <https://learn.microsoft.com/en-us/visualstudio/modeling/code-generation-and-t4-text-templates>`_
