```
OnEnable(){
}
```
به‌صورت خودکار زمانی اجرا می‌شود که یک گیم ابجکت یا اسکریپت فعال (Enable) شود.  
It is commonly used to activate Input Actions or subscribe to events.
# Example 
Input  actions :  
```
private void OnEnable()
{
    jump.Enable();
}
```

Events :
```
private void OnEnable()
{
    Button.onClick.AddListener(StartGame);
}
```
