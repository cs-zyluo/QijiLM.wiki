* 可以使用`checkpoint_path`

### `GLM`class

```python
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain

from QiJiModel.GLM_with_checkpoint import GLM

MODEL_PATH = "/home/qiji/chatglm-6b-int8"
CHECKPOINT_PATH = '/home/qiji/chatglm-6b-int8/ptuning/output/adgen-chatglm-6b-pt-128-2e-2/checkpoint-3000'

llm = GLM()
llm.load_model(model_name_or_path=MODEL_PATH, checkpoint_path=CHECKPOINT_PATH)

# test:测试是否可以正常运行回答
prompt = PromptTemplate(
    input_variables=["question"],
    template="{question}"
)
chain = LLMChain(llm=llm, prompt=prompt)
```