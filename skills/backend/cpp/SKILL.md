---
name: sde-cpp
description: >-
  Modern C++ (C++17/C++20) systems and backend engineering workflow. Use when
  implementing RAII resource management, lock-free or mutex concurrency, CMake
  builds, pybind11/CUDA bindings, or debugging memory safety with Sanitizers.
---

# C++ Back-End Skill

## Core Mental Model
- **RAII (Resource Acquisition Is Initialization)**: every heap allocation, file descriptor, mutex lock, and CUDA/NVLink handle must be owned by a scope-bound object (`std::unique_ptr`, `std::lock_guard`, custom RAII wrapper).
- **Zero-overhead abstractions**: pass large read-only objects by `const T&` or `std::string_view` / `std::span`; move (`std::move`) rather than copy when transferring ownership.

## Key Primitives & Workflows
1. **Ownership & Lifetime**:
   - Default to value semantics and `std::unique_ptr`; use `std::shared_ptr` only for genuine shared ownership across threads/graphs.
   - Prefer `std::span` / `std::string_view` for non-owning views, ensuring the underlying buffer outlives the view.
2. **Concurrency**:
   - Protect shared mutable state with `std::mutex` + `std::scoped_lock` (avoids multi-lock deadlocks) and `std::condition_variable` or atomics (`std::atomic` with explicit memory ordering).
   - Use `std::jthread` (C++20) for cooperative cancellation (`std::stop_token`).
3. **Build & Tooling**:
   - Configure `CMake` with out-of-source builds, `CMAKE_EXPORT_COMPILE_COMMANDS=ON`, and `-Wall -Wextra -Werror`.
   - Always run tests under **ASan + UBSan** (`-fsanitize=address,undefined`) and **TSan** (`-fsanitize=thread`) for concurrent code.

## Production Pitfalls
- **Dangling `string_view` / `span`**: returning a view to a temporary `std::string` or local vector.
- **Iterator invalidation**: mutating `std::vector` (`push_back`, `erase`) while iterating over it.
- **Data races & ABI mismatches**: mixing Debug/Release or incompatible `libstdc++` ABIs across shared libraries (`pybind11`).

## Verification Checklist
- [ ] Builds cleanly with `-Wall -Wextra` and zero warnings.
- [ ] Unit tests pass under AddressSanitizer + UndefinedBehaviorSanitizer.
- [ ] Concurrent paths tested under ThreadSanitizer with zero data-race reports.
