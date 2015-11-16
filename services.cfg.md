This file contains the nagios configuration for all services. To create services, you can use the `nagios_service` provider within your recipes.  
Example:
```
nagios_service 'default-service' do
  options 'service_description'    => 'default-service',
          'active_checks_enabled'  => 1,
          'passive_checks_enabled' => 1,
          'parallelize_check'      => 1,
          'obsess_over_service'    => 1,
          'check_freshness'        => 0,
          'notifications_enabled'  => 1,
          'event_handler_enabled'  => 1,
          etc....
end
```

To create services as objects, you call the create method on the class.  
Example:
```ruby
obj = Nagios::Service.create('default-service')
obj.active_checks_enabled = 1
obj.passive_checks_enabled = 1
obj.parallelize_check = 1
obj.obsess_over_service = 1
obj.check_freshness = 0
obj.notifications_enabled = 1
obj.event_handler_enabled = 1
etc....
```
  
Configurable items are:
```
host_name
use
hostgroup_name
service_description <provider name> 
display_name
servicegroups
is_volatile
check_command
initial_state
max_check_attempts
check_interval
retry_interval
active_checks_enabled
passive_checks_enabled
check_period
obsess_over_service
check_freshness
freshness_threshold
event_handler
event_handler_enabled
low_flap_threshold
high_flap_threshold
flap_detection_enabled
flap_detection_options
process_perf_data
retain_status_information
retain_nonstatus_information
notification_interval
first_notification_delay
notification_period
notification_options
notifications_enabled
contacts
contact_groups
stalking_options
notes
notes_url
action_url
icon_image
icon_image_alt
```
   
[More information about commands can be found here](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#service)

By using template items, you move the object into the [[templates.cfg]] file.  
Template items are:
```
name
register
```
[More information about templates can be found here](http://nagios.sourceforge.net/docs/3_0/objectinheritance.html)