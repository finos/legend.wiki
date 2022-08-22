# Overview 
A collection of coding guidelines for legend-engine.

# Guides / Code Organization Guide 
A guide on how the code in legend-engine is structured and how it should be evolved.

TODO - Pierre

# Guides / Implementing Database Connectors Guide 
A guide on how the database connector code is structured and how it should be evolved. 

TODO - Vikas 

# Guides / Other 

TODO - Work In Progress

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
