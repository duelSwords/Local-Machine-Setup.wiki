1. Install NodeJS and NVM
   ```bash
   brew install node nvm
   ```
2. Install the node version or latest version on nvm
   ```
   nvm install #.#.#
   nvm install node
   ```
3. Install global packages
   ```
   npm install -g jshint jscs
   ```
4. Add the following to your profile setup: (.zshrc)
   ```bash
   export NVM_ROOT=/usr/local/opt/nvm
   export NVM_DIR="$HOME/.nvm"

   [ -s "$NVM_ROOT/nvm.sh" ] && . "$NVM_ROOT/nvm.sh"
   [ -s "$NVM_ROOT/etc/bash_completion.d/nvm" ] && . "$NVM_ROOT/etc/bash_completion.d/nvm"
   ```