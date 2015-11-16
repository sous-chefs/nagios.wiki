This file contains configuration for all hostgroups. To create hostgroups, you can use the `nagios_hostgroup` provider within your recipes.  
Example:
```
nagios_hostgroup 'windows' do
  options 'alias'   => 'All windows servers',
          'members' => 'winbox1, winbox2',
end
```

To create hostgroups as objects, you call the create method on the class. The problem here is that you cannot add members by name, but you will need to convert them also into objects and push them into the object.  
Example:
```ruby
hostgroup = Nagios::Hostgroup.create('windows')
hostgroup.alias = 'All windows servers'

winbox1 = Nagios::Host.create('winbox1')
hostgroup.push(winbox1)

or

hostgroup.push(Nagios::Host.create('winbox2'))
```
  
Configurable items are:
```
hostgroup_name <provider name>
alias
use
members
hostgroup_members
notes
notes_url
action_url
```
  
[More information about hostgroups can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#hostgroup)

By using template items, you move the object into the [[templates.cfg]] file.  
Template items are:
```
name
register
```
[More information about templates can be found here](http://nagios.sourceforge.net/docs/3_0/objectinheritance.html)