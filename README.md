[![Release](https://jitpack.io/v/umjammer/vavi-nio-file-adb.svg)](https://jitpack.io/#umjammer/vavi-nio-file-adb)
[![Java CI](https://github.com/umjammer/vavi-nio-file-adb/actions/workflows/maven.yml/badge.svg)](https://github.com/umjammer/vavi-nio-file-adb/actions/workflows/maven.yml)
[![CodeQL](https://github.com/umjammer/vavi-nio-file-adb/actions/workflows/codeql.yml/badge.svg)](https://github.com/umjammer/vavi-nio-file-adb/actions/workflows/codeql.yml)
![Java](https://img.shields.io/badge/Java-17-b07219)

# vavi-nio-file-adb

<img src="https://github.com/umjammer/vavi-nio-file-adb/assets/493908/869f4bc6-95e1-42a9-907e-6ee01445b52c" width="200" alt="android_debug_bridge" /><sub><a href="https://androidcommunity.com/how-to-getting-adb-on-your-pc-without-installing-full-android-sdk-20180307/">© Android Community</a></sub>

mount the android world!

## Status

| fs         | list | upload | download | copy | move | rm | mkdir | cache | watch | library                                                          |
|------------|------|--------|----------|------|------|----|-------|-------|-------|------------------------------------------------------------------|
| adb        | ✅   | ✅    | ✅       |    |   |  |    | ✅   |       | [jadb](https://github.com/umjammer/jadb/)                        |
| adb (fuse) | ✅   | ✅    | ✅       |    |   |  |    | ✅   |       | [vavi-net-fuse](https://github.com/umjammer/vavi-apps-fuse/tree/master/vavi-net-fuse) |

## Install

 * [maven](https://jitpack.io/#umjammer/vavi-nio-file-adb)

## Usage

```shell
 $ (
 >  export JAVA_HOME=`/usr/libexec/java_home -v 17`; \
 >  ${ANDROID_SDK}/platform-tools/adb start-server; \
 >  cd ${PROJECT_DIR}; \
 >  mvn -o -P run test-compile antrun:run -Dmaven.test.skip=true -DmountPoint=${MOUNT_POINT}
 > )
```

## TODO

 * integration test
 * make other functions using shell commands?
 * ~~SyncTransport#readChunk is too slow, threading?~~ because of [#4782263](https://github.com/umjammer/jadb/commit/4782263f0cbd78bff12546ffee86e7f63dddf5a9)
 * symbolic link

## References

 * adb
   * https://github.com/cstyan/adbDocumentation
   * https://github.com/vidstige/jadb 🎯
   * https://nosix.hatenablog.com/entry/2016/09/24/173052
   * https://github.com/zach-klippenstein/adbfs
   * https://github.com/spion/adbfs-rootless
 * file transferring
   * Device File Explorer on Android Studio
   * [Android File Transfer](https://www.android.com/filetransfer/)
 * mtp
   * https://github.com/pranav-prakash/jmtpfs
 * sdcard image ~~is qcow2~~
   * ~~[libvirt](https://libvirt.org/) ... too much? needs server?~~ → [vavi-nio-file-qcow](https://github.com/umjammer/vavi-nio-file-qcow)
   * fat32?
     * other storages are yaffs (Yet Another Flash File System)
