## Things that tripped us up:
- Specifying the image in the deployment script only requires the container registry name and the tag. (Not the Container Registry Reference)
- The APIs deployed did not have default redirects to documentation.  The default GET was returning a 404 even though the app service was deployed correctly.
- Ensuring that the Managed Identity of the Container Slot is used to perform the Image Pull
-- Ensure that the Managed Identity of the Container Slot has access to pull the Image (from the Container Registry IAM)


## Demonstrate that a code change in an API is deployed initially to a staging environment and automatically to production with “zero downtime.”

- Team discussion

## Explain to your coach the logic that you are using for blue/green deployment and address the following points:
### Describe the mechanism that validates that the container and web app is ready

- Ran a health check bash script on deploy to check the URLs:
- https://github.com/Azure-Samples/openhack-devops-proctor/blob/main/resources/polling.sh
- Modified it to exit with code 1 on 503 responses. (This should exit the CD with an exception)

### Demonstrate that you are able to perform a rollback to the previous version

- Rollbacks to the previous version are handled automatically by not allowing a slot swap

### Demonstrate what triggers or constraints are used to determine when/whether it is safe to swap to the new version

- To determine whether we can swap we need to add end to end or integration tests
- The failure prevents an update to the new version (swap)
- The broken slot will be updated in the future with working code in the future.

### Demonstrate how you manage the version of each container image that is deployed

- The version of the container image is managed through by tagging the image with the commit short sha / id

### Demonstrate the mechanism for determining which version of your code should be in production (blue) and which should be in staging (green)

- The mechanism used is a deployment slot swap.  A deployment that passes all of the post deployment tests can be promoted to Production with a slot swap.

### Demonstrate which resource optimizations are performed once the deployment is complete > Note: this could be any optimization, including but not limited to restricting traffic flow to non-production slots or shutting the slot down altogether.

- Team discussion

### Demonstrate how configuration secrets are being managed

- Configuration secrets are being managed in either an Azure KeyVault resource or the Git Hub Secrets configuration.


