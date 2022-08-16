# Legend (Engine) Release Workflow

## Contributor workflow
* Contributors submit PRs for review
* PRs should be labelled appropriately (e.g feature, bug fix, protocol release) 
* PRs should provide additional detail such as whether the PR is backwards compatible, requires release of another Legend component etc 

## Reviewer workflow 
* Reviewers move PRs into the "Legend : Release Management" project dashboard : https://github.com/orgs/finos/projects/37/views/1 
* (In the future PRs which meet certain criteria will be automatically moved into the project dashboard)
* Reviewers complete the review and when the review cycle is complete, move the PR to a "Ready For Release" state 

## Release workflow 
* Project owners merge the PR to master and cut a release 

# Review Criteria 
TODO

# Automation TODOs
* Can we enforce a set of basic labels ?
* Add PR template to capture additional detail. See https://github.com/finos/legend-studio/blob/master/.github/PULL_REQUEST_TEMPLATE.md 
* Automate addition of PRs into dashboard. @akphi suggests we try https://github.com/itchysats/itchysats/pull/1383 
* Auto close PRs that are in draft for more than x days
* Auto close PRs that have been inactive for more than x days
