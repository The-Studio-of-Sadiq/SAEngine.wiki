# Working Together

Several engineers can work on one project. Everything runs on your office's own file server or
network; SAEngine uses no outside cloud.

## Share a project

**Project › Share Project...** puts an **office copy** of the project's versions in a shared
folder (for example `\\fileserver\projects\Tower A`) or on the office's own git server.
Colleagues use **Open Shared Project...** to make their own copy.

## Sync

**Sync with Office Copy** saves your work as a version, brings in the colleagues' versions and
merges part by part. A part changed on both sides is a conflict: you choose **Keep Mine** or
**Take Theirs** for it, and the other side's version stays in Versions.

## Part locks and presence

- **Lock Part for Editing...** stops others from sending changes to a part while you edit it.
- The Versions view shows who else has the project open.

## Live co-editing

Several engineers in the same part at the same moment, like a shared document: a colleague's edit
appears in your floor plan as they make it.

1. One engineer runs **Host Co-Editing Relay on This Computer** (or the office runs a relay on a
   server). SAEngine copies the address colleagues need, such as `ws://192.168.1.20:1234`.
   Windows may ask to allow SAEngine on private networks.
2. Everyone puts that address in the setting `saengine.collaboration.relayUrl` and runs
   **Start Live Co-Editing** (Project › Share › Live Co-Editing...).
3. The status bar shows how many colleagues are in the parts you have open; hover it for their
   names. Their selected members are outlined on the plan in their colour.

How edits merge: different members, or different fields of one member, all keep their edits; the
same field edited at once keeps the later edit; a member one engineer deleted stays deleted.
Save as usual; everyone ends with the same part, so the next sync has no conflict.

Use a relay only on a network you trust: anyone on it who knows the shared project's office-copy
location can join its sessions.

More: [docs/collaboration.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/collaboration.md),
[docs/office-server.md](https://github.com/The-Studio-of-Sadiq/SAEngine/blob/beta/docs/office-server.md).
