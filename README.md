# 刷题（shuati）

基于 [AnkiDroid](https://github.com/ankidroid/Anki-Android) 的安卓刷题应用项目。

本项目保留上游 GPL-3.0 许可，并计划在原有间隔复习能力上增加：

- PDF、Word 文档题库导入
- TXT/CSV/Anki 题库导入
- 单选题、多选题、判断题
- 模拟考试、计时与交卷
- 错题本、得分统计与答案解析
- 自动生成可安装的 Android APK

## 第一阶段范围

第一阶段以产品与技术规划为主：

- 确定题目统一数据模型
- 明确导入格式与解析规则
- 设计练习、考试和错题流程
- 规划 Android 模块与依赖
- 制定分阶段开发与构建方案

详细需求与技术方案见 `docs/PRODUCT_DESIGN.md`。

## 题库格式（第一版草案）

纯文本题库可使用以下格式：

```text
[单选]
题目：下列哪个选项是安卓系统开发语言？
A. C
B. Kotlin
C. CSS
D. SQL
答案：B
解析：Kotlin 是 Android 官方支持的开发语言之一。

[多选]
题目：下列哪些属于安卓四大组��？
A. Activity
B. Service
C. BroadcastReceiver
D. Fragment
答案：A,B,C
解析：Fragment 是 UI 组件，不属于四大组件。

[判断]
题目：Android 是开源操作系统。
答案：对
解析：Android 是开源移动操作系统。
```

## 许可证

本项目是 AnkiDroid 的 Fork，采用 GPL-3.0 许可证。修改、分发或提供衍生服务时，应遵守对应许可证要求，并保留版权及许可证声明。
