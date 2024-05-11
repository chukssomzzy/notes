# Core Operating System
*Kernel*: This is a central software that manages and allocates computer resources (i.e, the CPU, RAM and devices). 

The operation system consist of the kernel managing system resources and all the accompany standard software tools such as command line interpreter, graphical user interface, file utilities and editors. 

## Task performed by the kernel 
- *Process Scheduling*: A computer has one or more central processing units (CPUs), which execute the program instructions. Like other UNIX like operating system Linux is a preemptive multitasking operating system. Multitasking meaning that multiple program can reside in memory and each may receive use of CPU. Preemptive meaning that the law governing which program get use of the operating system is determined by the kernel process scheduler not the process themselves. 
- Memory Management: Linux employs virtual memory hence process are isolated from each other and only the part of the program that is in use is kept in memory hence allowing more process to be memory and access the CPU. 
- Provision of a file system: The kernel provides a file system on disk, allowing files to be created, retrieved, updated, detected and so on.
- Creation and Termination of processes: A kernel can load a program into memory allocating it resources (i.e memory, CPU and access to files ) and when the process terminates it frees the resources allocated for use by subsequent programs. 
- Access to devices: The kernel provides a simple and standardize interface for program to access devices connected to the computer while arbitrating connection by multiple process. 
- Networking: The kernel transmits and receives network messages (packets) on behalf of user processes. This task includes routing of network packets to the target system. 
- Provision of a system calls API: Processes can request the kernel to perform a specific task by using the kernel entry point known as system calls. 

## Kernel mode and User Mode 
Modern processor architecture allows processor to operate in at least two different mode. Virtual Memory spaces can me marked as kernel space and user space and when a processor is operating in user space access to kernel space is prohibited. While running in kernel space CPU can access both spaces.
Some kernel operations can only be performed while the system is in kernel space example include the halt instruction to stop the system, access the memory management hardware and initiating device I/O operations. 
## Process Vs Kernel views of the system

A process runs many things many things asynchronously but it doesn't know when it would have access to CPU, or where it is located in RAM or where the files connected to it allocated on disk, or by it self communicate with a device. A process by it self cannot stop it own execution, A process can not create another process by itself, A process is isolated from each other cannot communicate with each other by itself. 
In constract a kernel knows where every single file is located in memory, which process would be execute next and when it would be executed. 

## The Shell 
A shell is a special purpose program that reads command types by users and execute a program in response to the command. 
### Types of Shell 
1. Bourne Shell (sh)
2. C shell written at berkeley
3. Korn shell (ksh) written at AT&T
4. Bourne again shell (bash)

## Users and Groups

### Users 
Every user of the a linux system has a unique username and a numeric UID which is usually on a line of the password file `/etc/passwd`;  and might include the following additional information: Group Id, Home Directory, Login shell. 

### Groups 
It important to organize users into groups if they are working on the same project all share the same set  of files. Each group is identified by a single line in the system group file `/etc/group` and includes group name, group id and user list. 

### Superuser
The super user has special privilege which allows it to bypass every permissions on the system and has a UID of 0 and login name of root. 
## Single Directory Hierarchy, Directory, Links and Files 

The Kernel maintains a single hierarchy directory structure to organize all files in the system. Unlike Microsoft windows where each disk device has it own directory hierarchy. 

### File types 
In Linux every file is marked with a type, one of this file is marked with a type regular file to indicate plain text. Some other types includes devices, pipe, sockets, directory and symbolic link. 

> The term file is used to denote a file of any type not just a regular file. 

## Directory and Links 
A directory is a special file whose content correspond to a table of filename with corresponding references to the file. 
> The filename plus reference association is called a link, also files might have multiple link hence multiple filename in the same or different directory 

Every directory must have two links which is link to itself `.` and a link to it parent `..` 

## Symbolic Links 
A symbolic like has a  filename + pointer reference in a director, but the file pointer reference contains a string that names another file.
> Often hard link and soft link are used as synonyms for normal and symbolic links.

## Filenames 
Filenames on UNIX may be upto 255 character and may contain any character except `/`, `\0`. But it better to uses names in the portable character set `[_.-1-9a-zA-Z]` to avoid escaping because of shell special meaning.

## Pathname 

A path name is a series of filenames separated by `/` , optionally starting with a '/' (absolute path) and the filename may identify any type of file. 

## CWD 
The current working directory is the location of a process program in the single directory hierarchy in UNIX operating system. 
A login shell has it CWD set as the home directory of the password file entry for the logged in user initially. 

## File Ownership And Permission 

Each file usually have a user and group id associated with it. The ownership of the a file is usually determined by right available to users of the file. 
There categories of file ownership: the owner of the file (userId), users in group associated with the group id of the file, the others users of the system. Each category of ownership have three bit that represents the read, write and execute making 9 bits. 

## File I/O model 
UNIX file I/O is universe in the sense that the same system calls like `read()`, `write()`, `close()` are used on any file type including devices. The kernel translates the application's I/O request into appropriate File-system or device driver operations that performs I/O on the target file or devices.
> UNIX has no end of file character, the end of file character is detected by a read that returns no data. 

## File Descriptor
A I/O system call refer to open file using a file Descriptor, a small non negative number. The file Descriptor is gotten from a call to open with the Pathname of the file to open. Each process inherit three open file descriptor on start: 0 (standard input), 1 (standard output), 2 (standard error). 

## Filters 
Filters refers to program that reads it input from standard input perform some transformation on that input and output the result to standard out example cat, grep, tr, sed, awk. 

## Command Line Args 
Programs can access the word passed together with it in the command line. 

```C 
int main(int argc, char *argc[])
```


## Processes 
When a program is executed the kernel loads the program into virtual memory, setup process variables and kernel bookkeeping data structures to represent the process information such as (Process Id, termination status, user ID, group ID). 
> From kernel perspective a process is an entity within which the kernel must share various resources of the computer.

## Process Memory Layout 
1. Text: The instructions of the program 
2. Data: Static variables used by the process
3. Heap: An area in memory from which a process can dynamically allocate extra memory. 
4. Stack: A region of memory that grows and shrink as functions are called and returned, are used to allocate memory for local variables. 

## Process Creation and Program Execution 
A process creates a copy of itself with the `fork()` system call. The process that calls fork is the parent process while the new process created is the child process. The new process created has the parent text, data, heap and stack into a new virtual memory for the child process at the time of `fork()` system call and the n



