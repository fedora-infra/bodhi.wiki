# Continuous Deployment

## General Requirement

* Staging instance will automatically track a designated branch in the Github repo.
* sysadmin must be able to get a box rebuilt in a stable, reproducible manner
* Rel-eng needs to be able to trigger composes
* Predictable, reusable approaches that focus on automation rather than human intervention
* Improved current staging instance checks or create a new process that will not render staging unusable with more frequent builds or deploys
* Automated integration testing in koji staging instance

## Goals

* Create automatic deployment in staging
* Use this automation then in production and release branching
* Create a staging environment that does not rely solely on RPM's
* Ensure a healthy staging instance for future releases
* Create a better testing environment so that  when testing beta builds in staging,  the staging Koji instance has all the data from production, and its database is synchronized with production data at the same time that Bodhi’s database was. 

## Background and strategic fit

The team are currently deploying Bodhi manually with ansible playbook. This is causing a lot of overhead on the team and we wish to reduce the amount of effort it is taking to manually test in staging. We want to achieve automatic deployment to on commit to `staging` branch in github. 


## Assumptions & Risks

Assumptions:

* We will be using github for branching

Risks:

* Moving the whole thing to OpenShift will put a big strain on  VM resources
* Dependencies on other teams
* Gather and buildinstall are resource intensive if we decide to add functionality to koji to run pungi tasks in koji itself
* We may not have enough resources to have a large memory on openshift node

## Community Considerations

* If we decide to move away from RPM's, communication to the community needs to be very clear

# Documentation Considerations

* Updates to fedoraprject.org
* Updates to read-the-docs.io
* Upates to ansible playbook

# Detailed Requirements

This [project table](https://github.com/fedora-infra/bodhi/projects/8) represents the detailed requirements which are in scope.