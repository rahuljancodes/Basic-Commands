# 🌐 Network Commands Reference

## 📡 Static Routing

```bash
ip route <destination network> <subnet mask> <next hop>
show ip route                    # Check the routing table
```

## 🔄 Dynamic Routing (Classful)

```bash
router rip
network 192.168.1.0
```

## 🔄 Dynamic Routing (Classless)

```bash
enable
conf t
router rip
version 2
no auto-summary
network 192.168.10.0
network 192.168.10.96
end
```

## 🌍 IPv6 Routing

```bash
ipv6 route <destination>/<prefix> <next-hop>
show ipv6 route
```

## 🌍 IPv6 Dynamic Routing

```bash
ipv6 unicast-routing
ipv6 router rip rahul
int gig0/0
ipv6 rip rahul enable
```

---

# 💻 Operating System Lab Commands

## 📂 Unit 1: Basic File & Directory Operations

> **File System Navigation & Management**

| Command | Description               | Usage Example             |
| ------- | ------------------------- | ------------------------- |
| `ls`    | List directory contents   | `ls -la`                  |
| `dir`   | Windows directory listing | `dir /w`                  |
| `pwd`   | Print working directory   | `pwd`                     |
| `mkdir` | Create directory          | `mkdir new_folder`        |
| `cp`    | Copy files/directories    | `cp file.txt backup.txt`  |
| `mv`    | Move/rename files         | `mv old.txt new.txt`      |
| `rm`    | Remove files/directories  | `rm -rf folder/`          |
| `touch` | Create empty file         | `touch newfile.txt`       |
| `cat`   | Display file contents     | `cat file.txt`            |
| `head`  | Show first lines          | `head -10 file.txt`       |
| `tail`  | Show last lines           | `tail -f logfile.txt`     |
| `grep`  | Search text patterns      | `grep "pattern" file.txt` |
| `chmod` | Change permissions        | `chmod 755 script.sh`     |
| `ln`    | Create links              | `ln -s target link`       |

---

## 🔧 Unit 2: Advanced System Operations

> **System Administration & Process Management**

```bash
# Commands to be added based on curriculum requirements
# This section is reserved for Unit 2 specific commands
```

---

## 📁 Unit 3: File System Calls

> **Low-level File Operations**

| System Call | Purpose                | Parameters                      |
| ----------- | ---------------------- | ------------------------------- |
| `open()`    | Open file descriptor   | `open(pathname, flags, mode)`   |
| `close()`   | Close file descriptor  | `close(fd)`                     |
| `read()`    | Read from file         | `read(fd, buffer, count)`       |
| `write()`   | Write to file          | `write(fd, buffer, count)`      |
| `lseek()`   | Reposition file offset | `lseek(fd, offset, whence)`     |
| `unlink()`  | Remove file            | `unlink(pathname)`              |
| `rename()`  | Rename file            | `rename(oldpath, newpath)`      |
| `stat()`    | Get file status        | `stat(pathname, statbuf)`       |
| `chmod()`   | Change permissions     | `chmod(pathname, mode)`         |
| `chown()`   | Change ownership       | `chown(pathname, owner, group)` |
| `link()`    | Create hard link       | `link(oldpath, newpath)`        |
| `symlink()` | Create symbolic link   | `symlink(target, linkpath)`     |

---

## 📂 Unit 4: Directory Operations

> **Directory Management System Calls**

| System Call  | Function               | Description                            |
| ------------ | ---------------------- | -------------------------------------- |
| `opendir()`  | Open directory stream  | Opens directory for reading            |
| `closedir()` | Close directory stream | Closes directory stream                |
| `readdir()`  | Read directory entry   | Reads next directory entry             |
| `chdir()`    | Change directory       | Changes current working directory      |
| `mkdir()`    | Create directory       | Creates new directory                  |
| `rmdir()`    | Remove directory       | Removes empty directory                |
| `getcwd()`   | Get current directory  | Returns current working directory path |

---

## ⚡ Unit 5: Process Management

> **Process Creation & Control**

### 🔄 Process Control Functions

| Function    | Purpose                 | Return Value                      |
| ----------- | ----------------------- | --------------------------------- |
| `fork()`    | Create child process    | PID of child (parent) / 0 (child) |
| `execv()`   | Execute program         | Does not return on success        |
| `wait()`    | Wait for child process  | Child's exit status               |
| `exit()`    | Terminate process       | Does not return                   |
| `getpid()`  | Get process ID          | Current process PID               |
| `getppid()` | Get parent process ID   | Parent process PID                |
| `kill()`    | Send signal to process  | 0 on success, -1 on error         |
| `nice()`    | Change process priority | New priority value                |
| `sleep()`   | Suspend execution       | 0 if full time elapsed            |

---

## 🧵 Unit 6: Thread Management

> **POSIX Thread Operations**

### 🔗 Thread Lifecycle

```c
// Thread Creation & Management
pthread_create()    // Create new thread
pthread_join()      // Wait for thread termination
pthread_exit()      // Terminate calling thread
pthread_cancel()    // Cancel thread execution
```

| Function         | Signature                                          | Purpose                      |
| ---------------- | -------------------------------------------------- | ---------------------------- |
| `pthread_create` | `pthread_create(thread, attr, start_routine, arg)` | Creates new thread           |
| `pthread_join`   | `pthread_join(thread, retval)`                     | Waits for thread completion  |
| `pthread_exit`   | `pthread_exit(retval)`                             | Terminates current thread    |
| `pthread_cancel` | `pthread_cancel(thread)`                           | Requests thread cancellation |

---

## 🔒 Unit 7: Synchronization Mechanisms

> **Thread Synchronization & Communication**

### 🚦 Semaphores

```c
// Semaphore Operations
sem_init()      // Initialize semaphore
sem_destroy()   // Destroy semaphore
sem_post()      // Increment semaphore (V operation)
sem_wait()      // Decrement semaphore (P operation)
```

### 🔐 Mutex (Mutual Exclusion)

```c
// Mutex Operations
pthread_mutex_init()        // Initialize mutex
pthread_mutex_destroy()     // Destroy mutex
pthread_mutex_lock()        // Acquire mutex lock
pthread_mutex_unlock()      // Release mutex lock
```

| Synchronization | Function                          | Purpose                         |
| --------------- | --------------------------------- | ------------------------------- |
| **Semaphore**   | `sem_init(sem, pshared, value)`   | Initialize semaphore with value |
|                 | `sem_destroy(sem)`                | Destroy semaphore               |
|                 | `sem_post(sem)`                   | Signal/increment semaphore      |
|                 | `sem_wait(sem)`                   | Wait/decrement semaphore        |
| **Mutex**       | `pthread_mutex_init(mutex, attr)` | Initialize mutex                |
|                 | `pthread_mutex_destroy(mutex)`    | Destroy mutex                   |
|                 | `pthread_mutex_lock(mutex)`       | Acquire exclusive lock          |
|                 | `pthread_mutex_unlock(mutex)`     | Release lock                    |

---

## 📚 Quick Reference Summary

### 🎯 Command Categories

- **File Operations**: `ls`, `cp`, `mv`, `rm`, `chmod`
- **System Calls**: `open()`, `read()`, `write()`, `close()`
- **Process Control**: `fork()`, `exec()`, `wait()`, `exit()`
- **Threading**: `pthread_create()`, `pthread_join()`
- **Synchronization**: Semaphores & Mutex operations

### 💡 Pro Tips

- Always check return values for system calls
- Use `man` command for detailed documentation: `man fork`
- Compile with `-pthread` flag for thread programs
- Handle errors appropriately in system programming
