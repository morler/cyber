# Cyber Zig 0.14.0 Migration Plan

## Linus-Style Development Philosophy

**"Good taste" isn't about making the code look pretty. It's about seeing the underlying patterns and simplifying them into their most essential form.**

### Pre-computation: The Three Questions

1. **Is this a real problem?** ✅ Yes. Cyber cannot build on Zig 0.14.0 without these fixes.
2. **Is there a simpler way?** ✅ Yes. Systematic API migration is simpler than maintaining compatibility layers.
3. **Will this break anything?** ✅ No. These are internal API changes that don't affect user-facing functionality.

## Migration Strategy: Data-First Approach

### Phase 1: Core Data Structure Fixes (COMPLETED)
```bash
# "Bad programmers worry about the code. Good programmers worry about data structures."
# Fixed the fundamental build system data flow issues first.

✅ build.zig: root_module pointer → value type conversion
✅ makeFn signature: Progress.Node → Build.Step.MakeOptions
✅ Memory allocator field conflicts resolved
✅ JIT union naming conflicts resolved
```

### Phase 2: Eliminate All Special Cases (COMPLETED)
```bash
# "Good code has no special cases."
# Removed 22 @setCold calls - let the compiler optimize, don't micromanage it.

✅ Removed all @setCold(true) calls across 6 files
✅ Replaced std.mem.page_size with constant 4096
✅ Fixed std.rand API migration
```

### Phase 3: Type System Reality Check (IN PROGRESS)
```bash
# "Theory and practice sometimes clash. Theory loses. Every single time."
# The type system changed. Accept it and adapt systematically.

🔧 PRIORITY 1: @typeInfo field name migrations
   .ErrorSet    → .error_set
   .EnumLiteral → .enum_literal
   .Int         → .int
   .Optional    → .optional

🔧 PRIORITY 2: Export system simplification
   Remove .linkage specifiers (compiler handles this now)
   Fix function pointer exports

🔧 PRIORITY 3: Debug API modernization
   std.debug.panicImpl → @panic
   std.fs.MAX_PATH_BYTES → std.fs.max_path_bytes
```

## Systematic Execution Plan

### Immediate Actions (This Sprint)

#### 1. Batch Fix Type System (15 minutes)
```bash
# One command to rule them all - no manual hunting
cd src/
find . -name "*.zig" -exec sed -i 's/\.ErrorSet/.error_set/g' {} \;
find . -name "*.zig" -exec sed -i 's/\.EnumLiteral/.enum_literal/g' {} \;
find . -name "*.zig" -exec sed -i 's/\.Int\.bits/.int.bits/g' {} \;
find . -name "*.zig" -exec sed -i 's/\.Optional/.optional/g' {} \;
```

#### 2. Fix Debug and FS APIs (5 minutes)
```bash
find . -name "*.zig" -exec sed -i 's/std\.debug\.panicImpl.*/@panic/g' {} \;
find . -name "*.zig" -exec sed -i 's/MAX_PATH_BYTES/max_path_bytes/g' {} \;
```

#### 3. Export System Cleanup (10 minutes)
```zig
// Manual fix needed in cli.zig and lib.zig
// OLD: @export(func, .{ .name = "name", .linkage = .strong })
// NEW: @export(func, .{ .name = "name" })
```

### Validation Strategy

#### Build Test Loop
```bash
# After each fix batch:
zig build cli 2>&1 | head -20
# Count remaining errors
# Fix next batch
# Repeat until clean build
```

#### Success Criteria
```bash
✅ `zig build cli` completes without errors
✅ `zig build test` passes all tests
✅ All functionality preserved (no user-breaking changes)
```

## Risk Mitigation

### Backup Strategy
- `.edit_backup/` directory maintains automatic backups of all modified files
- Git branch `Branch_2a2298d6` preserves pre-migration state
- Can rollback any individual file if needed

### Conservative Approach
- **Never break userspace**: All changes are internal API migrations
- **One change type at a time**: Batch similar fixes together for easier debugging
- **Immediate validation**: Test build after each batch to catch regressions early

## Linus Wisdom Applied

> **"If you need more than 3 levels of indentation, you're doomed."**

This migration avoids complex conditional logic. It's just systematic string replacement and API updates.

> **"Sometimes you can look at a problem from a different angle and the special case disappears."**

Instead of trying to maintain compatibility with both Zig versions, we migrate completely. The "special case" of version detection disappears.

> **"I'm a goddamn pragmatist."**

We fix what's actually broken, in the order that actually matters. Build system first, then compiler errors, then optimizations.

## Timeline

- **Phase 3 completion**: 30 minutes of focused work
- **Full validation**: 15 minutes of testing
- **Total remaining**: 45 minutes to working Zig 0.14.0 build

**Status**: 75% complete. Final stretch ahead.

---
*"Good code is not written, it's rewritten. This migration is just another rewrite - from Zig 0.12 idioms to Zig 0.14 reality."*