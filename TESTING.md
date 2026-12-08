---
title: 测试代码规范补充
---

# 测试代码规范补充

本补充面向 C 测试代码，与 `SKILL.md` 配合使用，框架无关（Unity、CMocka、自研断言宏均可，下文以 `TEST_ASSERT_EQ(expected, actual)` 示意）。测试代码同样遵循通用规则；本文件只写测试特有规则，并明确哪些通用规则在测试中放宽。平台相关的测试分层见 `MCU_RTOS.md` 和 `LINUX_USERSPACE.md`。

## 1. 放宽与不放宽的通用规则

**Rules**:
- 放宽魔法数字：测试输入和期望值可直接写字面量；缓冲区大小、协议长度等边界值仍引用生产代码的宏，常量变化时测试自动跟随。
- 放宽函数长度与嵌套：测试函数保持线性，不写分支和循环；多组数据用表驱动（第 4 节）。
- 不放宽：大括号换行、`s_`/`p_` 命名前缀、中文注释、返回值检查、资源配对。
- 期望值写字面量，不在测试里重新计算被测逻辑，否则测试会和实现一起出错。

## 2. 文件组织与命名

**Rules**:
- `test_<module>.c` 对应 `<module>.c`；测试函数命名为 `test_<被测函数>_<条件>_<预期>`，让名字本身说明意图。
- 测试文件内的辅助对象用 `s_` 前缀，辅助函数标记 `static`。
- 测试只走公共 API。需要重置模块内部 `s_` 状态时，模块提供受 `UNIT_TEST` 宏保护的 `<module>_reset_for_test()`；`#include "module.c"` 仅作为纯静态逻辑小模块的备选。
- 注释只写场景背景或为什么这样构造输入，不复述断言。

## 3. 单个测试的结构

**Rules**:
- 一个测试只验证一个行为，按 Arrange / Act / Assert 三段书写，段间用空行分隔。
- 每个测试开头重置被测模块状态，测试之间不依赖执行顺序。
- 断言失败信息应包含期望值与实际值；断言宏的统一约定由项目选定的框架决定。

**Examples**:

❌ **Bad**:
```c
// 名字不说明意图，一个测试验证多件事，断言依赖内部状态
void test1(void)
{
    uint8_t d[4] = {1, 2, 3, 4};
    TEST_ASSERT_EQ(ERROR_SUCCESS, uart_tx_write(d, 4));
    TEST_ASSERT_EQ(4, s_tx_write_idx);
    TEST_ASSERT_EQ(ERROR_SUCCESS, uart_tx_write(d, 4));
}
```

✅ **Good**:
```c
void test_uart_tx_write_len_exceeds_max_returns_invalid_param(void)
{
    uint8_t data[PACKET_MAX_LEN + 1U] = {0};
    uart_reset_for_test();

    ErrorCode_t result = uart_tx_write(data, PACKET_MAX_LEN + 1U);

    TEST_ASSERT_EQ(ERROR_INVALID_PARAM, result);
}
```

<!-- TESTING_TODO: 第 4～8 节（表驱动用例、覆盖重点、测试替身与确定性、测试程序的两种形态、审查清单）待补 -->
