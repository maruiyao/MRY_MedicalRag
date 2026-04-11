# 基于RAG与LLM带有记忆功能的医疗问答系统

本项目使用的知识图谱数据集来源于[Open-KG](http://data.openkg.cn/dataset/disease-information)，参考了[RAGOnMedicalKG](https://github.com/liuhuanyong/RAGOnMedicalKG)、[QASystemOnMedicalKG](https://github.com/liuhuanyong/QASystemOnMedicalKG)


## 整体流程：

<img src="ragimg/overall.png" style="zoom:100%;" />


本项目设计了一个基于 RAG 与llm-agent技术的医疗问答系统，带有记忆功能。利用一系统文档切片、索引构建、向量生成、检索优化、查询优化技术实现系统的记忆功能。利用DiseaseKG数据集利用云端Neo4j服务构建知识图谱，结合实体识别技术和Text-to-Cypher技术，精确的检索知识图谱。最终将记忆查询与知识图谱查询汇集，形成最终context，利用llm协助形成最终回答。


## 项目亮点：

(1) 传统的 RAG 技术通常是利用向量数据库实现的。区别于传统的 RAG 实现方 式，本项目采用了知识图谱，为大模型提供了更加精确的外部信息。

(2) 本项目构建了一个医疗领域的知识图谱，并采用大语言模型优化了知识图谱数 据集文件的实体信息，使得构建出的知识图谱更加准确与科学。

(3) 本项目通过规则匹配的方式构建了一个实体识别数据集（NER），得益于（2） 在实体名字上的优化，我们的模型可以轻松的在构建的数据集上表现出极高的性能。

(4) 本项目针对实体识别任务提出并实施了三种数据增强策略：实体替换、实体掩 码和实体拼接， 提升了 RoBERTa 模型的性能。 在测试集上，这些数据增强措施使得 RoBERTa 模型的 F1 分数从原来的 96.77%提升至 97.40%。

(5) 为了避免数据标注所造成的人工成本，本项目直接设计 Prompt，结合上下文学习与思维链技术，采用大语言模型对用户的提问进行意图识别。这种方法在减少人工成本的基础上保证了意图识别过程的准确度。

(6) 本项目使用 Streamlit 框架对上述模型进行部署，实现了高度封装。我们的界面 涵盖了注册与登录、大语言模型的选择、创建多个聊天窗口等多项功能。



## Python环境配置

一个例子:

```
git clone https://github.com/maruiyao/MRY_MedicalRag.git
cd MRY_MedicalRag
conda create -n MRY_MedicalRag python=3.10
conda activate MRY_MedicalRag
pip install -r requirements.txt
```

## 环境准备

配置Neo4j、Qdrant、LLM_MODEL、LLM_EMBEDDING的api,具体可见.env.example


## 运行界面



意图识别、知识库查询、对话界面都写在了```webui.py```中。2024.5.21，我们为界面增加了登陆、注册界面，设置了用户和管理员两种身份，您可以使用命令启动：

```
streamlit run login.py
```

登陆界面如下图所示：

<img src="img/login.png" style="zoom:100%;" />

注册界面如下图所示：

<img src="img/register.png" style="zoom:100%;" />

管理员登陆界面如下图所示：

<img src="img/admin.png" style="zoom:70%;" />

用户登陆界面如下图所示：

<img src="img/user.png" style="zoom:70%;" />

几个运行例子：

<img src="img/e1.png" style="zoom:40%;" />

<img src="img/e2.png" style="zoom:40%;" />

<img src="img/e3.png" style="zoom:40%;" />

<img src="img/e4.png" style="zoom:40%;" />

<img src="img/e5.png" style="zoom:40%;" />

<img src="img/e6.png" style="zoom:40%;" />

<img src="img/e7.png" style="zoom:40%;" />

## 未来工作

### NL2Cyhper

我们将意图归为16类，已经涵盖了大部分意图，但是无法穷尽所有的意图，无法充分利用知识图谱中的数据。因此，我们尝试进行NL2Cyhper：抛弃实体识别和意图识别两个操作，直接根据用户的问题生成查询语句。

<img src="img/nl2cyhper.jpg" style="zoom:30%;" />

问题：需要人工进行数据标注。

## 联系方式

如果您的复现遇到了困难，请随时联系！

邮箱：zeromakers@outlook.com

