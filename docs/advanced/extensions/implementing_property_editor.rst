Implementing ``CharonPropertyEditorElement``
============================================

Each custom property editor must implement the ``CharonPropertyEditorElement`` interface from the `charon-extensions <https://www.npmjs.com/package/charon-extensions>`_ package:

.. code-block:: typescript

  export declare interface CharonPropertyEditorElement {
    valueControl: ValueControl;
  }

When the editor is rendered, Charon sets ``valueControl`` to allow your component to:

- Subscribe to input value changes.
- Update the current value.
- Access schema metadata.
- Add custom validation.
- Respond to focus events.

.. contents:: On this page
   :local:
   :depth: 2

----

``ValueControl``
----------------

The ``ValueControl`` interface loosely mirrors Angular’s `AbstractControl <https://angular.dev/api/forms/AbstractControl>`_. Here's a simplified definition:

.. code-block:: typescript

  export declare interface ValueControl<TValue = any> {
    readonly schemaProperty: SchemaProperty;

    readonly valueChanges: ObservableLike<TValue>;
    readonly value: TValue;

    setValue(value: TValue, options?: ControlEventEmitOptions): void;

    registerDoFocus(fn: (options?: FocusOptions) => void, targetName?: string): TeardownLogic;

    readonly errors: Object | null;

    addValidators(validators: ValueValidatorFn | ValueValidatorFn[]): void;
    removeValidators(validators: ValueValidatorFn | ValueValidatorFn[]): void;
    hasValidator(validator: ValueValidatorFn): boolean;
  }
  
Purpose of ``ValueControl``
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The primary purpose of the ValueControl<TValue> interface is to act as a centralized, stateful container that manages a single piece of data (a form field's value) along with all its associated metadata, lifecycle, and interaction states.

It decouples the **data model** and **validation logic** from the specific user interface component (e.g., an HTML ``<input>``).

Key responsibilities include:

* **Value Management:** Storing the current value, tracking its original/starting value, and handling updates (``setValue``, ``patchValue``, ``reset``).
* **Validation & Status:** Tracking the control's validation state (``valid``, ``invalid``, ``pending``, ``errors``), providing methods to add/remove validators (``addValidators``, ``hasError``), and updating the status (``updateValueAndValidity``).
* **Interaction State:** Tracking user interaction flags (``touched``, ``untouched``, ``dirty``, ``pristine``) and providing methods to change them (``markAsTouched``).
* **Hierarchy/Structure:** Maintaining a tree structure with references to its ``parent`` and ``root`` control, allowing for complex, nested forms and path-based lookups (``getByPath``).
* **Observability:** Exposing change events via observables (``valueChanges``, ``statusChanges``) to allow other parts of the application to react to state changes.
* **UI Integration (Focus/Toggle):** Providing methods and handlers (``focus``, ``toggle``, ``registerDoFocus``, ``registerDoToggle``) to programmatically control the *view* component it represents.

Reacting to Value Changes
^^^^^^^^^^^^^^^^^^^^^^^^^

When your editor receives the ``valueControl``, subscribe to ``valueChanges``:

.. code-block:: tsx

  useEffect(() => {
    const subscription = valueControl.valueChanges.subscribe(value => {
      setLocalValue(value); // Update local state
    });

    return () => subscription.unsubscribe(); // Cleanup on unmount
  }, [valueControl]);

When the user edits the field, call:

.. code-block:: tsx

  valueControl.setValue(newValue); // it will trigger `valueControl.valueChanges` even if values are same (!)

The format and type of the value are described in ``valueControl.schemaProperty``.

Handling Focus Events
^^^^^^^^^^^^^^^^^^^^^

Charon can request that your editor focuses the first interactive element. Use ``registerDoFocus``:

.. code-block:: tsx

  useEffect(() => {
    const teardown = valueControl.registerDoFocus(() => {
      inputRef.current?.focus();
    });

    return () => teardown(); // Unregister on unmount or control change
  }, [valueControl]);

Providing Custom Validators
^^^^^^^^^^^^^^^^^^^^^^^^^^^

To enable custom validation:

1. Register validators when ``valueControl`` is assigned.
2. Clean them up when your component is destroyed or ``valueControl`` changes.

Example:

.. code-block:: tsx

  useEffect(() => {
    const validateValue = (control: ValueControl): Object | null => {
      if (isValidColor(control.value)) {
        return null;
      }
      return {
        ERROR_CUSTOM: 'Invalid value for color in #XXXXXX format.'
      };
    };

    valueControl.addValidators(validateValue);
    return () => valueControl.removeValidators(validateValue);
  }, [valueControl]);

----

Reaching Host Services
----------------------

A property editor is handed one value, but the rest of the editor is still reachable through the root of the
control tree:

.. code-block:: typescript

  import { getRootDocumentControl } from 'charon-extensions';

  const root = getRootDocumentControl(valueControl);
  const languages = root.services.translationLanguage?.languages$;

That gives the document being edited, its schema, and the document-level services - game data queries, dialogs,
notifications, undo/redo, and persisted UI state. See :doc:`Host Services <host_services>`.

----

See also
--------

- :doc:`UI Extensions <overview>`
- :doc:`Implementing a Schema Editor <implementing_schema_editor>`
- :doc:`Host Services <host_services>`
- :doc:`Creating a Custom Editor with React <creating_react_extension>`
- :doc:`Creating a Custom Editor with Angular <creating_angular_extension>`
- `charon-extensions package (NPM) <https://www.npmjs.com/package/charon-extensions>`_
- `Web Components (MDN) <https://developer.mozilla.org/en-US/docs/Web/API/Web_components>`_
