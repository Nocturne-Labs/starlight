# Mint Tokens for the Midnight Network
## Prerequisite
- Install Compact: 
```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/midnightntwrk/compact/releases/latest/download/compact-installer.sh | sh
source $HOME/.local/bin/env # or source $HOME/.local/bin/env.fish
compact update 0.26.0
```

- Install Node.js
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"  # This loads nvm bash_completion
nvm ls-remote
nvm install v24 # replace with the latest LTS version
nvm use v24
npm install -g corepack
```

- Setup Compact contracts
```bash
cd compact-contracts
yarn && \
SKIP_ZK=true yarn compact
```

- Build our smart contracts
```bash
compact compile smart-contracts/Tokenization.compact smart-contracts/artifacts/Tokenization
```