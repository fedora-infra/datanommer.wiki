**Whenever we're not in freeze**

1. Install Timescaledb on db-datanommer01
1. Extract the datanommer source code somewhere on db-datanommer01
1. Run the migration script
1. While the script is running, deploy the new apps in OpenShift
1. Unsubscribe the datanommer AMQP queue from everything and purge it
1. Stop the new datanommer pod (with `oc scale --replicas=0`)
1. Run the migration script again, multiple times if necessary, until it completes in a few minutes.

**Start of the downtime window**

1. Re-subscribe the datanommer AMQP queue to everything
1. Stop the current datanommer service
1. Run the migration script again
1. Start the new datanommer pod
1. Update the proxies to point to the new datagrepper app in Openshift
1. Merge the [Badges PR](https://pagure.io/fedora-infra/ansible/pull-request/791)
1. Run the ansible playbook to update Badges to use the backported `datanommer.models` file

**End of the downtime window**