OSv is **mostly** implements Linux's ABI. This means that most unmodified executable code compiled for Linux can be run in OSv. However, there are a few areas where OSv is known to be imperfectly compatible with Linux, and we will list these cases here. 

# Processes
OSv supports only a single process. Therefore, **fork()**, **vfork()** and **clone()** are not supported (their use in an executable will cause a crash because of a missing symbol).

Moreover, in OSv there is no isolation between the single process and the kernel - we do not track which memory, and which resources (threads, mutexes, etc.) belong to the process and which to the kernel. So exec() in an attempt to switch only the process but not the kernel, is not supported. So all exec() variants - **execl()**, **execlp()**, **execle()**, **execv()**, **execvp()**, **execvpe()**, and **execve()** - are not supported.

# Users
# Signals