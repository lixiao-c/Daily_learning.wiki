## 目录
### [mmap简介](##mmap简介)
### [mmap使用](##mmap使用)
### [mmap原理](##mmap原理)


## mmap简介

mmap顾名思义就是将文件映射到内存的函数，通过mmap，便可以在userspace修改文件内容，避免了用户态和内核态的切换。mmap通常和munmap搭配使用，munmap将会接触mmap的映射。但是解除并不意味着写会，如果需要较强的一致性，还需要特殊的同步函数（例如msync，在pm中还可用__mmclflush）。

```
#include <sys/mman.h>
void *mmap(void *addr, size_t length, int prot, int flags,
                 int fd, off_t offset);
int munmap(void *addr, size_t length);
```
## mmap使用
使用mmap之前，首先要获取要映射文件的文件描述符，然后使用mmap进行映射。其中参数addr是使用者想要映射的内存地址，如果没有特殊的内存地址需求，可以为NULL，此时OS会分配一块内存并返回。

映射之后便可以使用mmset或mcopy进行内存操作，此时内存页会被变为脏页，OS会写会到相应文件中，但这种方式不能保证内存中的内容和磁盘内容始终一致。强一致性可以使用msync进行同步。在pm上也可以使用__mm_clflush进行cache line刷新。因为pm设备是挂在内存总线上的，因此cache的刷会就会使pm同步。

在pm上使用mmap的代码参见
[IO_PM_interface_flush.c](https://github.com/lixiao-c/Daily_learning/blob/master/IO_PM_interfaces.c)

## mmap原理
在默认使用mmap时，mmap并不会真的将文件的内容拷贝到内存中，而是等到读取相应内存时，触发缺页中断，才会读取文件。当使用MAP_POPULATE的标志时，mmap则会一开始就将文件内容拷贝到内存中，在读取时就不会有缺页的现象了。

对此，有研究表明使用mmap读取文件的速度并不一定比传统的read快，甚至性能还略有下降。在使用Ext4-DAX的系统中，以4K大小顺序读4G文件，最后花费的时间如下图：
![mmap read对比图](https://github.com/lixiao-c/Daily_learning/blob/master/mmap%26read.PNG)

造成这种情况的原因主要是频繁的用户态与内核态的切换。每次读4k，在使用默认的mmap时，几乎每一次都会缺页，造成用户态和内核态的频繁切换，如果是更细粒度的读，估计这种情况会大大缓解。

在参考文献中的论文中，提出来mmap-ahead的方式，仿照read-ahead进行预取，节省状态切换的时间，不失为一种好的解决办法。
## 参考文献
1. http://www.man7.org/linux/man-pages/man2/mmap.2.html<br>
1. Jungsik Choi, Jiwon Kim, Hwansoo Han,"Efficient Memory Mapped File I/O for In-Memory File Systems"