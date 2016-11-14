```bash
#!/usr/bin/env bash

# install nodejs
set -uoxv
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo update-alternatives --install /usr/bin/node node /usr/bin/nodejs 10

# resolve dependencies
npm install

# run test
npm test
```

## Examples

https://github.com/rocket-ci/node-example