# dTelecom registry IDL

This repository publishes the Anchor interface description for the [dTelecom Solana registry program](https://github.com/dTelecom/registry-program). Use it when building a client that reads node or client registry accounts, or encodes the program’s instructions.

[registry.json](idl/registry.json) is the machine-readable interface. [registry.ts](types/registry.ts) is its TypeScript type helper. Match the program address and interface version to the deployment your client targets. The program implementation and tests live in the linked source repository.

To regenerate the TypeScript helper after updating the IDL, run this from the repository root with Anchor CLI 0.30.1.

```sh
anchor idl type idl/registry.json -o types/registry.ts
```
