**Attention !**

Mac vient avec son propre Ruby, il est préférable de suivre les étapes suivantes :

1. Installer [HomeBrew](https://brew.sh).

   ```
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```
2. Faites les update / upgrade de HomeBrew (un p'ti rtfm ça fait pas de mal)
3. Executer

   ```
   brew install chruby ruby-install java graphviz 
   echo 'export PATH="/opt/homebrew/opt/ruby/bin:$PATH"' >> ~/.zshrc
   source  ~/.zshrc
   gem install -n /opt/homebrew/opt/ruby/bin jekyll 
   ```
4. Ensuite, là ou vous avez checkout le git : 
   ```
   bundle install
   ```
5. Pour lancer le serveur et tester le contenu :
   ```
   bundle exec jekyll serve
   ```