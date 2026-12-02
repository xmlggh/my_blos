---
title: Markdown 写作速查
date: 2026-12-02 11:00:00
tags:
  - Markdown
categories:
  - 参考
cover: /images/cover-markdown.jpg
excerpt: Hexo + NexT 支持的 Markdown 扩展语法速查，包括代码块、表格、提示框、Tabs、Mermaid 图表等。
---

## 标题

```markdown
# H1 一级标题
## H2 二级标题
### H3 三级标题
```

## 代码块

支持 **N 多语言高亮**，代码块右上角有一键复制按钮：

```javascript
// JavaScript 示例
function greet(name) {
  return `Hello, ${name}!`;
}
console.log(greet('World'));
```

```python
# Python 示例
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a

print(fibonacci(10))  # 55
```

```bash
# 终端命令
npx hexo server --debug
```

## 表格

| 语法 | 效果 | 说明 |
|------|------|------|
| **粗体** | **粗体** | 两端加 `**` |
| *斜体* | *斜体* | 两端加 `*` |
| ~~删除线~~ | ~~删除线~~ | 两端加 `~~` |
| `代码` | `代码` | 两端加 `` ` `` |
| [链接](url) | [链接](https://example.com) | 方括号 + 圆括号 |

## NexT 扩展标签

### Note 提示框

```markdown
{% note success %}
✅ 操作成功！
{% endnote %}

{% note warning %}
⚠️ 注意事项
{% endnote %}

{% note danger %}
🚫 危险操作
{% endnote %}

{% note info %}
ℹ️ 这是一条信息
{% endnote %}
```

效果：

{% note success %}
✅ 操作成功！
{% endnote %}

{% note warning %}
⚠️ 注意事项
{% endnote %}

{% note danger %}
🚫 危险操作
{% endnote %}

{% note info %}
ℹ️ 这是一条信息
{% endnote %}

### Tabs 标签页

```markdown
{% tabs %}
{% tab JavaScript %}
console.log('Hello');
{% endtab %}
{% tab Python %}
print('Hello')
{% endtab %}
{% endtabs %}
```

### 代码块折叠

````markdown
```bash
#hexo_fold
npx hexo clean
npx hexo generate
npx hexo deploy
```
````

## 图片

```markdown
![alt 文本](/images/example.png)

<!-- 支持响应式和懒加载（NexT 自动处理）-->
```

## Mermaid 图表

> 需要在 `_config.next.yml` 中开启 `mermaid.enable: true`

```mermaid
graph TD
    A[Markdown 写作] --> B{Hexo 构建}
    B --> C[public/ 静态文件]
    C --> D[GitHub Actions]
    D --> E[GitHub Pages]
    E --> F[全球 CDN 用户访问]
```

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as GitHub
    participant A as Actions
    participant P as Pages
    U->>G: git push
    G->>A: 触发 workflow
    A->>A: npm ci & hexo generate
    A->>P: 上传 public/
    P->>U: 自动部署完成 ✅
```

## 引用

> 这是一段引用文字。
> 可以有多行。

## 列表

- 无序列表项 1
- 无序列表项 2
  - 嵌套项
  - 嵌套项
- 无序列表项 3

1. 有序列表项 1
2. 有序列表项 2
3. 有序列表项 3

## 数学公式

行内：`$E = mc^2$` 显示为 $E = mc^2$

块级：

`$$\int_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}$$`

$$\int_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}$$

> ⚠️ 使用数学公式需要在文章 front-matter 添加 `mathjax: true`，并安装对应插件。

---

写完后在浏览器里预览一下效果，满意就 commit + push 吧 🚀
