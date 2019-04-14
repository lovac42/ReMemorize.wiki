# Reviewer Scheduling Options:

_New Cards: Rescheduling/Repositioning new cards during review will convert it to a review card with the interval set to the graduating interval and the ease factor set to the starting ease in deck options._

### Integer Input:  
```0``` forget card, reset to new.  
```2``` set next interval (and due date).  
```-2``` change due date from today.  

### Date Input:  
```1/25/2019``` or ```1/25```  
```1/1/2020``` but not ```1/1``` which implies ```1/1/2019``` (this is blocked).  


### Prefixes:  
```p``` prefix to apply change to previous card, can also be used with the ease factor input.  
```-``` (negative) prefix to change the due date only, keeping the same interval.  

### Examples:
```-3``` change due to 3 days from today.  
```p5``` change interval and due of previous card to 5.  
```p-5/15``` change due of previous card to May 15th.  



# Browser Scheduling Options:
Config options must be enabled.  

_New Cards: Rescheduling/Repositioning new cards in the browser will convert it to a review card with the interval set to the graduating interval and the ease factor set to the starting ease in deck options._

### Reschedule dialog: (positive integer)
Use this to change new interval and due date (from today).  
Do not use negative values.

### Reposition dialog: (positive integer)
Use this to change due date only (from today).  
Do not use negative values.




