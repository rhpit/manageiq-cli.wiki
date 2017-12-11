The goal is to define all the desired (_wish list_) requirements that we would like to see in version 1.0 of the CLI. For us to achieve this, we will need to break this down into a three step process:

1. Define all desired requirements for version 1.0.
2. Review and trim the list of requirements based on ones that may not be able to be fulfilled for version 1.0.
3. Confirm and make the official requirements for version 1.0.

Once all three steps are completed, we will have the finalized list of requirements "features/functionality" in which the CLI needs to perform for the first release. At this point, there should not be any additional requirements added. This should have been handled in the requirements process. Adding additional requirements to the first release will potentially impact the delivery date that was targeted.

## Desired (_Tentative_) Requirements

1. Provision and teardown virtual machine(s) in providers.
    * Openstack
    * Beaker
    * AWS
2. Provision and teardown containerized "pods" applications in Openshift.
3. Create and delete providers.
4. Networking capabilities.
    * Create floating IP addresses
    * Delete floating IP addresses
    * Attach floating IP address to a cloud providers instance
    * Detach floating IP address from a cloud providers instance
5. Cancel an existing provision request.
6. Validate resources to be provisioned.
    * Image, size, etc
7. Query overall status for a provision or teardown request (reporting the requests state)
    * Provisioning
    * Provisioned
    * Deleting
    * Deleted
8. Query details for provisioned instance(s).
    * Hostname, IP address, etc

## Final Requirements for Version 1.0

1. Provider support for the following providers.
    * Openstack
    * Beaker
    * AWS
    * Openshift
2. Provision and teardown resources in the supported providers above.
3. Create and delete providers.
4. Networking capabilities.
    * Create floating IP addresses
    * Delete floating IP addresses
    * Attach floating IP address to a cloud providers instance
    * Detach floating IP address from a cloud providers instance
5. Cancel an existing provision request.
6. Validate resources to be provisioned.
    * Image, size, etc
7. Query overall status for a provision or teardown request (reporting the requests state)
    * Provisioning
    * Provisioned
    * Deleting
    * Deleted
8. Query details for provisioned instance(s).
    * Hostname, IP address, etc
