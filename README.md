# Token Minting DApp for the Midnight Network
## Prerequisite
### Node.js
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
nvm ls-remote # Get the latest LTS version
nvm install v24 # replace with the latest LTS version
nvm use v24 # replace with the latest LTS version
npm install -g corepack
```

### Compact toolchain
```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/midnightntwrk/compact/releases/latest/download/compact-installer.sh | sh
source $HOME/.local/bin/env # or `source $HOME/.local/bin/env.fish` for fish
compact update 0.26.0
```

### Setup Compact contracts templates
```bash
cd smart-contracts/compact-contracts
yarn && SKIP_ZK=true yarn compact
```

## Build our smart contract
```bash
cd smart-contracts
compact compile Tokenization.compact artifacts/Tokenization
```