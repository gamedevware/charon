Specification
=============

The ``Specification`` field is a flexible extension point available on both :doc:`Schema <schema>` and :doc:`Property <../properties/property>` documents. It enables developers to attach additional metadata in a standardized format that can be used for custom logic in UI field editors, source code generation, or other tooling integrations.

.. contents:: On this page
   :local:
   :depth: 2

----

Overview
--------

The ``Specification`` field stores a string formatted using the `application/x-www-form-urlencoded <https://url.spec.whatwg.org/#application-x-www-form-urlencoded-percent-encode-set>`_ standard (commonly referred to as `URLSearchParams <https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams>`_ format). It contains key-value pairs separated by ampersands (`&`), where each key and value are URL-encoded.

For example:

.. code-block::

    icon=table&group=Combat

----

Use Cases
---------

The `Specification` field is commonly used for:

- **Schema metadata**:  
  Define an icon, group behavior, or UI preferences:
  
  .. code-block::

     icon=table&group=Gameplay

- **Property editor extensions**:  
  Pass configuration values to custom editors:
  
  .. code-block::

     editor=ext-conversation-editor

- **Source code generation**:  
  Customize how types or methods are generated:
  
  .. code-block::

     typeName=MyEnum&csAttribute=Obsolete

----

Known Keys
----------

Keys that Charon itself reads. Extensions and your own tooling can define more.

.. list-table::
   :header-rows: 1
   :widths: 28 14 58

   * - Key
     - On
     - Meaning
   * - ``icon``
     - Schema
     - Icon shown next to the schema in the navigation menu.
   * - ``group``
     - Schema
     - Folder path of the schema in the navigation menu, sections separated by ``/``.
   * - ``displayTextTemplate``
     - Schema
     - The :doc:`Display Text Template <display_text_template>` of the schema.
   * - ``menuVisibility``
     - Schema
     - Whether the schema is shown in the navigation menu. See :doc:`Schema <schema>`.
   * - ``display``
     - Property
     - ``Hidden`` keeps the property out of the document form.
   * - ``editor``
     - Schema, property
     - Id of an extension's editor to use instead of the built-in one. See
       :doc:`Extensions <../../advanced/extensions/overview>`.
   * - ``csAttribute``, ``tsAttribute``, ``uecppAttribute``, ``haxeAttribute``
     - Schema, property
     - A custom attribute written into the generated code of that language. Repeat the key to add several. See
       :doc:`Working with C# Code <../working_with_csharp_code_7_3>`.
   * - ``csBaseType``, ``tsBaseType``, ``uecppBaseType``, ``haxeBaseType``
     - Schema
     - A base type or interface for the generated class of that language. Repeat the key to add several.
   * - ``typeName``
     - Property
     - Name of the type generated for a pick list, multi-pick list, or formula; see
       :doc:`Pick List <../datatypes/all/pick_list>` and :doc:`Formula <../datatypes/all/formula>`.
   * - ``precision``, ``displayPrecision``
     - Property
     - Decimal places stored and shown for a :doc:`Number <../datatypes/all/number>`.
   * - ``param.<name>``, ``resultType``, ``knownType``
     - Property
     - Parameters, result type, and known types of a :doc:`Formula <../datatypes/all/formula>`.
   * - ``localOnly``
     - Property
     - Limits a :doc:`Reference <../datatypes/all/reference>` to documents inside the current document.
   * - ``pathFilter``
     - Property
     - Filters the documents a :doc:`Reference <../datatypes/all/reference>` can point to by their path (a JSON Pointer;
       ``*`` for all, empty for root-level documents only).

The data type pages list the keys of each type, and the editor offers most of them as fields of their own, so you
rarely write the string by hand.

----

Encoding Guide
--------------

All keys and values must be properly URL-encoded to ensure compatibility with parsing libraries and avoid format-breaking characters.

Encoding in JavaScript
^^^^^^^^^^^^^^^^^^^^^^

In any browser console or Node.js REPL:

  .. code-block:: js

    const params = new URLSearchParams({
      icon: "sword",
      group: "Items and Stuff",
      noThumbnail: true
    });
    console.log(params.toString());
    // Output: icon=sword&group=Items%20and%20Stuff&noThumbnail=true


Encoding in Excel
^^^^^^^^^^^^^^^^^^^^^

To encode values manually using Excel formulas:

- Build a key-value pair:

  .. code-block::

    =ENCODEURL("noThumbnail") & "=" & ENCODEURL("true")


- Combine multiple:

  .. code-block::

    =ENCODEURL("icon") & "=" & ENCODEURL("sword") & "&" & ENCODEURL("group") & "=" & ENCODEURL("Items and Stuff")


----

Best Practices
--------------

- **Use lowercase or camelCase for keys** to ensure consistency.
- **Avoid spaces or special characters** in keys; values should always be encoded.

----

See also
--------

- :doc:`Display Text Template <display_text_template>`
- :doc:`Property <../properties/property>`
- :doc:`Schema <schema>`
- :doc:`All Data Types <../datatypes/list>`
- :doc:`Creating a Schema <../creating_schema>`

