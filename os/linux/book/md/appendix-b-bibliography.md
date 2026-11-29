<!-- Source: Linux System Programming, 2nd ed. (Robert Love, O'Reilly 2013) - PDF pages 433-436 -->

#### **APPENDIX B**
## **Bibliography**

This bibliography presents recommended reading related to system programming,
broken down into four subcategories. None of these works are required reading. Instead,
they represent my take on the top books on the given subject matter. If you find yourself
pining for more information on the topics discussed here, these are my favorites.

Some of these books address material with which this book assumes the reader is already
conversant, such as the C programming language. Other texts included make great
supplements to this book, such as the works covering _gdb_, Git, or operating system
design. Whatever the case, I recommend them all. Of course, these lists are certainly
not exhaustive—please do explore other resources.
### **Books on the C Programming Language**

These books document the C programming language, the lingua franca of system pro‐
gramming. If you do not code C as well as you speak your native tongue, one or more
of the following works (coupled with a lot of practice!) ought to help you in that direc‐
tion. If nothing else, the first title—universally known as _K&R_ —is a treat to read. Its
brevity reveals the simplicity of C.

The C Programming Language, 2nd ed. Brian Kernighan and Dennis Ritchie. Prentice

Hall, 1988. This book, written by the author of the C programming language and
his then coworker, is the bible of C programming.

[C in a Nutshell. Peter Prinz and Tony Crawford. O’Reilly Media, 2005. A great book](http://oreil.ly/C_Nutshell)

covering both the C language and the standard C library.

[C Pocket Reference. Peter Prinz and Ulla Kirch-Prinz. Translated by Tony Crawford.](http://oreil.ly/C_PocketRef)

O’Reilly Media, 2002. A concise reference to the C language, handily updated for
ANSI C99.

**407**

Expert C Programming. Peter van der Linden. Prentice Hall, 1994. A wonderful dis‐

cussion of lesser-known aspects of the C programming language, elucidated with
an amazing wit and sense of humor. This book is rife with non sequiturs and jokes.

C Programming FAQs: Frequently Asked Questions, 2nd ed. Steve Summit. Addison
Wesley, 1995. This beast of a book contains more than 400 frequently asked ques‐
tions (with answers) on the C programming language. Many of the FAQs beg
obvious answers in the eyes of C masters, but some of the weightier questions and
answers should impress even the most erudite of C programmers. Note there is an
online version that has likely been more recently updated.
### **Books on Linux Programming**

The following texts cover Linux programming, including discussions of topics not cov‐
ered in this book and Linux programming tools.

Unix Network Programming, Volume 1: The Sockets Networking API. W. Richard Ste‐

vens et al. Addison-Wesley, 2003. The definitive tome on the socket API; unfortu‐
nately not specific to Linux, but fortunately recently updated for IPv6.

UNIX Network Programming, Volume 2: Interprocess Communications. W. Richard

Stevens. Prentice Hall, 1998. An excellent discussion of interprocess communica‐
tion (IPC).

[PThreads Programming. Bradford Nichols et al. O’Reilly Media, 1996. A deeper refer‐](http://shop.oreilly.com/product/9781565921153.do)

ence to the POSIX threading API, Pthreads, supplementing this book.

[Managing Projects with GNU Make. Robert Mecklenburg. O’Reilly Media, 2004. An](http://shop.oreilly.com/product/9780596006105.do)

excellent treatment on GNU Make, the classic tool for building software projects
on Linux.

[Version Control with Subversion. Ben Collins-Sussman et al. O’Reilly Media, 2004. A](http://shop.oreilly.com/product/9780596004484.do)

comprehensive take on Subversion, the successor of CVS for revision control and
source code management on Unix systems, by three of Subversion’s own authors.

[Version Control with Git. Jon Loeliger et al. O’Reilly Media, 2012. A excellent intro‐](http://shop.oreilly.com/product/0636920022862.do)

duction to Git, the sometimes confusing but always powerful distributed revision
control system.

[GDB Pocket Reference. Arnold Robbins. O’Reilly Media, 2005. A handy pocket guide](http://shop.oreilly.com/product/9780596100278.do)

to _gdb_, Linux’s debugger.

[Linux in a Nutshell. Ellen Siever et al. O’Reilly Media, 2009. A whirlwind reference to](http://shop.oreilly.com/product/9780596154493.do)

all things Linux, including many of the tools comprising Linux’s development
environment.

### **Books on the Linux Kernel**

The two titles listed here cover the Linux kernel. Reasons for investigating this topic are
threefold. First, the kernel provides the system call interface to user space and is thus
the core of system programming. Second, the behaviors and idiosyncrasies of a kernel
shed light on its interactions with the applications it runs. Finally, the Linux kernel is a
wonderful chunk of code, and these books are fun.

Linux Kernel Development. Robert Love. Addison-Wesley, 2010. My own effort in this

category is ideally suited to system programmers who want to know about the
design and implementation of the Linux kernel. Not an API reference, this book
offers a great discussion of the algorithms used and decisions made by the Linux
kernel.

[Linux Device Drivers. Jonathan Corbet et al. O’Reilly Media, 2005. This is a great guide](http://shop.oreilly.com/product/9780596005900.do)

to writing device drivers for the Linux kernel, with excellent API references. Al‐
though aimed at device drivers, the discussions will benefit programmers of any
persuasion, including system programmers merely seeking more insight into the
machinations of the Linux kernel. A great complement to my own Linux kernel
book.
### **Books on Operating System Design**

These two works, not specific to Linux, address operating system design in the abstract.
As I’ve stressed in this book, a strong understanding of the system on which you develop
can only improve your output.

Operating System Concepts. Abraham Silberschatz et al. Prentice Hall, 2012. An excel‐

lent introduction to operating systems, their history, and their underlying algo‐
rithms. Includes an excellent set of case studies.

UNIX Systems for Modern Architectures. Curt Schimmel. Addison-Wesley, 1994. This

book, less on Unix than modern processor and cache architectures, is an excellent
introduction to how operating systems cope with the complexities of modern sys‐
tems. Although growing a bit dated, I still highly recommend it.
