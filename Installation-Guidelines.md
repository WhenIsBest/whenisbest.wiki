## How to run whenisbest in your local server

### Setting up
whenisbest uses [Ruby on rails](http://rubyonrails.org/) which includes HTML, CSS/SASS, JavaScript/CoffeeScript for the front-end. **Note: whenisbest has only been tested on the Windows operating system. Our team members use Ruby version 2.2 OR 2.3 with Rails version 5.** Thus we recommend getting Ruby version 2.3 (whenisbest is **not** compatible in 2.4).

Never used ruby on rails before? We've used this ruby on rails [tutorial](http://guides.rubyonrails.org/getting_started.html) to get started. 

After you've installed ruby, do the following checks (Windows specific):
1. Open the command prompt.
1. Type the following command and make sure you have ruby with version 2.2 or 2.3.
```
ruby -v
```
3. Then type the following to make sure you have sqlite3 database 
```
sqlite3 --version
```
4. Then, if you _have not_ installed rails, type in this command:
```
gem install rails
```
5. Finally, type in this command and make sure you have version 5:
```
rails --version
```
### Running whenisbest
First [Clone](https://help.github.com/articles/cloning-a-repository/) this whenisbest repository so you have it locally. Once you have ruby on rails set up, navigate to the whenisbest folder and you should be able to start the server by running

```
$ bin/rails server
```
or for windows:

```
ruby bin\rails server
```
You might be prompted to type the command "bundle install" after attempting to start the server. Go ahead and do so. Once it's running, go to localhost:3000 on your webrowser to use whenisbest. If you want to edit the source code, you should be able to use just any code text editor.

You should be greeted by this page when you run whenisbest:
![screenshot 193](https://cloud.githubusercontent.com/assets/16448052/23838060/dfd5ca64-0767-11e7-8f8f-95b60c516a86.png) 

If you cannot see the front end for some reason, these instructions may work:

First check to see if your app/views/layouts/application.html.erb has this:
```
    <%= stylesheet_link_tag    'default', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_include_tag 'default', 'data-turbolinks-track': 'reload' %>
```
if so, change the lines to this:
```
    <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
```
If that still doesn't work, follow these instructions:

1. Go to the whenisbest directory and open Gemfile in a text editor.
1. Add "gem 'coffee-script-source', '1.8.0'" to Gemfile and save.
1. Open your terminal and navigate to the whenisbest directory
1. Type 'bundle update coffee-script-source' and press ENTER.
1. Close your terminal and open a new one.
1. Start the server. Source: http://stackoverflow.com/questions/28312460/object-doesnt-support-this-property-or-method-rails-windows-64bit