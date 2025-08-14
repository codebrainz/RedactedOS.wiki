```gas
/*
 * RedactedOS Boot Sequence (ARM64)
 * This file contains the low-level startup code for the kernel.
 * It sets up the CPU, clears memory, detects hardware, and jumps to the C entry point.
 */
#include "sysregs.h"                                              // Include system register definitions

.global _start                                                    // Make _start symbol globally visible
.section .text                                                    // Place following code in the .text section

/*
 * Entry point: _start
 * Only core 0 continues; other cores halt in low-power mode.
 */
_start:
    mrs x0, mpidr_el1                                            // Read Multiprocessor Affinity Register (core ID) into x0
    and x0, x0, #3                                               // Mask to get lower 2 bits (core number)
    cbz x0, setup_vars                                           // If core 0, continue to setup_vars; else halt
half:
    wfe                                                          // Wait for event (low-power idle)
    b half                                                       // Loop forever (halt non-core 0 CPUs)

/*
 * Zero out the BSS section (uninitialized global/static variables).
 * This ensures all variables start with a known value (zero).
 */
setup_vars:
    ldr     x5, =__bss_start                                     // Load address of BSS segment start into x5
    ldr     x6, =__bss_end                                       // Load address of BSS segment end into x6
clear_bss:
    cmp     x5, x6                                               // Compare current pointer to end of BSS
    b.ge    check_hw                                             // If at or past end, continue; else clear next
    str     xzr, [x5], #8                                        // Store zero to [x5], increment x5 by 8 bytes
    b       clear_bss                                            // Repeat until BSS is cleared

/*
 * Detect hardware platform by checking the program counter address.
 * Sets BOARD_TYPE variable for later use by the kernel.
 * If not recognized, halt.
 */
check_hw:
    adr     x0, .                                                // Get current PC (program counter) into x0

    movz    x1, #0x4100, lsl #16                                 // Set x1 to 0x41000000 (Virt board type)
    and     x2, x0, #0xFFF00000                                  // Mask PC to get high bits
    cmp     x2, x1                                               // Compare to Virt address
    b.eq    virt                                                 // If match, jump to virt

    movz    x1, #0x4000, lsl #16                                 // Set x1 to 0x40000000 (Virt alt board type)
    and     x2, x0, #0xFFF00000                                  // Mask PC to get high bits
    cmp     x2, x1                                               // Compare to Virt alt address
    b.eq    virt                                                 // If match, jump to virt

    mov     x1, #0x80000                                         // Set x1 to 0x80000 (Raspberry Pi board type)
    and     x2, x0, #0xFFFFF000                                  // Mask PC to get high bits
    cmp     x2, x1                                               // Compare to Pi address
    b.eq    rpi                                                  // If match, jump to rpi

    mov     x1, #0x100000                                        // Set x1 to 0x100000 (Raspberry Pi alt board type)
    and     x2, x0, #0xFFFFF000                                  // Mask PC to get high bits
    cmp     x2, x1                                               // Compare to Pi alt address
    b.eq    rpi                                                  // If match, jump to rpi

    b       .                                                    // Halt if none (infinite loop)

/*
 * Set BOARD_TYPE to Virt and continue to stack setup.
 */
virt:
    mov     w0, #1                                               // Set board type to 1 (Virt)
    adrp    x1, BOARD_TYPE                                       // Get page address of BOARD_TYPE variable
    strb    w0, [x1, #:lo12:BOARD_TYPE]                          // Store board type to BOARD_TYPE
    b       stack_setup                                          // Continue to stack setup

/*
 * Set BOARD_TYPE to Raspberry Pi and continue to exception level drop.
 */
rpi:
    mov     w0, #2                                               // Set board type to 2 (Raspberry Pi)
    adrp    x1, BOARD_TYPE                                       // Get page address of BOARD_TYPE variable
    strb    w0, [x1, #:lo12:BOARD_TYPE]                          // Store board type to BOARD_TYPE
    b       drop_el3                                             // Continue to drop_el3

/*
 * Drop from EL3 (secure monitor) to EL2 (hypervisor) if needed.
 * Set up system control and status registers for lower exception levels.
 */
drop_el3:
    mrs x0, CurrentEL                                            // Read current exception level into x0
    lsr x0, x0, #2                                               // Shift right to get EL value
    cmp x0, #3                                                   // Compare to EL3
    b.ne el2_entry                                               // If not EL3, go to el2_entry

    msr sctlr_el2, xzr                                           // Reset EL2 system control register

    ldr x0, =SCR_VALUE                                           // Load SCR_VALUE constant
    msr scr_el3, x0                                              // Set EL3 secure configuration register

    ldr x0, =SPSR3_VALUE                                         // Load SPSR3_VALUE constant
    msr spsr_el3, x0                                             // Set EL3 saved program status register

    adr x0, el2_entry                                            // Get address of el2_entry
    msr elr_el3, x0                                              // Set EL3 exception link register
    eret                                                         // Return from exception to EL2

/*
 * Drop from EL2 (hypervisor) to EL1 (kernel).
 * Set up timer, control, and status registers for kernel mode.
 */
el2_entry:
    mrs x0, CurrentEL                                            // Read current exception level
    lsr x0, x0, #2                                               // Shift to get EL value
    cmp x0, #2                                                   // Compare to EL2
    b.ne stack_setup                                             // If not EL2, go to stack_setup

    ldr x0, =CNTHCTL_VALUE                                       // Load CNTHCTL_VALUE constant
    msr cnthctl_el2, x0                                          // Set EL2 timer control register

    msr cntvoff_el2, xzr                                         // Set EL2 timer offset to zero

    mov x0, #3 << 20                                             // Set FP/SIMD access bits
    msr cpacr_el1, x0                                            // Enable FP/SIMD for EL1

    ldr x0, =SCTLR_VALUE_MMU_DISABLED                            // Load SCTLR value with MMU disabled
    msr sctlr_el1, x0                                            // Set EL1 system control register

    ldr x0, =HCR_RW                                              // Load HCR_RW constant
    msr hcr_el2, x0                                              // Set EL2 hypervisor configuration register

    mov x0, 0x1C5                                                // Set SPSR value for EL2
    msr spsr_el2, x0                                             // Set EL2 saved program status register

    adr x0, stack_setup                                          // Get address of stack_setup
    msr elr_el2, x0                                              // Set EL2 exception link register

    eret                                                         // Return from exception to EL1

/*
 * Set up the kernel stack and enable FP/SIMD for EL1.
 * Jump to the main kernel C entry point.
 */
stack_setup:
    ldr x1, =ksp                                                 // Load address of kernel stack pointer
    mov sp, x1                                                   // Set stack pointer to kernel stack

    mov x29, xzr                                                 // Clear frame pointer
    mov x30, xzr                                                 // Clear link register
    mrs x1, CPACR_EL1                                            // Read CPACR_EL1 register
    orr x1, x1, #(3 << 20)                                       // Enable FP/SIMD for EL1
    msr CPACR_EL1, x1                                            // Write back to CPACR_EL1
    bl kernel_main                                               // Branch to kernel_main (C entry point)

    b .                                                          // Infinite loop (should never return)

```