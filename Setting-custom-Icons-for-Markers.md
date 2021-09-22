```csharp
var mapCentre = await PositionMap.GetCenter();
            
var icon = new Icon(new IconOptions()
{
    IconUrl = "leaf-orange.png",
    IconSize = new Point(64, 64)
});
    
var marker = new Marker(mapCentre, new MarkerOptions
{                                
    Keyboard = MarkerViewModel.Keyboard,
    Title = MarkerViewModel.Title,
    Alt = MarkerViewModel.Alt,
    ZIndexOffset = MarkerViewModel.ZIndexOffset,
    Opacity = MarkerViewModel.Opacity,
    RiseOnHover = MarkerViewModel.RiseOnHover,
    RiseOffset = MarkerViewModel.RiseOffset,
});

await marker.AddTo(PositionMap);
await icon.AddTo(marker);

```

**Result**
![](https://user-images.githubusercontent.com/2060470/133435811-d0e9745b-f360-4c84-9bcb-0aa478b41d95.png)
