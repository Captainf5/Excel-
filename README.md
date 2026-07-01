# Excel 公式练习台

> 为博派AI数据分析课程学员提供的在线交互式 Excel 公式练习工具

## 📋 功能特性

- ✅ **3 大公式分类**：查找引用、逻辑判断、统计聚合
- ✅ **6 道精选题目**：覆盖 VLOOKUP、INDEX+MATCH、IF、SUMIF、COUNTIFS 等高频函数
- ✅ **即时判题反馈**：输入公式后 AI 智能验证，立即显示对错
- ✅ **详细解析**：每道题提供正确答案、公式解析和使用提示
- ✅ **进度追踪**：实时显示答题进度
- ✅ **响应式设计**：支持电脑、平板、手机多端访问

## 🚀 在线访问

**部署方式 1：GitHub Pages（推荐）**

1. 在 GitHub 创建新仓库，例如 `excel-formula-trainer`
2. 上传 `index.html` 到仓库根目录
3. 进入仓库 Settings → Pages → Source 选择 `main` 分支
4. 几分钟后访问：`https://你的用户名.github.io/excel-formula-trainer/`

**部署方式 2：Vercel（更快）**

1. 访问 [vercel.com](https://vercel.com)，登录 GitHub 账号
2. 点击 "New Project" → 导入 GitHub 仓库
3. 一键部署，获得专属域名（支持自定义）

**部署方式 3：本地使用**

直接双击 `index.html` 在浏览器中打开即可使用（无需服务器）

## 📦 文件结构

```
06-Bopai Skills/
├── index.html          # 完整的单页应用（HTML + CSS + JS）
└── README.md           # 本文档
```

## 🎯 使用说明

### 学员端操作
1. 打开练习台网页
2. 选择想要练习的公式分类
3. 阅读场景和数据表，理解题目要求
4. 在输入框中填写 Excel 公式（以 `=` 开头）
5. 点击"提交答案"，系统立即判题并给出反馈
6. 点击"💡 需要提示？"可查看解题思路

### 题目设计逻辑
- **场景真实**：所有题目来源于真实工作场景（销售、人事、财务等）
- **难度递进**：每个分类从简单到困难，循序渐进
- **多种写法**：接受多种正确写法（绝对引用、相对引用、列引用）

## 🔧 扩展开发

### 添加新题目
在 `index.html` 中找到 `questionBank` 对象，按以下格式添加：

```javascript
{
    id: 7,  // 唯一ID
    difficulty: 'medium',  // easy | medium | hard
    scenario: '场景描述',
    data: [  // 数据表格
        ['列名1', '列名2'],
        ['数据1', '数据2']
    ],
    question: '题目问题',
    answers: ['=正确答案1', '=正确答案2'],  // 支持多种写法
    correctFormula: '=推荐的标准答案',
    explanation: '公式解析',
    hint: '解题提示'
}
```

### 接入真实 AI 判题
当前使用规则引擎验证。如需接入 LLM API（如 OpenAI、文心一言）：

1. 在 `checkAnswer()` 函数中添加 API 调用
2. 发送用户公式 + 题目上下文给 AI
3. 让 AI 判断语义是否正确（不仅限于字符串匹配）

示例代码片段：
```javascript
async function checkAnswerWithAI(userFormula, question) {
    const response = await fetch('你的AI API端点', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            prompt: `用户公式：${userFormula}\n题目要求：${question.question}\n正确答案：${question.correctFormula}\n请判断用户公式是否正确。`
        })
    });
    const result = await response.json();
    return result.isCorrect;
}
```

## 📊 技术栈

- **纯前端实现**：HTML5 + CSS3 + Vanilla JavaScript
- **零依赖**：无需 Node.js、npm 或任何框架
- **即插即用**：单文件部署，支持任何静态托管平台

## 🎓 教学价值

此工具可配合以下课程使用：
- 《博AI增效：10倍AI职场办公增效》
- 《博AI增效：AI赋能数据分析实战》
- 企业内训：Excel + AI 数据分析课程

## 📝 后续迭代计划

- [ ] 添加更多公式分类（日期时间、文本处理、数组公式）
- [ ] 题目难度自适应（根据答题正确率推荐题目）
- [ ] 学员答题数据统计（需后端支持）
- [ ] 导出学习报告（PDF 或图片）
- [ ] Power Query 数据清洗练习模块
- [ ] Python/DAX 公式练习

## 👨‍💼 作者

**冯博 | 博派AI增效课创始人**  
- GitHub: [@Captainf5](https://github.com/Captainf5)
- 课程咨询：博派AI官网

---

**License**: MIT  
**版本**: v1.0 (2026-07-01)
