# .NET 9 Upgrade Report

## Project target framework modifications

| Project name                                   | Old Target Framework    | New Target Framework         | Commits                   |
|:-----------------------------------------------|:-----------------------:|:----------------------------:|---------------------------|
| Xamarin.UITest.Shared                          |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest.Repl                            |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest                                 |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest.Tests.Shared                    |   previous              | net9.0                       | aecb3f29                  |
| IntegrationTests.Shared                        |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest.Repl.Evaluation                 |   previous              | net9.0                       | aecb3f29                  |
| AndroidTestApp                                 |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest.Integration.Shared              |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest.Repl.Console                    |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest.Tests.Integration               |   previous              | net9.0                       | aecb3f29                  |
| iOSCalSmoke                                    |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest.Repl.Console.Dummy              |   previous              | net9.0                       | aecb3f29                  |
| Xamarin.UITest.Tests                           |   previous              | net9.0                       | aecb3f29                  |

## All commits

| Commit ID              | Description                                |
|:----------------------|:-------------------------------------------|
| aecb3f29              | Commit upgrade plan                        |
| dbd963c0              | Store final changes for step 'Validate global.json SDK version compatibility' |
| bdea121c              | Line 20: Replaced the obsolete X509Certificate constructor with X509CertificateLoader.LoadCertificate(byte[]) as per SYSLIB0057 documentation. |

## Project feature upgrades

### Xamarin.UITest (iOS)

- Line 20: Replaced the obsolete X509Certificate constructor with X509CertificateLoader.LoadCertificate(byte[]) as per SYSLIB0057 documentation.

## Next steps

- Run and validate all tests for upgraded projects.
- Review and update any custom code for .NET 9 compatibility if needed.
