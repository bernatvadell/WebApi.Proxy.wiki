In this example we explain how to create an delegating handler for generate request's signature HMAC.

We need add a new class with name: "HMACHandler" and this inherits of "DelegatingHandler".

Add this 
```
using System;
using System.Linq;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Security.Cryptography;
using System.Text;
using System.Text.RegularExpressions;
using System.Threading;
using System.Threading.Tasks;

namespace Demo
{
    public class HMACHandler : DelegatingHandler
    {
        private static Regex _queryPattern = new Regex("(.+?)=(.+?)(?:&|$)", RegexOptions.Singleline);
        protected async override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken cancellationToken)
        {
            //Create random nonce for each request
            string nonce = Guid.NewGuid().ToString("N");

            //Calculate UNIX time
            DateTime epochStart = new DateTime(1970, 01, 01, 0, 0, 0, 0, DateTimeKind.Utc);
            TimeSpan timeSpan = DateTime.UtcNow - epochStart;
            string requestTimeStamp = Convert.ToUInt64(timeSpan.TotalSeconds).ToString();
            
            var hmacMessage = HMacAuthenticationConfig.Default.APPId + request.Method.Method + nonce + requestTimeStamp;
            
            //Calculate query params
            if (!string.IsNullOrEmpty(request.RequestUri.Query))
            {
                var matches = _queryPattern.Matches(request.RequestUri.Query);

                var queryParams = Enumerable.Range(0, matches.Count)
                    .Select(x => matches[x])
                    .ToDictionary(x => x.Groups[1].Value, x => x.Groups[2].Value);

                hmacMessage += string.Join("&", queryParams
                                                    .OrderBy(x => x.Key, StringComparer.InvariantCulture)
                                                    .Select(x => string.Format("{0}={1}", x.Key, x.Value))
                                                    .ToList());
            }

            //Checking if the request contains body, usually will be null wiht HTTP GET and DELETE
            if (request.Content != null)
            {
                byte[] content = await request.Content.ReadAsByteArrayAsync();
                using (MD5 md5 = MD5.Create())
                {
                    //Hashing the request body, any change in request body will result in different hash, we'll incure message integrity
                    byte[] requestContentHash = md5.ComputeHash(content);
                    hmacMessage += Convert.ToBase64String(requestContentHash);
                }
            }

            var secretKeyByteArray = Convert.FromBase64String(HMacAuthenticationConfig.Default.APIKey);

            byte[] signature = Encoding.UTF8.GetBytes(hmacMessage);

            using (HMACSHA256 hmac = new HMACSHA256(secretKeyByteArray))
            {
                byte[] signatureBytes = hmac.ComputeHash(signature);
                string requestSignatureBase64String = Convert.ToBase64String(signatureBytes);
                //Setting the values in the Authorization header using custom scheme (amx)
                request.Headers.Authorization = new AuthenticationHeaderValue("amx", string.Format("{0}:{1}:{2}:{3}", HMacAuthenticationConfig.Default.APPId, requestSignatureBase64String, nonce, requestTimeStamp));
            }
            
            return await base.SendAsync(request, cancellationToken);
        }
    }
}
```

Now, we need pass in to WebApiConfiguration or declaring with attribute: "DelegatingHandlerAttribute"

```
var generator = new Proxy.ProxyGenerator<IGoogleMapAPI>(new Proxy.WebApiConfiguration
{
    BaseAddress = "http://maps.googleapis.com/maps/api/",
    DelegatingHandlers = new System.Net.Http.DelegatingHandler[] {
        new Demo.HMACHandler()
    }
});
```

or

```
[DelegatingHandler(typeof(Demo.HMACHandler))]
public interface IGoogleMap
{
    [Name("geocode")]
    IGeocode Geocode { get; }
}
```
