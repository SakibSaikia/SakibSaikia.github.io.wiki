
### First Time Setup
* Install WSL from an admin cmd prompt
  * `wsl --install -d Ubuntu`
* Type `bash` to switch to WSL environment
* Update packages
  * `sudo apt-get update`
  * `sudo apt-get upgrade -y`
* Install build environment
  * `sudo apt-get install make build-essential`
* Install Ruby
  * `sudo apt-get install ruby`
  * `sudo apt-get install ruby-dev`
  * `sudo apt-get install ruby2.7-dev`
* Upgrade RubyGems
  * `sudo gem update --system`
* Install Jekyll and bundler
  * `sudo gem install jekyll bundler`

See : https://jekyllrb.com/docs/quickstart/

Using bash in Windows for installation : https://jekyllrb.com/docs/windows/#installation

### In case of Installation errors
* Install zlib. `sudo apt-get install zlib1g-dev`
* Install nokogiri. `sudo gem install nokogiri -v '1.8.1'`
* `bundle update`

### Upgrading
* `bundle update jekyll` See https://jekyllrb.com/docs/upgrading/

### Basic 
* jekyll build (or bundle exec jekyll build)
* jekyll serve (or bundle exec jekyll serve)
* `bundle exec jekyll serve --livereload` to refresh automatically

Run the above from a bash window using WSL from the base directory. You might have to do `sudo install bundle` once before you can run bundle exec.

Changing Code Font size - http://vps.abeysuriya.com/2015/09/17/jekyll-syntax-highlighting.html

Math - http://gastonsanchez.com/visually-enforced/opinion/2014/02/16/Mathjax-with-jekyll/
MathJax cheat - https://math.meta.stackexchange.com/questions/5020/mathjax-basic-tutorial-and-quick-reference
