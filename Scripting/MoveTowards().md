```
MoveTowards( );
```
MoveTowards is a method used to move an object from its current position towards a target position at a controlled speed.

```
Vector3.MoveTowards(current, target, maxDistanceDelta);
```
• current: موقعیت فعلی شیء. 
• target: موقعیت مقصد.  
• maxDistanceDelta: حداکثر فاصله حرکت در هر فریم.  
Example :
```
transform.position = Vector3.MoveTowards(
    transform.position,
    pointB.position,
    speed * Time.deltaTime
);



```
• حرکت با سرعت ثابت انجام می‌شود.  
• شیء از مقصد عبور نمی‌کند.  
• با رسیدن به مقصد متوقف می‌شود.  
• برای حرکت دشمنان، موانع و اشیاء متحرک کاربرد دارد.  
