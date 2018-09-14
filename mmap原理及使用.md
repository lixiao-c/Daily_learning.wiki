## 目录
### [mmap简介](##mmap简介)
### [mmap原理](##mmap原理)


## mmap简介

mmap顾名思义就是将文件映射到内存的函数，通过mmap，便可以在userspace修改文件内容，避免了用户态和内核态的切换。mmap通常和munmap搭配使用，munmap将会接触mmap的映射。但是解除并不意味着写会，如果需要较强的一致性，还需要特殊的同步函数（例如msync，在pm中还可用__mmclflush）。

```
#include <sys/mman.h>
void *mmap(void *addr, size_t length, int prot, int flags,
                 int fd, off_t offset);
int munmap(void *addr, size_t length);
```
## mmap原理
