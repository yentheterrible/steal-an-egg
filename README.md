# Steal an Egg / Havoc

Repository containing the gated Luau client payload for the Havoc Steal an Egg project.

## Source

[`sae.luau`](sae.luau) contains the payload and integration with the earlier [Havoc Library](https://github.com/yentheterrible/havoc-lib).

The payload expects a separate loader, which is not included in this repository. Direct execution is not the intended entry point.

## Limitations

- The local launch guard is intended to prevent accidental direct launches; it is not tamper-proof access control.
- The UI dependency is archived.
- The payload relies on game-specific client APIs and has not been revalidated for current compatibility.
- Client modifications should only be used in environments where explicit permission exists.

No standalone release or runtime compatibility guarantee is provided by this repository.
