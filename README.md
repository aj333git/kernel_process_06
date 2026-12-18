# Linux Kernel VMA Inspector

A Linux kernel module that inspects and reports Virtual Memory Areas (VMAs)
of a given process inside the Linux kernel.

This module demonstrates practical exploration of:

- mm_struct
- vm_area_struct
- Process memory layout
- Kernel-level traversal of VMAs

---

## 🧠 Background

In Linux, every process has an `mm_struct` that contains a linked list (or RB-tree in newer kernels)
of `vm_area_struct` objects representing memory regions.

This module walks through a process's VMA list and prints:

- Start address
- End address
- Permissions
- Region size

---
# Linux Kernel Memory Management: Virtual Memory Areas (VMAs)

## 1. What Is a VMA?

The Linux kernel represents each **Virtual Memory Area (VMA)** using:

```c
struct vm_area_struct;
```

A VMA describes a particular virtual memory region, including **where it begins and ends**, **what it represents**, and **what operations are permitted on it**.

Each process in Linux has its own **virtual address space**. This address space is divided into multiple regions, such as:

- Program code (Text Segment)
- Global and static variables (Data Segment)
- Heap
- Stack
- Memory-mapped files
- Shared libraries

The Linux kernel uses VMAs to maintain information about these memory regions.

Instead of managing region-level information separately for individual virtual pages, Linux groups **continuous virtual address ranges** into VMAs.

> Each VMA describes **one complete virtual memory region**.

---

## 2. Why Does Linux Need VMAs?

Different memory regions serve different purposes:

| Memory Region  | Purpose                                         |
|----------------|-------------------------------------------------|
| Program Code   | Contains executable instructions                |
| Data Segment   | Contains global and static variables            |
| Heap           | Contains dynamically allocated memory           |
| Stack          | Contains function calls and local variables     |
| Memory Mapping | Represents mapped files or other mapped memory  |

The kernel needs to maintain different information about each region.

For example:

- Program code may have **read and execute** permissions.
- Heap memory may have **read and write** permissions.
- A mapped file may be associated with a **backing file and file offset**.
- Stack memory has its own **region boundaries and properties**.

A VMA allows the kernel to maintain this information at the **memory-region level** rather than repeatedly maintaining the same region-level information for individual pages.

---

## 3. Seven Important Things a VMA Maintains

Each VMA maintains information about its associated virtual memory region.

1. **Start Address (`vm_start`)**: where the virtual memory region begins.
2. **End Address (`vm_end`)**: where the virtual memory region ends.
3. **Permissions and Properties (`vm_flags`)**: what operations are permitted, such as reading, writing, and execution.
4. **Owner Address Space (`vm_mm`)**: the `mm_struct` to which this VMA belongs.
5. **Backing File (`vm_file`)**: whether a file is associated with the mapping.
6. **File Offset (`vm_pgoff`)**: the offset within the backing file where the mapping begins, expressed in pages.
7. **Mapping Operations (`vm_ops`)**: optional callbacks for mapping-specific handling.

---

## 4. VMA and `mm_struct` Relationship

Every user-space process has a memory descriptor represented by:

```c
struct mm_struct;
```

The `mm_struct` represents the process's **user-space address space** and maintains its VMAs.

Conceptually:

```text
              Process
                 |
                 v
            mm_struct
                 |
       +---------+---------+
       |         |         |
       v         v         v
     VMA 1     VMA 2     VMA 3
       |         |         |
       v         v         v
     Code      Heap      Stack
```

Each VMA describes a separate virtual memory region.

A process can have multiple VMAs for program code, data, heap, stack, shared libraries, memory-mapped files, and other mappings.

---

## 5. How Can We See VMAs From User Space?

Linux exposes process memory mappings through:

```bash
cat /proc/<PID>/maps
```

For example:

```bash
cat /proc/self/maps
```

This displays the virtual memory regions of the process, including:

- Start and end addresses
- Memory permissions
- File offset
- Device and inode information
- Associated pathname, when available

Each mapping entry generally corresponds to a VMA.

---

## 6. Important Notes

- A VMA represents a **contiguous range of virtual addresses** with common mapping properties.
- A VMA is **not** an individual physical memory page.
- A VMA does **not** mean that every virtual page in its range is already backed by a physical page.
- The kernel uses **page tables** to translate virtual addresses into physical addresses.
- A process's VMAs are associated with its `mm_struct`.
- Kernel threads normally have `mm == NULL` because they do not own an independent user-space address space.

---

## 7. Key Takeaway

A VMA is a kernel data structure that describes a **continuous virtual address range** within a process's address space.

It allows Linux to maintain region-level information such as **boundaries, permissions, backing files, and mapping-specific operations** without maintaining all these properties separately for every virtual page.

# ✅ Step 3 — Commit It

```bash
git add README.md
git commit -m "Add structured README with usage and kernel details"
git push


commands:-

make
secure boot
sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 \
    ~/kernel_keys/MOK.key \
    ~/kernel_keys/MOK.crt \
    unified_vma_inspector.ko
    
    
    load the module
   sudo insmod unified_vma_inspector.ko target_pid=1


watch kernel log live
dmesg -w

remove themodule
sudo rmmod unified_vma_inspector
confirm
dmesg | tail

make clean



versions 1.1
make VERSION=1.1
or
make VERSION=1.1 SRC=unified_vma_inspector.c

mv unified_vma_inspector.ko unified_vma_inspector_1.1.ko

mv unified_vma_inspector_1_1.ko unified_vma_inspector_1_2.ko
sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 \
    ~/kernel_keys/MOK.key \
    ~/kernel_keys/MOK.crt \
    unified_vma_inspector_1.1.ko
    
    or 
    
sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 \
    ~/kernel_keys/MOK.key \
    ~/kernel_keys/MOK.crt \
    unified_vma_inspector_1_1.ko
    
    
    sudo insmod unified_vma_inspector_1.1.ko target_pid=1
    or
    sudo insmod unified_vma_inspector_1_1.ko target_pid=1
    confirm it loaded 
    lsmod | grep unified_vma_inspector

    watch kernel log live
dmesg -w
    sudo rmmod unified_vma_inspector_1.1
    or 
    sudo rmmod unified_vma_inspector
    
    
    
    
    
    version1.2
    
    mv unified_vma_inspector_1_1.ko unified_vma_inspector_1_2.ko
    
    sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 \
    ~/kernel_keys/MOK.key \
    ~/kernel_keys/MOK.crt \
    unified_vma_inspector_1_2.ko
    
     sudo insmod unified_vma_inspector_1_2.ko target_pid=1
confirm it loaded 
    lsmod | grep unified_vma_inspector

    watch kernel log live
dmesg -w

sudo rmmod unified_vma_inspector











make                  # builds both versions
make all              # same

# Or build only one version if you prefer:
make unified_vma_inspector_1_1.ko
make unified_vma_inspector_1_2.ko
