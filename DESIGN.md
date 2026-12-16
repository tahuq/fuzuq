# fuzuq design notes

These design notes explain why fuzuq keeps its software tag report sorted, small and free of runtime dependencies.

Goal: software tag for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- XMP and IPTC can hold conflicting values for the same field, so this case is handled explicitly.
