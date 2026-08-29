# 介绍一下LangChain、LangGraph、RAG等是什么？能做什么？需要怎么做？

**用户:**

介绍一下LangChain、LangGraph、RAG等是什么？能做什么？需要怎么做？

**元宝:**

这三个词经常一起出现，但层级不一样：**RAG 是一种"让大模型查资料再回答"的方法论**，**LangChain 是把 LLM、工具、RAG 串成线性管线的框架**，**LangGraph 是 LangChain 团队出的、用"图+状态"编排复杂多步 Agent 的进阶框架**。下面分开讲清楚。

---

## 📌 RAG：Retrieval-Augmented Generation（检索增强生成）

### 是什么

简单说就是：**不让大模型只靠训练记忆答题，而是先去你的知识库里查几篇相关文档，把文档当上下文塞进 prompt，再让 LLM 生成答案**。

它解决的是 LLM 的三个老毛病：

- **知识截止**：模型不知道你公司刚发的文档、2024 年后的新规
- **幻觉**：瞎编细节，RAG 给它"原文依据"就能压住
- **私域数据**：不想微调（贵、慢、难维护），就用检索

### 能做什么

企业内部问答（制度/手册/工单）、客服机器人、论文/法规检索问答、个人知识库助手……凡是"答案主要在某个封闭文档集里"的场景都合适。

### 怎么做（经典 6 步管线）

1. **Data Loading**：用 loader 吃进 PDF / Word / Markdown / 数据库
2. **Chunking**：按段落或滑动窗口切成小块（注意重叠 overlap）
3. **Embedding**：每块转成向量（OpenAI / BGE / text-embedding 都行）
4. **Vector Store**：存进 FAISS / Milvus / Pinecone / PGVector
5. **Retrieval**：用户提问 → 同样 embedding → 余弦相似度召回 top-k
6. **Generation**：把召回片段拼进 prompt → LLM 生成

> 💡 这是"朴素 RAG"。进阶还有 **Query 改写 → 多路召回 → Rerank → 溯源标注**，以及"Agentic RAG"（让 Agent 自己决定要不要再查、去哪查）。

---

## 🔗 LangChain：LLM 应用的"胶水 + 零件箱"

### 是什么

2022 年起家的 LLM 应用框架，**核心是 LCEL（LangChain Expression Language）——把"提示模板 / LLM / 输出解析 / 工具调用"像管道一样 **`prompt | model | parser`** 串起来**，形成有向无环图（DAG），单向流动、不回头。

它给你一堆现成零件：

- Document Loaders / Text Splitters / Embeddings / VectorStores
- Chain（RetrievalQA 就是最经典的 RAG Chain）
- Agent（ReAct 那套"想→做→看结果"）
- Memory（对话历史）

### 能做什么

- 标准 RAG 问答（用户问 → 检索 → 答）
- 单轮工具调用（查天气、翻邮件、跑 SQL）
- 聊天机器人带简单 Memory
- 快速原型验证

### 短板

**原生接近无状态**，每次跑完就丢，要持久化得自己接 Memory；**不支持循环**，流程是开发者预定义好的，LLM 运行时不能"不满意就重做一步"。

> 📊 类比：**LangChain 像工厂流水线**——原料进去，工序固定，成品出来，中途不回头。

---

## 🕸️ LangGraph：让 Agent 能"循环决策"的导演

### 是什么

LangChain 团队 2024 年初出的新库，**基于图（nodes + edges）建模工作流**：

- **Node** = 一个函数或 LCEL 链（干一件事）
- **Edge** = 条件跳转（`add_conditional_edges`，根据运行状态选下一跳）
- **State** = 一个 TypedDict 在节点间传递、被不断修改，显式持久化

关键突破：**支持循环 + 显式状态管理**，LLM 可以在运行时决定"这一步不满意，回到上一步重做"，或者"先让规划 Agent 出计划，再分派给三个执行 Agent"。

### 能做什么（LangChain 干不了的）

- **多 Agent 协作**：主管 Agent 派活 → 检索 Agent / 写码 Agent / 测试 Agent 并行 → 汇总
- **Plan-Execute 模式**：写计划 → 逐步执行 → 看结果 → 修订计划 → 继续
- **Human-in-the-loop**：流程跑到某步等人审，人点了再往下走
- **Agentic RAG**：提问先被改写 → 多路检索 → 若置信度低就换思路再查 → 合成
- **生产级**：checkpointer 做长短记忆、LangGraph Studio 可视化调试，Klarna / Uber 在用

> 📊 类比：**LangGraph 像项目经理**——派活、收结果、不满意打回去重做，记得住每轮聊过啥。

---

## 🆚 三者怎么选（一张表收口）

| 维度 | RAG | LangChain | LangGraph |
| --- | --- | --- | --- |
| 定位 | 方法论（查+答） | 线性 LLM 应用框架 | 图结构状态化 Agent 框架 |
| 流程形态 | — | DAG，单向 | 有向图，**支持循环** |
| 状态 | — | 隐式，需手动接 Memory | **显式 State 对象** |
| 适合 | 私域问答场景 | 简单 RAG、原型、单轮工具 | 多 Agent、复杂 RAG、生产 |

**选型口诀**：

- 流程从 A→B→C 就完事 → **LangChain（LCEL）**
- 要让 LLM 自己决定"要不要再查一次 / 换条路 / 找另一个 Agent" → **LangGraph**
- 两者不是二选一，**LangGraph 里照样用 LangChain 的零件**（loader/embedding/chain 都能当 node）

---

## 🛠️ 起步建议

如果是新手想动手：

1. 先用 **LangChain + FAISS** 把朴素 RAG 跑通（6 步管线，200 行内能跑）
2. 再加 **ReRank + 溯源**，把召回质量拉起来
3. 遇到"一次检索不够，需要多跳 / 反思 / 多角色协作"时，迁到 **LangGraph**，把原来的 Chain 包成 Node 就行，零件复用

> ⚠️ 一个常见误区：很多人以为"LangChain 过时了，直接上 LangGraph"——不对。**LangGraph 是 LangChain 的上层**，简单场景 LangChain 反而更轻更快，别为了用而用。

如果想再往下钻，可以告诉我你的具体场景（比如"公司制度问答"还是"多 Agent 写研报"），能给到更贴的管线设计。

<details><summary>引用 5 篇资料作为参考</summary>

1. [附录 C - 智能体框架速览](https://jimmysong.io/zh/book/agentic-design-patterns/appendix-c-quick-overview-of-agentic-frameworks)
2. [岗位JD写着"熟悉LangChain/LangGraph",但这两者到底啥关系?](http://mp.weixin.qq.com/s?src=11&timestamp=1782283593&ver=6801&signature=krrB44rt6UI2A0E6pAVerloKLd0MOqIxF882WQOqKcC4hDmegC-eox64KmUaBlO*cVLtfhoHhaYhf7eFQ0eB8KazDuIXy6*80doN3OTaEcJjLbW2LIhsgYJG4GkRWXsm&new=1)
3. [LangChain vs LangGraph:一文带你搞懂AI Agent框架差异](https://devpress.csdn.net/v1/article/detail/149498887)
4. [Complete Guide to Using LangChain and LangGraph for RAG](https://futurestackdev.com/blog/ai-engineering/langchain-langgraph-rag-guide)
5. [LangChain vs. LangGraph: A Developer’s Guide to Choosing Your AI Workflow](https://duplocloud.com/blog/langchain-vs-langgraph/)

</details>

**用户:**

我是新手，想动手，我的硬件是AMD AI MAX 395，操作系统是windows，有wsl，应该如何动手？

**元宝:**

你这台机器（Ryzen AI MAX+ 395 / Strix Halo，128GB 统一内存）在消费级本地 LLM 里属于**顶配 APU**——96GB 可变显存能塞下 Qwen3.5-35B-A3B 这种 MoE，45 tok/s，还能同时跑 6 个 Agent 实例。但新手直接冲本地模型容易卡在 ROCm 对 gfx1151 支持不成熟这件事上，所以动手路径我给你**分两层解耦**：先 API 把管线跑通，再把 LLM 端点换成你本机的 LM Studio。**两头都不耽误，前面不卡新手进度，后面能吃到 395 的硬件红利。**

---

## 🛠️ Stage 0：WSL 环境先就位

Windows + WSL2 Ubuntu（22.04/24.04 都行），先改 `.wslconfig`（Windows 用户目录下），395 这机器关键是**给 WSL 留够内存，让 APU 可变显存能吃到 96GB**：

```ini
# C:\Users\<you>\.wslconfig
[wsl2]
memory=100GB
processors=16
swap=8GB
```

进 WSL 后确认：

```bash
# 基础包
sudo apt update && sudo apt install -y python3.11 python3-pip git curl

# 装 conda（新手省心）或 uv（更快你自选）
curl -sL https://install.anaconda.com | bash
# 或者：curl -LsSf https://astral.sh/uv/install.sh | sh

conda create -n lc python=3.11 -y
conda activate lc
pip install langchain langchain-openai langchain-community faiss-cpu \
            langgraph "openai>=1.0" python-dotenv
```

> 💡 向量库先用 `faiss-cpu`，RAG 跑通前不急着上 GPU 版；395 的 iGPU 在 ROCm 下对 FAISS 没加速意义，反而引入 Vulkan/ROCm 混用复杂度。

---

## 🧪 Stage 1：最小 RAG 闭环（先用 API，别碰本地模型）

新手最大的坑是**一上来就想"我硬件强我要本地跑"，然后卡三天环境还没见到第一条 RAG 输出**。正确姿势：

1. 搞个 OpenAI / 阿里云百炼 / DeepSeek 的 API Key（几块钱额度够玩一个月）
2. `.env` 里 `OPENAI_API_KEY=sk-xxx`
3. 准备 3-5 个 `.md` 或 `.pdf` 当知识库（比如把你感兴趣的几篇文档丢进 `./data/`）

最小可跑代码（单文件 `rag_demo.py`）：

```python
import os
from dotenv import load_dotenv
load_dotenv()

from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.document_loaders import DirectoryLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import FAISS
from langchain.chains import RetrievalQA

# 1. 吃文档
loader = DirectoryLoader("./data", glob="**/*.md")
docs = loader.load()

# 2. chunk
splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
chunks = splitter.split_documents(docs)

# 3. embed + FAISS
embeddings = OpenAIEmbeddings()
vs = FAISS.from_documents(chunks, embeddings)

# 4. RAG chain（LCEL 写法）
llm = ChatOpenAI(model="gpt-4o-mini")
qa = RetrievalQA.from_chain_type(llm, retriever=vs.as_retriever(k=3))

ans = qa.invoke("你的问题")
print(ans["result"])
```

跑通这个，你就已经把"加载 → 切块 → embed → 检索 → 生成"全链路摸了一遍。**此时 API 成本大概几分钱**，重点是管线通了。

---

## 🔄 把 LLM 端点换成你本机 395（可选，RyzenClaw 路径）

等你 Stage 1 跑爽了，再换本地——AMD 官方给 395 的推荐路径就是 **WSL2 + LM Studio + llama.cpp（Vulkan 后端）**，原因：

- ROCm 对 gfx1151（Strix Halo）还在实验，vLLM 编不过，Ollama 在 WSL2 里会 `total_vram="0 B"` fallback CPU
- llama.cpp + Vulkan 不依赖 ROCm，Mesa RADV 驱动 runtime 编 shader，稳

步骤简化版：

1. Windows 侧装 **LM Studio**，模型选 **Qwen3.5-35B-A3B-Q4\_****K\_****M**（MoE 激活 \~10B，395 的 96GB 可变显存能吞下，\~45 tok/s）
2. LM Studio → Local Server → 开 `OpenAI-compatible API`（默认 `http://localhost:1234/v1`）
3. WSL 里代码只改两行：

```python
llm = ChatOpenAI(
    model="qwen3.5-35b-a3b",   # LM Studio 里显示的模型名
    base_url="http://127.0.0.1:1234/v1",
    api_key="not-needed"        # LM Studio 不校验
)
embeddings = OpenAIEmbeddings(base_url="...", api_key="...")  # 嵌入也可用本地 bge / 或继续用云端
```

管线**一行不用重构**，这就是解耦的好处。

> ⚠️ 想纯本地（连 embedding 也本地）：LM Studio 也支持 embed 端点，或者 WSL 里 `pip install sentence-transformers` 用 `BAAI/bge-small-zh-v1.5` + CPU 跑，395 的 16 核搓 embedding 绰绰有余。

---

## 🕸️ Stage 2：迁 LangGraph（把上面的 RAG 包成 Node）

RAG 跑通后，试试"多跳检索"——比如用户问"对比 A 和 B"，需要检索两次再合成，这时候 LangChain 的线性 Chain 就有点憋，换 LangGraph：

```python
from langgraph.graph import StateGraph, MessagesState, START, END

def retrieve(state):
    # 这里调你 Stage1 的 vs.as_retriever()
    return {"context": "检索到的文本"}

def generate(state):
    # 调 llm
    return {"messages": [llm.invoke(state["context"])]}

sg = StateGraph(MessagesState)
sg.add_node("retrieve", retrieve)
sg.add_node("generate", generate)
sg.add_edge(START, "retrieve")
sg.add_edge("retrieve", "generate")
sg.add_edge("generate", END)

app = sg.compile()
```

LangGraph 官方的 `MessagesState` 最小例就是这个结构，你以后加"反思 → 不满意就再查一次"只需要加个 conditional edge：

```python
sg.add_conditional_edges("generate", should_research_again)
```

---

## 📋 给你的 395 + 新手路线总图

| 阶段 | 目标 | LLM 来源 | 耗时 |
| --- | --- | --- | --- |
| 0 | WSL + conda + 装包 + `.wslconfig` 96GB | — | 半小时 |
| 1a | RAG 闭环跑通 | 云端 API | 1 小时 |
| 1b | 换 LM Studio 本地 Qwen3.5-35B-A3B | 本机 395 Vulkan | 1 小时 |
| 2 | LangGraph 多跳 / Agentic RAG | 同上 | 半天 |

> 💡 真新手建议 **1a 用 API 别省这几毛钱**——395 的 ROCm 坑（Ollama WSL fallback CPU、vLLM 编不过）够你卡两天，管线懂了再回来啃硬件才有意义。

如果卡在某一步（比如 LM Studio 的模型名和 OpenAI 客户端对不上、或者 `.wslconfig` 改完 WSL 起不来），哪步报什么错贴出来，我帮你对。

<details><summary>引用 13 篇资料作为参考</summary>

1. [AMD推出“RyzenClaw”“RadeonClaw”方案,助力本地PC端侧AI智能体部署](https://www.hukeji.com/shouji/202603/116232.html)
2. [LangChain](https://langchain.com)
3. [langgraph · PyPI](https://pypi.org/project/langgraph/)
4. [AMD  Strix Halo 96GB 显存实战:Ollama 跑 Qwen3.5-122B-A10B MoE 的完整踩坑指南与最佳实践](https://www.freex.cc/archives/AMD-Strix-Halo-96GB-Ollama-Qwen3-5-122B-A10B-MoE.html)
5. [LangChain 入门与实战:从底层原理到 RAG 智能问答系统](https://blog.ai4.plus/posts/2025/langchain-ru-men-yu-shi-zhan-cong-di-ceng-yuan-li-dao-rag-zh)
6. [LangGraph 快速案例:飞速上手指南](https://www.learngraph.online/learngraph/module-1-langgraph-basics/1.2%20Fast%20example.html)
7. [在 AMD Ryzen AI MAX+ 395 上部署 llama.cpp(Vulkan 后端)](https://blog.51cto.com/crazydxf/14611522)
8. [三天背完2025最新LangChain大模型应用开发八股文,通过率爆表了(含RAG、Agent、LCEL)](https://adg.csdn.net/694d015f5b9f5f31781ac5a6.html)
9. [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
10. [使用 LangChain 表达式语言(LCEL)构建 RAG 链](https://devpress.csdn.net/v1/article/detail/154886399)
11. [AMD 发布 OpenClaw 部署方案:在 Ryzen AI Max+ 395 或 Radeon AI PRO R9700 平台上运行自己的 AI 智能体](https://www.ithome.com/0/928/984.htm)
12. [从0到1,LangChainRAG全链路实战AI知识库](https://coding.imooc.com/class/959.html?mc_marking=fcf2eca7188265b1c9f8eab5999c9cd3&mc_channel=banner)
13. [【2025最新】LangChain大模型从入门到精通实战教程:手把手教你基于LangChain构建RAG问答系统,全程干货无废话,自学少踩99%坑!!](https://www.snm0516.aisee.tv/video/BV1RhtPzREu8)

</details>

**用户:**

能否举例说明LangGraph如何实现多Agent协作？

**元宝:**

没问题，这就给你一个\*\*“看得见、摸得着”的多 Agent 协作示例\*\*，而且完全适配你现在的 **Windows + WSL + 395 本地模型** 环境。

这个例子叫 **“研究员-作家”双人协作流水线**。

### 场景设定

我们要写一个关于某个技术话题的报告。一个人力不从心，于是我们安排两个 Agent：

1. **研究员 (Researcher)**：负责查资料（调用 RAG 检索），把事实找出来。
2. **作家 (Writer)**：负责读资料，写出流畅的文章。
3. **评审员 (Critic)**：负责挑刺。如果写得不好，打回去让作家重写。

**这就是 LangGraph 最核心的能力：循环（Loop）。**

---

### 架构图（脑内先有个图）

在 LangGraph 里，这不是一条线，而是一个**带环的图**：

```text
[START]
   │
   ▼
[Researcher Node] --> (把查到的资料写入 State)
   │
   ▼
[Writer Node]     --> (把写的草稿写入 State)
   │
   ▼
{Critic Edge}     -- 满意? --> [END]
   │
   └-- 不满意? ----> [Writer Node] (循环回写)
```

---

### Step 1: 定义“全局黑板”（State）

在多 Agent 系统中，大家怎么交流？
LangChain/LangGraph 的方式是定义一个 **State（状态）**。这就像一个所有 Agent 都能读写的共享黑板。

```python
from typing import List, TypedDict, Annotated
import operator

# 定义状态的结构
class State(TypedDict):
    # 用户输入的主题
    topic: str
    
    # 研究员查到的资料（列表，因为可能查很多次）
    research_data: Annotated[List[str], operator.add] 
    
    # 作家写的草稿
    draft: str
    
    # 评审员的反馈
    critique: str
    
    # 循环次数（防止死循环）
    loop_count: int
```

> **💡 关键点**：`Annotated[List[str], operator.add]` 意味着每次 Researcher 运行，新的资料会被**追加**到列表里，而不是覆盖旧的。

---

### Step 2: 定义三个 Agent（Node 函数）

每个 Agent 就是一个 Python 函数。它们接收当前的 `State`，返回需要更新的字段。

假设我们已经在 LM Studio 里启动了 Qwen 模型，并且有一个 `invoke_llm` 函数封装了调用。

```python
# 伪代码：封装好的 LLM 调用
def invoke_llm(prompt: str) -> str:
    # 这里连接你的 http://localhost:1234/v1
    pass

# 1. 研究员 Agent
def researcher_node(state: State):
    print("--- 研究员正在查资料... ---")
    topic = state["topic"]
    
    # 模拟 RAG 检索（这里你可以替换成上一轮教的 FAISS 检索代码）
    # 真实场景：retrieved_docs = vector_store.similarity_search(topic)
    # 为了简化，我们假设检索到了一段文字
    findings = f"关于'{topic}'的关键事实：1. AMD 395 有 128GB 统一内存。2. 它适合运行 MoE 模型。"
    
    # 返回更新：把找到的资料加到列表里
    return {"research_data": [findings]}

# 2. 作家 Agent
def writer_node(state: State):
    print("--- 作家正在奋笔疾书... ---")
    topic = state["topic"]
    data = "\n".join(state["research_data"]) # 读取研究员写的资料
    critique = state.get("critique", "") # 看看有没有评审意见
    
    prompt = f"""
    主题：{topic}
    参考资料：{data}
    评审意见（如果有）：{critique}
    请根据以上信息写一篇短文。
    """
    draft = invoke_llm(prompt)
    return {"draft": draft}

# 3. 评审员 Agent (这是一个 Conditional Edge 的判断逻辑，但我们用 Node 来生成反馈)
def critic_node(state: State):
    print("--- 评审员正在审阅... ---")
    draft = state["draft"]
    
    prompt = f"""
    请审阅以下草稿。如果内容包含了'128GB 统一内存'这一关键卖点，且字数超过50字，请回复'通过'。
    否则，请指出缺失的地方。
    草稿内容：{draft}
    """
    feedback = invoke_llm(prompt)
    
    if "通过" in feedback:
        return {"critique": "满意", "loop_count": state["loop_count"] + 1}
    else:
        return {"critique": feedback, "loop_count": state["loop_count"] + 1}
```

---

### Step 3: 组装图（Graph Construction）

现在是见证奇迹的时刻。我们把上面的节点连起来，并定义那个关键的**循环逻辑**。

```python
from langgraph.graph import StateGraph, START, END

# 1. 初始化图
workflow = StateGraph(State)

# 2. 添加节点
workflow.add_node("researcher", researcher_node)
workflow.add_node("writer", writer_node)
workflow.add_node("critic", critic_node)

# 3. 定义边（流程走向）

# 起点 -> 研究员
workflow.add_edge(START, "researcher")

# 研究员 -> 作家
workflow.add_edge("researcher", "writer")

# 作家 -> 评审员
workflow.add_edge("writer", "critic")

# 4. 定义条件边（最重要的一步：决定是结束还是循环）
def should_continue(state: State):
    """决定下一步去哪"""
    # 如果评审说满意，或者循环超过3次，就结束
    if "满意" in state["critique"] or state["loop_count"] >= 3:
        return END
    # 否则，回到作家节点重写
    else:
        return "writer"

# 给 critic 节点添加条件出口
workflow.add_conditional_edges(
    "critic",
    should_continue,
    {
        "writer": "writer", # 如果不满意，去 writer
        END: END            # 如果满意，去结束
    }
)

# 5. 编译图
app = workflow.compile()
```

---

### Step 4: 运行它！

在你的 WSL 终端里运行这段代码：

```python
inputs = {
    "topic": "介绍 AMD Ryzen AI MAX 395 处理器的优势",
    "loop_count": 0
}

# 流式输出，你可以看到每一步是怎么走的
for output in app.stream(inputs):
    print(output)
    print("-" * 50)

# 查看最终结果
final_state = app.invoke(inputs)
print("最终稿件：")
print(final_state["draft"])
```

### 你会看到的执行流程（魔法时刻）：

1. **Researcher** 查到了 395 的参数。
2. **Writer** 写了一版，但忘了提 128GB 内存。
3. **Critic** 说：“漏了 128GB 内存，重写。”
4. **Graph** 检测到没通过，自动把流程**拉回 Writer**。
5. **Writer** 这次加上了 128GB 内存，重新写。
6. **Critic** 说：“通过。”
7. **Graph** 检测到 `END`，流程终止。

---

### 结合你的 395 硬件怎么玩？

1. **并行化（进阶）**：
在上面的例子里，Researcher 和 Writer 是串行的。如果你有两个模型（比如一个 7B 专门负责检索，一个 32B 负责写作），LangGraph 支持 `Send` API 或者使用 `add_edge` 连接多个节点实现并行。
你的 395 有 128GB 内存，完全可以**同时加载两个量化模型**（比如一个 Qwen2-7B 做 RAG，一个 Qwen3.5-35B-A3B 做写作），在 LangGraph 里让它们并行工作，速度极快。
2. **可视化调试**：
LangGraph 有个神器叫 **LangSmith** 或 **LangGraph Studio**。你可以把上面的 Graph 画出来，看着那个小球（代表 State）在两个节点之间来回跳动，直到满足条件才出去。这对新手理解 Agent 逻辑非常有帮助。
3. **接入 RAG**：
把上面 `researcher_node` 里的伪代码，替换为你上一轮学到的 `FAISS.as_retriever()`，你就拥有了一个**拥有私人知识库的、会自我反思的写作团队**。

### 总结

- **LangChain** 是零件（螺丝刀、扳手）。
- **LangGraph** 是流水线设计图（谁先拧螺丝，谁后装轮胎，装错了要不要退回去返工）。
- **多 Agent** 就是在这张图上安排不同的工人（Nodes），让他们看着同一块黑板（State），听从指挥系统（Conditional Edges）的调度。

这个例子跑通后，你就掌握了 LangGraph 的灵魂。接下来你想尝试把它和你本地的 LM Studio 连起来，还是想试试更复杂的（比如让 Agent 自己决定要不要上网搜？）

（注：文档部分内容可能由 AI 生成）
