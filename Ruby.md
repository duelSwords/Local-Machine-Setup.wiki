1. Install ruby rbenv
```bash
brew install ruby rbenv 
```

2. Use the rbenv to install a version of ruby `rbenv install -l` will list of available stable versions 
```
rbenv install #.#.#
```
3. Set it as the new ruby default 
```
rbenv global #.#.#
```
4. Verify that its now set to that version of Ruby
```
ruby -v
```
5. Install Rails
```
sudo gem install rails
```
6. Add the following to your profile setup: (.zshrc)
```bash
eval "$(rbenv init -)"
RUBIES+=(~/.rbenv/versions/*)
```