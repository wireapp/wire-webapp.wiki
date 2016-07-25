## Amazon Web Services

### Requirements

1. Install [Python 2.7.x](https://www.python.org/downloads/)
1. Install [AWS Command Line Interface (CLI)](http://aws.amazon.com/cli/) by downloading or via command-line `pip install awscli`
1. Install [Flask](http://flask.pocoo.org) by downloading or via command-line `pip install flask`
1. Run `aws configure` on command-line and enter the following information
  * `AWS Access Key ID` *Will be provided by the backend team*
  * `AWS Secret Access Key` *Will be provided by the backend team*
  * `Default region name` **`eu-west-1`**
  * `Default ouput format` *Press enter for* **`None`**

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