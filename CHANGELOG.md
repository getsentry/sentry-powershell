# Changelog

## Unreleased

### Dependencies

- Bump Dotnet SDK from v7.1.0 to v7.1.1 ([#165](https://github.com/getsentry/sentry-powershell/pull/165))
  - [changelog](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#711)
  - [diff](https://github.com/getsentry/sentry-dotnet/compare/7.1.0...7.1.1)

## 0.6.0

### Breaking Changes

- This release uses version 7 of the Sentry SDK for .NET. Read its [upgrade notes](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#700) if you set .NET SDK options in `Start-Sentry`.
- `EnableLogs` is removed. `Write-SentryLog` already sent logs without it, so nothing changes for logs. Remove `$_.EnableLogs = $true` from your `Start-Sentry` block, because setting it now fails with "The property 'EnableLogs' cannot be found". If `Start-Sentry` is in a `try` block, or `$ErrorActionPreference` is `Stop`, Sentry doesn't start. To drop logs, use `$_.SetBeforeSendLog([System.Func[Sentry.SentryLog, Sentry.SentryLog]] { $null })`. ([#156](https://github.com/getsentry/sentry-powershell/pull/156))
- `EnableMetrics` is removed. To drop metrics, use `SetBeforeSendMetric` and return `$null`. ([#156](https://github.com/getsentry/sentry-powershell/pull/156))

### Features

- Add support for PowerShell 7.7, which runs on .NET 11. ([#156](https://github.com/getsentry/sentry-powershell/pull/156))

### Dependencies

- Bump Dotnet SDK from v6.10.0 to v7.1.0 ([#148](https://github.com/getsentry/sentry-powershell/pull/148))
  - [changelog](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#710)
  - [diff](https://github.com/getsentry/sentry-dotnet/compare/6.10.0...7.1.0)

## 0.5.0

### Fixes

- Warn instead of silently ignoring `InAppInclude` / `InAppExclude` when a sentry-dotnet bump moves the internal members they are read through ([#144](https://github.com/getsentry/sentry-powershell/pull/144))
- Remove the `SdkComposer` fallback transport in `SynchronousWorker`, which has thrown since the sentry-dotnet 5.1.1 bump. The SDK's own default worker and transport are used instead ([#143](https://github.com/getsentry/sentry-powershell/pull/143))
- Silence CS1701/CS1702 warnings emitted by `Add-Type` when importing the module on PowerShell hosts whose runtime `System.Runtime` version differs from the one `Sentry.dll` was compiled against ([#129](https://github.com/getsentry/sentry-powershell/pull/129))

### Features

- Honor `InAppInclude` / `InAppExclude` options when classifying PowerShell stack frames. Entries are matched against the PowerShell module name (the directory under a `$env:PSModulePath` entry) with prefix-then-dot semantics, mirroring how the .NET SDK matches namespaces. Regex variants (`AddInAppIncludeRegex` / `AddInAppExcludeRegex`) are also supported. The existing default — module frames are not in-app, script frames are — is preserved for modules not matched by any rule. ([#135](https://github.com/getsentry/sentry-powershell/pull/135))
- Add `Add-SentryAttachment` cmdlet that infers a content type from the file extension (including PowerShell-specific extensions like `.ps1`, `.psm1`, `.psd1`) so the Sentry UI can preview attachments as text/JSON instead of falling back to `application/octet-stream` ([#134](https://github.com/getsentry/sentry-powershell/pull/134))
- Add support for .NET 10 / PowerShell 7.6 ([#133](https://github.com/getsentry/sentry-powershell/pull/133))
- Add `Write-SentryLog` cmdlet, a native PowerShell API for sending structured logs (Sentry Logs) ([#131](https://github.com/getsentry/sentry-powershell/pull/131), [#133](https://github.com/getsentry/sentry-powershell/pull/133), [#137](https://github.com/getsentry/sentry-powershell/pull/137))
- Add `Add-SentryEventProcessor` cmdlet for registering a global event processor from a PowerShell script block ([#130](https://github.com/getsentry/sentry-powershell/pull/130))

### Dependencies

- Bump Dotnet SDK from v5.16.1 to v6.10.0 ([#133](https://github.com/getsentry/sentry-powershell/pull/133), [#137](https://github.com/getsentry/sentry-powershell/pull/137))
  - [changelog](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#6100)
  - [diff](https://github.com/getsentry/sentry-dotnet/compare/5.16.1...6.10.0)

## 0.4.0

### Fixes

- Fix PowerShell 7.5.2+ compatibility for SynchronousTransport ([#105](https://github.com/getsentry/sentry-powershell/pull/105))
- Remove workaround for Dotnet SDK issue causing a hang on process exit - automatic flush should work now. ([#85](https://github.com/getsentry/sentry-powershell/pull/85))

### Dependencies

- Bump Dotnet SDK from v5.4.0 to v5.16.1 ([#83](https://github.com/getsentry/sentry-powershell/pull/83), [#89](https://github.com/getsentry/sentry-powershell/pull/89))
  - [changelog](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#5161)
  - [diff](https://github.com/getsentry/sentry-dotnet/compare/5.4.0...5.16.1)

## 0.3.0

### Breaking changes

- Drop support for PowerShell 7.2 and 7.3 ([#71](https://github.com/getsentry/sentry-powershell/pull/71))

### Fixes

- Attachments support regression introduced in v0.2.0 ([#80](https://github.com/getsentry/sentry-powershell/pull/80))
- Diagnostic logs: exceptions didn't have full context ([#81](https://github.com/getsentry/sentry-powershell/pull/81))

### Features

- Add support for PowerShell 7.5 ([#76](https://github.com/getsentry/sentry-powershell/pull/76))

### Dependencies

- Bump Dotnet SDK from v4.13.0 to v5.4.0 ([#71](https://github.com/getsentry/sentry-powershell/pull/71), [#78](https://github.com/getsentry/sentry-powershell/pull/78), [#79](https://github.com/getsentry/sentry-powershell/pull/79))
  - [changelog](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#540)
  - [diff](https://github.com/getsentry/sentry-dotnet/compare/4.13.0...5.4.0)

## 0.2.1

### Fixes

- Capture doesn't work if `-Debug` wasn't set ([#74](https://github.com/getsentry/sentry-powershell/pull/74))
- Don't log debug messages if `-Debug` wasn't set ([#75](https://github.com/getsentry/sentry-powershell/pull/75))

### Dependencies

- Bump Dotnet SDK from v4.12.1 to v4.13.0 ([#69](https://github.com/getsentry/sentry-powershell/pull/69))
  - [changelog](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#4130)
  - [diff](https://github.com/getsentry/sentry-dotnet/compare/4.12.1...4.13.0)

## 0.2.0

### Features

- Send events to Sentry fully synchronously ([#59](https://github.com/SummitHosting/sentry-powershell/pull/59), [#62](https://github.com/SummitHosting/sentry-powershell/pull/62))
- Add StackTrace context to frames coming from inline script/command ([#65](https://github.com/getsentry/sentry-powershell/pull/65))

### Fixes

- StackTrace parsing on Windows PowerShell 5.1 ([#50](https://github.com/getsentry/sentry-powershell/pull/50))
- Fix out of bounds context for short scripts ([#58](https://github.com/getsentry/sentry-powershell/pull/58))
- Windows PowerShell needs both unsafe 4.5.3 and 6.0.0 dll ([#61](https://github.com/getsentry/sentry-powershell/pull/61))

### Dependencies

- Bump Dotnet SDK from v4.4.0 to v4.12.1 ([#47](https://github.com/getsentry/sentry-powershell/pull/47), [#51](https://github.com/getsentry/sentry-powershell/pull/51), [#52](https://github.com/getsentry/sentry-powershell/pull/52), [#53](https://github.com/getsentry/sentry-powershell/pull/53), [#54](https://github.com/getsentry/sentry-powershell/pull/54), [#57](https://github.com/getsentry/sentry-powershell/pull/57))
  - [changelog](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#4121)
  - [diff](https://github.com/getsentry/sentry-dotnet/compare/4.4.0...4.12.1)

## 0.1.0

### Features

- Send events synchronously so they're not lost when the script exits ([#39](https://github.com/getsentry/sentry-powershell/pull/39))

### Fixes

- Transaction sampling ([#38](https://github.com/getsentry/sentry-powershell/pull/41))

### Dependencies

- Bump Dotnet SDK from v4.1.2 to v4.4.0 ([#44](https://github.com/getsentry/sentry-powershell/pull/44), [#45](https://github.com/getsentry/sentry-powershell/pull/45))
  - [changelog](https://github.com/getsentry/sentry-dotnet/blob/main/CHANGELOG.md#440)
  - [diff](https://github.com/getsentry/sentry-dotnet/compare/4.1.2...4.4.0)

## 0.0.2

### Various fixes & improvements

- add changelog (c5bcf218) by @vaind
- chore: use env file to change craft log level (4431f857) by @vaind
- chore: change craft log level to trace (77ffea0c) by @vaind
- docs: add sentry psgallery link (bd550ba5) by @vaind
- fixup psd links (9b04cf8a) by @vaind

## 0.0.1

Initial manual release of the PowerShell Sentry SDK.
