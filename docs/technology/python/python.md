# Python

## 安装

https://www.python.org/downloads/

```
python --version
# 或
python -V
```

验证有没有 pip:
```
python -m pip --version
```

## 运行
在终端运行：
```
python
```
![alt text](image.png)

在 VSCode 中运行：

先安装 Microsoft 出品的 Python 插件，然后新建 .py 文件，点击右上角运行按钮。 
![alt text](image-1.png)

运行Python文件：
```
python test.py
```

## 变量
变量名支持字母、下划线、数字。但不能在变量名里加入空格，不能以数字开头。

变量名 = 值
```
msg = "你好"
print(msg)
```

## 注释
```
# 这是单行注释

"""
这是多行注释
"""
```

## 条件判断
```
grade = 98

if grade >= 90:
    print("优")
elif 80 <= grade < 90:
    print("良")
elif 60 <= grade < 80:
    print("中")
else:
    print("差")
```

## 条件运算符

与：and

或：or

取反：not

## 循环
```
for 项 in 序列:
    代码块
```

## 列表
```
food_list = ["糖果", "巧克力", "薯片", "棒棒糖"]

# 获取列表元素
food_list[0]

# len: 查看列表长度
len(food_list)

# append: 在列表末尾添加元素
food_list.append("可乐")

# insert: 在列表指定位置插入元素
food_list.insert(1, "果冻")

# remove: 删除指定值的元素
food_list.remove("薯片")

# pop: 删除指定索引的元素
food_list.pop(1)
```

## 字典
```
grade = {
    "html": 100,
    "js": 99,
    "css": 88
}

print(grade['js'])
```

## 函数
```
# 定义函数
def 函数名(参数1, 参数2, ...):
    代码块

# 调用函数
函数名()
```

## 类
```
class Student:
    # 构造方法：创建对象时自动执行，用来初始化数据
    def __init__(self, name, age):
        self.name = name   # 实例属性
        self.age = age

    # 实例方法，第一个参数必须是 self
    def say_hello(self):
        print(f"我叫 {self.name}，今年 {self.age} 岁")


# 创建实例
s1 = Student("张三", 30)
# 调用方法
s1.say_hello()
# 访问属性
print(s1.name)
```

## 引入模块
```
import 模块名
```

## 接口
先安装依赖
```
pip install fastapi uvicorn
```

```python
# main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel

app = FastAPI()

# 允许跨域，前端页面直接访问
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"], # 生产不要写 *，改成前端域名
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# 定义接收的数据模型
class Msg(BaseModel):
    name: str
    age: int

# GET接口
# hello 函数名，前端访问/api/hello的时候，FastAPI 就会自动执行 `hello()` 这个函数
@app.get("/api/hello")
def hello(name: str = "访客"):
    # f 就是 f-string，格式化字符串
    return {"code": 200, "msg": "get请求成功", "data": f"你好，{name}"}

# POST接口（常用，前端传json）
@app.post("/api/post-data")
def post_data(req: Msg):
    return {
        "code": 200,
        "msg": "post接收成功",
        "data": {"yourName": req.name, "yourAge": req.age}
    }

# uvicorn: web 服务器
if __name__ == "__main__":
    import uvicorn
    uvicorn.run("main:app", host="127.0.0.1", port=8000, reload=True)


"""
启动服务：
python main.py

const baseUrl = "http://127.0.0.1:8000";
const resp1 = await fetch(`${baseUrl}/api/hello?name=前端小伙伴`);
const data1 = await resp1.json();
console.log('get请求结果: ', data1)

const resp2 = await fetch(`${baseUrl}/api/post-data`, {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({ name:'xhh', age:20 })
});
const data2 = await resp2.json();
console.log('post请求结果: ', data2)
"""
```
