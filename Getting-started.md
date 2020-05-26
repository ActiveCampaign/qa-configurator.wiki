Using the configurator library is simple. In order to load yaml configuration files from a folder, all you need to do is the following:

```ruby
require 'configurator'

App.config.files_path = '/config/'
App.config.load_all!
```

With the commands above, you will load all YAML files from '/config/' folder. 