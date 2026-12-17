# vevij design notes

These design notes explain why vevij keeps its nfd lint report sorted, small and free of runtime dependencies.

Goal: nfd lint for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Case-insensitive file systems make Readme.md and README.md collide, so this case is handled explicitly.
