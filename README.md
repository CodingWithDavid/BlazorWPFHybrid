# BlazorWPF

A minimal Hello World Blazor Hybrid application hosted inside a WPF desktop app.

This project shows how to render Razor components in a native Windows window using WPF, WebView2, and `Microsoft.AspNetCore.Components.WebView.Wpf`.

## What This App Demonstrates

- A WPF desktop shell
- A `BlazorWebView` host
- Razor components rendered inside WebView2
- Local static assets from `wwwroot`
- Dependency injection configured for Blazor Hybrid

## Project Structure

```text
.
├── App.xaml
├── App.xaml.cs
├── BlazorWPF.csproj
├── BlazorWPF.sln
├── Main.razor
├── MainWindow.xaml
├── MainWindow.xaml.cs
├── _Imports.razor
├── docs/
│   └── blazor-server-to-blazor-hybrid-wpf.md
└── wwwroot/
    ├── index.html
    └── css/
        └── app.css
```

## Requirements

- Windows
- .NET 8 SDK or newer
- WebView2 Runtime

The app targets `net8.0-windows` and uses WPF, so it must be built and run on Windows.

## Build

```powershell
dotnet build BlazorWPF.sln
```

## Run

```powershell
dotnet run --project BlazorWPF.csproj
```

## How It Works

`MainWindow.xaml` hosts a WPF `BlazorWebView` control:

```xml
<blazor:BlazorWebView HostPage="wwwroot\index.html"
                       Services="{DynamicResource services}">
    <blazor:BlazorWebView.RootComponents>
        <blazor:RootComponent Selector="#app"
                              ComponentType="{x:Type local:Main}" />
    </blazor:BlazorWebView.RootComponents>
</blazor:BlazorWebView>
```

`MainWindow.xaml.cs` creates the service provider and registers Blazor Hybrid support:

```csharp
var services = new ServiceCollection();
services.AddWpfBlazorWebView();

Resources.Add("services", services.BuildServiceProvider());
```

`Main.razor` is the root Razor component rendered inside the WPF window.

## Related Notes

See [docs/blazor-server-to-blazor-hybrid-wpf.md](docs/blazor-server-to-blazor-hybrid-wpf.md) for a short article describing the changes needed to move from Blazor Server hosting to Blazor Hybrid WPF hosting.
