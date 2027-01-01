# STProbe: Testing Path Traversal in Xiaomi’s SpecialTypesProvider

![STProbe: Testing Path Traversal in Xiaomi’s SpecialTypesProvider](http://vulners.com/static/img/sploithound.png)

## What STProbe is

STProbe is a purpose-built Android application for testing one specific content provider: `com.xiaomi.camera.parallelservice.provider.SpecialTypesProvider`. It generates content URIs containing directory traversal sequences, submits them through the Android `ContentResolver` API, records the results, and writes the findings to external storage.

The tool is designed for controlled, on-device security testing. Its presence does not establish that a Xiaomi device is vulnerable, that the tested provider is reachable by every application, or that any file has been exposed.

## What the tool tests

Each test URI is based on the following authority and path structure:

```text
content://com.xiaomi.camera.parallelservice.provider.SpecialTypesProvider/<test-path>
```

The Java implementation defines separate `QUERYPATHS` and `OPENPATHS` arrays. The query tests call `ContentResolver.query`, while the open tests use the provider through `ContentResolver.open...` operations. The application logs whether each attempt succeeds or fails and captures query-related details such as cursor row and column counts where a cursor is returned.

The checked paths include direct and URL-encoded traversal variants, such as:

```text
processing/../../../../etc/hosts
processing/%2e%2e/%2e%2e/%2e%2e/%2e%2e/etc/hosts
```

These examples test whether the provider resolves a requested path outside the directory it is expected to expose. They do not, by themselves, demonstrate successful exploitation.

## Repository structure

The supplied repository contains four principal files:

- `app/src/com/chai/stprobe/MainActivity.java` — implements URI construction, provider queries, file-opening attempts, logging, and result output.
- `AndroidManifest.xml` — configures the application for APK packaging.
- `build.sh` — compiles and signs the APK with `javac`, `d8`, `aapt2`, and `apksigner`.
- `README.md` — provides repository documentation.

## Building the APK

The provided `build.sh` script performs the build workflow. It locates `android.jar`, compiles the Java source, converts the resulting classes to DEX format, links the Android resources, creates a debug keystore, and signs the output APK.

The resulting artifact is written to:

```text
out/stprobe.apk
```

The script and repository documentation should be consulted for the exact local toolchain requirements before building. The available context does not establish a minimum Android SDK level, JDK release, Android build-tools release, or tested device model.

## Running the probe

After installing the signed APK on an authorized test device, launching `MainActivity` starts the test sequence. The app constructs one URI for each entry in `QUERYPATHS` and `OPENPATHS`, invokes the corresponding `ContentResolver` operation, and records the outcome.

Results are written to a file on external storage. The exact filename and complete path are defined by the Java source but are not included in the supplied excerpt, so they should not be assumed.

## Interpreting the results

A failed attempt means only that the tested URI did not return usable content or could not be opened in that run. A successful attempt may indicate a path-handling weakness, but it still requires validation to determine:

- which file was actually reached;
- whether the provider returned the original target or a different file;
- whether access depends on a specific firmware build or device configuration;
- whether Android permissions or provider declarations restricted access; and
- whether the behavior extends beyond read operations.

The supplied context shows no affected Xiaomi model, firmware version, Android release, or fixed version. It also provides no confirmed proof of concept against a named device build and no evidence of exploitation in the wild.

## Security considerations

STProbe is a diagnostic tool, not evidence of malware or device compromise. Because it writes results to external storage, test output may contain sensitive path or response information. Test devices and result files should therefore remain within the scope of the organization’s authorization and data-handling procedures.

The provider’s defensive behavior should be evaluated by canonicalizing requested paths, rejecting direct and encoded traversal sequences, and confirming that the resolved path remains within the provider’s intended base directory. Access controls and provider permissions are also relevant because a locally installed application must be able to reach the provider for the test to be meaningful. No vendor patch or official mitigation is identified in the supplied material.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=stprobe-testing-path-traversal-in-xiaomi-s-specialtypesprovider-3381b3)

#STProbe #AndroidSecurity #PathTraversal #ContentProvider #MobileSecurity #SecurityTesting