# cedar-content-distribution

[![CI](https://github.com/metadatacenter/cedar-content-distribution/actions/workflows/ci.yml/badge.svg?branch=develop)](https://github.com/metadatacenter/cedar-content-distribution/actions/workflows/ci.yml)

Serves static content for CEDAR (port 4240 in local development).

## Development

Use the Node version pinned in CEDAR's toolchain manifest (currently Node 26.15.1). From a
configured CEDAR workspace, build and run the frontend stack with `cedarcli build frontends` (or
`npm ci` and `npm pack --dry-run` locally).

Setup, build, and runtime instructions are maintained in the
[CEDAR frontend runbook](https://github.com/metadatacenter/cedar-development/blob/develop/ops/FRONTEND-RUNBOOK.md).

## Questions

If you have questions about this repository, please subscribe to the [CEDAR Developer Support
mailing list](https://mailman.stanford.edu/mailman/listinfo/cedar-developers).
After subscribing, send messages to cedar-developers at lists.stanford.edu.
