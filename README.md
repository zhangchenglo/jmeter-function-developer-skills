# JMeter Functions Developer

一个用于开发 Apache JMeter 自定义函数的 Skills

## 简介

这个 Skill 可以帮助你使用 Java 和 JavaFaker 库快速创建各种 JMeter 自定义函数。通过交互式对话，它会自动生成符合 JMeter 规范的函数代码，包括：

- **随机数据生成函数**：姓名、电话、邮箱、身份证、地址、IP、血型等
- **日期时间函数**：随机日期、时间生成、日期格式化
- **自定义业务逻辑函数**：根据你的需求生成任意 JMeter 函数

## 安装方法

### 方法一：手动安装

克隆或下载此 skill：
```bash
git clone https://github.com/your-repo/jmeter-functions-developer.git
```

Claude Code:

放在Claude Code 安装目录 skills 文件夹下：

~~~~
~/claude/skills/jmeter-functions-developer
~~~~



## 使用方法

### 开始使用

1. 在 Claude Code 中召唤此 skill 或直接描述你的需求，例如：
   ```
   我想调用/jmeter-functions-developer 这个skills 来实现创建一个生成随机中文姓名的 JMeter 函数 
   ```

2. Skill 会引导你完成以下步骤：
   - 检测项目结构
   - 选择函数类型
   - 配置参数
   - 选择代码模板
   - 生成函数类
   - 构建 JAR 包
   - (可选) 生成单元测试
   - 部署到 JMeter

### 工作流程

1. **检测项目**：Skill 会检测当前目录是否存在 `jmeter-functions` 项目，如果你有类似于二次开发jmeter函数的项目工程，则不会重复创建`jmeter-functions`项目，会让你选择是否使用本地的项目，如果没有，则创建新的项目工程
2. **选择类型**：随机数据、日期时间、或自定义业务逻辑
3. **配置参数**：交互式收集参数信息（名称、是否必填、类型、默认值）
4. **预览代码**：生成代码预览供确认
6. **生成代码**：创建函数类文件
7. **构建打包**：执行 Maven 打包命令
8. **部署提示**：将 JAR 复制到 JMeter 的 `lib/ext` 目录

## 代码模板

Skill 提供 6 种常用模板，适配不同场景：

| 模板 | 场景 |
|------|------|
| A | 无参数函数（如随机中文名） |
| B | 单个必填参数（如带区号的电话） |
| C | 多个必填参数（如范围随机数） |
| D | 可选参数（如可指定域名的邮箱） |
| E | 纯业务逻辑（无需 JavaFaker） |
| F | 带参数验证和错误处理 |

## 使用示例

### 示例 1：创建随机中文姓名函数

```
> 我想创建一个生成随机中文姓名的 JMeter 函数

✅ 检测到项目结构
✅ 生成函数类: RandomChineseName.java
✅ 构建完成: target/jmeter-functions-1.0-SNAPSHOT.jar

在 JMeter 中使用: ${__RandomChineseName()}
```

### 示例 2：创建随机年龄函数

```
> 创建一个随机年龄函数，参数是最小年龄和最大年龄

✅ 已创建 RandomAge.java
✅ 参数配置: minAge(必填), maxAge(必填)
✅ 支持参数验证

在 JMeter 中使用: ${__RandomAge(18, 60)}
```

## JMeter 中使用

1. 构建 JAR：
   ```bash
   cd jmeter-functions
   mvn clean package -DskipTests
   ```

2. 复制到 JMeter 的 `lib/ext` 目录：
   - **Windows**: `<JMeter>/lib/ext/`
   - **macOS**: `/Applications/ApacheJMeter.app/Contents/Resources/app/lib/ext/`
   - **Linux**: `/opt/jmeter/lib/ext/`

3. 重启 JMeter

4. 在测试计划中使用：
   ```
   ${__RandomChineseName()}
   ${__RandomPhoneNumber(+86)}
   ${__RandomAge(18, 60)}
   ${__RandomEmail(@company.com)}
   ```

## JavaFaker 数据类型速查

| 数据类型 | 方法 |
|----------|------|
| 中文姓名 | `faker.name().fullName()` |
| 电话号码 | `faker.phoneNumber().cellPhone()` |
| 邮箱地址 | `faker.internet().emailAddress()` |
| 密码 | `faker.internet().password(min, max, upper, special)` |
| 地址 | `faker.address().fullAddress()` |
| 血型 | `faker.blood().type()` |
| 公司名称 | `faker.company().name()` |
| 职位标题 | `faker.job().title()` |
| 随机字符串 | `faker.lorem().characters(length)` |
| 出生日期 | `faker.date().birthday()` |

## 注意事项

1. **函数命名**：函数 key 必须以 `__` 开头
2. **参数验证**：使用 `checkParameterCount()` 验证参数个数
3. **参数获取**：通过 `CompoundVariable.execute()` 获取参数值
4. **JAR 部署**：将 JAR 放入 `lib/ext` 目录后需重启 JMeter
