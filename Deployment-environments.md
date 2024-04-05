# Quantic

There are two [GitHub deployment environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment) for Quantic: [Quantic Staging](https://github.com/coveo/ui-kit/settings/environments/2646622374/edit) and [Quantic Production](https://github.com/coveo/ui-kit/settings/environments/2546058554/edit). Both environments are restricted to protected branches (i.e., `master`, `prerelease/*`, and `release/*`). 

When deploying Quantic, we must [authorize an org using the JWT flow](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_auth_jwt_flow.htm) which requires the following variables and secrets:

- `SFDX_AUTH_JWT_KEY_FILE` (variable): The name of the private key file to pipe the `SFDX_AUTH_JWT_KEY` secret value into.
- `SFDX_AUTH_JWT_USERNAME` (variable): The SFDX user name.
- `SFDX_AUTH_CLIENT_ID` (secret): The SFDX JWT consumer key.
- `SFDX_AUTH_JWT_KEY` (secret): The SFDX JWT private RSA key.

Those variables and secrets have identical names and values in both environments.

The only difference between the Quantic Staging and Production environments is that Production leverages [custom deployment protection rules](https://docs.github.com/en/actions/deployment/protecting-deployments/configuring-custom-deployment-protection-rules) to automatically approve the last steps of the deployment process.

Quantic end-to-end tests run in the global environment with a different set of consumer / private keys. However, the key file and user name are the same as in the Staging and Production environments. This implies that `SFDX_AUTH_CLIENT_ID` and `SFDX_AUTH_JWT_KEY` are also defined as repository secrets while `SFDX_AUTH_JWT_KEY_FILE` and `SFDX_AUTH_JWT_USERNAME` are not, since they are not sensitive values.

## Staging

The `create-quantic-package` workflow uses this environment. This workflow is dispatched every day at 23:00 UTC.

## Production

The `quantic-prod` job in the `release` workflow uses this environment. This workflow is dispatched every Wednesday at 13:00 UTC.