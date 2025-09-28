# .NET 9.0 Upgrade Plan

## Execution Steps

Execute steps below sequentially one by one in the order they are listed.

1. Validate that an .NET 9.0 SDK required for this upgrade is installed on the machine and if not, help to get it installed.
2. Ensure that the SDK version specified in global.json files is compatible with the .NET 9.0 upgrade.
3. Upgrade Xamarin.UITest.Shared\Xamarin.UITest.Shared.csproj
4. Upgrade Xamarin.UITest.Repl\Xamarin.UITest.Repl.csproj
5. Upgrade Xamarin.UITest\Xamarin.UITest.csproj
6. Upgrade Xamarin.UITest.Tests.Shared\Xamarin.UITest.Tests.Shared.csproj
7. Upgrade IntegrationTests\IntegrationTests.Shared\IntegrationTests.Shared.csproj
8. Upgrade Xamarin.UITest.Repl.Evaluation\Xamarin.UITest.Repl.Evaluation.csproj
9. Upgrade IntegrationTests\AndroidTestApp\AndroidTestApp.csproj
10. Upgrade Xamarin.UITest.Integration.Shared\Xamarin.UITest.Integration.Shared.csproj
11. Upgrade Xamarin.UITest.Repl.Console\Xamarin.UITest.Repl.Console.csproj
12. Upgrade Xamarin.UITest.Tests.Integration\Xamarin.UITest.Tests.Integration.csproj
13. Upgrade IntegrationTests\iOSCalSmoke\iOSCalSmoke.csproj
14. Upgrade Xamarin.UITest.Repl.Console.Dummy\Xamarin.UITest.Repl.Console.Dummy.csproj
15. Upgrade Xamarin.UITest.Tests\Xamarin.UITest.Tests.csproj

## Settings

### Excluded projects

| Project name | Description |
|:-------------------------------|:---------------------------:|

### Aggregate NuGet packages modifications across all projects

_No NuGet package modifications required based on analysis._

### Project upgrade details

#### Xamarin.UITest.Shared\Xamarin.UITest.Shared.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest.Repl\Xamarin.UITest.Repl.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest\Xamarin.UITest.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest.Tests.Shared\Xamarin.UITest.Tests.Shared.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### IntegrationTests\IntegrationTests.Shared\IntegrationTests.Shared.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest.Repl.Evaluation\Xamarin.UITest.Repl.Evaluation.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### IntegrationTests\AndroidTestApp\AndroidTestApp.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest.Integration.Shared\Xamarin.UITest.Integration.Shared.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest.Repl.Console\Xamarin.UITest.Repl.Console.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest.Tests.Integration\Xamarin.UITest.Tests.Integration.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### IntegrationTests\iOSCalSmoke\iOSCalSmoke.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest.Repl.Console.Dummy\Xamarin.UITest.Repl.Console.Dummy.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`

#### Xamarin.UITest.Tests\Xamarin.UITest.Tests.csproj modifications
Project properties changes:
  - Target framework should be changed to `net9.0`
