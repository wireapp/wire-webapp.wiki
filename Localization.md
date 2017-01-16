## Requirements

1. Access on [Crowdin](https://crowdin.com/project/wire-cs)
1. Installation of `crowdin-cli-py` (`pip install crowdin-cli-py` or [Download](https://sourceforge.net/projects/crowdin/))

## Setup

Create a `.crowdin.yaml` file in your user directory (`~` or `%USERPROFILE%`) with the following content:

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

### If you want to add a new text

1. Add the `key` and `value` for the text to our `strings.coffee` file and execute `python trans.py`
1. Go to our [Crowdin page](https://crowdin.com/translate/wire-cs/378/en-de) and translate the copy (don't forget to "approve it!)
1. Execute `python trans.py` again

### If you want to change an existing text

1. Go to our [Crowdin page](https://crowdin.com/translate/wire-cs/378/en-de) and translate the copy
1. Approve the translation in Crowdin
1. Execute `python trans.py` again

Note:
The `trans.py` this will upload the sources and generate `strings.coffee`, `strings-de.coffee`, `strings-xx.coffee`, etc. from Crowdin.