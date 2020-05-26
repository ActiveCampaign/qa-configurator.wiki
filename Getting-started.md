Using the configurator library is simple. In order to load yaml configuration files from a folder, all you need to do is the following:

```ruby
require 'configurator'

App.config.files_path = '/path/to/files'
App.config.load_all!
```