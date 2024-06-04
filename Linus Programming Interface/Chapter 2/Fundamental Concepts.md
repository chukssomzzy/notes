# Core Operating System
*Kernel*: This is a central software that manages and allocates computer resources (i.e, the CPU, RAM and devices). 

The operating system consist of the kernel managing system resources and all the accompanying standard software tools such as command line interpreter, graphical user interface, file utilities and editors. 

## Task performed by the kernel 

- *Process Scheduling*: A computer has one or more central processing units (CPUs), which execute the program instructions. Like other UNIX like operating system, Linux is a preemptive multitasking operating system. Multitasking meaning that multiple program can reside in memory and each may receive use of CPU. Preemptive meaning that the law governing which program get use of the CPU and for how long is determined by the kernel process scheduler not the process themselves. 
- _Memory Management_: Linux employs virtual memory hence process are isolated from each other and only the part of the program that is in use is kept in memory hence allowing more process to be in memory and access the CPU. 
- Provision of a file system: The kernel provides a file system on disk, allowing files to be created, retrieved, updated, detected and so on.
- Creation and Termination of processes: A kernel can load a program into memory allocating it resources (i.e. memory, CPU and access to files) and when the process terminates it frees the resources allocated for use by subsequent programs. 
- _Access to devices_: The kernel provides a simple and standardizes interface for program to access devices connected to the computer while arbitrating connection by multiple process. 
- _Networking_: The kernel transmits and receives network messages (packets) on behalf of user processes. This task includes routing of network packets to the target system. 
- _Provision of a system calls API_: Processes can request the kernel to perform a specific task by using the kernel entry point known as system calls. 

## Kernel mode and User Mode 
Modern processor architecture allows processor to operate in at least two different mode. Virtual Memory spaces can be marked as kernel space and user space and when a processor is operating in user space access to kernel space is prohibited. While running in kernel space, CPU can access both spaces.
Some kernel operations can only be performed while the system is in kernel space, example includes: the halt instruction to stop the system, access of the memory management hardware and initiating device I/O operations. 
## Process Vs Kernel views of the system

A process runs many things asynchronously, but it doesn't know when it would have access to CPU, or where it is located in RAM or where the files connected to it are allocated on disk, or by itself communicate with a device. A process by itself cannot stop it own execution, A process can not create another process by itself, A process is isolated from each other cannot communicate with each other by itself. 
In contract a kernel knows where every single file is located in memory, which process would be executed next and when it would be executed. 

## The Shell 
A shell is a special purpose program that reads command typed by users and execute a program in response to the command. 
### Types of Shell 
1. Bourne Shell (sh)
2. C shell written at Berkeley
3. Korn shell (ksh) written at AT&T
4. Bourne again shell (bash)

## Users and Groups

### Users 
Every user of the Linux system has a unique username and a numeric UID which is usually on a line of the password file `/etc/passwd`; and might include the following additional information: Group ID, Home Directory, Login shell. 

### Groups 
It important to organize users into groups if they are working on the same project, all share the same set of files. Each group is identified by a single line in the system group file `/etc/group` and includes group name, group ID and user list. 

### Superuser
The superuser has special privilege which allows it to bypass every (permissions) on the system and has a UID of 0 and login name of root. 

## Single Directory Hierarchy, Directory, Links and Files 

The Kernel maintains a single hierarchy directory structure to organize all files in the system. Unlike Microsoft Windows where each disk device has it own directory hierarchy. 

### File types 
On Linux every file is marked with a type, one of this file is marked with a type regular file to indicate plain text. Some other types include devices, pipe, sockets, directory and symbolic link. 

> The term file is used to denote a file of any type not just a regular file. 

## Directory and Links 
A directory is a special file whose content correspond to a table of filename with corresponding references to the file. 
> The filename plus reference association is called a link, also files might have multiple link hence multiple filename in the same or different directory 

Every directory must have two links, which is a link to itself `.` and a link to it parent `..` 

## Symbolic Links 
A symbolic like has a filename + pointer reference in a directory, but the file pointer reference contains a string that names another file.
> Often, hard link and soft link are used as synonyms for normal and symbolic links.

## Filenames on UNIX 
may be up to 255 character and may contain any character except `/`, `\0`. But it better to uses names in the portable character set `[_.-1-9a-zA-Z]` to avoid escaping because of shell special meaning.

## Path name 

A path name is a series of filenames separated by `/`, optionally starting with a '/' (absolute path) and the filename may identify any type of file. 

## CWD 
The current working directory is the location of a process program in the single directory hierarchy in UNIX operating system. 
A login shell has it CWD set as the home directory of the password file entry for the logged-in user initially. 

## File Ownership And Permission 

Each file usually have a user and group ID associated with it. The ownership of the file is usually determined by right available to users of the file. 
There categories of file ownership: the owner of the file (user ID), users in group associated with the group ID of the file, the others users of the system. Each category of ownership have three bits that represents the read, write and execute making 9 bits. 

## File I/O model 
UNIX file I/O is universe in the sense that the same system calls like `read()`, `write()`, `close()` are used on any file type including devices. The kernel translates the application's I/O request into appropriate File-system or device driver operations that performs I/O on the target file or devices.
> UNIX has no end of file character, the end of file character is detected by a read that returns no data. 

## File Descriptor
A I/O system call refer to open file using a file Descriptor, a small non-negative number. The file Descriptor is gotten from a call to open with the Path name of the file to open. Each process inherit three open file descriptors on start: 0 (standard input), 1 (standard output), 2 (standard error). 

## Filters
refers to program that reads it input from standard input perform some transformation on that input and output the result to standard out example cat, `grep`, `tr`, `sed`, `awk`. 

## Command Line Arguments 
Programs can access the word passed together with it in the command line. 

```C 
int main(int argc, char *argc[])
```


## Processes 
When a program is executed the kernel loads the program into virtual memory, setup process variables and kernel bookkeeping data structures to represent the process information such as (Process ID, termination status, user ID, group ID). 
> From the kernel perspective, a process is an entity within which the kernel must share various resources of the computer.

## Process Memory Layout 
1. Text: The instructions of the program 
2. Data: Static variables used by the process
3. Heap: An area in memory from which a process can dynamically allocate extra memory. 
4. Stack: A region of memory that grows and shrink as functions are called and returned, is used to allocate memory for local variables. 

## Process Creation and Program Execution

A process creates a copy of itself with the `fork()` system call. The process that calls fork is the parent process, while the new process created is the child process. The new process created has the parent text, data, heap and stack copied into a new virtual memory for the child process at the time of `fork()` system call and modification to the new virtual memory is independent of the parent. 

In other for another program to be started by a process, the process has to create a child process by a system call then exec the program, which replaces the text, data, heap and stack of the process in execution.

## Process ID and Parent Process ID 
Every process has a unique integer process ID `PID` and a parent process ID `PPID` that identifies the process that requested the kernel to create the process. 

## Process Termination and Termination Status 
A process can terminate in two ways: 
1. By call the `_exit()` system call to request it termination and the integer passed determines it termination status. This means the process defined it termination status zero (succeeded) and nonzero (failed). 
2. This happens when a process is terminated by a signal and the termination status depends on the type of signal that terminated the process User and Group ID 
Each process has a number of associates group IDs and user IDs example includes: 
1. _Real User ID and Real Group ID_: This credential is inherited from the parent process of the process a login shell inherit them from the system password file. 
2. _Effective User ID and Effective Group ID_: This credential is effectively the same with the above, but it used in determining the permissions of a process when accessing protected system resources such as files and interprocess communication objects. Changing of the cred allows the process assume privilege of another user or group. 
3. Supplementary Group ID: this credential identifies additional groups a process belong, and it used for permission like the above, also inherited from parent process why the login inherit them from the system group file. 
## Privilege Process 
A privileged process is one that has an effective user ID of 0 (superuser) hence bypass or restrictions put by the kernel while a non privilege is one run with a non zero effective user ID and must abide by kernel rules. 
> A process can be privileged by been executed by a privileged user or by set-user-ID mechanism if the program file user ID is 0 (superuser).

## Capabilities 
#Capability are operations performed by a privileged user, where each operation is a capability and can be granted to a non-privileged user or process. This allows a specific user access to some capability, but not all. 
> Capability names start with `CAP_` example would be `CAP_KILL`

## #INIT Process 
The init process is created by the kernel on system start and is usually located in `/sbin/init`. The init process is the parent of all processes, hence all process are forked by init or descendants of init, hence reaps ownership of a child process with dead parent. 

> The init process cannot be killed, not even by the superuser. 

## #Daemon Process 
This is a special purpose process that is created and managed by the system like any other process but differ by the following: 
1. It long-lived and usually started at boot time and stop at shut down. 
2. It runs in the background, hence has no controlling terminal from which it can read and write inputs. 

## Environment List
This is a set of environmental variables maintained by a process in the user space memory. When ever a child process is `fork()` it inherits a copy of the parent environmental variable and when a new program is exec the environmental variable isn't changed unless a new set of environment list is specified.
## Resource Limit 
Every process consumes system resources like open files, memory, CPU time, Interprocess Communication Object etc. A process can increase and decrease it soft limit but can only reduce it hard limit, unless it has  `CAP_SYS_RESOURCE` capability.  

## Memory Mappings 
`mmap()`system call tell the kernel to create a new mapping in the calling process virtual address space. A mapping may either be a file mapping which allows the content of a file be mapped to a region of memory in the process and can be accessed by bytes operations, another is anonymous mapping which does not have corresponding file, but the bit in the mapping are cleared. 
Memory mapping are used in initialization of a process text segment, allocation of a new zero filled memory, file I/O and interprocess communication.

## Static and Shared Library 

An object library contains compiled object code of logically related set of functions that are used by an application program. Placing of functions in reusable of library to ease Creation and maintainable of the function.

### Static & Shared Library

1. _Static Library_: A static library is a structured bundle of compiled object module. A program that uses a static library module must provide the library during linking of the program into executable. Some problems encountered with static library includes duplication of module in different process, update of module in static file require relinking of depending program. 
2. _Shared Library_: Shared Library solves the problem of static library by ensuring that only a single copy of the object library exist in memory. When shared Library is used the record of the shared Library is placed into the executable which would be resolved at run time, This also solve the problem of static library that requires relinking.
## Interprocess Communication and Synchronization 

An operating system includes multiple processes that must cooperate to achieve a task. In other, for this process to cooperate they need to communicate and synchronize with each other. Linux provides mechanism for process to communicate and synchronize with each other 
1. Signals (Synchronization and communication)
2. Pipes (communication)
3. Sockets (Communication)
4. File Locking (Synchronize communication)
5. Message Queues (Communication)
6. Semaphore (Synchronization)
7. Shared Memory (Communication)

## Signal 
This is a software interrupt aka soft interrupt, used to tell a running process that an exceptional condition has occurred and different types of signal are used to identify different exceptional conditions. Signal names usually start with SIG***. 
A signal is sent by the kernel by other process or by the process itself, example includes: 
1. The user type the interrupt character (usually control-C) on the keyboard. 
2. One of the process child has terminated.
3. A timer (alarm clock) set by the process expired 
4. The process attempted to access an invalid memory address. 
What the process do when it receives a signal 
1. Ignore 
2. Handle with an interrupt service handler attached for the signal 
3. The process is killed `SIGKILL`
4. It is suspended to be resumed by the receipt of the signal. 

A signal handler is a programmer defined function that is automatically invoked when a signal is received. 

## Threads 
A thread is a single unit of execution within a process, a thread in a process shares the same data area and heap segments. Hence, process can share the same global variable, consequently data sharing and synchronization is easy to implement in cooperative threads. 

## Process Groups and Shell Job Control 

The shell creates a new process to execute any program on the shell terminal. 

```bash 
ls -l | sort -k5n | less 
```

Each of the program in command above have process group identifier which is the same as the process identifier of one of the program in the command which allows all the program in the process group controlled by a signal at once and be controlled by the job control shell. 

## Session, Controlling Terminals and Controlling process

A Session is a collection of process groups (jobs). A session is created by a session leader whose process ID becomes the session ID of the session and every process has the same session ID in a session. 
A session is associated with a controlling terminal. 
> The controlling terminal is established when the session leader first opens a terminal device. 

A session started by an interactive terminal like the bash, the login terminal is the controlling terminal. A consequence of opening the controlling terminal the session leader becomes the controlling process for job control. 

A process can be a foreground job that is, it can send and receive i/o from the controlling terminal, if the controlling terminal receives a terminate signal or suspend signal it terminates or suspend the foreground job attached to it. 

## Pseudoterminals

A pseudo terminal is a pair of connected virtual device, known as master and slave. This device provides an IPC channel allowing data to be transferred in both direction. 
A slave device provides interface that behaves like a terminal, that allows terminal oriented program to be connected to the slave device, then the master device also provides an interface that allows terminal oriented application to be connected to it hence input on the terminal oriented device connected to the master undergo normal input processing before being used to drive the program connected to the slave terminal after undergoing normal output process. 
However, output from the program connected to the slave device is feed back to the master device after undergoing input processing. This is normally used in network login program like telnet and ssh. 

## Date & Time 
There are two type, the real time which is coordinated to 1 Jan 1970 and process time which is the time it takes to execute a process in both the user and kernel mode.

## Client Server Architecture 

A client-server application is one which is broken into two separate processes. 
- A client which ask the server to carry out some action by sending a defined request. 
- A server, which examines the client request, then performs appropriate action based on the request message. 
## The `/proc` file system 

The `/proc` file system is a virtual file system that provides an interface to kernel data structures in form that looks like file and files directory on the kernel. 

