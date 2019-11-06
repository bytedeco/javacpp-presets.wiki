Introduction
------------
Native binaries are inherently large in size, and we need to use a different set of libraries for each supported platform. However, if your application does not depend on all these libraries or does not need to support all these platforms, there are a few ways to reduce easily the number of dependencies, apart from manually excluding artifacts one by one or removing files from uber JARs.


Include binaries only for one or more platforms
-----------------------------------------------
For applications depending on artifacts with names ending with `-platform`, to limit dependencies to a single platform, set the `javacpp.platform` system property of Maven to the desired platform, for example:
```bash
mvn -Djavacpp.platform=linux-x86_64 ...
```

To include binaries for 2 or more platforms, we can rely on a different set of profiles, but always starting by setting the `javacpp.platform.custom` system property to reset the default one from `javacpp.platform`. For example, in the case of the host platform, Linux, and Windows, we can use commands starting with:
```bash
mvn -Djavacpp.platform.custom -Djavacpp.platform.host -Djavacpp.platform.linux-x86_64 -Djavacpp.platform.windows-x86_64 ...
```

**Note**: This works only with Maven. It does not work with Gradle, sbt, or any other build system.


Including binaries only for mobile platforms
--------------------------------------------
Mobile platforms (Android and iOS) typically rely on Gradle for their build systems, so the trick mentionned above does not work. However, since the artifacts that are useful to a given mobile application are determined at build time, we can directly specify only the desired artifacts in the build file--without relying on any `-platform` artifacts. For example, to include only binaries useful for FFmpeg on ARM64 and x86_64 platforms, we can use entries such as the following inside the `dependencies { }` block of the `app/build.gradle` file:

```groovy
implementation group: 'org.bytedeco', name: 'ffmpeg', version: '4.2.1-1.5.2'
implementation group: 'org.bytedeco', name: 'ffmpeg', version: '4.2.1-1.5.2', classifier: 'android-arm64'
implementation group: 'org.bytedeco', name: 'ffmpeg', version: '4.2.1-1.5.2', classifier: 'android-x86_64'
```


Excluding all binaries via `-platform` artifacts
------------------------------------------------
On the other hand, to remove all dependencies related to a given library for all platforms, the mechanisms already in place for the `pom.xml` file are most efficient. For example, if the application uses JavaCV but without anything related to OpenCV, we can add a dependency such as the following to avoid all of its large artifacts:
```xml
    <dependency>
        <groupId>org.bytedeco</groupId>
        <artifactId>javacv-platform</artifactId>
        <version>1.5.2</version>
        <exclusions>
            <exclusion>
                <groupId>org.bytedeco</groupId>
                <artifactId>opencv-platform</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
```

**Note**: This works the same with similar features in Gradle, sbt, and other build systems. We can use this method, and then readd only the desired artifacts in the way mentionned above in the previous section.


---
For additional assistance, please feel free to post your questions on [the mailing list](http://groups.google.com/group/javacpp-project) or [open new issues](https://github.com/bytedeco/javacpp-presets/issues) on GitHub.
