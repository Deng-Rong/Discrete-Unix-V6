Unix V6++ is an educational operating system developed and maintained by the Operating Systems Group in the Department of Computer Science and Engineering at Tongji University. For over a decade, it has served as a stable and reliable experimental platform for the department’s courses on "Operating Systems" and "Operating System Course Design." By faithfully porting the classic Unix V6 kernel to the 80386 architecture—preserving the design philosophy and implementation techniques of every original module—it provides an invaluable engineering resource for students to master operating system principles and learn system-level implementation skills.

A limitation of the original Unix V6++ system is its use of contiguous memory management, which precludes experiments involving paged memory management. To enable students to explore modern memory management techniques—such as shared memory, `mmap`, and copy-on-write (COW)—the "Discrete Unix V6" project was developed. It builds upon the Unix V6++ foundation by introducing paged memory management while retaining the design philosophy of all other original Unix V6 modules. Key features include:
. Support for allocating non-contiguous physical page frames to adjacent logical pages within the same logical segment.
. Retention of the existing process image location during expansion or contraction.
. Implementation of the `fork` system call using copy-on-write (COW) technology.
. Support for paging-based swapping.
This platform allows students to conduct experiments on shared memory, `mmap`, COW, and virtual memory, laying a solid foundation for exploring core technologies in modern operating systems.

Both Unix V6++ and Discrete Unix V6 run on the Bochs or QEMU virtual machines, functioning as complete Unix systems on the 80386 architecture. They include a bootloader, a kernel, a standard C library, and a shell, along with common Unix utilities such as `cat`, `ls`, `echo`, and `date`.

The platform allows users to modify the kernel and develop new applications. Notably, Discrete Unix V6 evolved from Unix V6++ and represents the collective ingenuity of students from the Department of Computer Science and Engineering and the Guohao Honors College (classes of 2022 and 2023).
. The 2022 cohort, represented by outstanding students Xu Hong, Jiang Mingyang, Zhou Zi'ang, Xu Zhiming, Xi Ruihao, and Ding Zi'ang. They performed a "discretization" of the Unix V6++ kernel to develop a system prototype for the "Discrete Unix V6" system.
. Students from the Class of 2023—notably Lu Yifan and Li Bingzhou—designed and implemented a history buffer and scroll-back feature for the TTY terminal. This functionality overcomes the TTY display memory capacity limitations, allowing users to review past output by using the Page Up/Page Down keys or the mouse scroll wheel, thereby facilitating the system development process.

Finally, a special acknowledgment goes to Li Bingzhou. While assisting the course team in organizing the project source code and addressing system flaws, he designed and implemented a near-perfect page-swapping system for a pure paged memory architecture. When the system faces insufficient memory—preventing a running process from acquiring the necessary physical page frames—this mechanism swaps out the entire image of another process, writing it asynchronously to the disk swap area. This approach effectively reduces the overhead associated with process image switching during swap operations.


Unix V6++是同济大学计算机系操作系统组研发、维护的教学用操作系统。十余年来，为本系《操作系统》，《操作系统课程设计》提供稳定可靠的实验支撑环境。该系统在80386平台上高保真移植经典内核Unix V6，忠于原系统所有模块设计理念与实现技巧，是学生掌握操作系统原理、学习系统实现技巧，不可多得的工程教学素材。

美中不足的是Unix V6++系统使用连续存储管理方式，无法开展基于页式存储管理技术的内核实验。为了给同学们提供探索共享内存、mmap、写时复制，等等现代内存管理技术的实验环境，项目Discrete Unix V6离散化Unix V6++系统，在完整保留Unix V6其余模块设计理念的前提下，为探索现代页式存储管理技术提供实验基座，包括：
. 允许为属于同一个逻辑段的相邻逻辑页面分配不相邻的物理页框。
. 进程图像扩展、收缩时，原进程图像不动。
. 基于COW技术实现fork系统调用。
. 页式对换技术。
基于该平台，可以指导学生展开针对共享内存、mmap、COW和虚拟内存的相关实验，为探索现代操作系统核心技术打基础。

Unix V6++ 和 Discrete Unix V6系统跑在Bochs虚拟机、QEMU虚拟机上，是运行在80386平台的完整Unix系统。包括引导程序boot，内核kernel，标准C函数库、用户界面shell，提供cat、ls、echo、date。。。常用Unix工具。平台支持用户改动内核、新建应用程序。最典型的，Discrete Unix V6脱胎于Unix V6++，是凝结2022、2023计算机系、国豪学院全体同学智慧结晶的优秀作品。

. 2022级 以徐宏，蒋明阳，周子昂，徐志铭，奚睿豪，丁子昂为代表的优秀学子。他们离散化了Unix V6++内核，为Discrete Unix V6系统打造系统原型。

. 2023级 以陆亦凡、李秉洲为代表，同学们为tty终端设计实现历史缓冲区与滚屏回溯功能。该特性突破tty显存容量限制，利用按键pgup/pgdn和鼠标滚轮滚屏回看历史显示信息，为系统开发过程提供便利。 

最后，特别鸣谢李秉洲同学。在配合课程组整理项目源代码、修改系统瑕疵的过程中，该同学为纯页式存储器设计实现了一个近乎完美的页式对换系统。该系统在内存不足，现运行进程无法获得足够物理页框时，整体换出其它进程图像，将其异步写入盘交换区，减小交换操作产生的进程图像切换开销。
