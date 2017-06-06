# Requirements
* Node version 7.10.0 for executing JavaScript code server-side.
* Gem version 2.5.2 to install libraries and manage RubyGems
* Ruby version 2.3.3 
* Ruby DevKit (to build DevKit follow the instructions on https://github.com/oneclick/rubyinstaller/wiki/Development-Kit#building-the-devkit)
* Jekyll version 3.4.3 to generate static the website 
* NPM version 4.6.1 to run scripts included in package.json file 

# Steps
Open a terminal, go into the metrics-website folder and follow the instructions below:
1. `gem update`
2. `gem install bundler`
3. `bundle install`
4. `npm update`
5. For UNIX based OS run `npm run prod` and for Windows run `npm run prod_win`
6. For UNIX based OS run `npm run go` and for Windows run `npm run go_win`
> And then the website is going to be shown under http://127.0.0.1:8080/ on your standard web browser.
