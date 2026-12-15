> [!CAUTION]
> We strongly recommend that you *don't use* the <xref:System.Net.HttpListener> class. Use [ASP.NET Core](/aspnet/core/fundamentals/servers/kestrel) instead, which provides a fully supported, cross-platform, and higher-performance HTTP server.
>
> On non-Windows platforms, `HttpListener` doesn't receive security updates. On these platforms, `HttpListener` uses a managed implementation that doesn't support HTTPS, offers a narrower set of features, and isn't designed to handle untrusted traffic. We won't fix security vulnerabilities in this implementation in any version of .NET, including currently supported versions, and reports about this implementation aren't eligible for the [.NET Bug Bounty Program](https://www.microsoft.com/msrc/bounty-dot-net-core). If you can't migrate yet, use it only with traffic you fully trust, and never expose it to untrusted clients. A reverse proxy doesn't make it safe to expose.
>
> On Windows, `HttpListener` is built on `HTTP.sys` and receives only limited servicing.
