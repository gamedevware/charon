Patch and Diff Workflow
=======================

Charon can compute the **difference** between two game data files and represent it as a reusable
patch. That patch can later be applied to any compatible target file. This enables branching
workflows, incremental DLC updates, audit trails, and automated data merging in CI/CD pipelines.

.. contents:: On this page
   :local:
   :depth: 2

----

Overview
--------

Two commands form the workflow:

``DATA CREATEPATCH``
   Compares two game data sources and produces a *patch file* describing every addition,
   modification, and deletion between them.

``DATA APPLYPATCH``
   Applies a patch file to a target game data file.

.. code-block::

   dataBase1 (before)  ─┐
                         ├─ CREATEPATCH ─→ patch.json
   dataBase2 (after)   ─┘

   target.json  ──┬── APPLYPATCH ──→ patched target.json
   patch.json   ──┘

Common use cases:

- **Feature branch merge** - keep a stable baseline; apply a feature branch as a patch.
- **DLC / live updates** - ship incremental changes without distributing the full file.
- **Code-review diff** - generate a human-readable changelog of data edits for review.
- **Automated reconciliation** - merge concurrent edits from multiple environments in CI.

----

Creating a Patch
----------------

.. code-block:: bash

   dnx dotnet-charon -- DATA CREATEPATCH \
       --dataBase1 gamedata_before.json \
       --dataBase2 gamedata_after.json \
       --output    changes.patch.json \
       --outputFormat json

- ``--dataBase1`` is the **baseline** (before).
- ``--dataBase2`` is the **modified** version (after).
- Both can be local files or remote server URLs. A single ``--credentials`` value is used
  for both when they are remote.

.. tip::
   When both sources are remote and the dataset is large, download them first with
   ``DATA BACKUP`` and run ``CREATEPATCH`` on the local copies to avoid network round-trips.

Patch file format
^^^^^^^^^^^^^^^^^

The patch file follows the standard game data JSON format. Under ``Collections`` it is keyed first by the **Id of
the schema** (the schema name is accepted as well when applying), then by the ``Id`` of each changed document. A document value is the new state of that document; ``null``
means the document was deleted. For an ``Item`` schema whose Id is ``6b083a81aac54c1f50b3bb47``, a patch that deleted
``Rusty``, added ``Axe`` and changed ``Sword`` reads:

.. code-block:: json

   {
     "Collections": {
       "6b083a81aac54c1f50b3bb47": {
         "Rusty": null,
         "Axe": { "Id": "Axe", "Damage": 5 },
         "Sword": { "Id": "Sword", "Damage": 12 }
       }
     }
   }

A document that carries its ``Id`` replaces the existing one, so it can also bring back a deleted document; see
:doc:`Modding Support <modding>` and :doc:`Document Merge Logic <merge_logic>` for the rules.

----

Applying a Patch
----------------

.. code-block:: bash

   dnx dotnet-charon -- DATA APPLYPATCH \
       --dataBase target.json \
       --input    changes.patch.json \
       --inputFormat json

Validation on apply
^^^^^^^^^^^^^^^^^^^^

``DATA APPLYPATCH`` validates the target after applying the patch with repairs only - ``repair``,
``deduplicateIds``, ``repairRequiredWithDefaults`` and ``resolveConflictingUnions`` - and no integrity
checks. The command takes no ``--validationOptions`` parameter, so check the result separately whenever
the patch is not fully trusted:

.. code-block:: bash

   dnx dotnet-charon -- DATA VALIDATE \
       --dataBase target.json \
       --validationOptions checkRequirements checkFormat checkUniqueness \
                           checkReferences checkSpecification checkConstraints \
       --output err

----

End-to-End Example: Feature Branch Merge
-----------------------------------------

.. code-block:: bash

   # 1. Backup the stable main branch
   dnx dotnet-charon -- DATA BACKUP \
       --dataBase "https://charon.live/view/data/MyGame/main/" \
       --output main.json --outputFormat json --credentials "$CHARON_KEY"

   # 2. Backup the feature branch
   dnx dotnet-charon -- DATA BACKUP \
       --dataBase "https://charon.live/view/data/MyGame/feature-loot/" \
       --output feature.json --outputFormat json --credentials "$CHARON_KEY"

   # 3. Compute the diff
   dnx dotnet-charon -- DATA CREATEPATCH \
       --dataBase1 main.json \
       --dataBase2 feature.json \
       --output loot_changes.patch.json

   # 4. (Optional) review the patch in a text editor or commit it to version control

   # 5. Apply to a staging branch
   dnx dotnet-charon -- DATA APPLYPATCH \
       --dataBase staging/gamedata.json \
       --input loot_changes.patch.json

----

Storing Patches in Version Control
------------------------------------

Patch files are plain JSON (or BSON / MessagePack). They can be:

- Committed alongside game source code to track data changes per feature branch.
- Applied conditionally during a build - e.g., apply a hotfix patch only in production builds.
- Accumulated as a migration log: ``v1.0→v1.1.patch.json``, ``v1.1→v1.2.patch.json``, and so on.

See also
--------

- :doc:`Document Merge Logic <merge_logic>`
- :doc:`DATA CREATEPATCH Command <commands/data_create_patch>`
- :doc:`DATA APPLYPATCH Command <commands/data_apply_patch>`
- :doc:`Backup and Restore <backup_restore>`
- :doc:`CI/CD Integration <cicd>`
- :doc:`Importing and Exporting Data <import_export>`
