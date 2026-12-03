---
titulo: "Mitigaciones modernas: ASLR, NX, canarios, PIE y CFG"
categoria:
  - "14. Penetration Tester — Cobertura exhaustiva"
tags:
  - "mapa-tecnologico"
  - "nivel-dominar"
  - "pentest"
  - "cobertura-exhaustiva"
  - "guia-completa"
  - "Binarios, reversing y exploit"
nivel: dominar
estrella: true
tipo: guia
estado: completa
actualizado: 2026-11-30
relacionado_con:
  - "[[PENETRATION-TESTER]]"
  - "[[INDICE - Cobertura exhaustiva]]"
  - "[[INDICE - Binarios y reversing]]"
  - "[[SOFTWARE-ENGINEERING]]"
---

# Mitigaciones modernas: ASLR, NX, canarios, PIE y CFG — Guía exhaustiva 🧰

> Binarios, reversing y exploit. Guía larga del bloque de cobertura exhaustiva de [[PENETRATION-TESTER]]. Entorno: Kali Linux + laboratorio aislado.

## 1. Mentalidad

En binarios, reversing y exploit, mitigaciones modernas: aslr, nx, canarios, pie y cfg es una competencia core del pentester. La mentalidad es metódica: entender el protocolo/sistema, identificar la superficie, validar hipótesis con evidencia, documentar para reproducibilidad.

Cada técnica tiene su contexto: no se aplica fuerza bruta donde basta enumeración pasiva; no se escala privilegios sin antes mapear el grafo de confianza. El pentester profesional prioriza signal over noise.

## 2. Base teórica

x86/x64: registers, calling conventions (System V AMD64, Microsoft x64), instructions. ELF/PE: headers, sections (.text, .data, .bss, .rodata), symbols, relocations. Debug: gdb (break, watch, step, backtrace), radare2 (aaa, pdf, afl), Ghidra (decompile, analyze). Anti-debug: ptrace, timing, checksum, hardware breakpoints. Stack overflow: buffer, saved RIP, ROP (gadgets, chains), canary bypass. Heap: malloc/free, bins (fast, small, large, unsorted), UAF, double free, tcache poisoning, house of force/spirit. Format string: %n, %s, %p, arbitrary read/write. Integer overflow: signed/unsigned, truncation, wraparound. Mitigations: ASLR (PIE, heap, stack, libs), NX/DEP, Stack Canary (SSP), PIE, RELRO (partial/full), CFG, CET, PAC. Shellcode: position-independent, syscalls, encoder, loader. Fuzzing: AFL++ (persistent, QEMU), libFuzzer (in-process), honggfuzz, crash triage (exploitable, gdb). Firmware: binwalk (extract), UART (baud, 115200), JTAG (OpenOCD, boundary scan). Malware: static (strings, imports, sections), dynamic (sandbox, Cuckoo, CAPE), YARA, Volatility. Kernel: LKM, rootkit, KPTI, KASLR, eBPF. Crypto: RSA, ECC, AES, GCM, padding oracle, timing, nonce reuse. Obfuscation: packing (UPX, VMProtect), control flow flattening, opaque predicates, string encryption.

## 3. Comandos y cheat sheet

| Comando | Para qué |
|---|---|
| `gdb ./binary` | debug |
| `r2 -A ./binary` | radare2 |
| `ghidra` | reversing |
| `checksec --file=./binary` | mitigaciones |
| `pwn checksec ./binary` | pwnlib |
| `afl-fuzz -i in -o out ./target` | fuzzing |
| `binwalk -e firmware.bin` | firmware |
| `python3 -c "from pwn import *; context.arch='amd64'; print(asm(shellcraft.sh()))"` | shellcode |

## 4. Flujo práctico en Kali

1. x86/x64 asm: write shellcode execve(/bin/sh)
2. ELF/PE analysis: Ghidra + radare2 + checksec
3. Stack overflow + ROP (ret2libc)
4. Heap UAF + tcache poisoning
5. Format string arbitrary read/write
6. AFL++ fuzzing on target + crash triage
7. Firmware extraction (binwalk) + UART/JTAG
8. Malware static + dynamic (CAPE) + YARA
9. Crypto: padding oracle + timing attack.

## 5. Profundidad: qué pasa por dentro

Binarios: x86/x64 registers (RAX, RBX, RCX, RDX, RSI, RDI, RBP, RSP, R8-R15), calling convention (System V: RDI, RSI, RDX, RCX, R8, R9; Microsoft: RCX, RDX, R8, R9). ELF: Ehdr, Phdr, Shdr, .text/.data/.bss/.rodata/.got/.plt, dynamic linking. PE: DOS header, NT headers, sections, IAT/EAT, relocations. Debug: gdb (break *addr, watch *ptr, bt, info reg), radare2 (aaa, pdf @ sym.main, afl, izz), Ghidra (decompile, cross-ref, script). Anti-debug: ptrace(PTRACE_TRACEME), rdtsc timing, INT3 checksum, hardware breakpoints (DR0-DR3). Stack overflow: buffer -> saved RBP -> saved RIP; ROP: pop rdi; ret, pop rsi; ret, syscall; ret. Canary: __stack_chk_fail; leak via format string/partial overwrite. Heap: malloc (ptmalloc2) bins: fast (64B), small (512B), large (mmap), unsorted, tcache (per-thread 64 entries). UAF: free -> use -> control vtable/func ptr. tcache poisoning: overwrite tcache_perthread_struct -> arbitrary alloc. Format string: %n writes, %p leaks, %s reads; FORTIFY_SOURCE checks. Integer: signed overflow UB, unsigned wraparound, truncation (64->32). Mitigations: ASLR (mmap base, heap, stack, vdso, vvar), NX (PROT_EXEC), Canary (SSP), PIE (ET_DYN), RELRO (GOT readonly), CFG (valid indirect targets), CET (SHSTK, IBT), PAC (ARM). Shellcode: position-independent (call/pop, jmp/call), syscalls (execve, open, read, write), encoder (xor, shikata_ga_nai). Fuzzing: AFL++ (forkserver, persistent, qemu, frida), libFuzzer (LLVM, in-process, corpus), crash triage (exploitable, gdb, rr). Firmware: binwalk (-e extract, -M recurse), UART (TX/RX/GND, 115200 8N1), JTAG (TAP, IDCODE, BYPASS, OpenOCD). Malware: static (strings, imports, entropy, PEiD), dynamic (Cuckoo, CAPE, Procmon, Regshot, Wireshark), YARA rules, Volatility (memory). Kernel: LKM (init/exit, module_param, char/block/net device), rootkit (syscall hook, ftrace, kprobe, eBPF), KPTI (user/kernel page tables), KASLR (kernel text offset). Crypto: RSA (PKCS#1 v1.5, OAEP), ECC (ECDSA, ECDH, Ed25519), AES (ECB, CBC, CTR, GCM), padding oracle (PKCS#7), timing attack (compare), nonce reuse (GCM, CTR). Obfuscation: UPX (pack), VMProtect (virtualization), control flow flattening, opaque predicates, string encryption (xor, rc4).

## 6. Configuración avanzada y rendimiento

pwntools (CTF/pwn), one_gadget (libc), ROPgadget/ROPper, checksec.sh, pwndbg/GEF. AFL++ (persistent mode, QEMU, frida, nyx), libFuzzer (sanitizers: ASan, MSan, UBSan). Ghidra scripts (Java/Python), BinDiff (patch diffing). Binwalk (firmware), Firmwalker, FACT. YARA (rules), Volatility3 (plugins), malware-jail (dynamic). Kernel: LKM development, eBPF (bpftrace, bcc). Crypto: test vectors (Wycheproof), side-channel (timing, cache).

## 7. Errores comunes: síntoma → causa → solución

| Síntoma | Causa | Solución |
|---|---|---|
| gdb no adjunta | ptrace_scope / YAMA | /proc/sys/kernel/yama/ptrace_scope=0 |
| ROP gadgets insuficientes | binary pequeño | ret2libc / ret2dlresolve |
| Heap exploit falla | tcache/glibc version | leak libc base + one_gadget |
| Format string %n bloqueado | FORTIFY_SOURCE | partial overwrite / GOT |
| Integer overflow no exploitable | logic bug | business logic flaw |
| RELRO full | GOT readonly | ret2dlresolve / .fini_array |
| Shellcode crashea | alignment / bad chars | encoder + alignment |
| AFL++ sin crashes | coverage bajo | dict + seeds + persistent mode |
| Firmware binwalk no extrae | custom compression | manual analysis + entropy |
| UART sin output | baud rate / wiring | logic analyzer + autobaud |
| JTAG no conecta | IDCODE / TRST | OpenOCD config + scan chain |
| Volatility profile missing | custom profile | Linux kernel symbols + dwarf |
| Crypto padding oracle | timing attack | constant-time compare |
| Obfuscation unpack falla | VMProtect/VM | dynamic analysis + dump. |

## 8. Seguridad, legal y alcance

Binarios: solo binarios de prueba/lab. Debugging/RE: solo software autorizado. Exploit dev: solo lab aislado. Fuzzing: solo targets de prueba. Firmware: propio/autorizado. Malware: solo muestras de lab (zoo). Kernel: solo kernel de prueba (VM). Crypto: solo implementaciones de prueba. Obfuscation: solo binarios de prueba.

---

## 9. Ejercicios

1. x86/x64 asm: write shellcode execve(/bin/sh)
2. ELF/PE analysis: Ghidra + radare2 + checksec
3. Stack overflow + ROP (ret2libc)
4. Heap UAF + tcache poisoning
5. Format string arbitrary read/write
6. AFL++ fuzzing on target + crash triage
7. Firmware extraction (binwalk) + UART/JTAG
8. Malware static + dynamic (CAPE) + YARA
9. Crypto: padding oracle + timing attack.

---

## 10. Relaciones

[[PENETRATION-TESTER]] · [[INDICE - Cobertura exhaustiva]] · [[INDICE - Binarios y reversing]] · [[SOFTWARE-ENGINEERING]]

Volver al [[INDICE - Cobertura exhaustiva]] y al [[PENETRATION-TESTER]]
