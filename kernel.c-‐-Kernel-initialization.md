# RedactedOS Kernel Initialization Tutorial

This document explains the kernel initialization process in `kernel.c` for RedactedOS.  
It uses a "literate code" style, showing code snippets and detailed explanations for each step.

---

## Overview

The kernel's entry point is the `kernel_main()` function.  
This function is responsible for initializing all major subsystems, setting up hardware, and starting essential processes.

```c
void kernel_main() {
    // ...initialization steps...
}
```

---

## 1. Hardware Detection

```c
detect_hardware();
```

**What it does:**  
Detects the hardware platform (e.g., QEMU/virt, Raspberry Pi) and sets global variables like `BOARD_TYPE`.  
This allows the kernel to tailor initialization for the detected hardware.

---

## 2. Memory Page Allocator Initialization

```c
page_allocator_init();
```

**What it does:**  
Initializes the page allocator, which manages physical memory pages.  
This is essential for dynamic memory allocation and process isolation.

---

## 3. Exception Vector Setup

```c
set_exception_vectors();
```

**What it does:**  
Sets up the CPU's exception vector table so that faults and interrupts are handled by kernel routines.

---

## 4. Main Process Initialization

```c
init_main_process();
```

**What it does:**  
Creates the main kernel process or thread, which may serve as the root for all other processes.

---

## 5. Console Module Loading

```c
load_module(&console_module);
```

**What it does:**  
Loads the console module, enabling text output to the screen or serial port for debugging and interaction.

---

## 6. MMU Allocation

```c
mmu_alloc();
```

**What it does:**  
Allocates and sets up the Memory Management Unit (MMU), enabling virtual memory and address translation.

---

## 7. Hardware Information Printing

```c
print_hardware();
```

**What it does:**  
Prints detected hardware information to the console, useful for debugging and confirmation.

---

## 8. Random Number Generator Module

```c
load_module(&rng_module);
```

**What it does:**  
Loads the random number generator module, providing entropy for cryptography and networking.

---

## 9. Interrupt Initialization

```c
irq_init();
kprintf("Interrupts initialized");
enable_interrupt();
```

**What it does:**  
Initializes the interrupt controller, prints a status message, and enables interrupts globally.

---

## 10. Graphics Module Loading

```c
load_module(&graphics_module);
```

**What it does:**  
Loads the graphics subsystem, enabling graphical output via framebuffer or GPU.

---

## 11. PCI Setup (Conditional)

```c
if (BOARD_TYPE == 2 && RPI_BOARD >= 5)
    pci_setup_rp1();
```

**What it does:**  
If running on Raspberry Pi 5 or newer, sets up PCI devices for additional hardware support.

---

## 12. Disk Module Loading

```c
load_module(&disk_module);
```

**What it does:**  
Loads disk drivers, enabling access to storage devices and filesystems.

---

## 13. Input and Network Module Loading

```c
bool input_available = load_module(&input_module);
bool network_available = load_module(&net_module);
```

**What it does:**  
Loads input (keyboard, mouse) and network modules, enabling user interaction and networking.

---

## 14. Audio Module Loading

```c
load_module(&audio_module);
```

**What it does:**  
Loads audio drivers, enabling sound output.

---

## 15. MMU Finalization

```c
mmu_init();
```

**What it does:**  
Finalizes MMU setup, completing virtual memory initialization.

---

## 16. Kernel Status Messages

```c
kprint("Kernel initialization finished");
kprint("Starting processes");
```

**What it does:**  
Prints status messages to the console, indicating progress.

---

## 17. Boot Filesystem and Process Initialization

```c
init_boot_filesystem();
if (input_available) init_input_process();
if (network_available) launch_net_process();
init_bootprocess();
```

**What it does:**  
- Initializes the boot filesystem.
- Starts input and network processes if available.
- Begins the main boot process (e.g., login screen, desktop).

---

## 18. Scheduler Module Loading

```c
load_module(&scheduler_module);
```

**What it does:**  
Loads the process scheduler, enabling multitasking and process management.

---

## 19. Kernel Panic (Fallback)

```c
panic("Kernel did not activate any process");
```

**What it does:**  
If no process was started, triggers a kernel panic to halt the system and display an error.

---

# Summary

The kernel initialization sequence in `kernel.c` sets up all critical subsystems, detects hardware, and prepares the OS to run user and system processes.  
Each step is modular, allowing for flexible hardware and feature support.

If you want to dig deeper into any specific function or subsystem, explore its source file or ask for a