---
name: migrate-to-shoehorn
description: 把测试文件里的 `as` 类型断言迁移到 @total-typescript/shoehorn。适用于用户提到 shoehorn、想替换测试中的 `as`，或需要只造一部分测试数据时。
---

# 迁移到 Shoehorn

## 为什么用 shoehorn？

`shoehorn` 让你在测试里只传部分数据，同时仍然让 TypeScript 满意。它用类型安全的替代写法取代 `as` 断言。

**只用于测试代码。** 永远不要在 production code 里用 shoehorn。

测试里用 `as` 的问题：

- 大家被训练成不去用它
- 必须手动指定目标类型
- 故意造错数据时得写两次（`as unknown as Type`）

## 安装

```bash
npm i @total-typescript/shoehorn
```

## 迁移范式

### 只需要少数属性的大对象

改造前：

```ts
type Request = {
  body: { id: string };
  headers: Record<string, string>;
  cookies: Record<string, string>;
  // ...20 more properties
};

it("gets user by id", () => {
  // Only care about body.id but must fake entire Request
  getUser({
    body: { id: "123" },
    headers: {},
    cookies: {},
    // ...fake all 20 properties
  });
});
```

改造后：

```ts
import { fromPartial } from "@total-typescript/shoehorn";

it("gets user by id", () => {
  getUser(
    fromPartial({
      body: { id: "123" },
    }),
  );
});
```

### `as Type` → 换成 `fromPartial()`

改造前：

```ts
getUser({ body: { id: "123" } } as Request);
```

改造后：

```ts
import { fromPartial } from "@total-typescript/shoehorn";

getUser(fromPartial({ body: { id: "123" } }));
```

### `as unknown as Type` → 换成 `fromAny()`

改造前：

```ts
getUser({ body: { id: 123 } } as unknown as Request); // wrong type on purpose
```

改造后：

```ts
import { fromAny } from "@total-typescript/shoehorn";

getUser(fromAny({ body: { id: 123 } }));
```

## 什么时候用哪一个

| 函数            | 用在什么场景                                         |
| --------------- | ---------------------------------------------------- |
| `fromPartial()` | 传部分数据、但希望仍然通过类型检查                   |
| `fromAny()`     | 传故意造错的数据（保留自动补全）                     |
| `fromExact()`   | 强制传完整对象（之后可以再换成 fromPartial）          |

## 工作流

1. **摸清情况** —— 先问用户：
   - 哪些测试文件里的 `as` 断言在制造麻烦？
   - 是不是在处理大对象、但只关心其中几个属性？
   - 是否需要传故意造错的数据来测错误路径？

2. **安装并迁移**：
   - [ ] 安装：`npm i @total-typescript/shoehorn`
   - [ ] 找出测试文件里的 `as` 断言：`grep -r " as [A-Z]" --include="*.test.ts" --include="*.spec.ts"`
   - [ ] 把 `as Type` 换成 `fromPartial()`
   - [ ] 把 `as unknown as Type` 换成 `fromAny()`
   - [ ] 补上从 `@total-typescript/shoehorn` 里来的 import
   - [ ] 跑一遍类型检查验证
