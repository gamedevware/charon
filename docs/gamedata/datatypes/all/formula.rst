Formula
=======

The **Formula** data type allows storing and evaluating C# expressions within game data. It enables developers to define logic that performs calculations based on dynamic inputs and parameters not known until runtime. A formula can be any valid C# expression that returns a value of a supported data type.

Formulas are especially useful in scenarios involving complex calculations, such as determining weapon damage based on factors like target resistance and attack type. By encapsulating such logic in formulas, developers can fine-tune gameplay mechanics without modifying or recompiling the source code.

At runtime, formulas are evaluated using arguments passed to them. These arguments can reference other data properties or objects, providing a high level of flexibility in defining game rules and balancing.

For example, a damage formula might look like this:

.. code-block:: js
  
  (weaponPower * (1.0 - targetResistance)) * attackMultiplier

This expression multiplies weapon power by a factor based on the target’s resistance and then scales the result by an attack multiplier. The final result is the computed damage.


Writing a Formula
-----------------

A formula property is defined in three parts, set in the property form (they are stored as the
``param.<name>``, ``resultType`` and ``knownType`` keys of the :doc:`Specification <../../schemas/specification>`):

- **Parameters** - the inputs, each with a name (Latin letters, digits and underscores) and a type. At most 4
  parameters are supported; to pass more, pass one object that holds them.
- **Result Type Name** - the type of the value the formula returns. Only one result is supported, whatever the
  language.
- **Known Type Names** - any other type the expression refers to besides the parameters and the result. Only static
  members of known types can be used, for example ``System.Math``.

The expression is written in C# syntax (C# 3.5, with ``?.``, ``??`` and ``**`` added) and may use the parameters by
name. The editor reports an expression that does not parse as *Invalid formula format*. What is stored is the parsed tree; see :doc:`Formula Expression AST <../../../advanced/formula_expression_ast>`.

What a game can do with the formula depends on the language of the generated code: C#, TypeScript, and Unreal Engine
C++ evaluate it, Haxe only exposes the parsed tree, and Lua does not support formulas. See
:doc:`Generating Source Code <../../generating_source_code>` for the tiers, and the page for your language for how to call
it and what ``this`` refers to.

Source Code Type
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | Language                                              | Type                                                            |
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | C#                                                    | ``class``                                                       |
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | TypeScript                                            | ``class``                                                       |
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | C++ (Unreal Engine)                                   | ``UCLASS``                                                      |
   +-------------------------------------------------------+-----------------------------------------------------------------+
   | Haxe                                                  | ``class``                                                       |
   +-------------------------------------------------------+-----------------------------------------------------------------+
Uniqueness
   Formulas cannot be marked as unique.
Specification 
   Formulas support the following specification parameters:

   - ``param.<name>`` - Defines a formula parameter and its type.  
   
     Example: ``param.id=System.Int32``

   - ``resultType`` - Specifies the return type of the formula.  
   
     Example: ``resultType=System.String``

   - ``knownType`` - Declares types known to the formula. Only static members of known types can be accessed.

     Example: ``knownType=System.Math``

   - ``typeName`` - Custom type name for the generated class. If omitted, a name is derived from the containing schema and property.  
   
     Example: ``typeName=MyDamageCalculatingFormula``

Example
-------

.. code-block:: js
  
  "target.HP < 100"
  "x != 0"
  "target.DoDamage(100)"
  "(weapon.Damage / target.DamageResistance) / 2"

See also
--------

- :doc:`Data Types <../list>`
- :doc:`Formula Expression AST <../../../advanced/formula_expression_ast>`