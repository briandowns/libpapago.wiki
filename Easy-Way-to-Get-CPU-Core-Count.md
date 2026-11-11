Helper function to be used when setting thread count in config.

```c
#include <unistd.h>

#if defined(__APPLE__) || defined(__FreeBSD__)
#include <sys/types.h>
#include <sys/sysctl.h>
#endif

int
cpu_count(void)
{
#if defined(__APPLE__) || defined(__FreeBSD__)
    int mib[2] = { CTL_HW, HW_NCPU };
    int ncpu = 0;
    size_t len = sizeof(ncpu);
    if (sysctl(mib, 2, &ncpu, &len, NULL, 0) == -1 || ncpu < 1) {
        return 1;
    }
    return ncpu;
#else // Linux and other POSIX
    long n = sysconf(_SC_NPROCESSORS_ONLN);
    return n < 1 ? 1 : (int)n;
#endif
}
```