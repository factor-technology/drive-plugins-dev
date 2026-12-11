<!-- published at /help/admin/permissions.html on the Drive host -->

# Sharing and Permissions

## Scopes and owners

Every project belongs to a **scope** — either a user's personal scope or a **group** scope. The scope is the "Owner" column on the Projects page. When you create a project you choose the scope: your own, or any group you can write to.

If a project is in *your* scope, you have full (ADMIN) rights to it unconditionally.

## Permission levels

Access to a project is granted at one of these levels; higher levels include the lower ones:

| Level | Grants |
|---|---|
| **READ** | Open the project and view everything. |
| **WRITE** | Edit setup, upload data, run jobs, delete the project. |
| **EXECUTE** | Currently the same as WRITE. Members of a company's group are added at this level. |
| **ADMIN** | Everything, plus manage the project's member list and permissions. |

Your effective permission on a project is the *strongest* of: a direct grant on the project, a grant through group membership, and ownership (project in your own scope).

A well has an access list of its own, with Read, Write and Admin, shown by **Well access** in the Active Well step. Changing the well's data, its data source or its **Receiving data** switch needs Write on the well. A project's Automatic runs need Write on the project and Read on the well.

## Project members

On the Projects page, the **Project members** action on a row opens the access-control dialog (available to project ADMINs). Press **+** to add a row, type or pick the user (the suggestions are the members of your company's group; for anyone else, type the exact user name), choose their level (new rows start at READ), and save. Your own row is locked. The table shows direct grants only, not access that comes through a group.

## Groups

Groups (sidebar → **Groups**) share many projects with a team at once: projects created in a group's scope are accessible to the group's members, each at the level you give them in the group.

- **Add Group** — any user can create a group and becomes its administrator.
- **Edit** (group admins) — add or remove members and set each member's level over the group's projects.
- **Delete** — available to the group admin, and only once the group does not own any projects.

Use a group scope for team-owned projects, and direct project membership for one-off sharing across team lines.

## People who sign in through your company

If your company signs in to Factor Drive through its own identity provider, such as Microsoft Entra ID or Okta, removing a person at your identity provider will not by itself end that person's access to Factor Drive. Factor Drive asks your identity provider about a person only when that person signs in, and a browser session that stays in use, an API token and a connected assistant such as Claude or ChatGPT do not sign in again. Removing the person from your company's group will end their access to the group's projects, but not to the projects that person made or that others shared with them directly; and if your identity provider still lets them sign in, they will rejoin the group the next time they sign in.

When a person leaves your company or should lose access, email support@factor.technology with the email address that person signs in with. Factor support will lock the person's account. The lock will sign the person out of Factor Drive in every browser, refuse their API token, refuse their connected assistants access to projects, and stop the Automatic runs that the person turned on. The lock will not delete anything: the projects and wells the person made will stay, and everyone they are shared with will keep access to them.

## API access

Automation and integrations authenticate with a token obtained from **Account → Get API Token**. A token acts as *you*: anything using it can do exactly what you can do, on exactly the projects you can access, and nothing more. You can have one token at a time; it does not expire, and generating a new one revokes the old.

The [geosteering agent](../guide/agent.md) for Claude, ChatGPT and other hosts does not use this token: connecting it signs you in to Drive through your browser.
