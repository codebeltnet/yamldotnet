# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For more details, please refer to `PackageReleaseNotes.txt` on a per assembly basis in the `.nuget` folder.

> [!NOTE]
> Changelog entries prior to version 8.4.0 was migrated from previous versions of `Cuemon.Extensions.YamlDotNet`, `Cuemon.Extensions.AspNetCore`, `Cuemon.Extensions.AspNetCore.Mvc` and `Cuemon.Extensions.Diagnostics`.

## [11.0.1] - 2026-12-14

This is a service update that updates package dependencies, repairs DocFX API examples and adds runnable run actions, migrates the documentation image build to the shared framework-view builder, and adopts the shared verification, release, and assurance workflows.

### Added

- Added runnable `csrun` run-action generation, browser UI integration, and verification scripts under `.docfx/BuildRunActions.ps1`, `.docfx/TestRunActions.ps1`, `.docfx/run-actions.manifest.json`, `.docfx/run-actions.settings.json`, `.docfx/templates/modern/public/main.js`, and `.docfx/templates/modern/public/run-actions.js`,
- Added local DocFX framework-view image and browser regression checks in `.docfx/TestDocfxImage.ps1` and `.docfx/TestFrameworkSearch.ps1`,
- Added shared GitHub Actions workflows for verification (`.github/workflows/verify.yml`), pull requests (`.github/workflows/pr.yml`), prereleases (`.github/workflows/prerelease.yml`), releases (`.github/workflows/release.yml`), deployment (`.github/workflows/deploy.yml`), and post-release assurance (`.github/workflows/assurance.yml`), plus DocFX completion helper scripts in `.github/scripts/resolve-docfx-completion.sh` and `.github/scripts/test-docfx-completion.sh`.

### Changed

- Updated `Codebelt.Extensions.Xunit` and `Codebelt.Extensions.Xunit.Hosting.AspNetCore` (13.0.0 to 13.0.1), the eight `Cuemon.*` packages (11.0.0 to 11.0.1), `Microsoft.NET.Test.Sdk` (18.12.0 to 18.13.0), `SonarAnalyzer.CSharp` (10.36.0.15337 to 10.38.0.16364), `xunit.runner.visualstudio` (4.0.1 to 4.0.2), `xunit.v3` and `xunit.v3.runner.console` (4.0.3 to 4.0.4), and `YamlDotNet` (18.1.0 to 18.1.1) in `Directory.Packages.props`,
- Migrated `.docfx/BuildDocfxImage.ps1` and `.docfx/docfx.json` to the shared multi-TFM framework-view `codebeltnet/docfx:2` builder with net11.0, net10.0, and netstandard2.0 views, staging `.docfx/run-actions` and ignoring generated `/.docfx/run-actions/` output in `.gitignore`,
- Updated `.github/workflows/service-update.yml`, `.github/workflows/trigger-downstream.yml`, and `.github/workflows/scorecard.yml` to run on `ubuntu-26.04` with `actions/checkout@v7`, standardized `kebab-case` dispatch inputs with legacy key fallback, pre-dispatch assurance checks, and `ossf/scorecard-action` 2.6.0,
- Updated `.github/CONTRIBUTING.md`, `AGENTS.md`, and `README.md` to document the split workflows, framework-view DocFX build and maintenance rules, and the `pr.yml` status badge.

### Removed

- Removed the legacy `.github/workflows/ci-pipeline.yml` workflow in favor of the split verification, PR, release, deployment, and assurance workflows,
- Removed `.docfx/Dockerfile.docfx` and `.docfx/nginx.conf` following migration to the shared framework-view DocFX builder.

### Fixed

- Fixed the `EmitterExtensions`, `NodeOptions`, and `ScalarOptions` API examples under `.docfx/api/types/` to emit the stream and document start and end events that a raw YamlDotNet `Emitter` requires, and removed the duplicate `AddFailureConverter` registration from the `YamlFormatterOptions` example, which `YamlFormatterOptions` already registers by default.

## [11.0.0] - 2026-11-12

This major release adds .NET 11 support, removes .NET 9 targets, and updates the .NET and package toolchains alongside CI, release automation, and documentation asset caching.

### Added

- .NET 11 package assets and test targets, while the core package continues to target .NET Standard 2.0,
- `SonarAnalyzer.CSharp` 10.36.0.15337 for non-test projects.

### Changed

- Updated `Codebelt.Coverlet.MTP` from 10.1.0 to 11.0.0, `Codebelt.Extensions.Xunit` and `Codebelt.Extensions.Xunit.Hosting.AspNetCore` from 12.0.2 to 13.0.0, and the eight `Cuemon.*` packages from 10.8.1 to 11.0.0,
- Updated `Microsoft.NET.Test.Sdk` from 18.11.0 to 18.12.0, `Microsoft.Testing.Extensions.HangDump` from 2.5.1 to 2.5.3, and `xunit.v3` and `xunit.v3.runner.console` from 4.0.2 to 4.0.3,
- Moved CI runners to Ubuntu 26.04 and removed preview SDK provisioning and explicit coverage filters,
- Split Docker test environments for .NET 10 and .NET 11 and updated contributor guidance for the supported targets and Ubuntu 26.04 WSL distribution,
- Updated service-update automation to derive releases from stable Git tags, preserve a planned newer changelog version, and validate release dates,
- Pinned Scorecard workflow actions to commit SHAs,
- Updated framework availability in package and DocFX documentation and made file-scoped namespaces a C# build requirement.

### Fixed

- Fingerprinted documentation assets receive immutable caching only for successful and 304 responses, and range requests are disabled.

### Removed

- .NET 9 targets from packages and tests; the core package retains .NET Standard 2.0, while the other packages target .NET 10 or later.

## [10.1.9] - 2026-10-17

This is a patch release that updates dependencies, consolidates agent guidance and revises documentation hosting.

### Added

- Added `nginx.conf` for port 8080, immutable caching of fingerprinted public assets and disabled caching and validators for stable documentation URLs.

### Changed

- Updated `Cuemon.AspNetCore`, `Cuemon.AspNetCore.Mvc`, `Cuemon.Extensions.AspNetCore`, `Cuemon.Extensions.AspNetCore.Authentication`, `Cuemon.Extensions.Core`, `Cuemon.Extensions.DependencyInjection`, `Cuemon.Extensions.IO`, `Cuemon.Extensions.Reflection` from 10.7.1 to 10.8.1,
- Updated `Codebelt.Extensions.Xunit`, `Codebelt.Extensions.Xunit.Hosting.AspNetCore` from 12.0.1 to 12.0.2,
- Updated `Microsoft.NET.Test.Sdk` from 18.10.0 to 18.11.0,
- Replaced `Microsoft.Testing.Extensions.CodeCoverage` with `Codebelt.Coverlet.MTP` 10.1.0 and added `Microsoft.Testing.Extensions.HangDump` 2.5.1,
- Updated `xunit.runner.visualstudio` from 4.0.0 to 4.0.1,
- Updated `xunit.v3`, `xunit.v3.runner.console` from 4.0.0 to 4.0.2,
- Consolidated the complete test, benchmark and XML documentation guidance in `AGENTS.md`, preserving examples and path scopes and updating guidance links,
- Configured DocFX for separate member pages, the `templates/ms-style` template and a monthly sitemap; switched documentation containers to `dhi.io/nginx` and the `codebeltnet/docfx:2` builder,
- Updated the contributor test command to use Microsoft Testing Platform `--project` syntax.

## [10.1.8] - 2026-09-12

This is a patch release that modernizes the test infrastructure and updates
project dependencies. The primary focus is upgrading the xunit testing framework
to v4 alongside the Microsoft.Testing.Platform runner, replacing coverlet with
Microsoft.Testing.Extensions.CodeCoverage, and enhancing build configuration.

### Changed

- xunit framework upgraded from v3.2.2 to v4.0.0, including xunit.v3, xunit.v3.runner.console, and xunit.runner.visualstudio,
- Codebelt.Extensions.Xunit upgraded from 11.2.1 to 12.0.1,
- Codebelt.Extensions.Xunit.Hosting.AspNetCore upgraded from 11.2.1 to 12.0.1,
- Cuemon package family upgraded from 10.7.0 to 10.7.1 (AspNetCore, Extensions.AspNetCore, Extensions.AspNetCore.Authentication, Extensions.Core, Extensions.DependencyInjection, Extensions.IO, Extensions.Reflection),
- Microsoft.NET.Test.Sdk upgraded from 18.9.0 to 18.10.0,
- MinVer upgraded from 7.0.0 to 8.0.0,
- Test coverage infrastructure replaced with Microsoft.Testing.Extensions.CodeCoverage v18.11.2,
- CI/CD pipeline updated to remove RunConfiguration.DisableAppDomain setting (no longer needed with xunit v4 and Microsoft.Testing.Platform),
- Project-level test runner configuration centralized in global.json with Microsoft.Testing.Platform,
- Build configuration (Directory.Build.props and Directory.Build.targets) aligned with xunit v4 requirements,
- Editor configuration and git attributes added for consistent developer environment,
- Contributing guide updated to reflect Codebelt standards and improved developer guidance.

## [10.1.7] - 2026-08-16

This is a patch release focused on package dependency upgrades and test infrastructure improvements.

### Changed

- Codebelt.Extensions.Xunit upgraded from 11.1.2 to 11.2.1,
- Codebelt.Extensions.Xunit.Hosting.AspNetCore upgraded from 11.1.2 to 11.2.1,
- Cuemon.AspNetCore family upgraded from 10.5.5 to 10.7.0,
- Cuemon.Extensions.AspNetCore upgraded from 10.5.5 to 10.7.0,
- Cuemon.Extensions.AspNetCore.Authentication upgraded from 10.5.5 to 10.7.0,
- Cuemon.Extensions.Core upgraded from 10.5.5 to 10.7.0,
- Cuemon.Extensions.DependencyInjection upgraded from 10.5.5 to 10.7.0,
- Cuemon.Extensions.IO upgraded from 10.5.5 to 10.7.0,
- Cuemon.Extensions.Reflection upgraded from 10.5.5 to 10.7.0,
- Microsoft.NET.Test.Sdk upgraded from 18.8.1 to 18.9.0,
- Namespace documentation updated to use absolute URLs for improved link stability and SEO,
- Test runner environments consolidated into single multi-target image supporting .NET 8-11,
- DocFX configuration enhanced with sitemap generation for improved discoverability.

## [10.1.6] - 2026-07-22

This is a patch release focused on package maintenance, internal refactoring, and tooling improvements.

### Changed

- Codebelt.Extensions.Xunit upgraded from 11.1.1 to 11.1.2,
- Cuemon.AspNetCore and related packages upgraded from 10.5.4 to 10.5.5,
- Microsoft.NET.Test.Sdk upgraded from 18.7.0 to 18.8.1,
- Build configuration refined with newer analyzer defaults,
- DocFX nginx base image updated to 1.31-alpine,
- HttpExceptionDescriptor YAML serialization helpers refactored for improved maintainability.

### Fixed

- Converter XML documentation type references corrected for consistent documentation generation.

## [10.1.5] - 2026-07-01

This is a patch release focused on API documentation completeness, package maintenance, and CI/CD robustness.

### Added

- Comprehensive API documentation for all public types and namespaces across Codebelt.Extensions.YamlDotNet, Codebelt.Extensions.AspNetCore.Text.Yaml, and Codebelt.Extensions.AspNetCore.Mvc.Formatters.Text.Yaml libraries,
- Type-level usage examples and namespace-level guidance for developers,
- Enhanced agent instructions for DocFX documentation maintenance.

### Changed

- Codebelt.Extensions.Xunit upgraded from 11.1.0 to 11.1.1,
- Codebelt.Extensions.Xunit.Hosting.AspNetCore upgraded from 11.1.0 to 11.1.1,
- Cuemon.AspNetCore family upgraded from 10.5.3 to 10.5.4,
- Microsoft.NET.Test.Sdk upgraded from 18.6.0 to 18.7.0,
- YamlDotNet upgraded from 18.0.0 to 18.1.0.

### Fixed

- CI deployment condition to prevent skipped optional jobs (such as disabled macOS matrix runs) from suppressing deployment.

## [10.1.4] - 2026-06-05

This is a service update that focuses on package dependencies.

## [10.1.3] - 2026-05-23

This is a service update that focuses on package dependencies, including a major upgrade to YamlDotNet that may impact consumers with custom type inspectors.

> [!WARNING]
> **YamlDotNet v18.0.0 Breaking Change**: YamlDotNet was upgraded from v17.0.1 to v18.0.0. This version introduces breaking changes to the `ITypeInspector` interface and `TypeInspectorSkeleton` class by adding two new methods. If you have custom `ITypeInspector` implementations, you must update them to implement `HasParseMethod()` and `Parse(Type, string)` methods. For guidance, refer to the [YamlDotNet v18.0.0 release notes](https://github.com/aaubry/YamlDotNet/releases/tag/v18.0.0).

### Changed

- YamlDotNet upgraded from 17.0.1 to 18.0.0,
- Microsoft.NET.Test.Sdk upgraded from 18.4.0 to 18.5.1,
- coverlet tooling upgraded from 10.0.0 to 10.0.1,
- Nginx DocFX image updated from 1.30.0 to 1.31.0.

## [10.1.2] - 2026-04-17

This is a service update that focuses on package dependencies.

## [10.1.1] - 2026-03-25

This is a service update that focuses on package dependencies.

### Changed

- Codebelt.Extensions.Xunit upgraded from 11.0.7 to 11.0.8,
- Cuemon.AspNetCore and related extension packages upgraded from 10.4.0 to 10.5.0,
- coverlet code coverage tools upgraded from 8.0.0 to 8.0.1.

## [10.1.0] - 2026-02-28

This is a minor release that improves minimal API formatter integration, while also tightening option registration behavior across ASP.NET Core formatter setup.

### Added

- `ServiceCollectionExtensions` class in the Codebelt.Extensions.AspNetCore.Text.Yaml namespace was extended with a new method: `AddMinimalYamlOptions`.

### Changed

- `ServiceCollectionExtensions` class in the Codebelt.Extensions.AspNetCore.Text.Yaml.Formatters namespace to use TryConfigure in `AddYamlFormatterOptions`.

### Fixed

- Prevented repeated `IConfigureOptions<TOptions>` registrations when formatter/options extension methods are called multiple times.

## [10.0.3] - 2026-02-20

This is a service update that focuses on package dependencies.

## [10.0.2] - 2026-02-15

This is a service update that focuses on package dependencies.

## [10.0.1] - 2026-01-22

This is a service update that focuses on package dependencies.

## [10.0.0] - 2025-11-13

This is a major release that focuses on adapting the latest `.NET 10` release (LTS) in exchange for current `.NET 8` (LTS).

> To ensure access to current features, improvements, and security updates, and to keep the codebase clean and easy to maintain, we target only the latest long-term (LTS), short-term (STS) and (where applicable) cross-platform .NET versions.

## [9.0.8] - 2025-10-20

This is a service update that focuses on package dependencies.

## [9.0.7] - 2025-09-15

This is a service update that focuses on package dependencies.

## [9.0.6] - 2025-08-16

This is a service update that focuses on package dependencies.

## [9.0.5] - 2025-07-11

This is a service update that focuses on package dependencies.

## [9.0.4] - 2025-06-15

This is a service update that focuses on package dependencies.

## [9.0.3] - 2025-05-24

This is a service update that focuses on package dependencies.

## [9.0.2] - 2025-04-15

This is a service update that focuses on package dependencies.

## [9.0.1] - 2025-01-28

This is a service update that primarily focuses on package dependencies and minor improvements.

## [9.0.0] - 2024-11-13

This major release is first and foremost focused on ironing out any wrinkles that have been introduced with .NET 9 preview releases so the final release is production ready together with the official launch from Microsoft.

### Added

- YamlConverterExtensions class in the Codebelt.Extensions.YamlDotNet.Converters namespace that consist of one extension method for the ICollection{YamlConverter} interface: `AddFailureConverter`
- YamlConverterExtensions class in the Codebelt.Extensions.AspNetCore.Text.Yaml.Converters namespace received a new extension method for the IServiceCollection interface: `AddProblemDetailsConverter`

### Changed

- YamlSerializerOptions class in the Codebelt.Extensions.YamlDotNet namespace to use `camelCase` naming convention instead of `PascalCase` and omit null values by default
- ToYaml method on the ExceptionDescriptorExtensions class in the Codebelt.Extensions.YamlDotNet.Diagnostics namespace to have a signature of `Action{YamlFormatterOptions}` (breaking change)
- YamlConverterFactory class in the Codebelt.Extensions.YamlDotNet namespace to include a `YamlFormatter` parameter in all factory methods (breaking change)
- YamlConverter class in the Codebelt.Extensions.YamlDotNet.Converters namespace to expose a YamlFormatter property (`Formatter`) instead of a YamlFormatterOptions (FormatterOptions) property (breaking change)
- AddHttpExceptionDescriptorConverter method on the YamlConverterExtensions class in the Codebelt.Extensions.AspNetCore.Text.Yaml.Converters namespace to support `Instance` (Uri) and `TraceId` (string)
- AddYamlExceptionResponseFormatter method on the ServiceCollectionExtensions class in the Codebelt.Extensions.AspNetCore.Text.Yaml.Formatters namespace to support `ProblemDetails`

### Fixed

- AddYamlFormattersOptions method on the MvcBuilderExtensions class in the Codebelt.Extensions.AspNetCore.Mvc.Formatters.Text.Yaml namespace to pass setup delegate to AddYamlExceptionResponseFormatter
- AddYamlFormattersOptions method on the MvcCoreBuilderExtensions class in the Codebelt.Extensions.AspNetCore.Mvc.Formatters.Text.Yaml namespace to pass setup delegate to AddYamlExceptionResponseFormatter

## [8.4.0] - 2024-09-20

### Added

ExceptionDescriptorExtensions class in the Codebelt.Extensions.YamlDotNet.Diagnostics namespace that converts an ExceptionDescriptor to YAML

### Changed

- YamlFormatter class in the Codebelt.Extensions.YamlDotNet.Formatters namespace to now supports excluding non-essential properties from serialization
- YamlFormatter class in the Codebelt.Extensions.YamlDotNet.Formatters namespace now provides full control of YAML deserialization using an action delegate factory (IDeserializer, Parser)

## [8.3.2] - 2024-08-04

### Fixed

- YamlFormatter class in the Codebelt.Extensions.YamlDotNet.Formatters namespace to use WithCaseInsensitivePropertyMatching (https://github.com/aaubry/YamlDotNet/discussions/946)
  - Although v16.0.0 of YamlDotNet has breaking changes, this is not reflected in the API from Codebelt.Extensions.YamlDotNet until next major release


## [8.3.0] - 2024-04-09

### Added

- ExceptionConverter class in the Codebelt.Extensions.YamlDotNet.Converters namespace that converts an Exception to YAML
- ExceptionDescriptorConverter class in the Codebelt.Extensions.YamlDotNet.Converters namespace that converts an ExceptionDescriptor to YAML
- YamlConverter class in the Codebelt.Extensions.YamlDotNet.Converters namespace that converts an object to and from YAML (YAML ain't markup language)
- YamlFormatter class in the Codebelt.Extensions.YamlDotNet.Formatters namespace that serializes and deserializes an object, in YAML format
- YamlFormatterOptions class in the Codebelt.Extensions.YamlDotNet.Formatters namespace that provides configuration options for YamlFormatter
- YamlFormatterOptionsExtensions class in the Codebelt.Extensions.YamlDotNet.Formatters namespace that consist of one extension method for the YamlFormatterOptions class: SetPropertyName
- EmitterExtensions class in the Codebelt.Extensions.YamlDotNet namespace that consist of many extension method for the IEmitter interface: WriteStartObject, WriteString, WritePropertyName, WriteValue, WriteEndObject, WriteStartArray, WriteEndArray and WriteObject
- NodeOptions class in the Codebelt.Extensions.YamlDotNet namespace that provides configuration options for EmitterExtensions
- ScalarOptions class in the Codebelt.Extensions.YamlDotNet namespace that provides configuration options for EmitterExtensions
- YamlConverterFactory class in the Codebelt.Extensions.YamlDotNet namespace that provides a factory based way to create and wrap an YamlConverter implementations
- YamlSerializerOptions class in the Codebelt.Extensions.YamlDotNet namespace that provides configuration options for SerializerBuilder and DeserializerBuilder

[11.0.1]: https://github.com/codebeltnet/yamldotnet/compare/v11.0.0...v11.0.1
[11.0.0]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.9...v11.0.0
[10.1.9]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.8...v10.1.9
[10.1.8]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.7...v10.1.8
[10.1.7]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.6...v10.1.7
[10.1.6]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.5...v10.1.6
[10.1.5]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.4...v10.1.5
[10.1.4]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.3...v10.1.4
[10.1.3]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.2...v10.1.3
[10.1.2]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.1...v10.1.2
[10.1.1]: https://github.com/codebeltnet/yamldotnet/compare/v10.1.0...v10.1.1
[10.1.0]: https://github.com/codebeltnet/yamldotnet/compare/v10.0.3...v10.1.0
[10.0.3]: https://github.com/codebeltnet/yamldotnet/compare/v10.0.2...v10.0.3
[10.0.2]: https://github.com/codebeltnet/yamldotnet/compare/v10.0.1...v10.0.2
[10.0.1]: https://github.com/codebeltnet/yamldotnet/compare/v10.0.0...v10.0.1
[10.0.0]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.8...v10.0.0
[9.0.8]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.7...v9.0.8
[9.0.7]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.6...v9.0.7
[9.0.6]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.5...v9.0.6
[9.0.5]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.4...v9.0.5
[9.0.4]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.3...v9.0.4
[9.0.3]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.2...v9.0.3
[9.0.2]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.1...v9.0.2
[9.0.1]: https://github.com/codebeltnet/yamldotnet/compare/v9.0.0...v9.0.1
[9.0.0]: https://github.com/codebeltnet/yamldotnet/releases/tag/v9.0.0
[8.4.0]: https://github.com/codebeltnet/yamldotnet/releases/tag/v8.4.0
[8.3.2]: https://github.com/codebeltnet/yamldotnet/releases/tag/v8.3.2
[8.3.0]: https://github.com/codebeltnet/yamldotnet/releases/tag/v8.3.0
