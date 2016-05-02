#### Url Generation

The geocode's url is:
http://maps.googleapis.com/maps/api/geocode/json?address={address}&key={key}

By default, WebApi Proxy builds the url according to this format:
{baseurl}/{controller}/{action}?{query}

Segments:
BaseUrl: http://maps.googleapis.com/maps/api/
Controller: geocode
Action: json
Query: address={address}&key={key}

If you need to implement a custom url builder you can create an implementation of IUrlBuilder
```
public interface IUrlBuilder
{
    string Build(ActionDefinition action);
}
```

And pass it in the container definition or controller definition with UrlBuilderAttribute
example:
```
[UrlBuilder(typeof(MyCustomUrlBuilder))]
public interface IGoogleMap
{
    [Name("geocode")]
    IGeocode Geocode { get; }
}
```

or, if you only apply this UrlBuilder for a specific controller

```
[UrlBuilder(typeof(MyCustomUrlBuilder))]
public interface IGeocode
{
    ...
}
```