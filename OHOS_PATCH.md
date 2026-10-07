# FlexColorScheme OHOS compatibility

This fork is based on the complete upstream `flex_color_scheme` 8.4.0 release.
It adds `TargetPlatform.ohos` cases to the four exhaustive platform switches
that otherwise fail to compile with the CPF-Flutter OpenHarmony SDK.

OHOS follows the corresponding Android adaptive values for web behavior,
comfortable visual density, and tooltip sizing. Package APIs and dependencies
remain aligned with upstream 8.4.0.

To update this fork, start from the next upstream release supported by the
project's Flutter SDK, then reapply the OHOS switch cases and review the result
against the full package test suite.
