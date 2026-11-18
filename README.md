# SsrsClient

A lightweight .NET client for **SQL Server Reporting Services (SSRS)**. Manage reports and folders from C# code through the SSRS REST API (v2.0), without generating SOAP proxies or calling raw HTTP endpoints yourself.

> **Status:** early version (0.1.0), not actively maintained. Not published on NuGet.

## Features

- List, get, download, upload and delete reports (`.rdl`)
- List, create and delete folders
- NTLM authentication (current Windows identity or explicit credentials)
- Basic authentication
- Pluggable authentication through `IAuthProvider` (OAuth, Kerberos, …)
- Fluent builder with configurable timeout
- Async API with `CancellationToken` support
- Errors surfaced as `SsrsException` with the HTTP status code and response body
- Targets **.NET Standard 2.0**, **.NET 6** and **.NET 8** (works with .NET Framework 4.7.2+)

## Installation

The package isn't on NuGet. Reference the project directly, or build a local package:

```bash
git clone https://github.com/BelangerOlivier/SsrsClient.git
dotnet pack SsrsClient/src/SsrsClient/SsrsClient.csproj -c Release -o ./nupkg
```

## Usage

```csharp
using SsrsClient;

var client = new SsrsClientBuilder()
    .WithBaseUrl("https://yourserver/reports/api/v2.0")
    .WithNtlm()                                  // current Windows user
    .WithTimeout(TimeSpan.FromSeconds(60))
    .Build();

// List the reports in a folder
var reports = await client.ListReportsAsync("/Sales");
foreach (var report in reports)
    Console.WriteLine($"{report.Path} (modified {report.ModifiedDate:d})");

// Download a report definition
byte[] rdl = await client.DownloadReportAsync("/Sales/Monthly Summary");
await File.WriteAllBytesAsync("MonthlySummary.rdl", rdl);

// Upload (and overwrite) a report
await client.UploadReportAsync("/Sales", "Monthly Summary", rdl, overwrite: true);

// Folders
await client.CreateFolderAsync("/Sales/Archive");
var folders = await client.ListFoldersAsync("/Sales");
```

All paths must start with `/`.

### Authentication

```csharp
.WithNtlm()                                        // current Windows identity
.WithNtlm("user", "password", "DOMAIN")            // explicit Windows credentials
.WithBasic("user", "password")                     // HTTPS only
.WithCustomAuth(new MyTokenAuthProvider())         // your own IAuthProvider
```

Load credentials from environment variables or a secrets manager; never hard-code them.
`IgnoreSslErrors()` is available for test servers with self-signed certificates. Don't use it in production.

### Error handling

```csharp
try
{
    await client.GetReportAsync("/Sales/Missing");
}
catch (SsrsException ex) when (ex.StatusCode == 404)
{
    Console.WriteLine("Report not found.");
}
```

## API

| Method | Description |
|---|---|
| `ListReportsAsync(folderPath)` | Reports whose path contains `folderPath` (all reports if empty) |
| `GetReportAsync(path)` / `GetReportAsync(id)` | A single report by path or ID |
| `DownloadReportAsync(path)` | The report definition (`.rdl`) as bytes |
| `UploadReportAsync(folder, name, rdl, overwrite)` | Upload a report, optionally replacing an existing one |
| `DeleteReportAsync(path)` | Delete a report |
| `ListFoldersAsync(folderPath)` | Folders whose path starts with `folderPath` |
| `CreateFolderAsync(folderPath)` | Create a folder |
| `DeleteFolderAsync(folderPath)` | Delete a folder |

## Building and testing

```bash
dotnet build
dotnet test
```

Tests use xUnit and [MockHttp](https://github.com/richardszalay/mockhttp), so no SSRS server is needed.

## License

[MIT](LICENSE)
