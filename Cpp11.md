> 简单介绍 C++11 中常用的语法，易于学习，还可以简化代码，提高可读性。

C++11 是 2011 年通过的 C++ 语言的标准，用于取代早先的 C++03 和 C++98，是 C++ 标准化过程中的一个重要的里程碑。其中一些内容在今后学习中可能会用到，故在此简要整理。


## 类型推导 auto

`auto`　用于类型推断，即让编译器根据初始化代码推断声明变量的真实类型。
````c++
auto i = 42;   // i is an int
auto p = new Node;  // p is a Node*
````

## 空指针 nullptr

以前都是用　`0` 表示空指针，现在空指针有了专门的关键字 `nullptr`（就像 Java 里的 `null`）。
````c++
int *p = NULL;     // 老用法，仍可用
int *q = nullptr;  // C++11
````

## 统一初始化 {}

C++11 提供了一种统一的初始化方法，如同 C 风格的初始化列表。
````c++
struct Student {
  string name;
  int age;
};

Student sa{"Zhang", 20};  
Student *p = new Student{"Li", 19};
````

## 基于范围的 for 循环

类似于 `foreach` 的循环，不但可以用于容器、还可以遍历数组、初始化列表，设置任何重载了非成员函数 `begin()` 和 `end()` 的类型。
````c++
std::vector<int> v {1,2,3,4,5};
for(auto x : v) {
  cout << x << endl;
}

int a[] = {1,2,3,4,5};
for(int& e : a) {
  e = e*e;
}
````

## 模板的别名 using

用 `typedef` 可以一个类型的别名，但不能用于模板，正确的写法是用 `using`。
````c++
template<typename T>
struct Node {
  T data;
  Node *next;
};

template<typename T>
using LinkList = LNode<T>*;
````

## Lambda 函数

C++11加入了对匿名函数（也叫 Lambda）的支持，替代函数对象或函数指针的时候非常方便。一个 Lambda 函数可以用如下方式定义：
````c++
[](int x, int y) { return x+y; }
````
这是一个不具名函数的返回类型由 `return` 后的表达式确定。

一个简单的例子是用 `for_each` 打印容器中的数据：
````c++
vector<int> v {1,2,3,4,5};
for_each(begin(v), end(v), [](int n) { cout << n << endl; });
````

Lambda 函数还可以通过引入参数（=传值，&传引用）使用其他变量。以下程序在遍历的同时进行累计：
````c++
vector<int> v {1,2,3,4,5};
int total = 0;
for_each(begin(v), end(v), [&total](int x) {
  total += x;
});
````
甚至可以用 `[&]` 表示 Lambda 函数中用到的参数都以引用传入。上述 Lambda 函数可以进一步简化为：
````c++
[&](int x) { total += x; }
````

## 通用智能指针 shared_ptr

如果动态分配内存忘记释放，就会造成内存泄露。通用智能指针 `shared_ptr`（定义在`<memory>`中）可以自动管理内存（分配和释放）从而减少 `new` 和 `delete` 的使用。
````c++
#include <memory>

struct Node {
  int data;
  Node *next;
};

int main() {
  auto p = std::make_shared<Node>();
  p->data = 42;
  *p = {42, nullptr};

  return 0;
}
````
其中 `std::make_shared<>()` 模板函数可以分配内存和初始化，代替了 `new`，这里 `p` 的类型为 `std::shared_ptr<int>`，用法与普通指针相同，但当分配的空间不再使用时，会自动释放。
