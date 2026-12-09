<!-- This skills bundle has been generated using 'A-Skills' (https://github.com/a-mcorp/a-skills). -->
# Infrastructure Diagrams

## Principles
- Draw every infrastructure diagram by one fixed routine, so that the same code always gives the same diagram, and a redraw differs only where the code has changed.
- Draw from the code alone: the infrastructure code and the values its pipelines pass by default, never the deployed state. Each diagram states the branch and the commit it was drawn from.
- Show what runs and how it connects: the deployments, their modules, the Resources inside them and the most important relations between them. Leave out variables, outputs, access grants, diagnostic settings and other helpers that create nothing that runs.
- Give every diagram tables, in the order of its nodes, for what a diagram cannot show: the deployments, the SKUs and sizes, and the authentication and connectivity.

## Scope
- Draw one diagram per repository. Resources of other repositories appear only where they connect to this repository's Resources, in one group per repository, marked as external, with the labels their own diagram gives them.
- Draw the deployments in the order the pipelines run them, and leave out a deployment that has no code yet.
- Draw the configuration that the pipelines' default values produce. Mark a module switched off by default as optional, with the value that switches it on in its group's label (`<module> · <INPUT> = <value>`). Other alternatives (SKUs, tiers, endpoint types, sizes) appear only in the tables.

## Syntax
- Use Mermaid `graph LR`, in the subset that older renderers accept: the `graph` keyword instead of `flowchart`, no HTML in labels, no links to or from subgraphs, no long arrows.
- Quote every label, of nodes and of arrows alike (`["…"]`, `-->|"…"|`), so that any character parses.
- Use the Resources' labels in the code as node IDs, with the index for a Resource deployed in iteration (`<label>_<index>`), so they stay unique and stable. A deployment without infrastructure code uses its file's name, in snake_case.
