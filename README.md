## Changwu Li

**华中科技大学（HUST）博士研究生** · [CGCL](https://github.com/CGCL-codes) / [IntelliStream Lab](https://github.com/intellistream) · [vLLM-HUST](https://github.com/vLLM-HUST)

专注于 **大模型推理系统（LLM Serving Systems）**，研究多卡 MoE 服务中的专家复用与调度、多轮对话中的历史前缀状态恢复，以及设备侧解码控制。维护 vLLM / vLLM-Ascend 推理性能研报与技术专题，连接社区进展与研究问题。

---

### 代表项目

| 项目 | 研究与实践 |
| :--- | :--- |
| **LatchMoE** · [公开 GPU 代码](https://github.com/Li-changwu/LatchMoE-GPU) | 面向需要动态换入专家的多卡 MoE 在线服务，研究 Prefill 执行粒度与专家驻留复用的协同，探索有限显存下 Decode 尾延迟与有效吞吐的权衡。 |
| **[GenNova](https://gennova.sage.org.ai/)** · [安装与下载](https://gennova.sage.org.ai/download.html) | 大模型推理引擎，研究多轮对话的 PD 分离预填充流水线中，各级从主机内存恢复历史前缀状态（含 KV）时恢复量不均的问题。下游可利用上游计算提前恢复，但传输启动受本地可用显存限制；计算就绪时若状态仍未恢复完成，便会造成停顿，影响预填充吞吐。 |
| **[推理性能研报与研究工作台](https://workbench.sage.org.ai/#/)** · [GitHub](https://github.com/intellistream/auto-research-report-website) | 持续追踪 vLLM / vLLM-Ascend 优化，按八个推理环节整理 PR，并结合论文开展技术专题分析。研究助手支持围绕自定义问题检索和生成调研报告。 |
| **[Cruise](https://github.com/Li-changwu/Cruise)** | 昇腾 NPU 设备驻留解码原型，基于 CANN DataFlow Device UDF 将解码循环、Paged-KV 更新与采样下沉至设备侧，减少逐 Token 的主机协调。 |

研报网站负责人，维护 [ACL Graph 技术专题](https://workbench.sage.org.ai/#/topics/aclgraph)，并参与 [vLLM-HUST](https://github.com/vLLM-HUST) 推理运行时生态建设。

---

### 学术论文

- **[WWW '26]** **Changwu Li**, Tongjun Shi, Shuhao Zhang, Binbin Chen, Bingsheng He, Xiaofei Liao, Hai Jin.  
  *StreamFP: Fingerprint-guided Data Selection for Efficient Stream Learning.*  
  In *Proceedings of the ACM Web Conference 2026*. [[Code](https://github.com/CGCL-codes/StreamFP)] · [[DOI](https://doi.org/10.1145/3774904.3792584)]

---

### 技术栈

- **推理系统与运行时**：`vLLM / vLLM-Ascend` · `Ascend CANN (ACL Graph / DataFlow Device UDF)` · `PyTorch` · `CUDA Graph` · `Triton`
- **系统开发与性能剖析**：`Python` · `C / C++` · `Ascend Profiling / PyTorch Profiler` · `Linux`
