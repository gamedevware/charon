Change Requests
===============

.. versionadded:: vNext

A **change request** proposes moving changes into a branch. Instead of overwriting a branch the way a
push does (see :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`), you review the proposed changes
one by one, accept or reject each of them, and the accepted ones land in the target branch as a single validated commit.

.. contents:: On this page
   :local:
   :depth: 2

----

What a Change Request Is
------------------------

Every change request has a **target branch** - the branch that receives the changes - a title, a description, and a
state: *open*, *merged*, or *closed*. Each branch request also gets a project-local number such as ``#12`` for display.
Two kinds exist:

.. list-table::
   :header-rows: 1
   :widths: 15 55 30

   * - Kind
     - Where the changes come from
     - Typical author
   * - ``branch``
     - Another branch of the same project. The request is live: it follows the source branch, so new commits
       there show up in the review without recreating anything.
     - A designer finishing work on a feature branch.
   * - ``proposal``
     - The result of an import, run against the target branch head without applying it.
     - A user who wants to check an import before it lands in the branch.

Both kinds are reviewed and completed the same way. The source branch is never modified by a change request.

A branch change request cannot be opened when the source branch has nothing the target lacks, nor from a branch into
itself. Only one open branch request can exist for a given pair of branches.

Proposals are short-lived
^^^^^^^^^^^^^^^^^^^^^^^^^

A proposal is kept in the server's memory only. It has no number (it reads ``0``), it is not listed with the other
requests, and it leaves no record behind once it is gone. It is addressed by its id, so it can be shared as a link with
anyone who can view the target branch.

A proposal is discarded **one hour after it was last opened**. Reading it, or any step of its review, starts the hour
again. A merged or closed proposal stays readable for the same hour. A server restart discards every proposal.

Changes are compared against the **merge base** - the latest revision both branches share. A change counts as
*incoming* when only the source changed it, as a *conflict* when both sides changed it differently, and as
*converged* when both sides ended up with the same result. Converged changes need no decision. Changes made only
on the target are not listed. Comparisons are exact: ``null`` and an empty text are different values.

----

Data Merges Well, Schema Less So
--------------------------------

A change request is at its best when it carries **data**. Documents are merged one at a time, each against the
version both branches started from, so two designers can fill in different items, tune different numbers, or even
edit the same document, and the review shows exactly where their work meets. Every conflict is about one document,
and a decision about it touches nothing else.

A schema is different. It is not one more document but the shape of every document of its type, so changing it
changes all of them at once. That is why schema is decided first, and why it deserves more care.

**A schema changed on one side only** merges cleanly: the change is applied and the documents on the other side
are reshaped to fit it. What reshaping cannot do is invent values. Suppose the source branch added a *Rarity*
property to *Item* and filled it in for every item it had. Items created on the target in the meantime never knew
about *Rarity*, so after the merge they have it empty or set to its default value. Nothing is lost, but the result
can need a pass to fill the gaps, and if the property is required, validation stops completion until the gaps are
filled. It works the other way round too: a property deleted on the source takes the target's values with it,
including values the source never saw.

**Schemas changed on both sides, in different schemas,** are riskier. Each branch wrote its data against its own
version of the schema, and schemas are tied together by references and shared properties in ways that a merge,
deciding one item at a time, does not follow. Each change can be applied without a conflict, and the result can
still be a combination that neither branch has ever had or validated. Read the validation dry run before you
complete, and expect it to report more than either branch did on its own.

**The same schema changed on both sides** is the way to get results nobody predicted. Each property is decided on
its own, so it is easy to end up with a schema that existed on neither side: the source's new property next to the
target's renamed one, or a property whose data type follows a shared property decided the other way. The documents
are then reshaped to that mix and compared against it, so conflicts in the data can appear or disappear for reasons
that only make sense in light of the schema decisions made a stage earlier.

In practice: make schema changes in one place, merge them first, and let the other branches take them in before
they build data on top. The change requests that follow then carry mostly data, which is what they handle best.

----

Reviewing in Three Stages
-------------------------

The server keeps no review state. The review is a sequence of three stages, and the decisions you make are kept in
your browser until you complete the request. Each decision is stored with the base, source and target values it was
made on, so it survives a reload and comes back the next time you open the request. Stored decisions are dropped
after 30 days without changes, and when the request is merged. **Reset decisions...**, in the menu next to
**Complete...**, forgets them all and starts the review again from the defaults.

1. **Schema.** Changes to document types (schemas), their properties, shared properties and the project settings are
   compared first, and each is decided as a whole: a property, or the project settings document with all its fields.
   A schema change reshapes the data of every document of that schema, so schema is settled before data is compared.
   The list groups schema items under the schema they belong to. Once the last schema conflict is decided, documents
   are compared on their own and the review moves on to the first document conflict. Each schema item is one of:

   - *incoming* - changed on the source only. Decide ``accept`` or ``reject``.
   - *conflict* - changed differently on both sides, or a *name clash*: the source added or renamed an item to a
     name the target gave another item. Decide ``takeSource`` or ``takeTarget``. Taking the source in a name clash
     deletes the target's item of that name, together with its documents or values; the item shows how many.
     Keeping the target leaves the source's change out.
   - *converged* - identical on both sides. No decision.
   - *deleted* - a schema, property or shared property deleted on either side. **Deletions always win**: the item is deleted in the
     result whatever the other side did to it, because a deletion removes dependent data and references that cannot
     be brought back along with it. A deleted item is listed together with the number of documents and dependent
     properties that go with it, but takes no decision. To keep the item, stop the deletion at its source or close
     the change request.

   A property linked to a shared property takes its data type, size, reference, specification, requirement, uniqueness
   and default value from the shared property, so those follow the decision on the shared property item. The
   property's own item decides its name, display name, description and link. A link to a deleted shared property is
   removed.

   Decisions that would leave two schemas, two properties of one schema, or two shared properties with the same
   name are refused with ``changeRequestNameClash``, naming them. This happens when, for example, you reject the
   source's rename of a schema but accept a new schema it added under the old name.

2. **Data.** Once schema decisions are known, the documents of the three states are reshaped to the resulting
   schema and compared document by document. Each document is *incoming*, *conflict* or *converged*, with the same
   decisions as above. Changing a schema decision compares the documents again.

3. **Review.** Both lists are shown with their decisions, and a validation dry run reports what completion would
   break, without changing anything.

If either branch moves while you review, completion is refused. Open the request again: every
decision whose row still shows the same values is applied again; a row whose values changed is marked and needs a
new decision, even an incoming change that would otherwise be accepted by default.

----

Completing
----------

Completion is a single call that carries the reviewed revisions of both branches and a decision for **every**
incoming and conflicting schema item and document. A missing decision is refused, and so is a decision that is
not allowed for its row.

- The accepted changes are applied to the target as **one merge commit** that carries schema and data together, so
  the target never sits in a half-merged state. Open transactions on the target are not aborted.
- The commit is validated like any bulk edit. When validation fails, the request stays open and nothing is
  written; fix the cause or change a decision and complete again.
- If you **reject everything**, no commit is made and the request is closed as rejected.
- If either branch **moved** since the revisions you reviewed, completion is refused and a new review is required.
- Rejecting an incoming document of a branch request is permanent in the usual version-control sense: after a merge
  the merge base moves past it, so a later request from the same branch does not offer it again.

The result reports the state, the merge revision, and how many changes were accepted and rejected.
A merged branch request records the source branch as a second parent in the target's history, which can be
filtered with ``kind:merge``.

Other ways a request ends
^^^^^^^^^^^^^^^^^^^^^^^^^

- **Close** closes an open request as rejected. A closed branch request can be reopened while both branches
  still exist; a closed proposal cannot, and its imported changes are discarded.
- Deleting the source or the target branch closes the request.
- Restoring the project from a restore point closes all of its requests.
- Deleting the project deletes its requests.
- If the source head is already contained in the target - for example because the branches were merged another
  way - the request is marked merged on its next read.

----

Permissions
-----------

- Anyone who can view the project can list and read change requests.
- **Edit** access to the target branch is enough to create, update, complete, close and reopen a request.
- Accepting a **schema** change additionally needs **design** access to the target branch. Completion is refused
  when the resulting schema differs from the target's current one and the caller lacks it.

See :doc:`Roles and Permissions <permission_and_roles>` for what each role grants.

----

Limits
------

- Change requests work only in **journaled projects**, that is, with :doc:`change history <change_history>` enabled on the branch. Otherwise
  the request is refused and the branch capabilities report ``journaling: false``.
- A branch request needs a revision both branches share. It cannot be opened when history deletion detached
  one of them.
- Change requests between branches are part of the **Studio** and **Enterprise** subscriptions. Studio allows
  50 open branch requests per project; Enterprise has no limit. On other subscriptions new branch requests cannot
  be opened and closed ones cannot be reopened. Proposals need no subscription, and requests that are already
  open can still be completed or closed.
- The server administrator can turn change requests off with ``ChangeRequests:IsEnabled`` set to ``false``.
  Every change request operation, proposals included, then answers *not supported*.
- A project can hold a limited number of open proposals at once (50 by default). A proposal writes no history.
- Merged and closed requests are removed after a retention period (180 days by default, configured by the
  server administrator).

----

REST API
--------

All operations are under ``/project/{projectId}/change-request/`` (OpenAPI tag ``ChangeRequest``) and are
addressed by ``changeRequestId``, the identifier returned by the create and list calls. Only
``getChangeRequest`` additionally accepts the display number (``12``) of a branch request, so a link such as
``/change-request/12`` can be resolved with one call. Failures use the usual :doc:`error body <rest>` with an error code.

A proposal is opened by ``importAsChangeRequest``: ``PUT /datasource/{dataSourceId}/change-request/`` takes the same
parameters and body as the ``import`` operation, minus ``dryRun``, and returns the import ``report`` with the new
``changeRequest``. ``changeRequest`` is null when the import failed or changed nothing. Every operation below then
works on it by its id.

.. list-table::
   :header-rows: 1
   :widths: 8 32 60

   * - Method
     - Path
     - Operation
   * - GET
     - ``/``
     - ``listChangeRequests`` - query ``filters``, ``query``, ``skip``, ``take``. Newest first. ``filters`` takes
       ``property operator value`` triplets, as the history search does, over ``state``, ``authorId``,
       ``branchName`` (source or target), ``createdAt`` and ``updatedAt``; ``query`` matches the title, the
       description or the number. Proposals are never listed.
   * - POST
     - ``/``
     - ``createChangeRequest`` - opens a branch request; body ``CreateChangeRequest``: ``title``, ``description``,
       ``targetBranchName``, ``sourceBranchName``.
   * - GET
     - ``/{changeRequestId}/``
     - ``getChangeRequest`` - the record plus its live status (revisions and mergeability) while open.
   * - PATCH
     - ``/{changeRequestId}/``
     - ``updateChangeRequest`` - ``title`` and ``description``.
   * - GET
     - ``/{changeRequestId}/schema-changes/``
     - ``getChangeRequestSchemaChanges`` - stage 1 items for the current revisions, each with its base, source and
       target bodies.
   * - POST
     - ``/{changeRequestId}/analysis/``
     - ``analyzeChangeRequest`` - body: ``expectedSourceRevisionHash``, ``expectedTargetRevisionHash``,
       ``schemaDecisions``. Returns ``analysisId`` with ``incoming``, ``conflicts`` and ``converged`` counts.
   * - GET
     - ``/{changeRequestId}/changes/``
     - ``getChangeRequestChanges`` - query ``analysisId``, ``filter`` (``all``, ``incoming``, ``conflict``,
       ``converged``), ``schemaId``, ``skip``, ``take``. A page of document rows.
   * - POST
     - ``/{changeRequestId}/validate/``
     - ``validateChangeRequest`` - body ``CompleteChangeRequest``. Dry run: returns ``isValid`` and a ``report``,
       changes nothing.
   * - POST
     - ``/{changeRequestId}/complete/``
     - ``completeChangeRequest`` - body ``CompleteChangeRequest``: both ``expected...RevisionHash`` values,
       ``schemaDecisions`` (``itemId``, ``decision``) and ``dataDecisions`` (``schemaId``, ``documentId``,
       ``decision``). Returns ``state``, ``mergeRevisionHash``, ``acceptedCount``, ``rejectedCount``.
   * - POST
     - ``/{changeRequestId}/close/``
     - ``closeChangeRequest``
   * - POST
     - ``/{changeRequestId}/reopen/``
     - ``reopenChangeRequest`` - branch requests only.

A decision is ``accept`` or ``reject`` for an *incoming* row and ``takeSource`` or ``takeTarget`` for a *conflict*
row. A typical client reads the schema changes, posts the schema decisions to ``analysis``, pages through
``changes`` with the returned ``analysisId``, calls ``validate``, and finally calls ``complete`` with all decisions.
An ``analysisId`` is kept for a few minutes; when it has expired, post the analysis again.

Every change to a request, and every new commit on the source or target branch of an open request, raises a
``ChangeRequestChangedNotification`` carrying only identifiers: the request id and number, both branch ids, and the
head the event moved. Clients read the request again to see what changed.

----

In the Web Application
----------------------

- **Change Requests** in the side navigation lists the requests of the project, open ones by default. The **Filter**
  menu narrows the list by state (including *archived*, which means merged or closed), author, branch and time.
- **Create Change Request...** is offered on that page, on **Project Settings - Branches** (for the whole project and
  for each branch), and in the **Actions** menu of the change history. The dialog asks for the source and target
  branches, a title and a description. With **Complete if no conflicts**, the request is completed at once accepting
  every change; a request with conflicts, schema deletions or validation errors stays open for review instead.
- A request page has a **Summary** tab and, while the request is open, a **Conflicts** tab and a **Changes** tab.
  Each counts what it lists: the conflicts still waiting for a side, and every other change. Both show each change
  side by side with its decision, and mark a decision remembered from an earlier review.
- In the **Import Data** wizard, **Review the changes before applying them** opens the import as a proposal instead
  of applying it, and takes you to its page. A proposal that has expired shows a notice to import the file again.

See also
--------

- :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`
- :doc:`Roles and Permissions <permission_and_roles>`
- :doc:`REST API <rest>`
- :doc:`Patch and Diff <../advanced/patch_diff>`
