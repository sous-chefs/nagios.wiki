# Wrapper Cookbook
In order to use this cookbook in the most flexible way, you may want to write a wrapper cookbook around it. Here below some examples of what you can achieve when doing this:

As base you should create the following wrapper cookbook structure:  
metadata.rb
```ruby
# METADATA.RB
name             'nagios_wrapper'
maintainer       'Your Name'
maintainer_email 'Your Email'
license          'All rights reserved'
description      'Wrapper cookbook around Nagios'
long_description IO.read(File.join(File.dirname(__FILE__), 'README.md'))
version          '0.1.0'
depends          'nagios'
```
recipes/default.rb
```ruby
# RECIPES/DEFAULT.RB

#
# do some pre-actions here.
#

include_recipe 'nagios::default'

#
# do some post-actions here.
#
```
  
During the chef-client converge, the definitions are loaded just before the recipe compilation. This will mean that all definitions are available at compile-time for all recipes. So within your wrapper cookbook, you can define any definition and use it similar as a LWRP.  

# Default settings

Within the default recipe of the nagios cookbook there is some default configuration added. This configuration comes from the recipes: `_load_default_config` and `_load_databag_config`. You can enable or disable this default configuration by setting the following attributes within your cookbook:

attributes/default.rb
```ruby
# ATTRIBUTES/DEFAULT.RB

default['nagios']['server']['load_default_config'] = (true|false)
default['nagios']['server']['load_databag_config'] = (true|false)
```

# Adding custom commands
If you are loading the default settings and databag configuration, it's possible that you miss configuration items that you need for example while creating contacts from the `nagios_contacts` databag and setting for example the service_notification_commands. You can add these missing items within the pre-actions section of your cookbook, so before you include the default nagios recipe.  
Here an example:

recipes/default.rb
```ruby
# RECIPES/DEFAULT.RB

nagios_command 'service_nofify_by_awssns' do
  options 'command_line' => '/usr/bin/my_special_command'
end

include_recipe 'nagios::default'

#
# do some post-actions here.
#
```

# Adding system icons to nagios
The providers allow you to add partial info and merge this into the existing information. This allows you to add parts of the configuration at a later time and keep in mind that the last writer wins. So you could add some post-actions that compliment the data that is already added to the model by the default cookbook. In the following example we add icon information to the hosts, based on the ohai information of the chef nodes.

recipes/default.rb
```ruby
# RECIPES/DEFAULT.RB

#
# do some pre-actions here.
#

include_recipe 'nagios::default'


nodes = search(:node, "*:*")

nodes.each do |n|
  icon = nil
  case n['os']
  when /windows/
    icon = 'win40.png'
  when /linux/
    icon = 'linux40.png'
  end

  case n['family']
  when /rhel/
    icon = 'redhat.png'
  when /aix/
    icon = 'aix.png'
  when /apple/
    icon = 'apple.png'
  end # YOU CAN APPEND THIS LIST WITH ALL THE COMBINATIONS THAT YOU HAVE
  icon

  nagios_host n['hostname'] do
    options 'icon_image' => icon
  end
end