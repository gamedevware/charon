On-Premises Deployment
=======================

The Charon server edition can be self-hosted on your own infrastructure. This gives teams
complete control over data residency, network access, and configuration, while providing the
same collaboration features as the hosted ``charon.live`` service.

.. contents:: On this page
   :local:
   :depth: 2

----

When to Self-Host
-----------------

Consider on-premises deployment when:

- **Data residency requirements** prohibit storing game data on third-party cloud services.
- **NDA or IP restrictions** require all data to stay within a private network.
- **Network isolation** - studios working on unannounced titles with air-gapped environments.
- **Cost at scale** - large teams where a self-hosted MongoDB instance is more economical than
  the hosted subscription.

----

Prerequisites
-------------

- A Linux, Windows, or macOS server with .NET 8 runtime installed.
- A running **MongoDB** instance (v6.0 or later recommended), accessible from the server.
- Optional: an SMTP server or email relay for transactional emails (registration, 2FA, etc.).
- Optional: a reverse proxy (nginx, Caddy, or similar) to provide HTTPS termination.

----

Data Compatibility
------------------

Files created by the server edition are **fully compatible** with the standalone CLI and
engine plugins. A branch can be downloaded at any time with ``DATA BACKUP`` as an ordinary game data file and opened
locally:

.. code-block:: bash

   dnx dotnet-charon -- DATA BACKUP \
       --dataBase "https://charon.example.com/view/data/MyGame/main/" \
       --output myGame_main.json \
       --credentials "$CHARON_API_KEY"

   dnx dotnet-charon -- SERVER START myGame_main.json --launchDefaultBrowser

This portability is a deliberate design decision - teams are never locked in to the hosted
service.

----

Safety Snapshots
----------------

.. versionadded:: vNext

Apart from the backups a workspace configures for itself, the server keeps a short-lived local copy of
every project so an operator can undo a destructive action. These copies are not shown to users and do
not count against a workspace's backup storage.

A snapshot holds the game data of every branch of one project. It is taken:

- before a project is restored from a backup;
- before a project or a branch is deleted;
- before a branch is rolled back to an earlier revision;
- on a schedule, for each project in use that changed since its last snapshot.

Snapshots are written to ``<Location>/<project id>/<UTC time>-<reason>-<suffix>.tar.zst``. They are
configured in the ``ArchiveStorage:SafetySnapshots`` section of ``appsettings.json``:

.. list-table::
   :header-rows: 1
   :widths: 25 25 50

   * - Setting
     - Default
     - Meaning
   * - ``IsEnabled``
     - ``true``
     - Turns safety snapshots on or off.
   * - ``Location``
     - ``./data/safety-snapshots``
     - Directory the snapshots are kept in.
   * - ``RetentionDays``
     - ``7``
     - A snapshot older than this is deleted.
   * - ``MaxTotalSize``
     - ``5368709120`` (5 GB)
     - Size limit, in bytes, for all snapshots on the server. Past it the oldest are deleted first.
   * - ``Schedule``
     - ``0 * * * *``
     - Cron schedule of the periodic snapshot.

A snapshot that cannot be written is logged as a warning and never blocks the action it precedes.

To recover a project, pick the snapshot taken before the damage and send the file as the raw body of
``POST /project/{projectId}/archives/upload-restore/``, as a workspace administrator. A snapshot restores
only over the project it was taken from, so the data of a deleted project has to be imported branch by
branch into a new one instead. The file is a Zstandard-compressed TAR of BSON documents, one
``snapshots/<branch id>/gamedata.bson`` per branch.

----

Backup Payload Cache
--------------------

.. versionadded:: vNext

Only the newest backup of a project is stored whole. When a new one is written, the one before it is
rewritten as a binary delta against it, which costs roughly what changed between the two. Restoring,
verifying or downloading an older backup rebuilds it from the newest one through the deltas between them,
on the spool volume.

To write that delta the server needs the previous backup, so it keeps the newest backup of each project
on local disk instead of downloading it again. The cache is configured in the
``ArchiveStorage:PayloadCache`` section of ``appsettings.json``:

.. list-table::
   :header-rows: 1
   :widths: 25 25 50

   * - Setting
     - Default
     - Meaning
   * - ``IsEnabled``
     - ``true``
     - Turns the cache on or off. With it off, every backup run downloads the previous backup.
   * - ``Location``
     - ``./data/archive-payload-cache``
     - Directory the cached backups are kept in, one subdirectory per project.
   * - ``RetentionDays``
     - ``3``
     - A cached backup older than this is deleted, so projects nobody edits stop using disk.
   * - ``MaxTotalSize``
     - ``5368709120`` (5 GB)
     - Size limit, in bytes, for all cached backups on the server. Past it the oldest are deleted first.

A backup whose uncompressed size passes 200 MB is logged as a warning, and past 300 MB as an error: the
delta encoder holds an index of the newest backup in memory, about one to two and a half times its size.

----

Request Size
------------

``Server:MaxReceivedMessageSize`` in ``appsettings.json`` is the largest request body, in bytes, the server takes for an
operation that checks its size before reading the body; today that is ``checkChangeRequestPatch``. The default is
``20971520`` (20 MiB). The AI chat's agent uploads its patches through the agent runner, which has its own limit,
``AgentRunner:Sandbox:MaxRestBodyBytes`` (20 MiB by default), so raise both to let the agent check larger patches.

----

AI Chat
-------

.. versionadded:: vNext

The AI chat answers questions about a project inside the web application. Three things have to be in place:
the configuration switch, the membership catalog and a provider key. The ``appsettings.json`` that ships with the
server has both switches on; without the other two the chat stays unavailable.

**Switch.** In the ``LlmChat`` section of ``appsettings.json``:

.. list-table::
   :header-rows: 1
   :widths: 35 15 50

   * - Setting
     - Default
     - Meaning
   * - ``LlmChat:IsEnabled``
     - ``true`` in the shipped file
     - Turns the chat on or off; a missing value means off. Applies without a restart; turning it off ends the
       turns that run.
   * - ``LlmChat:Agent:IsEnabled``
     - ``true`` in the shipped file
     - Turns the agent on or off; a missing value means off.
   * - ``LlmChat:Providers``
     - empty
     - The server's own provider keys, see *Provider key* below.
   * - ``LlmChat:Assistant:DocumentationArchive``
     - empty
     - Location of a zip of the documentation, see below. Empty means the assistant has no documentation tools.
   * - ``LlmChat:Assistant:MaxDocumentationArchiveMegabytes``
     - ``64``
     - Largest documentation archive the server accepts.

**Membership catalog.** The chat is a plan feature, as on ``charon.live``: a workspace uses it only when its
membership package lists ``llmAssistant`` (and ``llmAgent`` for the agent) in ``includedFeatures``. A workspace without a
subscription is on the package marked ``"fallback": true``. In the built-in catalog that package has the chat but not the
agent, runs on the server's ``DeepSeek`` key only and has a small monthly allowance. To change that, override the catalog
with ``./data/override/Charon.Server.MembershipPackages.json`` (relative to the server's working directory) and edit that
package:

.. code-block:: text

   {
     "name": "free",
     "fallback": true,
     "includedFeatures": ["llmAssistant", "llmAgent"],
     "features": {
       "llmProviders": ["claude", "deepseek"],
       ...
     },
     ...
   }

The override replaces the whole catalog, so start from a copy of the built-in one. It must keep exactly one fallback
package, and it is reloaded when the file changes if ``./data/override/`` existed at start. A broken override is
logged and the built-in catalog is used. Optionally, ``serviceTokens.aiCompletion`` (per workspace per month) and
``serviceTokens.aiCompletionPerUserPerDay`` (per user per day) of a package limit the chat on the server's key;
without them it is not limited.

``features.llmProviders`` of a package names the providers whose server keys may serve its workspaces: ``claude`` and
``deepseek``. A missing or empty list allows all of them. When the server has a key of none of the named providers, the AI
features are not available to these workspaces. The list does not limit a workspace's own keys.

**Provider key.** The chat answers through the server's key, configured in ``LlmChat:Providers`` (entries with
``Provider``, ``ApiKey`` and optionally ``DefaultModelName``; providers are ``Claude`` and ``DeepSeek``;
the first listed entry the package allows is used), or through a workspace's own key, which a workspace administrator adds under *External API
Keys* in the workspace settings. The other AI features of the server use the same providers. An entry with an unknown
provider or an empty key is skipped with a warning in the log. When a workspace has an own key, the chat uses only the
workspace's keys; usage on them is not counted against the plan. With no key at all the chat reports itself
unavailable. The workspace owner accepts the chat terms once before members can use it.

.. code-block:: json

   {
     "LlmChat": {
       "IsEnabled": true,
       "Providers": [
         { "Provider": "Claude", "ApiKey": "sk-ant-your-key", "DefaultModelName": "claude-haiku-5-5" },
         { "Provider": "DeepSeek", "ApiKey": "sk-your-key" }
       ]
     }
   }

The same can be set with environment variables, for example ``LlmChat__Providers__0__Provider=Claude`` and
``LlmChat__Providers__0__ApiKey=sk-ant-your-key``. Earlier versions read the server's key from an ``AiTools`` section;
that section is no longer read, so move its values to ``LlmChat:Providers``.

**Models.** ``DefaultModelName`` is the model the Assistant, the Agent and the other AI features use on that key.
Without it the provider's fast model is used (``claude-haiku-5-5``, ``deepseek-flash``). The name must be a model
of that provider (it starts with ``claude-`` or ``deepseek-``); the server does not start with a name that is not.
A workspace's own key has its own optional *Default Model* and falls back to the server's value. In a chat a user
picks another model with the model menu or by typing ``/model``; the list comes from the provider's model listing.
On the server's key only models that have a row in the price table are offered, so the price table also decides
which models the server's key may be spent on. If the listing cannot be read, a pre-defined list from
``LlmChat:Models`` is offered.

**Documentation.** ``LlmChat:Assistant:DocumentationArchive`` points at a zip of the documentation repository (the
folder holding ``index.rst`` may be nested). The server reads it once at start, in the background, when the chat is
on at that moment; an update of the documentation needs a restart. Accepted forms:

.. code-block:: json

   {
     "LlmChat": {
       "IsEnabled": true,
       "Assistant": {
         "DocumentationArchive": "https://docs.example.com/charon-docs.zip"
       }
     }
   }

.. code-block:: text

   https://docs.example.com/charon-docs.zip
   ftp://user:password@ftp.example.com/charon-docs.zip
   ftps://ftp.example.com/charon-docs.zip
   file:///opt/charon/charon-docs.zip
   /opt/charon/charon-docs.zip
   C:\Charon\charon-docs.zip

**Change Requests from the agent.** The agent hands its edits to the user as a patch it suggests; the chat shows it as
a card that opens a Change Request proposal (see :doc:`Change Requests <../web/change_requests>`). This needs Change
Requests and change history to be on. These settings bound it; a value outside its range is replaced by its default
and logged by the hourly retention job, except where noted:

.. list-table::
   :header-rows: 1
   :widths: 40 15 45

   * - Setting
     - Default
     - Meaning
   * - ``LlmChat:MaxPatchBytes``
     - ``20971520`` (20 MiB)
     - Largest patch file the agent may suggest, and that a review or a download reads from the sandbox. 1 byte to
       1 GiB.
   * - ``LlmChat:MaxChangeRequestCardsPerSession``
     - ``50``
     - Most Change Request cards one chat may hold; the agent then has to replace a proposed card. 1 to 200.
   * - ``LlmChat:Agent:MaxSuggestionsPerTurn``
     - ``10``
     - Most suggestions the agent may make in one answer. 1 to 100.
   * - ``ChangeRequests:MinPatchBytesPerElement``
     - ``12``
     - A patch or decisions file of 64 KiB or more with more than one opening ``{`` or ``[`` per this many bytes is
       refused before it is parsed, by the agent's suggestions and by the REST operation ``checkChangeRequestPatch``.
       Real game data stays far below this density. 1 to 1024; another value means the default, without a log entry.
   * - ``AgentRunner:Sandbox:MaxRestBodyBytes`` (agent runner)
     - ``20971520`` (20 MiB)
     - Largest request body the runner's gate forwards from a sandbox to the server, such as a patch to check. One
       such upload runs at a time per sandbox. 1 byte to 256 MiB; the runner does not start when the value does not fit
       ``AgentRunner:SandboxEndpoint:MaxBufferedRequestMegabytes``.

The server itself takes a patch of at most 20 MiB in ``checkChangeRequestPatch``, whatever these settings say.

**Operations.** These settings apply without a restart unless noted:

.. list-table::
   :header-rows: 1
   :widths: 40 15 45

   * - Setting
     - Default
     - Meaning
   * - ``LlmChat:ShutdownWaitSeconds``
     - ``60``
     - How long a stopping server waits for Assistant answers that need only the model; agent turns and turns waiting
       for the user's answer end at once, and the user sends the message again. 0 to 600. The host's stop time is set from it at start. Give the
       server's container a stop timeout above this value plus 10 seconds.
   * - ``LlmChat:SuspendedUsers``
     - empty
     - Ids of users for whom the chat is off; their running turns end at once.
   * - ``LlmChat:SuspendedWorkspaces``
     - empty
     - Ids of workspaces in which the chat is off for every member; their running turns end at once.
   * - ``LlmChat:MaxStoredBytesPerUserProject``
     - ``1073741824`` (1 GiB)
     - Most bytes of uploads and agent files one user's chats in one project may hold; past it uploads are refused
       with a message to delete old chats.
   * - ``LlmChat:Feedback:RetentionDays``
     - ``30``
     - Days an answer rating is kept after its last change. 1 to 365.
   * - ``LlmChat:Agent:BlockedCommands``
     - built-in list
     - Agent commands (without the ``/``) a message may not start with, such as ``login``, ``model`` or ``plugin``; such
       a message is not sent to the agent. Setting the list replaces the built-in one.
   * - ``LlmChat:Agent:MaxSandboxesPerWorkspace``
     - ``2``
     - Agent sandboxes one workspace may run at once. A workspace administrator can lower it for their workspace in
       the *LLM Chat* settings. 1 to 1000; with another value the agent is unavailable.
   * - ``LlmChat:Agent:SandboxRetentionDays``
     - ``31``
     - Days a user's agent sandbox may go unused, with no agent turn of that user in that project, before the hourly
       clean-up removes it. 1 to 3650.
   * - ``LlmChat:Agent:CleanupGraceHours``
     - ``24``
     - Hours a sandbox's user or project must stay missing, or the user without access to the project, before the
       clean-up removes it. 0 to 720.
   * - ``LlmChat:Agent:CleanupIntervalSeconds``
     - ``30``
     - Seconds between two sandboxes the clean-up removes. 1 to 3600.

The clean-up removes nothing when one sweep would remove more than half of the sandboxes (and at least ten), whatever
the reason; it logs an error instead, since that points at a wrong database, two servers sharing one agent runner or a
clock that jumped. It removes only sandboxes the agent runner recorded as created by this server; sandboxes created
before the runner kept that record are left for the user's Reset. A server's identity is derived from its public
address together with where its chats are stored (MongoDB hosts and database, or the folder's full path), unless
``LlmChat:Agent:ServerId`` names it (1 to 64 letters, digits, ``.``, ``_`` or ``-``). Changing the address, the
storage location or the setting leaves the sandboxes the server created before as another server's: they are kept and
never removed automatically. Run one agent runner per server.

**Usage prices.** Usage on the server's key is counted in units weighted by each model's price. The price table can
be replaced with ``./data/override/LlmUnitPrices.json``, read at start; an invalid file is logged and the built-in
table is used.

----

Contingency Plan
----------------

In the unlikely event that the Charon project is discontinued or key contributors become
unavailable, the full server source code and private Docker images will be published under
the **MIT license** by a designated successor. This guarantees that self-hosted deployments
can continue to be maintained by the community indefinitely.

The CLI and engine plugins rely on published NuGet packages, which are already public and
will remain unaffected regardless of the server's status.

----

Getting Help
------------

For licensing, installation, and support:

- Email: ``support@gamedevware.com``
- GitHub issues: `<https://github.com/gamedevware/charon/issues>`_

See also
--------

- :doc:`overview`
- :doc:`../web/workspaces_and_projects`
- :doc:`../web/permission_and_roles`
