## Preface

If you want to host Wire's web application on your own servers, you can make use of our Docker image.

## Environment variables

Variable | Required | Default | Description
:---|:---|:---|:---
NODE_ENV | no | production | Sets the environment operation mode. Possible values are `production` & `development`. This setting affects the server behaviour and the web client bundling. If set to `development`, all custom environment variables will be deactivated. [Read more](http://expressjs.com/en/advanced/best-practice-performance.html#set-node_env-to-production)
NODE_DEBUG | no | - | Used to decide which module will print debug information, e.g. `@wireapp/*`. [Read more](https://nodejs.org/docs/latest/api/util.html#util_util_debuglog_section)
PORT | no | 21080 | Sets the port the server is running on.
APP_BASE | no | - | Specifies the user facing domain of the app, e.g. `https://app.wire.com/`
APP_NAME | no | - | Specifies the name of the application, e.g. `Webapp`
BACKEND_REST | **yes** | - | Sets the endpoint for backend REST calls, e.g. `https://staging-nginz-https.zinfra.io` (**Note:** URL DOES NOT end with a trailing slash)
BACKEND_WS | **yes** | - | Sets the endpoint for the WebSocket connection, e.g. `wss://staging-nginz-ssl.zinfra.io` (**Note:** URL DOES NOT end with a trailing slash)
CSP_EXTRA_CONNECT_SRC | no | - | Adds additional CSP [connect-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/connect-src) entries. Multiple entries separated by comma. The default already includes `BACKEND_REST` & `BACKEND_WS`.
CSP_EXTRA_DEFAULT_SRC | no | - | Adds additional CSP [default-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/default-src) entries. Multiple entries separated by comma.
CSP_EXTRA_FONT_SRC | no | - | Adds additional CSP [font-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/font-src) entries. Multiple entries separated by comma.
CSP_EXTRA_FRAME_SRC | no | - | Adds additional CSP [frame-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-src) entries. Multiple entries separated by comma.
CSP_EXTRA_IMG_SRC | no | - | Adds additional CSP [img-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/img-src) entries. Multiple entries separated by comma.
CSP_EXTRA_MANIFEST_SRC | no | - | Adds additional CSP [manifest-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/manifest-src) entries. Multiple entries separated by comma.
CSP_EXTRA_MEDIA_SRC | no | - | Adds additional CSP [media-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/media-src) entries. Multiple entries separated by comma.
CSP_EXTRA_OBJECT_SRC | no | - | Adds additional CSP [object-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/object-src) entries. Multiple entries separated by comma.
CSP_EXTRA_PREFETCH_SRC | no | - | Adds additional CSP [prefetch-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/prefetch-src) entries. Multiple entries separated by comma.
CSP_EXTRA_SCRIPT_SRC | no | - | Adds additional CSP [script-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/script-src) entries. Multiple entries separated by comma.
CSP_EXTRA_STYLE_SRC | no | - | Adds additional CSP [style-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/style-src) entries. Multiple entries separated by comma.
CSP_EXTRA_WORKER_SRC | no | - | Adds additional CSP [worker-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/worker-src) entries. Multiple entries separated by comma.
FEATURE_CHECK_CONSENT | no | - | Feature toggle for the user consent check. Can be set to `true` or `false`.
URL_ACCOUNT_BASE | no | - | Sets the host URL for the account service (password reset, account deletion, etc.), e.g. `https://account.wire.com/` (**Note:** URL should end with a trailing slash)
URL_MOBILE_BASE | no | - | Sets the host URL for the mobile client, e.g. `/` (**Note:** URL should end with a trailing slash)
URL_TEAMS_BASE | no | - | Sets the host URL for the team settings service, e.g. `https://teams.wire.com/` (**Note:** URL should end with a trailing slash)
URL_WEBSITE_BASE | no | - | Sets the host URL for the website, e.g. `https://wire.com/` (**Note:** URL should end with a trailing slash)
