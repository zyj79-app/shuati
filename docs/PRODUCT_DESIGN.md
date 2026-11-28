# 产品与技术设计（第一阶段）

## 1. 目标

在 AnkiDroid 的 Android 基础上开发中文刷题应用，支持文档导入、题库练习、模拟考试和错题回顾。

## 2. 核心用户流程

1. 导入题库文件。
2. 系统解析题目并预览。
3. 用户确认导入或修正无法识别的题目。
4. 用户选择练习模式或模拟考试。
5. 用户提交答案并查看解析。
6. 系统记录答题、错题、用时和得分。

## 3. 支持题型

### 单选题

- 只有一个正确答案。
- 支持 2 至 8 个选项。
- 结果可选择立即反馈或交卷后反馈。

### 多选题

- 至少一个正确答案。
- 支持部分选中时判定为错误。
- 支持以逗号、空格或中文顿号分隔答案。

### 判断题

- 支持“对/错”“正确/错误”“是/否”“T/F”等答案表示。
- 内部统一保存为布尔值。

## 4. 文档导入

### TXT

- 支持 UTF-8/GB18030。
- 按题目段落、题型标记和答案标记解析。
- 解析失败的题目保留在导入预览中供人工修正。

### CSV

- 第一行为表头。
- 建议字段：`type,question,option_a,option_b,option_c,option_d,answer,analysis,tags`。
- 可兼容常见分隔符和引号格式。

### DOC/DOCX

- 不直接解析任意版式。
- 第一阶段提取段落文本，再复用 TXT 解析规则。
- 表格题库可在后续版本中转换为结构化题目。

### PDF

- PDF 文字版：提取文本并按题目规则解析。
- 扫描版：可接入 OCR；不保证公式、图像和复杂版式完全识别。
- 原始页码、图片和公式可作为题目附件保留。

## 5. 模拟考试

- 可按题库、题型和标签筛选题目。
- 支持固定数量、随机抽题和顺序抽题。
- 支持设置考试时长。
- 倒计时结束自动交卷。
- 用户可标记、跳过和回看题目。
- 交卷后展示得分、答错题目、用时和解析。

## 6. 数据模型草案

```kotlin
enum class QuestionType {
    SINGLE_CHOICE,
    MULTIPLE_CHOICE,
    TRUE_FALSE
}

data class Question(
    val id: String,
    val type: QuestionType,
    val question: String,
    val options: List<String> = emptyList(),
    val correctAnswers: List<String>,
    val analysis: String = "",
    val tags: List<String> = emptyList(),
)

data class ExamAttempt(
    val id: String,
    val questionIds: List<String>,
    val answers: Map<String, List<String>>,
    val startedAt: Long,
    val submittedAt: Long?
)
```

## 7. 建议技术方案

- 保留现有 AnkiDroid/Kotlin/Android 架构。
- 题库解析放入独立模块，减少对现有复习逻辑的侵入。
- 首先实现纯文本和 CSV 解析。
- DOCX 使用 Apache POI 或受控的轻量文档解析方案。
- PDF 使用 Android 可用且许可证兼容的 PDF 库。
- 解析失败时保留原始文本，不丢题、不静默猜答案。
- 考试记录使用本地数据库持久化。

## 8. 分阶段路线图

### 阶段一：规划与原型

- 完成需求、格式和数据模型。
- 添加可测试的示例题库。
- 建立 APK 与文档构建说明。

### 阶段二：TXT/CSV 导入

- 实现题目解析、预览和确认导入。
- 实现单选、多选、判断练习。
- 实现错题与答题统计。

### 阶段三：DOC/DOCX 与 PDF

- 提取文档文本和段落。
- 实现可人工修正的导入工作流。
- 对扫描版提供 OCR 可选能力。

### 阶段四：模拟考试

- 随机抽题、计时、标记、交卷和成绩报告。
- 支持考试配置保存与历史记录。

### 阶段五：发布

- 完成应用图标、启动页、中文文案和隐私声明。
- GitHub Actions 生成 APK。
- 发布签名说明、升级方式和版本说明。

## 9. 验收标准

- 导入至少 100 道 TXT/CSV 题目无崩溃。
- 三种题型均可正确作答与判分。
- 无法识别题目可在界面中修正，不会被静默丢弃。
- 模拟考试可计时、交卷并保存成绩。
- main 分支提交触发 APK 构建产物。
