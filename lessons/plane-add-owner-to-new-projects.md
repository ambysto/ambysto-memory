---
title: Add the owner to every Plane project an agent creates
kind: gotcha
applies_when: when a session creates a Plane project (the plane MCP `project create`, or a REST POST to `projects/`), or the owner cannot find a project or its tickets in Plane
projects: all
evidence: 2026-12-09 coding-playbook CPB-33 (CPB, ESLD, BYFAT and CHATQA were secret projects whose members were the agent account only)
last_validated: 2026-12-09
status: active
---

Right after creating a Plane project, add the owner's account as a project Admin (role 20), then list the project members to confirm it is there.
A project created with the agent's API key is secret (network 0) and has the agent as its only member, so the owner's search never shows the project or its tickets, even though they own the workspace.
The Plane API ignores a `network` change, so the project cannot be made public that way: add the owner as a member instead (REST `POST projects/<id>/members/` with `member` and `role`), or the owner switches Network in the web app.
Find the owner's member id with the plane MCP `member list_workspace`; never write it into a repo.
Confirm: `member list_project` on the new project lists the owner.
