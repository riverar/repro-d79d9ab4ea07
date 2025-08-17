# MinVersion Revision Targeting Example

Sample project demonstrating how to use `AppxAddDefaultTargetDeviceFamilyItem` to override automatic generation of `TargetDeviceFamily` entries in AppxManifest files, enabling precise targeting of OS revision numbers.

## Problem

By default, `TargetDeviceFamily` entries in `Package.appxmanifest` are overwritten at package time:

- `MinVersion` gets tied to project's `$(TargetPlatformMinVersion)`
- `MaxVersionTested` gets tied to project's `$(TargetPlatformVersion)`

This means manual entries in `Package.appxmanifest` are typically ignored.

## Solution

Set `AppxAddDefaultTargetDeviceFamilyItem` to `false` in your project file, then your values will pass through untouched.

**Project file:**
```xml
<PropertyGroup>
  <AppxAddDefaultTargetDeviceFamilyItem>false</AppxAddDefaultTargetDeviceFamilyItem>
</PropertyGroup>
```

**Package.appxmanifest:**
```xml
<TargetDeviceFamily Name="Windows.Desktop" 
                    MinVersion="10.0.26200.5752" 
                    MaxVersionTested="10.0.26200.5752" />
```
