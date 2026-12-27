# android-gpuimage-plus-maven #

- Site URL: <https://maven.wysaid.org/>
- Github URL: <https://github.com/wysaid/android-gpuimage-plus-maven>
- Explore items: <https://maven.wysaid.org/org/wysaid/gpuimage-plus/>

## Description ##

maven repo for [android-gpuimage-plus](https://github.com/wysaid/android-gpuimage-plus)

~~bintray: [https://bintray.com/wangyang/maven/gpuimage-plus](https://bintray.com/wangyang/maven/gpuimage-plus)~~

~~jcenter: [http://jcenter.bintray.com/org/wysaid/gpuimage-plus/](http://jcenter.bintray.com/org/wysaid/gpuimage-plus/)~~

## Usage ##

```gradle

repositories {
    google()
    mavenCentral()
    maven {
        // Use github hosted maven repo for now.
        // Repo url: https://github.com/wysaid/android-gpuimage-plus-maven
        url 'https://maven.wysaid.org/'
    }
}

dependencies {
    // Page size: 4KB (default)
    // Architectures: armeabi-v7a, arm64-v8a, x86, x86_64
    // Full-featured with FFmpeg bundled
    implementation 'org.wysaid:gpuimage-plus:3.2.2'

    // Page size: 16KB
    // Architectures: armeabi-v7a, arm64-v8a, x86, x86_64
    // Full-featured with FFmpeg bundled
    implementation 'org.wysaid:gpuimage-plus:3.2.2-16k'

    // Page size: 4KB (default)
    // Architectures: armeabi-v7a, arm64-v8a, x86, x86_64
    // Image-only version (no video features or FFmpeg)
    implementation 'org.wysaid:gpuimage-plus:3.2.2-min'

    // Page size: 16KB
    // Architectures: armeabi-v7a, arm64-v8a, x86, x86_64
    // Image-only version (no video features or FFmpeg)
    implementation 'org.wysaid:gpuimage-plus:3.2.2-16k-min'
}

```

> **Important:** The `3.1.2-16k` variants were linked with LLD 17 and can fail to load on
> 4KB-page-size devices. Use a current compatible version; for Android 15+ 16KB requirements,
> validate the packaged native libraries and their APK alignment in the consuming app.

> **Consumer compatibility check:** The published `3.2.2-16k-min` AAR was tested in a clean
> ARM64 Android 15 consumer APK on both 4KB- and 16KB-page-size emulators, with 16KB
> compatibility fallback disabled for the latter. Native initialization, direct APK loading
> and image filtering passed. This does not establish physical-device, video or other-ABI runtime coverage.
