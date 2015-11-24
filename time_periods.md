### Time Periods  

Create a data bag for time periods, nagios_timeperiods by default, for timeperiod defintions.  Time periods are named based on the id of the data bag, and the id and alias are required.
  
Here is an example timeperiod definition:  
  
```javascript
{
  "id": "time_period_name",
  "alias": "This time period goes from now to then",
  "times": {
    "sunday": "09:00-17:00",
    "monday": "09:00-17:00",
    "tuesday": "09:00-17:00",
    "wednesday": "09:00-17:00",
    "thursday": "09:00-17:00",
    "friday": "09:00-17:00",
    "saturday": "09:00-17:00"
  }
}
```
  
Additional information on defining time periods can be found in the [Nagios Documentation](http://nagios.sourceforge.net/docs/3_0/objectdefinitions.html#timeperiod).
