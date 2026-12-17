# qizec design notes

These design notes explain why qizec keeps its schema guard report sorted, small and free of runtime dependencies.

Goal: schema guard for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.
