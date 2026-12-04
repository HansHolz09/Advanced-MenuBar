# ProGuard

Advanced Menubar ships its ProGuard rules in `META-INF/proguard/advanced-menubar-core.pro`. They
keep the JNI callback classes. Without them, ProGuard may rename or remove those classes, causing
native menu functionality to fail in the packaged application.

## Nucleus

Nucleus can apply the ProGuard rules that libraries bundle. Turn this on in the release ProGuard
settings; no library-specific rules are needed then:

```kotlin
nucleus.application {
    buildTypes.release.proguard {
        consumerRules = true
    }
}
```

## Compose Desktop

The Compose Desktop Gradle plugin does not load ProGuard configuration bundled with libraries. When
ProGuard is enabled for release builds, add these rules manually to your application's ProGuard
file (for example, `src/main/compose-desktop.pro`):

```proguard
-keep class dev.hansholz.advancedmenubar.NativeMenuBridge { *; }
-keep class dev.hansholz.advancedmenubar.NativeTextContextMenuBridge { *; }
```

Make sure the file is included in the Compose Desktop configuration:

```kotlin
compose.desktop {
    application {
        buildTypes.release.proguard {
            configurationFiles.from(project.file("src/main/compose-desktop.pro"))
        }
    }
}
```

## GraalVM Native Image

Advanced Menubar artifacts include the JNI reachability metadata, Compose resources, and native
macOS libraries required for GraalVM Native Image. No library-specific reflection or resource
configuration is needed. Native macOS executables must be built on macOS.

The Tao sample demonstrates the Nucleus/GraalVM setup.
