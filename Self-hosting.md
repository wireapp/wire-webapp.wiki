## Preface

If you want to host Wire's web application on your own servers, you can make use of our Docker image.

## Environment variables

Variable | Required | Default | Description
:---|:---|:---|:---
NODE_ENV | no | production | Sets the environment operation mode. Possible values are `production` & `development`. This setting affects the server and the delivered client.
NODE_DEBUG | no | - | Regx for enabling logging in specific areas. E.g. `@wireapp/*`.
PORT | no | 21080 | Sets the port the server is running on.
APP_BASE | no | - | Specifies the user facing domain of the app.
APP_NAME | no | - | Specifies the name of the application.
BACKEND_REST | yes | - | Sets the endpoint for REST calls.
BACKEND_WS | yes | - | Sets the endpoint for the WebSocket connection.
CSP_EXTRA_CHILD_SRC | no | - | Adds additional CSP childSrc entries. Multiple entries separated by comma.
CSP_EXTRA_CONNECT_SRC | no | - | Adds additional CSP connectSrc entries. Multiple entries separated by comma. The default already includes `BACKEND_REST` & `BACKEND_WS`.
CSP_EXTRA_DEFAULT_SRC | no | - | Adds additional CSP defaultSrc entries. Multiple entries separated by comma.
CSP_EXTRA_FONT_SRC | no | - | Adds additional CSP fontSrc entries. Multiple entries separated by comma.
CSP_EXTRA_FRAME_SRC | no | - | Adds additional CSP frameSrc entries. Multiple entries separated by comma.
CSP_EXTRA_IMG_SRC | no | - | Adds additional CSP imgSrc entries. Multiple entries separated by comma.
CSP_EXTRA_MANIFEST_SRC | no | - | Adds additional CSP manifestSrc entries. Multiple entries separated by comma.
CSP_EXTRA_MEDIA_SRC | no | - | Adds additional CSP mediaSrc entries. Multiple entries separated by comma.
CSP_EXTRA_OBJECT_SRC | no | - | Adds additional CSP objectSrc entries. Multiple entries separated by comma.
CSP_EXTRA_PREFETCH_SRC | no | - | Adds additional CSP prefetchSrc entries. Multiple entries separated by comma.
CSP_EXTRA_SCRIPT_SRC | no | - | Adds additional CSP scriptSrc entries. Multiple entries separated by comma.
CSP_EXTRA_STYLE_SRC | no | - | Adds additional CSP styleSrc entries. Multiple entries separated by comma.
CSP_EXTRA_WORKER_SRC | no | - | Adds additional CSP workerSrc entries. Multiple entries separated by comma.
FEATURE_CHECK_CONSENT | no | - | Feature toggle for the user consent check.
URL_ACCOUNT_BASE | no | - | Sets the host URL for the account service (password reset, account deletion, etc.).
URL_MOBILE_BASE | no | - | Sets the host URL for the mobile client.
URL_TEAMS_BASE | no | - | Sets the host URL for the team settings service.
URL_WEBSITE_BASE | no | - | Sets the host URL for the website.
