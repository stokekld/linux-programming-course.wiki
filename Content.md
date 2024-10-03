
# Content

* Link List, Doubly Linked lists

* Preparing Your System
* GCC
* Preprocessor

### Libraries

* Static libraries
* Shared libraries
* Linking to libraries
* Dynamic linking loader

### Make

* Make and Makefiles
* Large projects

### Debugging

* gdb
* Core Dump Files (Producing, Examining)
* Valgrind
* Address Sanitizer


* System calls
* Return Values and Error Numbers

### Memory Management and Allocation

* Memory Management
* Dynamical Allocation
* Tuning malloc()
* Locking Pages

### Files and Filesystem

* Files, Directories and Devices
* The Virtual File System
* The ext2/ext3 Filesystem
* Journaling Filesystems
* The ext4/ Filesystem

### File I/O

* UNIX File I/O
* Opening and Closing
* Reading, Writing and Seeking
* Positional and Vector I/O
* Standard I/O Library
* Large File Support (LFS)

* Formatted input and output
* The /proc file system

### Advanced File Operations

* Stat Functions
* Directory Functions
* inotify
* Memory Mapping
* flock() and fcntl()
* Making Temporary Files
* Other System Calls



Duplicating File descriptor - dup() system call

### Process

* What is a Process?
* Process Limits
* Process Groups
* The proc Filesystem
* Inter-Process Communication Methods
* Using system() to Create a Process
* Using fork() to Create a Process
* Using exec() to Create a Process
* Using clone()
* Exiting
* Constructors and Destructors
* Waiting
* Daemon Processes


Orphan, Zombie and sleeping Process

### Pipes and Fifos

* Pipes and Inter-Process Communication
* popen() and pclose()
* pipe()
* Named Pipes (FIFOs)
* splice(), vmsplice() and tee()

### Asynchronous I/O

* What is Asynchronous I/O?
* The POSIX Asynchronous I/O API
* Linux Implementation

### Signals

* What are Signals?
* Signals Available
* Dispatching Signals
* Alarms, Pausing and Sleeping
* Setting up a Signal Handler
* Signal Sets
* sigaction()
* Reentrancy and Signal Handlers
* Jumping and Non-Local Returns
* siginfo and sigqueue()
* Real Time Signals


### POSIX Threads

* Multi-threading under Linux
* Basic Program Structure
* Creating and Destroying Threads
* Signals and Threads
* Forking vs. Threading
* Deadlocks and Race Conditions
* Mutex Operations
* Semaphores
* Futexes
* Conditional Operations

### Networking and Sockets

* Networking Layers
* What are Sockets?
* Stream Sockets
* Datagram Sockets
* Raw Sockets
* Byte Ordering
* Socket Address Structures
* Converting IP Addresses
* Host Information
* Service Port Information
* Protocol Information

* Basic Client Sequence
* socket()
* connect()
* close() and shutdown()
* UNIX Client
* Internet Client

* Basic Server Sequence
* bind()
* listen()
* accept()
* UNIX Server
* Internet Server

* write(), read()
* send(), recv()
* sendto(), recvfrom()
* sendmsg(), recvmsg()
* sendfile()
* socketpair()

* Getting and Setting Socket Options
* fcntl()
* ioctl()
* getsockopt() and setsockopt()

* What are netlink Sockets?
* Opening a netlink Socket
* netlink Messages

* Multiplexed and Asynchronous Socket I/O
* select()
* poll()
* pselect() and ppoll()
* epoll
* Signal Driven and Asynchronous I/O
* Concurrent Servers

### Inter Process Communication

* Methods of IPC
* POSIX IPC
* System V IPC
* Understanding the Linux interface facilities
* Semaphores, for managing access to resources
* Using functions like semctl(), semget() , semopt().
* Shared memory, for highly efficient data sharing between programs
* Using functions like shmat(),shmctl(),shmdt(),shmget()
* Messaging, for an easy way of passing data between programs
* Using functions like msgget(),msgctl(),msgrcv(),msgsnd()


## POSIX


### Shared Memory

* What is Shared Memory?
* POSIX Shared Memory
* System V Shared Memory

### Semaphores

* System V Semaphores

### Message Queues

* System V Message Queues

