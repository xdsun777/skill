---
name: file-find-optimize
description: 文件查找、内容搜索、内容总结与优化技能。提供高效的 find/grep 搜索模式、文件内容结构化总结方法，以及代码/文本优化建议的生成模式。
allowed-tools: Bash(find:*) Bash(grep:*) Bash(ls:*) Read Write Edit
---

# 文件查找与优化 Skill

在代码库中快速定位文件、搜索内容，并对找到的文件进行结构化总结和优化建议。

## 何时使用

- 用户要求"找到包含 XXX 的文件"、"搜索 XXX 内容"
- 用户要求"总结/分析这个文件"、"这段代码有什么问题"
- 用户要求"优化/改进这段代码"、"重构这个文件"
- 需要梳理项目结构和关键文件时

## 工作流程

```
1. 查找文件 (find/ls) → 2. 搜索内容 (grep) → 3. 阅读文件 (Read) → 4. 总结/优化 (分析+输出)
```

---

## 一、文件查找

### 1.1 按名称查找

```bash
# 精确名称查找
find . -name "config.py" -type f

# 模糊匹配（通配符）
find . -name "*.py" -type f
find . -name "*test*" -type f

# 忽略大小写
find . -iname "README*" -type f

# 限制深度
find . -maxdepth 2 -name "*.md" -type f

# 排除目录
find . -name "*.py" -not -path "*/node_modules/*" -not -path "*/.git/*"
```

### 1.2 按属性查找

```bash
# 最近修改的文件（24小时内）
find . -mtime -1 -type f

# 大文件（>1MB）
find . -size +1M -type f

# 空文件
find . -empty -type f

# 特定目录下的文件
find src/ tests/ -name "*.py" -type f
```

### 1.3 列出目录结构

```bash
# 树状显示（限制深度）
ls -R | grep ":$" | head -50

# 一级子目录
ls -d */ 2>/dev/null
```

---

## 二、内容搜索

> 环境未安装 ripgrep(rg)，使用 GNU grep。grep 比 rg 慢 5-10 倍，但功能完整。

### 2.1 基础搜索

```bash
# 递归搜索固定字符串（最常用）
grep -r "关键词" --include="*.py" .

# 忽略大小写
grep -ri "keyword" --include="*.md" .

# 显示行号
grep -rn "def main" --include="*.py" .

# 只列出包含匹配的文件名
grep -rl "TODO" --include="*.py" .

# 统计匹配次数
grep -rc "import" --include="*.py" . | grep -v ":0$"
```

### 2.2 正则搜索

```bash
# 扩展正则
grep -rE "def (test_|setUp|tearDown)" --include="*.py" .

# 反向匹配（不包含某模式的行）
grep -rv "^#" --include="*.py" . | head -50

# 匹配多个模式（或）
grep -rE "TODO|FIXME|HACK|XXX" --include="*.py" .
```

### 2.3 上下文搜索

```bash
# 显示匹配行的前后各3行上下文
grep -rC 3 "error" --include="*.py" .

# 只显示之后的行
grep -rA 5 "class " --include="*.py" .
```

### 2.4 排除目录

```bash
# 排除常见非源码目录
grep -r "pattern" \
  --exclude-dir={node_modules,.git,__pycache__,venv,dist,build} \
  --include="*.py" .
```

---

## 三、内容总结

### 3.1 总结流程

当需要总结文件时，按以下步骤：

1. **通读文件**：用 `Read` 工具读取完整文件（或分块读取大文件）
2. **识别结构**：提取类、函数、主要逻辑块
3. **归纳要点**：用简洁语言描述每个部分的作用
4. **输出总结**：按以下模板组织

### 3.2 总结模板

```
## 文件：{文件名}

**用途**：一句话概述

**结构**：
- {主要类/模块1}：{作用}
- {主要函数/方法2}：{作用}
- {关键配置/常量}：{说明}

**关键逻辑**：
1. {核心流程步骤1}
2. {核心流程步骤2}

**依赖**：
- 外部：{列出关键外部库/API}
- 内部：{列出引用的内部模块}

**注意事项**：{任何值得注意的点，如魔法数字、硬编码路径等}
```

### 3.3 多文件总结

```
## 项目概览：{目录/模块名}

**文件清单**（{N}个文件）：
| 文件 | 用途 | 行数 |
|------|------|------|
| main.py | 入口，路由注册 | ~120 |
| config.py | 配置管理 | ~80 |

**核心流程**：
{main.py} → {handler.py} → {service.py} → {db.py}
```

---

## 四、内容优化

### 4.1 优化检查清单

阅读代码/文本时，逐项检查：

| 类别 | 检查点 |
|------|--------|
| **可读性** | 变量/函数命名是否清晰？有无无意义缩写？ |
| **冗余** | 是否有重复代码块？是否有无用导入/变量？ |
| **健壮性** | 是否有未处理的边界情况？空值/NULL是否被处理？ |
| **简洁性** | 逻辑是否过度复杂？能否用更简单的方式实现？ |
| **一致性** | 风格是否与项目其他部分一致？ |

### 4.2 优化输出模板

```
## 优化建议：{文件名}

### 发现的问题

1. **[严重/中等/轻微] {问题标题}**
   - 位置：第 {N} 行
   - 现状：{当前代码/文本}
   - 问题：{为什么不好}
   - 建议：{改进方案}

2. ...

### 建议修改

**修改1**：{问题标题}
```diff
- 旧代码
+ 新代码
```

### 优化后预期效果
- {可量化的改进点}
```

### 4.3 优化原则

- **最小改动**：只改需要改的，不碰无关代码
- **匹配风格**：新代码延续项目现有风格
- **不引入风险**：不改动有外部依赖的接口签名
- **先总结再优化**：确保理解原逻辑后再提出修改

---

## 五、常用组合模式

### 5.1 项目快速梳理

```bash
# 1. 了解项目结构
find . -maxdepth 2 -name "*.py" -not -path "*/__pycache__/*" | sort

# 2. 找入口文件
grep -rl 'if __name__.*==.*__main__' --include="*.py" .

# 3. 找配置文件
find . -name "*.yaml" -o -name "*.yml" -o -name "*.toml" -o -name "*.json" -o -name ".env*"
```

### 5.2 代码质量快速扫描

```bash
# 查找 TODO/FIXME
grep -rnE "TODO|FIXME|HACK|XXX" --include="*.py" .

# 查找长函数（超过50行的函数定义区域）
grep -n "def " --include="*.py" -A 50 . | head -200

# 查找硬编码字符串（可能应提取为常量）
grep -rE "'[^']{20,}'" --include="*.py" . | head -30
```

### 5.3 依赖分析

```bash
# 查找所有 import 语句
grep -rh "^import\|^from" --include="*.py" . | sort -u

# 查找文件间引用关系
grep -r "from module_name" --include="*.py" .
```

---

## 六、大文件处理策略

对于超过 2000 行的文件，避免一次性读取全文：

1. **先读头部**：`Read file offset=1 limit=100` 了解导入和类定义
2. **搜索关键函数**：`grep -n "def \|class " file.py` 定位结构
3. **按需读取**：根据搜索定位的行号，精确读取关键段落
4. **逐段总结**：每段总结完后再读取下一段
