```csharp
var mapCentre = await PositionMap.GetCenter();

var div = @"
<div style=""background-color: #00000088; border-radius: 10px; padding: 16px;width: 80px"">
    <img src=""leaf-red.png""/>
</div>
";

var divIcon = new DivIcon(new DivIconOptions() { Html = div });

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
await divIcon.AddTo(marker);

```

**Result**

![](https://user-images.githubusercontent.com/2060470/133459578-eadc6c2d-e535-49a0-975c-7f28b6c1f5af.png)