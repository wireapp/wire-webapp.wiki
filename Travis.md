## Encrypt environment variables in Travis
1. Install Ruby
1. Install Travis (`gem install travis`)
1. Login to Travis (`travis login --pro`)
1. Switch to your project (within your console)
1. [Encrypt key with value](https://docs.travis-ci.com/user/encryption-keys/) (`travis encrypt SOMEVAR="secretvalue"`)