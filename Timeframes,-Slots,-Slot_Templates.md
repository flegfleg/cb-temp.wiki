## Timeframes

_Item A_ is at _Location B_ from _Date_C_ to _Date_D_.

## Slots

Slots are the new model for booking, that will enable multiple bookings per day in a future version. 

* are generated when users create a timeframe, one ore more slots per date.
* Store a description and a start and end time. 

* Example: Just one slot per day: 
   * "_Whole day_" - "_00:00-23:59_"
* Example: 2 slots per day: 
  * "_Morning_" - "_09:00-12:00_"
  * "_Afternoon_" - "_13:00-18:00_"

## Slot Templates

Slot templates store a group of slots, that are used by the slot generator to create all slots for each day within the timeframe.  

Example slot set:
  * "_Morning_" - "_09:00-12:00_"
  * "_Afternoon_" - "_13:00-18:00_"


N.B. For CB 1.0, there will only no UI for slot set management and creation, just the slot set "Whole day". 
  