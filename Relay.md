For Squiggle Hub frontend, we use [Relay](https://relay.dev/).

# Compiler

Relay has a [compiler](https://relay.dev/docs/guides/compiler/). `pnpm relay` will generate all necessary files (in `src/__generated__`).

If you use VS Code, you can install [Relay GraphQL extension](https://marketplace.visualstudio.com/items?itemName=meta.relay) to run the compiler in the background.

*Note: sometimes (rarely) the compiler crashes or starts to consume 100% CPU. Restarting VS Code will help.*