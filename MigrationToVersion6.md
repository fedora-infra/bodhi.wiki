# Migration plan for 5.7.5 to 6.0.0

1. ~Ask for a new release of [fedpkg](https://pagure.io/fedpkg) [#480](https://pagure.io/fedpkg/issue/480)~
1. ~Merge the pending dependency PRs~
1. ~Setup a downtime slot with someone from I&R~
1. ~Make a new release of Ipsilon~
1. ~Deploy the new Ipsilon release to staging~
1. ~Deploy the new Ipsilon release to prod~
1. ~Follow https://github.com/fedora-infra/bodhi/blob/develop/docs/developer/releases.rst#how-to-make-a-release~
1. Deploy to staging and do some tests
1. Update ansible to remove the staging checks in the bodhi playbooks & templates:
   ```
   playbooks/openshift-apps/bodhi.yml
   playbooks/include/proxies-reverseproxy.yml
   roles/bodhi2/base/templates/httpd.conf.j2
   roles/bodhi2/base/templates/production.ini.j2
   roles/openshift-apps/bodhi/templates/deploymentconfig.yml
   ```
1. Deploy to production on the bodhi-composer VM
1. Deploy to production on OpenShift