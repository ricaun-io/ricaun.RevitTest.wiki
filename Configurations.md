# `NUnit.Version`
Force to use Revit version to run the test.
# `NUnit.Language`
Set language when the Revit process start.
# `NUnit.Open`
Force to open new Revit process to run tests.
# `NUnit.Close` 
Force to close Revit process when test finish.
# `NUnit.Timeout` 
Timeout in minutes.
# `NUnit.Verbosity` 
More log.
# `NUnit.Metadata`
Disable metadata configuration.

## ricaun.RevitTest.TestAdapter
### Environment Variables
The `ricaun.RevitTest.TestAdapter` have this global environment variable that overwrite the others configuration, useful to use in `GitHub Actions` or other environment to overwrite the `TestProject` configuration.
```
RICAUN_REVITTEST_TESTADAPTER_NUNIT_VERSION
RICAUN_REVITTEST_TESTADAPTER_NUNIT_LANGUAGE
RICAUN_REVITTEST_TESTADAPTER_NUNIT_OPEN
RICAUN_REVITTEST_TESTADAPTER_NUNIT_CLOSE
RICAUN_REVITTEST_TESTADAPTER_NUNIT_TIMEOUT
RICAUN_REVITTEST_TESTADAPTER_NUNIT_VERBOSITY
RICAUN_REVITTEST_TESTADAPTER_NUNIT_APPLICATION
RICAUN_REVITTEST_TESTADAPTER_NUNIT_METADATA
```

## TestProject

### Using `AssemblyMetadata`
#### `.cs`
```c#
[assembly: AssemblyMetadata("NUnit.Version", "2024")]
[assembly: AssemblyMetadata("NUnit.Language", "ENU")]
[assembly: AssemblyMetadata("NUnit.Open", "true")]
[assembly: AssemblyMetadata("NUnit.Close", "true")]
[assembly: AssemblyMetadata("NUnit.Verbosity", "1")]
[assembly: AssemblyMetadata("NUnit.Application", "")]
```

#### `.csproj`
```xml
<!-- Release -->
<ItemGroup Condition="!$(Configuration.Contains('Debug'))">
  <AssemblyAttribute Include="System.Reflection.AssemblyMetadataAttribute">
    <_Parameter1>NUnit.Open</_Parameter1>
    <_Parameter2>true</_Parameter2>
  </AssemblyAttribute>
  <AssemblyAttribute Include="System.Reflection.AssemblyMetadataAttribute">
    <_Parameter1>NUnit.Close</_Parameter1>
    <_Parameter2>true</_Parameter2>
  </AssemblyAttribute>
</ItemGroup>
```

### Using `.runsettings`
#### `.csproj`
```xml
<!--.runsettings-->
<PropertyGroup>
  <RunSettingsFilePath>$(MSBuildProjectDirectory)\.runsettings</RunSettingsFilePath>
</PropertyGroup>
<ItemGroup>
  <None Update=".runsettings">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```
#### `.runsettings`
```xml
<?xml version="1.0" encoding="utf-8"?>
<RunSettings>
  <NUnit>
    <Version>2024</Version>
    <Language>pt</Language>
    <Open>true</Open>
    <Close>true</Close>
    <Verbosity>1</Verbosity>
    <Application></Application>
    <Metadata>false</Metadata>
  </NUnit>
</RunSettings>
```