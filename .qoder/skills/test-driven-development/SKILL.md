---
name: test-driven-development
description: RED-GREEN-REFACTOR 循环，先写测试再写实现
triggers:
  - 实现任何功能
  - 编写任何代码
  - /opsx:apply 命令执行中
---

# 测试驱动开发技能

## 核心原则

**先写测试，永远如此。没有例外，没有捷径。**

## RED-GREEN-REFACTOR 循环

### 1. RED（写失败的测试）

```javascript
// 先写测试，描述期望行为
it('应该计算有效输入的总价', () => {
  const result = calculateTotal([{ price: 10, qty: 2 }]);
  expect(result).toBe(20);
});
// 运行测试 → 确认失败（红色）
```

**要求：**
- 测试描述期望行为
- 测试必须失败（因为实现还不存在）
- 只写一个测试

### 2. GREEN（写最少的代码）

```javascript
// 写最少的代码让测试通过
export function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price * item.qty, 0);
}
// 运行测试 → 确认通过（绿色）
```

**要求：**
- 只写让测试通过的代码
- 不要过度设计
- 不要提前优化

### 3. REFACTOR（优化）

```javascript
// 在测试通过的情况下改进代码
export function calculateTotal(items) {
  validateItems(items);
  return items.reduce((sum, { price, qty }) => sum + price * qty, 0);
}
// 运行测试 → 确认仍然通过
```

**要求：**
- 测试必须保持通过
- 改进代码质量
- 消除重复

## 测试编写顺序

```
1. 正常流程测试
2. 边界条件测试
3. 错误处理测试
4. 集成测试（如需要）
```

## 检查清单

- [ ] 先写了测试
- [ ] 测试确实失败了
- [ ] 写了最少的代码
- [ ] 测试通过了
- [ ] 代码已优化
- [ ] 所有测试仍然通过

## 反模式

- ❌ 先写代码后补测试
- ❌ 一次写多个测试
- ❌ 测试通过前写多余代码
- ❌ 跳过 REFACTOR 步骤
