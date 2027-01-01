# AGENTS.md — `common/src/hu/blackbelt/judo/eclipse/epp/common`

Shared Eclipse command handlers for the judo EPP package.

| File | Purpose |
| --- | --- |
| `ContributeHandler.java` | `ContributeHandler` (AbstractHandler) opens `https://www.eclipse.org/contribute/` in a workbench browser. On `PartInitException` it calls `Program.launch` and returns `IStatus.OK` with the error message, so that failure is reported as success. |
