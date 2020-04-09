## Amazon Web Services

### Requirements

**EB CLI 3.17.1 (Python 3.7.3)**
1. Install Python 3.7
1. Start "cmd" with Admin access
1. Run "pip install awsebcli"
1. Add "%USERPROFILE%\AppData\Roaming\Python\Python37\Scripts" to "%PATH%"
1. Restart "cmd"
1. Run "eb --version" to test

1. Install Python 3.7 (comes with `pip`)
1. Run `pip install awscli`
1. Run `aws configure` on command-line and enter the following information
  * `AWS Access Key ID` *Will be provided by the backend team*
  * `AWS Secret Access Key` *Will be provided by the backend team*
  * `Default region name` **`eu-central-1`**
  * `Default ouput format` *Press enter for* **`None`**
1. Run `pip install awsebcli --upgrade --user`

### Security Credentials

Can be obtained from [here](https://console.aws.amazon.com/iam/home?#security_credential).

### Deployment Goals

- `grunt app_deploy_edge` (https://wire-webapp-edge.zinfra.io/)
- `grunt app_deploy_staging` (https://wire-webapp-staging.zinfra.io/)
- `grunt app_deploy_prod` (https://wire-webapp-prod-next.wire.com/)

If you want to use one of the goals listed above, you need to set the following environment parameters on your machine:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`

### URLs

1. https://wire-webapp-edge.zinfra.io/ (latest features)
1. https://wire-webapp-dev.zinfra.io/ (safety net for "staging")
1. https://wire-webapp-staging.zinfra.io/ (safety net for "production-next")
1. https://wire-webapp-prod-next.wire.com/ (safety net for "production")
1. https://app.wire.com/ (production environment)