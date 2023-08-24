
* 注意!!!你使用的路径必须是`./`的相对路径或者是`/home/`的绝对路径,不可以使用`~/`的路径

#### `__init__`构造函数
```python
def __init__(self, embeddings=None):  # 注意:默认的模型的类型是`text2vec-large-chinese`
```
* 参数
1. `embeddings`是一个模型,如果你不传入,那么就会使用默认的模型(一般不需要传入)


#### `load_text`加载文本内容

* 相似度匹配

```python
from QiJiOther.SimilaritySearch import SimilaritySearch

ss = SimilaritySearch()  # 实例化
file_path = "./xuhe/data/car_names.txt"  # 注意!!!你使用的路径必须是`./`的相对路径或者是`/home/`的绝对路径,不可以使用`~/`的路径
ss.load_text(file_path=file_path, chunk_size=100, chunk_overlap=50)  # 加载文本
```

#### `load_dir`加载一个文件夹下面的全部内容

* 参数介绍
* `def load_dir(self, dir_path: str, loader_cls: FILE_LOADER_TYPE, chunk_size: int = 300, chunk_overlap: int = 100,
  show_progress: bool = True) -> bool:`
* `dir_path`你需要导入的文件夹的路径
* `loader_cls`你要使用的`loader`的类型,例如`TextLoader`
* `show_progress`是否显示进度条

```python
from QiJiOther.SimilaritySearch import SimilaritySearch
from langchain.document_loaders import TextLoader

ss = SimilaritySearch()  # 实例化
dir_path = "./xuhe/data"  # 注意!!!你使用的路径必须是`./`的相对路径或者是`/home/`的绝对路径,不可以使用`~/`的路径
ss.load_dir(dir_path=dir_path, loader_cls=TextLoader)  # 加载文本

res_list = ss.search("丰田C-HR")

for _ in res_list:
    print()
    print(_)
```

#### `search`查找相似文本

* 返回的是一个`list`,里面是`str`类型的文本
* `def search(self, query: str, top_k: int = 3) -> list[str]:`中的`query`是查询的文本,`top_k`是返回的文本数量

```python
from QiJiOther.SimilaritySearch import SimilaritySearch

ss = SimilaritySearch()  # 实例化
res_list = ss.search("丰田C-HR")

for _ in res_list:
    print()
    print(_)
```
