> 基本的实现,不能放`checkpoing_path`

* 使用方法

```python
from QiJiModel.GLM import GLM

MODEL_PATH = "/home/qiji/chatglm2-6b/"  # 模型路径
llm = GLM()
llm.load_model(model_name_or_path=MODEL_PATH)
# 然后就可以放入`langchain`中使用
```

* 使用流式输出(streaming output)
  在GLM类中存在一个常量布尔值

```python
# author:xuhe
# 我要在这里设置一个常量,这个常量标志是否使用流式输出
# 注意,使用流式输出的时候,你不能自己print输出,它会自动输出的,但是你可以从run方法中获取返回值
STREAMING_OUTPUT: bool = False
```

你可以通过修改这个布尔值为`True`来使得可以流式输出

* 下面是`使用方法`

```python
from QiJiModel.GLM import GLM

MODEL_PATH = "/home/qiji/chatglm2-6b/"
llm = GLM()
llm.load_model(model_name_or_path=MODEL_PATH)

llm.STREAMING_OUTPUT = True  # 注意!

from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

# test:测试是否可以正常运行回答
prompt = PromptTemplate(
    input_variables=["question"],
    template="{question}"
)
chain = LLMChain(llm=llm, prompt=prompt)

index = 0
while index < 2:
    index += 1
    product = input('> ')
    # print(chain.run(product))  # 这样会输出两次
    chain.run(product)  # this is ok
```