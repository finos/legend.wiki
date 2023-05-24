# Overview

This is the release guide for Legend, including `Legend Omnibus` and various Legend components (engine, SDLC, etc.), some of which will eventually be moved into the relevant projects.

## Release Legend Omnibus

Legend Omnibus is an `all-in-one`, zero-configuration, zero-setup distribution of Legend; and we use it to record the combinations of Legend components that work together. Its releases are tracked at https://legend.finos.org/releases

To create a new release of Legend Omnibus, manually trigger the [(Manual) Create New Docker Release](https://github.com/finos/legend/actions/workflows/manual__create-new-docker-release.yml) pipeline. This pipeline will ask for various Legend components' versions, please provide the ones that need a bump, the tag for the Legend Omnibus could be left blank and that would be default to the current date in YYYY-MM-DD format (e.g. 2019-10-01). See screenshot below for an example:

<img width="1304" alt="Screenshot 2023-05-24 at 11 49 46 AM" src="https://github.com/finos/legend/assets/13574879/9e5fbba1-78d6-4a91-a3d4-247be0e25642">


## Release Legend components

Please consult these guides for project specific information. And if the guides are unclear, please open issues/PRs in the projects directly.

- **Legend Pure:** https://github.com/finos/legend/wiki/Release-Management---Legend-Pure
- **Legend Engine:** https://github.com/finos/legend/wiki/Release-Management---Legend-Engine
- **Legend Studio:** https://github.com/finos/legend-studio/blob/master/docs/workflow/release-process.md

> The Legend projects are actively being refactored to enable a smoother contribution and release workflow. Build process, release process etc are actively being changed.

## Other Logistics

### Maintainers

- **legend-maintainers** - Maintainers for the Legend ecosystem. See https://github.com/orgs/finos/teams/legend-maintainers/members
- **legend-XXX-maintainers\_** - Maintainers for the XXX project. E.g https://github.com/orgs/finos/teams/legend-engine-maintainers

### Secrets

Various Gtihub actions uses credentials and other sensitive material. Add this material as a secret requires admin privileges on the project and needs to be co-ordinated with legend-maintainers or legend-XXX-maintainers

## Debugging

If the Maven central UI does not show versions that have just been released. Use this URL instead https://repo1.maven.org/maven2/org/finos/legend/engine/legend-engine/3.13.0/
