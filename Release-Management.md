# Legend Pure 
See https://github.com/finos/legend/wiki/Release-Management---Legend-Pure

# Legend Engine 
See https://github.com/finos/legend/wiki/Release-Management---Legend-Engine
# Legend (Engine) Release Workflow

## Contributor workflow
* Contributors submit PRs for review
* PRs should be labelled appropriately (e.g feature, bug fix, protocol release) 
* PRs should provide additional detail such as whether the PR is backwards compatible, requires release of another Legend component etc 

## Reviewer workflow 
* Reviewers move PRs into the "Legend : Release Management" project dashboard : https://github.com/orgs/finos/projects/37/views/1 
* See CODEOWNERS for the list of reviewers https://github.com/finos/legend-engine/blob/master/CODEOWNERS
* (In the future PRs which meet certain criteria will be automatically moved into the project dashboard)
* Reviewers complete the review and when the review cycle is complete, move the PR to a "Ready For Release" state 

## Release workflow 
* Project owners merge the PR to master and cut a release 

# Review Criteria 
__Backwards Compatibility__
* Does the PR introduce a change that's backwards compatible ? 
    * Yes : How is the backwards compatibility ensured ?
    * No : What is the migration procedure ? Is the migration procedure part of the PR ?
* Backwards compatibility does not just apply to APIs. It also applies to things like server configuration ?

__Library Dependencies__
* Does the PR introduce new library dependencies ? 
* Are these dependencies safe wrto OSS licensing ?
* Does the platform already use a different library for the same function. For e.g we use Junit but a PR adds TestNg as a test dependency ?

__Testing__
* Does the PR have sufficient tests ?

__Database Connectors__
* TODOs

__Pure Protocol Change__
* TODOs 

__Multi project changes__
* Does the PR require changes to other legend projects ? If yes, does the PR clearly mention the dependencies ?
* Can each of the affected projects be patched piecemeal or does this require a co-ordinated change ? Is the release plan included in the PR ? 

# Release Tips 
* The Maven central UI does not show versions that have just been released. Use this URL instead https://repo1.maven.org/maven2/org/finos/legend/engine/legend-engine/3.13.0/ 

# Automation TODOs
* Can we enforce a set of basic labels ?
* Add PR template to capture additional detail. See https://github.com/finos/legend-studio/blob/master/.github/PULL_REQUEST_TEMPLATE.md 
* Automate addition of PRs into dashboard. @akphi suggests we try https://github.com/itchysats/itchysats/pull/1383 
* Auto close PRs that are in draft for more than x days
* Auto close PRs that have been inactive for more than x days
