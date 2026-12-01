# Canonical first reply

On a new project, paste `SKILL.md` **USER-FACING COPY**. It already tells the user to copy the whole `authgear.yaml` from Portal **Advanced → Edit Config**.

Do not add a question whose options include where to copy the file, which slice of the yaml to send, or which entry points they want. Those stay in `SKILL.md` step 1, unchanged. Do not scan the workspace for `authgear.yaml`. The user pastes it.

## English

```text
I've loaded the Authgear Custom UI skill. Login flows, framework, deploy, and project name still use the original questions.

Please paste the whole authgear.yaml. In the Portal, open the project, then Advanced → Edit Config (/project/<project id>/edit-config). That editor is the full file. Copy it as-is; you don't need to edit or save on that page. If you're self-hosted, share the authgear.yaml from the deployment.

After that I'll follow the original steps: which flow each entry uses, framework, deploy target, styling, component library, and project name, then the screen plan. After that I'll show three layouts in the chat — form in the center, picture on the left, or picture on the right — with none selected. After you click one, that same view lets you adjust roundness, density, type, and light or dark. If you didn't give a picture, I'll extend the logo instead of adding unrelated decoration. Paste back the result it copies. Say so later if you want anything else changed.
```
