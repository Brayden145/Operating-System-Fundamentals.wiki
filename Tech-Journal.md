Core - A chip with a processer
Processor - Performs one task at a time
POST - Stands for Power On Self Test
BIOS - Stand for Basic Info/Output System and reads the first 512 bytes of the MBR
Bootstrapping - The boot code starting the operating system
Boot Process - Power on, BIOS, POST, Master Boot Record(MBR)
Kernel Mode - Highest level of privilege
Driver - Software that communicates with the hardware
Levels of access - User is the lowest then administrator then system is the highest level
Path Injection - untrusted user input is used to construct a file system path without proper validation
C2 - (Command and Control) which is the place where hackers control what commands are being sent
UEFI - The setup program on modern day computers
Hex - 0-9 then A-F Notation: 0x 
Long Words - 32 bits or 4 bytes
Caches - L1 is the fastest and is stored right on the CPU, L2 and L3 are other caches. Acts as a temporary storage
Scheduler - Gives priority to which programs get to use the CPU. It lets one program run for a few nanoseconds then switches to another program until all programs are complete. It does this so the system does not crash.
Multithreading - Tells programs to run multiple core processors at once which increases speed.


***


CPU - does one thing at a time per core, but can do things very fast because it caches information(hyperthreading)
GPU - has thousands of cores that can truly only do one thing, but they’re not all dedicated to doing a single task. Can do lots of things at the same time
Metadata - summary of a larger data set, basically the data of data. Typically found in the very first line of a file, output, or a summary of a larger document(s)
Partition Table - logical structure of a drive. It is managed by the filesystem: Windows, by default, these days is NTFS. How the drive is laid out
Windows MFT - Master File Table - stores information about the files stored on the disk
Unallocated Space - unused sectors of a file allocation when save to disk
File Deletion - OS marks the file as being open space and can be freely overwritten. The file is still there but now can be overwritten. 
hdpram - forces a physical erasure of SSD memory cells
ShredOS - Linux distro for wiping drives


***


Motherboard - The thing that holds all the hardware
 - 24 pin power input
 - CPU sockets
 - RAM slots
 - Heatsinks
 - VRM (voltage regulator module)
 - SATA ports (for hard drives)
 - SSD slots
 - IO (input/output) panel
 - PSI slots (slot reserved for GPU’s)
 - Battery (silver disk)
 - Front panel header (for audio)
 - Chipset covered by a heatsink and has an invisible connection to the CPU (controls excess to the CPU or external devices)
 - Most peripherals and input devices do not need high bandwidth, so they are not required to be close to the chipset
 - Tracers are the thin or wide lines. The wider the line the more bandwidth is needed. Like tiny little wires and if disrupted what they are connected to cannot function properly
 - Built in shut down if the temperature of the motherboard gets too hot


***


Processes -a  running instance on a program
Program - a file with executable instructions
 - Windows typically executables .exe extension
 - Linux elf binary
 - You have parent and child processors
 - Parent process spawns a child process, killing the parent the child still runs
 - Process => OS
 - Process ID aka PID (process ID)
 - Parent process (PPID)
 - OS => Page Table (OS keeps track of what's in memory) 0x2328423
 - Resources it needs which are Handles (files, devices, network sockets, etc, it needs)
 - Security Context (permissions)
 - When a file is deleted or the OS isn't running there is no protection (except encryption) stopping the files from being viewed or accessed.
Thread - used to provide access to and from other resources on the system
 - Kept track of via TID
 - Threads are not to be accessed by different programs
Process Allocation - (20ms) (Quantum Time)
 - How much time a process has to run on a computer
 - Quantum Time = maximum time it has to run on the CPU
 - Affinity determines which core
 - Priority changes how much extra time a process gets on the CPU
Swapping - copying between RAM and disk
 - When your computer needs more space in RAM, that is unavailable, it checks for idle processors and moves those to disk (windows the pagefile.sys file). That becomes noticeable when physical RAM becomes full and your OS starts swapping and moving data back and forth.
