Workspace and Project Settings
==============================

Settings in the web application live at two levels: the **workspace**, which owns the subscription and the billing, and
each **project**, which owns its data and the people working on it. This page is a map of both - what each tab holds
and where it is explained.

.. contents:: On this page
   :local:
   :depth: 2

----

Workspace Settings
------------------

Open the settings of a workspace from its card on the home page. A workspace is the organizational unit of a company:
a team, a department, or a whole studio.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Tab
     - What it holds
   * - **General**
     - The workspace name (2-64 characters, letters, numbers and emoji) and a picture (128x128 px, ``.png`` or
       ``.jpg``).
   * - **Members**
     - The people in the workspace. Workspace owners and administrators are members of every project in it; see
       :doc:`Roles and Permissions <permission_and_roles>`.
   * - **Projects**
     - The projects of the workspace, including archived ones. See
       :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`.
   * - **Billing**
     - The subscription of the workspace and its limits. Which features need which plan is shown next to the feature
       itself with a plan badge.
   * - **External API Keys**
     - Your own provider keys, see below.
   * - **LLM Chat**
     - How the AI chat works for everyone in the workspace, see below.

External API Keys
^^^^^^^^^^^^^^^^^

By default the AI assistance and machine translation use the built-in provider, and project backups use the built-in
storage. **Add Key...** lets you bring your own account instead. A key is added for one provider:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Purpose
     - Providers
   * - AI assistance
     - Claude, DeepSeek. OpenRouter and Gemini are planned.
   * - Machine translation
     - DeepL, Google Translate
   * - Backup storage
     - S3, FTPS

A key can be enabled or disabled, and one key can be marked as primary. A backup schedule uses a storage key
when its destination is **External Storage**; see :doc:`Backup and Restore <../advanced/backup_restore>`.

An AI assistance key has an optional **Default Model**: the model the chat uses on that key unless a model is
picked in the chat. Leave it empty to use the server's default model for that provider.

LLM Chat
^^^^^^^^

The **LLM Chat** tab sets how the AI chat works for every member of the workspace. The owner and the administrators
of the workspace change it; other members see it read-only. **Save** applies every change of the page at once. A
workspace can only narrow what its plan and the server give: a setting the plan or the server already rules out is
shown disabled with the reason.

**General**

- **Chat** - off refuses new messages and the opening of chats, and the chat panel says the workspace administrator
  turned it off. Chats and their files stay and can be read again once it is back on. A turn already running when
  the switch is turned off finishes, and its member can still cancel it.
- **Agent** - off also means the Assistant never offers the Agent: ``/agent`` is refused, chats on the Agent become
  read-only with their history, and a running agent turn is cancelled.
- **Sandboxes at once** - how many Agent sandboxes the workspace runs at the same time; empty keeps the server's
  limit. It can only lower the server's limit, never raise it, and it is disabled while the Agent is off. A value above
  the server's limit is accepted, with a warning on the page, and the server's limit applies. Lowering it
  stops no sandbox that already runs; it applies when the next one starts. A member who starts the Agent while the
  workspace is at its limit reads "The workspace already runs as many agent sandboxes as it may. Try again once one of
  them is idle."
- **Attachments** - off removes the attach button from the chat and refuses uploads. Files attached earlier stay in
  their chats; files the Agent produces are not affected.
- **Agents may read project details and Change Requests without asking** - see below.

**Limits** are typed in millions of weighted tokens; ``0.5`` is half a million. One unit is about one input token of the
reference model; other models and output tokens weigh more. An empty field sets no limit of the workspace's own.

- **Per member per day on the server's key** - the smaller of this and the plan's limit applies.
- **Per member per day on the workspace's own key** and **Per month for the workspace on its own key** - the month's
  use so far and the day it starts again are shown under them. Zero blocks the use of the own key. A model without a
  price counts at the highest weight, so its limit is reached early. A limit below the Agent's minimum budget, shown
  on the page, blocks the Agent while the Assistant still runs.

A member who reaches a limit sees that it was set by the workspace administrator, and when it resets.

**Models** lists the models of the key the chat runs on: the workspace's own primary AI key when it has one, else the
server's. A ticked **Allowed** box limits the chat to the ticked models; with none ticked every model is allowed,
also models the provider adds later. **Default** is the model a new chat starts on; when any box is ticked, the
default must be one of the ticked models. A stored model the provider no longer offers is shown struck through and is
dropped at the next **Save**. A chat on a model that is no longer allowed runs its next answer on the default and says
so.

**History** keeps chats for 1 to 3650 days without activity; empty uses the server's period. The server has its own
period; when that one is shorter, it is the one that applies. Shortening the period asks first: older chats are
forgotten at the next clean-up and cannot be restored. The Agent's sandbox keeps its own copy of a chat's files for up
to 31 days without an agent turn.

**Instructions** are up to 5,120 bytes of text given to the Assistant and the Agent in every member's chats, below the
product's own rules: they cannot switch off those rules, the review of Change Requests or any permission. Every member
of the workspace can read them from the chat. The Agent follows them from its next session. Hidden characters are
removed when they are saved.

Without asking, the agent reads the game data of every branch of the project the user may view, and the history of
those branches: every past change, who made it and when, and the content of earlier revisions, including deleted
documents and changes that were rolled back. It can also search and read documents on the server. Reading more takes the user's approval ("REST access"):
the project's details, its Change Requests, and the names of the project's members.

With **Agents may read project details and Change Requests without asking** on, the agent reads them at once;
with it off, the agent asks in the chat and the user allows or rejects. A change applies when the agent's sandbox
next starts, which is at the user's next message to the agent.

Anything the agent reads, with or without approval, may be sent to the AI provider.

AI Chat: the Assistant and the Agent
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A chat starts on the **Assistant**, which answers questions about the project. When a task needs more - running
scripts, going through whole data sets, preparing Change Requests - the Assistant may offer to pass it to the
**Agent**. The offer card has **Run It with the Agent**, which moves the chat to the Agent and lets it carry on with
the task at once, and **Continue with the Assistant**. Typing ``/agent`` as a message moves the chat to the Agent
without an offer. When the workspace's plan does not include the Agent, the card names the plan that does and shows
**See Plans...** instead.

A chat moved to the Agent stays on the Agent; start a new chat to use the Assistant again.

When the workspace's plan no longer includes the Agent, or the Agent is switched off on the server, chats on the
Agent become read-only: they stay in the list and open with their whole history, files the agent published can still
be downloaded, but no message can be sent and cards cannot be answered. The place of the message box says why and,
for a plan, names the plan with the Agent. Nothing is deleted because of it; when the Agent is available again, the
chats can be continued.

Files you upload and files the agent publishes count towards a storage limit per user and project (1 GiB unless the
server sets another). Past it an upload is refused with a message to delete old chats, which frees their files.

General Chat
^^^^^^^^^^^^

Besides the chats of a project, you have general chats of your own. A general chat runs on the Assistant only and
answers questions about every workspace and project you take part in: which workspaces and projects you have, their
projects in general (names, descriptions, members, branches, sizes), each workspace's plan and the plan's limits,
the current usage, the members and their roles, and how Charon works from the product documentation. It reads no
game data - no schemas, documents or branch content. Asked about them, it says so and points you to the project:
open the project and ask in its chat. It only reads; it changes nothing, and it does not read invoices or payments.

Who gets it: the plan of your own workspace (the one created with your account) must include the AI assistant.
Being a member or an administrator of another workspace that has it is not enough for this chat. When your own plan
does not include it and the server offers plans, the chat says **The AI assistant is not part of your workspace's
plan.** with **See Plans...** for your own workspace; where the server offers no plans, the general chat is not offered instead.
When the AI chat of your own workspace is switched off in its **LLM Chat** settings, there is no general chat and
its button is not shown. Project chats are not affected: they follow the plan and settings of the project's
workspace, as before.

Who pays: your own workspace. Its **LLM Chat** settings apply to your general chats - the switch, the key, the
limits, the models, how long chats are kept and the custom instructions. What the Assistant reads about another
workspace (project names and descriptions, member names, plan, usage) is sent to the AI provider your own workspace
uses. When the administrator of another workspace switched its AI chat off, that workspace is still listed, but
its details are not read: asked about it, the Assistant says the workspace's administrator switched the AI chat off.

Each general chat is private to you, like a project chat. It has no Agent, no sandbox and no attachments;
``/agent`` is not available in it. Leaving another workspace does not delete your general chats.

Where to open it:

- On any page outside a project - the home page, the pages of any workspace, your profile - with the icon button in
  the top bar whose tooltip is **AI assistant**.
- On a project page whose project does not offer the chat, with the same button. A project whose settings switched
  the AI assistant off shows no chat button at all, and a general chat you kept open from another page is not told
  which page you are on there.
- In a project chat, with **General chats** in the chat's menu.

An open chat stays open when you move to another page. A general chat can be used on every page. On a project page
it says **A general chat cannot read game data.** and offers **New chat in this project** where that project offers
the chat. A project chat is read-only outside its project: the message box says **This chat belongs to the project
...** with a **Return to it** link back to the project.

----

Project Settings
----------------

Open **Project Settings** from the side navigation of a project; it is the last entry of the side navigation.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Tab
     - What it holds
   * - **General**
     - The project name (2-64 characters), a description, tags that describe your game - used to direct the AI
       assistance - a copyright text (up to 512 characters), and a picture. The description (up to 2000 characters)
       says what your game is about; the AI assistant and the agent read it as part of what they know about the
       project. Leave it empty to have none. The menu on this tab has **Transfer Project** and **Delete Project**,
       available to workspace administrators.
   * - **Members**
     - Who can open the project and with which role. See :doc:`Roles and Permissions <permission_and_roles>`.
   * - **Branches**
     - Create, push, rename, and delete branches. See
       :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`.
   * - **Backup**
     - Manual backup and restore, and the backup schedule. See :doc:`Backup and Restore <../advanced/backup_restore>`.
   * - **Internationalization**
     - The languages of the project and the translation workflow. See
       :doc:`Internationalization <../advanced/internationalization>`.
   * - **Publication**
     - The version of the game data. See :doc:`Publishing Game Data <../gamedata/publication>`.
   * - **Source Code**
     - The code generation settings. See :doc:`Generating Source Code <../gamedata/generating_source_code>`.
   * - **Extensions**
     - The UI extensions installed in the project. See :doc:`Extensions <../advanced/extensions/overview>`.
   * - **Features**
     - Switches for project-wide capabilities, see below.

Features
^^^^^^^^

An administrator can switch capabilities off for the whole project, for example to align it with internal policies by
removing the AI-powered features. The changes apply to every user of the project.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Feature
     - What it controls
   * - **UI Extension Support**
     - Whether custom UI extensions can change the editing interface. Disabled, the editor uses the standard field
       editors.
   * - **AI Assistance**
     - The LLM-driven functionality: content generation, predictive selection, and contextual documentation help.
   * - **Machine Translation**
     - The use of external machine translation APIs to translate project content into other languages.

Some features need a subscription plan that includes them; those carry a plan badge.

----

See also
--------

- :doc:`Web Application Overview <overview>`
- :doc:`Workspaces, Projects, and Branches <workspaces_and_projects>`
- :doc:`Roles and Permissions <permission_and_roles>`
