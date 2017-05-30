# Requirements
* Node version 7.10.0
* Gem version 2.5.2
* Ruby version 2.4.1
* Ruby DevKit (to build DevKit follow the instructions on https://github.com/oneclick/rubyinstaller/wiki/Development-Kit#building-the-devkit)
* Jekyll version 2.5.2

# Steps
Open a terminal, go into the metrics-website folder and follow the instructions below:
1. `gem update`
2. `gem install bundler`
3. `bundle install`
4. For UNIX based OS run `npm run prod` and for Windows run `npm run prod_win`
5. For UNIX based OS run `npm run go` and for Windows run `npm run go_win`
6. For UNIX based OS rus `npm run dev` and for Windows run `npm run dev_win`
> And then the website is going to be shown under http://127.0.0.1:8080/ on your standard web browser.
