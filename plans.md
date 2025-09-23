# Cyber项目Zig 0.13.0升级计划

## 【核心判断】
✅ **值得执行**: 这不是无聊的理论练习。Zig 0.13.0带来了LLVM 18支持和重要的工具链升级，解决了真实的编译性能和目标架构支持问题。

## 【关键洞察】
- **数据结构**: 主要破坏性变更集中在标准库API（ComptimeStringMap → StaticStringMap, ChildProcess → process.Child）
- **复杂度**: 可以被简化——大部分是简单的重命名和API调整，不涉及核心架构变更
- **风险点**: Progress API变更可能影响构建系统，但影响范围有限且可控

## 【Linus风格解决方案】

### 阶段0: 预检查验证
*"测试第一，理论滚蛋"*

```bash
# 使用0.13.0编译器进行构建测试
zig build cli
```

**目标**: 识别编译失败的确切位置，获得真实错误信息而非猜测。

### 阶段1: 标准库API重构
*"好的代码没有特例，消除所有分支逻辑"*

#### 1.1 ComptimeStringMap → StaticStringMap
**影响文件**: 4个
- `src/cli.zig:14,36`
- `src/parser.zig:19`
- `src/tokenizer.zig:7`

**操作**:
```zig
// 旧代码
const builtins = std.ComptimeStringMap(void, .{...});
// 新代码
const builtins = std.StaticStringMap(void).initComptime(.{...});
```

#### 1.2 ChildProcess → process.Child
**影响文件**: 3个
- `src/cgen.zig:643`
- `src/std/os.zig:675`
- `src/vm.zig:731,3541,3542`

**操作**:
```zig
// 旧代码
const res = try std.ChildProcess.run(.{...});
var child = std.ChildProcess.init(args.argv, args.allocator);
// 新代码
const res = try std.process.Child.run(.{...});
var child = std.process.Child.init(.{.argv = args.argv, .allocator = args.allocator});
```

### 阶段2: Progress API修复
*"如果实现需要超过3级缩进，重新设计它"*

**影响文件**: `build.zig:563`

**操作**:
```zig
// 旧代码
fn make(step: *std.Build.Step, _: *std.Progress.Node) anyerror!void {
// 新代码
fn make(step: *std.Build.Step, _: std.Progress.Node) anyerror!void {
```

**说明**: 传递Node值而非指针，移除不必要的activate()调用。

### 阶段3: 目录结构调整
*"工具应该直观，不需要解释"*

**操作**:
```bash
# .zig-cache目录会自动创建，确保.gitignore正确
echo ".zig-cache/" >> .gitignore
```

### 阶段4: 验证和测试
*"永远不要破坏用户空间"*

#### 4.1 构建验证
```bash
# 基础构建测试
zig build cli -Doptimize=ReleaseFast
zig build lib -Doptimize=ReleaseFast
zig build web-lib -Doptimize=ReleaseFast
```

#### 4.2 测试套件验证
```bash
# 完整测试
zig build test
zig build unit-test
zig build behavior-test
zig build trace-test
```

#### 4.3 跨平台验证
```bash
# WASM构建测试
zig build build-test -Doptimize=ReleaseFast -Dtarget=wasm32-wasi
```

## 【执行顺序】
*"按依赖关系递进，原子化操作"*

1. **先修复编译错误** - 让代码能够通过编译
2. **再修复链接错误** - 让程序能够构建成功
3. **最后修复运行时错误** - 让程序能够正确执行

## 【不做什么】
*"解决不存在的问题就是制造问题"*

❌ **不重构现有架构** - 升级不是重写的借口
❌ **不优化非关键路径** - 专注于破坏性变更修复
❌ **不引入新依赖** - 保持最小变更原则
❌ **不修改核心VM逻辑** - 除非编译器强制要求

## 【成功标准】
*"可测量的结果，不是感觉"*

1. ✅ 所有原有构建目标成功编译
2. ✅ 所有测试套件通过
3. ✅ 生成的二进制文件功能完整
4. ✅ 跨平台构建正常工作
5. ✅ 性能无明显回退

---

**核心原则**: *"这是工程问题，不是学术练习。快速、安全、最小化变更。"*

**预计工期**: 1-2个工作日，包括测试验证。

**风险评估**: 低风险。主要是API重命名，没有语义变更。