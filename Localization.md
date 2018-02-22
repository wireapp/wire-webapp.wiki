## Setup

1. Install [crowdin-cli](https://github.com/crowdin/crowdin-cli-2#installation)
1. Create a `keys/crowdin.yaml` in your `wire-webapp` folder and put the following:

**crowdin.yaml**
```yaml
api_key: ...
```

The API Key can be obtained at: https://crowdin.com/project/wire-cs/settings#api

On Unix this can be done with:
`echo -e "api_key: ..." >> ~/.crowdin.yaml`

Documentation:
- https://github.com/crowdin/crowdin-cli#split-project-configuration-and-user-credentials

## Usage

### Create & Update texts

1. Add an entry for the text to either [strings.js](https://github.com/wireapp/wire-webapp/blob/dev/app/script/strings.js) or [webapp.js](https://github.com/wireapp/wire-webapp/blob/dev/app/script/localization/webapp.js)
1. Execute `yarn translate` to upload your new text
1. Go to our [Crowdin page](https://crowdin.com/translate/wire-cs/378/en-de) and translate the copy (don't forget to "approve" it!)
1. Execute `yarn translate` to receive the translated texts
