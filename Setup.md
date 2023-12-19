## Homebrew 
1. Install Xcode command line tools
   ```
   xcode-select --install
   ```
2. Install homebrew 
    ```
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```
3. Add the $PATH
   ```
   echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/user/.zprofile
   eval "$(/opt/homebrew/bin/brew shellenv)"
   ```    
4. Verify brew has been installed. Should see output "Your System is ready to brew." 
    ```
    brew doctor
    ```
    
## Github
1. Install git if it not already installed. Check if installed `git --version`
   ```
   brew install git
   ```
2. Git configuration 
    ```
    git config --global user.name "DeveloperNoLife"
    git config --global user.email "secondName@gmail.com"
    ```
3. Add the SSH Key for the new machine. Output the file to "Users/user/.ssh/id_rsa"  
    ```   
    ssh-keygen
    ```
4. Copy the newly generated key     
   ```
   cat ~/.ssh/id_rsa.pub
   ```
5. Add the new SSH key to personal [github account setting](https://github.com/settings/keys)   
6. Now go to any repo and clone them locally   

## Visual Studio Code
1. [Install VSC](https://code.visualstudio.com/download)
2. Add the `Code` PATH. `command + shift + p` then type in "Shell Command: Install 'code' command in PATH"