This document explains how to run _compiled_ code (C code, C++ code, etc.) on OSv

# Compiling Linux applications for OSv
OSv in ABI-compatible with Linux, meaning that it should be able to run (minus any bugs still in OSv...) executable code compiled for Linux, as long as this code does not use a few unsupported features such as fork(). This means that you can compile your existing Linux application with its normal build process, and run the resulting Linux executable on OSv.

There's one snag, though: OSv cannot currently run "normal" (fixed-position) executables, and can only run a relocatable shared-object (a file normally given a ".so" extension). It looks for the main() function in that shared object, and runs it.

Converting a compilation process to produce a shared-object instead of an executable is fairly trivial: All you need to do is to add "**-fPIC**" option to the compilation of each source file (to produce an object file with position-independent code) and to add "**-shared**" to the linking stage, to produce a shared-object instead of an executable. That's it, and you can run the result on OSv (the next section explains how to do that).

By the way, some projects already create ".so"s that can be run in OSv unmodified. For example, the Java runtime (the JVM) is mostly a collection of shared objects, with the "java" executable being a simple main() that calls the right functions from libjvm.so. So to run Java in OSv, all we needed to do is to take unmodified ".so"s (we can take precompiled versions, e.g., from some Linux distribution), and add to it our own simple main which we compiled as explained above (see java/java.cc in OSv's source repository).

# Putting the application into OSv's image and running it

There are many ways of getting your application into OSv. You can upload it with scp, or with a Web application. But here we'll describe a more direct way (that is probably not recommended to anyone but OSv developers) - add the executable to OSv's image during OSv's compilation.

During the build of OSv ("make"), it consults a file bootfs.manifest on which files to copy into the image. For example, we compiled the "Memcached" application to a shared-object memcached.so as described above, and then added it to the built image by adding the following lines to bootfs.manifest:

    /memcached.so: ./tools/memcached/memcached.so
    /libevent-2.0.so.5: /usr/lib64/libevent-2.0.so.5.1.6



# Compiling applications which uses OSv APIs