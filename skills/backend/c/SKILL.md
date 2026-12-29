---
name: sde-c
description: >-
  C systems programming and low-level backend workflow. Use when writing POSIX
  socket/file I/O, explicit memory/buffer management, FFI/ABI interfaces, or
  debugging leaks, buffer overflows, and undefined behavior with ASan/Valgrind.
---

# C Back-End Skill

## Core Mental Model
- **Explicit ownership & bounds**: C has no automatic destructors or bounds checks—every `malloc`/`calloc` needs a clear owner and paired `free`, and every buffer pointer must travel with its `size_t` length.
- **Fail fast, clean up uniformly**: use single-exit `goto cleanup;` error handling so partial allocations and file descriptors never leak on error paths.

## Key Primitives & Workflows
1. **Safe String & Buffer Handling**:
   - Always pass `(buf, buf_len)` pairs; prefer `snprintf` over `sprintf`/`strcpy`.
   - Check integer overflow (`SIZE_MAX / count < elem_size`) before multiplying allocation sizes.
2. **System & POSIX I/O**:
   - Check every syscall return value (`< 0`), handle `EINTR` on blocking I/O, and handle partial `read`/`write` in loops.
   - Use `epoll` / `kqueue` for scalable non-blocking I/O multiplexing.
3. **Error Handling & Cleanup**:
   - Structure functions with `int rc = -1;` and `goto out;` cleanup labels to release locks, FDs, and heap memory in reverse acquisition order.
4. **Debugging & Static Analysis**:
   - Compile with `-std=c11 -Wall -Wextra -Wpedantic -fsanitize=address,undefined` and verify with `valgrind --leak-check=full`.

## Production Pitfalls
- **Use-after-free / double-free**: set pointers to `NULL` after `free()` in teardown paths.
- **Signed/unsigned comparison & UB**: signed integer overflow is undefined behavior; use `size_t` for sizes/indices and `uint32_t`/`int64_t` for fixed-width protocols.
- **Missing `NUL` terminator**: `strncpy` does not guarantee null-termination when truncated.

## Verification Checklist
- [ ] Compiles cleanly with `-Wall -Wextra -Wpedantic`.
- [ ] All error paths tested under ASan/UBSan and Valgrind with 0 leaks.
- [ ] Buffer lengths and syscall return values checked at every boundary.
