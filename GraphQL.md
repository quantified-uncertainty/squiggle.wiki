Notes on GraphQL usage in [Squiggle Hub](https://github.com/quantified-uncertainty/squiggle/tree/main/packages/hub).

# Playground

Here: https://squigglehub.org/api/graphql

Auth is cookie-based, so you should be signed in to https://squigglehub.org to test mutations.

# Backend

We use [Pothos](https://pothos-graphql.dev/) for implementing our GraphQL server.

Code is in [src/graphql](https://github.com/quantified-uncertainty/squiggle/tree/main/packages/hub/src/graphql) folder.

Particularly useful plugins that we use:
- [Prisma plugin](https://pothos-graphql.dev/docs/plugins/prisma)
- [Relay plugin](https://pothos-graphql.dev/docs/plugins/relay)

# Frontend

We use [Relay](https://relay.dev/).