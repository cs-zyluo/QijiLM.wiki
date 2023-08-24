* 这个模块使用`LLM`实现总结记忆,这个模块的使用方法和上面的`ConversationBufferMemory`类似

```python
from QiJiModel.GLM import GLM

MODEL_PATH = "/home/qiji/chatglm2-6b/"  # 模型路径
llm = GLM()
llm.load_model(model_name_or_path=MODEL_PATH)

# 请注意,你需要使用这些模块,可以使用更加高级的
from langchain.memory import ConversationSummaryMemory  # 用于存储对话的模块
from langchain.chains import ConversationChain

llm = GLM()

memory = ConversationSummaryMemory(llm=llm, verbose=True)  # 你需要传入一个LLM模型
conversation = ConversationChain(
    llm=llm,
    verbose=True,
    memory=memory
)
```