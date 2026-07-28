# Research spike: what a real ImageGen backend would require (candidate CLIs/APIs,

`01KYFZ6RBJEYPZ9RX0F86490TM` · subtask/feature · **done**

Decision (user-confirmed): use the locally-installed `imagen` CLI (wraps Google's Gemini Imagen API, already configured with a working API key on this machine).

## Hierarchy

- task: [[Ticket-01KYFZ6RBJ5718M3GQPAB76RHS]] Real diagram generation, and scope a real ImageGen backend — DiagramGenExtension and ImageGenExtension both fully mock generation with a setTimeout and
keyword-matched fake output; no backend exists for either.
- epic: [[Ticket-01KYFZ6RBHABFSC9K9NJ90168Q]] Motion next development phase — Close the gap between Motion's stated vision (organize/edit/visualize documentation, local-first) and what a user can actually reach today: several real, working modules (enrichment pipeline, editor extensions) have no UI entry point, plus a pre-existing editor mode-desync data-loss bug.
