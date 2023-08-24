* 使用方法

```python
from QiJiModel import Text2Vec

embedding_model_name = "/home/qiji/text2vec-large-chinese"  # 模型路径
embeddings = Text2Vec(model_name=embedding_model_name)
# 然后就可以放入'langchain' 中使用
```


* 补充使用示例(by xuhe)

```python
from langchain.vectorstores.chroma import Chroma
from QiJiModel import Text2Vec
from langchain.document_loaders import TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter

embedding_model_name = "/home/qiji/text2vec-large-chinese"  # 模型路径
embeddings = Text2Vec(model_name=embedding_model_name)
# 然后就可以放入'langchain' 中使用

# Load the document, split it into chunks, embed each chunk and load it into the vector store.
raw_documents = TextLoader('./xuhe/data/car_names.txt').load()  # 读取文本
text_splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)  # 实例化用来分割文本的类
documents = text_splitter.split_documents(raw_documents)  # 分割文本
db = Chroma.from_documents(documents, embeddings)  # 将文本转换为向量并存储

query = input('> ')  # 输入查询文本
docs = db.similarity_search(query, k=2)  # 查询，注意`k`是返回的文本数量
print(docs[0].page_content)  # 打印最相似的文本
print(docs[1].page_content)
```

* 介绍
    * embedding可以理解为一个向量转化器，将文字转化为向量，方便模型进行搜索和分类等。
