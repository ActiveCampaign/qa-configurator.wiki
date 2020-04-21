1. Add this line to your Gemfile `gem 'configurator', git: 'https://github.com/wildbit/configurator.git'`
2. Then do `bundle install`
3. Run command like this `encrypt_property_for_yaml encrypt [SECRET_PASSWORD] [CONTENT_TO_ENCRYPT]`
4. Running the command will give you an encrypted value like this `ENC(Vzwj44IdZ07EqWQJXolocY3kQOr/UYD02otU/dgM9loVnA==)`
5. Now you can place the encrypted value in a config file like `config/production.yaml`: 
```yaml
username: igor
password: ENC(Vzwj44IdZ07EqWQJXolocY3kQOr/UYD02otU/dgM9loVnA==)
```
6. Next you need to load the config files by doing this: 
```ruby
require 'configurator'

App.config.files_path = File.join(File.dirname(__FILE__), '../config')
App.config.load_all!
```
7. Now you should be able to access the config values in code like this: 
```ruby
puts App.config.production.username # => igor
puts App.config.production.password # => decrypted_password
```
8. Note: you must run your code using `bundle exec` in order for `require 'configurator'` to work
