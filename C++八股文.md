# C++ 基础

## 从编译到运行

### 构建阶段

主要有四个阶段：

```bash
源代码(.cpp)
   ↓ 输入
预处理	   # 阶段1
   ↓
编译		# 阶段2
   ↓	
汇编		# 阶段3
   ↓
链接		# 阶段4
   ↓ 输出
可执行程序(.exe / a.out)
```

#### 预处理（Preprocessing）

> `预编译`就是处理带`#`的指令
>
> 输入：`main.cpp`（源代码）
>
> 输出：`main.i`

预处理做的事：

- **展开`宏`**

  ```c++
  #define PI 3.14
  
  double r = PI;
  ```

  这会变为：

  ```c++
  double r = 3.14;
  ```

- **将`头文件`内容直接复制到`代码`中**

  > [!IMPORTANT]
  >
  > 这是预处理阶段的核心，如果**编译器找不到头文件**就会报错：no such file or directory
  >
  > <span style="color:red;">注意：头文件里通常只有 声明（declaration），没有 函数实现（definition）。所以这里复制的只是函数声明，而不是完整的代码实现（会把头文件中的全部内容都复制到源代码中）</span>

  例如对于：

  ```c++
  #include <iostream>	//iostream库中的内容就会直接复制到我们的代码
  ```

- **条件编译**

  如果编译时定义的是`DEBUG`而不是`RELEASE`，那么只有定义了`DEBUG`宏的代码才会保留

  ```c++
  #ifdef DEBUG
  cout << "debug";
  #endif
  ```

- **删除注释**



#### 编译（Compilation）

> 编译
>
> 输入：`main.i`
>
> 输出：`main.s`（汇编代码）

编译做的事：

- 最主要的：

  <div style="text-align:center; color:red;">把 <b>C++代码</b> 变为 <b>汇编代码</b></div>

- 同时也会做：

  - **语法检查**

    ```c++
    int a = ;	// 编译期报错：syntax error
    ```

  - **类型检查**

    ```c++
    int a = "hello";	// 编译时期报错
    ```

  - **优化**（有可能）

    例如：

    ```c++
    int a = 3 + 4;
    ```

    编译器直接变成：

    ```asm
    mov eax, 0
    ret



#### 汇编（Assembly）

> 编译
>
> 输入：`main.s`（汇编代码）
>
> 输出：`main.o`（机器码）

汇编所做的事:**`汇编器` 把 `汇编代码` 翻译为 `机器码`**。

但此时该文件还不能运行，因为可能还有外部函数没找到



#### 链接（Linking）

> `链接`
>
> 输入：`main.o`（机器码）
>
> 输出：`a.out（Linux）`（可执行文件）
>
> ​     `main.exe（Windows）`

链接做的事情：**把多个目标文件 + 库文件 合并成最终程序**



##### 链接 前先进行 `生成库`

> **生成库**：生成`静态库(.a)`、`动态库(.so / .dll)`

- `静态库（.a）`

  静态库就是多个.o文件打包，得到.a文件

  ![image-20260316090912948](./assets/image-20260316090912948.png)

- `动态库（.so）`

  动态库不是简单打包，而是**重新链接成一个共享库**。

  **生成步骤**：

  - **合并.o文件**
  - **生成共享目标文件**（**一组可被调用的函数和数据**）
  - **建立导出`符号表（export symbols）`**：动态库会记录哪些函数可以被外部程序使用
  - **建立`重定位表`**：因为地址不固定，需要记录**哪些地方需要在加载时修正地址**。如：函数调用、全局变量访问。这些信息会存入 `ELF 的重定位表`。
  - **生成`共享对象文件（.so）`**

  **`动态库`包含**：

  ```
  libmath.so
  │
  ├── 代码段（text）
  ├── 数据段（data）
  ├── 符号表（symbol table）
  ├── 重定位表（relocation table）
  └── 导出函数信息
  ```



##### 然后进行 `链接`（只链接静态库）

> 链接阶段会把 **可执行文件 所需的 静态库的代码** 复制到 `可执行文件`中
>
> 更准确地说：**链接器会从静态库中提取需要的 `.o` 文件复制到`可执行文件`，而不是整个 `.a` 文件。**

举个例子：

- 我的`可执行文件`：

  ```c++
  #include "math.h"	// 使用math库
  
  int main() {
      return add(1,2); // 可执行程序只使用了 math库 的 add函数
  }
  ```

- `math.h`所生成的静态库`libmath.a`的结构是这样的：

  ```
  libmath.a
  ├── add.o
  ├── sub.o
  ├── mul.o
  └── div.o
  ```

- `链接器`所做的：

  ```
  main.o 需要 add
  ↓
  在 libmath.a 中查找
  ↓
  找到 add.o
  ↓
  把 add.o 的代码复制到程序
  ```

![image-20260316093625254](./assets/image-20260316093625254.png)



## 介绍c++一下三大特性

### 简要回答

C++的三大特性就是：封装、继承、多态。 一句话概括就是：

`封装`：把**数据和操作**打包在一起，外人不能随便动，通过public，private，protected保护数据

`继承`：可以“**复制+扩展**”父类的内容，写代码更省力。

子类通过继承使用父类公开的数据，属性和方法，包括实现继承，接口继承和可视继承

`多态`：用“**同一种方式**”操作不同的对象，扩展性强。



### 详细回答

1. `封装`

   封装是指把**数据**和**操作数据的方法**包装在类里，通过**访问权限（public、private、protected）**来控制对外的暴露。

   好处是**提高安全性**，把实现**细节藏起来**，别人只能用你提供的接口，而**不能直接改内部数据**。

2. `继承`

   继承让**一个类（子类）拥有另一个类（父类）的属性和行为**，可以**在原有功能的基础上做改进和拓展**。

   **有了继承，代码可以复用**，比如定义一个Animal类，再派生出Dog、Cat等具体动物类，不用重复写代码。

3. `多态`

   多态指的是“**同一种接口，不同的行为**”。 主要有两种：

   - **`编译时多态`**（函数重载、运算符重载）

     其中编译时多态又叫**静态多态**，指的是**在编译阶段就确定了函数调用的绑定关系**。

     典型方式有两个：函数重载 和 运算符重载

     ```c++
     // 函数重载：同一个函数名，但参数不同
     int add(int a, int b) {
         return a + b;
     }
     
     double add(double a, double b) {
         return a + b;
     }
     ```

     ```c++
     // 运算符重载
     class Complex {
     public:
         int real;
         int imag;
     
         Complex(int r, int i) {
             real = r;
             imag = i;
         }
     
         // 运算符重载 +
         Complex operator+(const Complex& c) {
             return Complex(real + c.real, imag + c.imag);
         }
     };
     ```

   - **`运行时多态`**（虚函数+继承）

     运行时多态又叫**动态多态**，指的是**在程序运行时根据对象的实际类型来决定调用哪个函数**。

     原理是通过**重写父类虚函数**，生成**虚函数表和虚函数指针**，通过**父类**引用指向**不同的子类对象**选取**不同的虚函数表**进而实现多态。

     ```c++
     #include <iostream>
     using namespace std;
     
     // 基类
     class Animal {
     public:
         // 虚函数
         virtual void speak() {
             cout << "Animal makes a sound" << endl;
         }
     };
     
     // 派生类
     class Dog : public Animal {
     public:
         void speak() override {
             cout << "Dog barks" << endl;
         }
     };
     
     // 派生类
     class Cat : public Animal {
     public:
         void speak() override {
             cout << "Cat meows" << endl;
         }
     };
     
     int main() {
         Animal* a;   // 父类指针
     
         Dog d;
         Cat c;
     
         a = &d;
         a->speak();   // 运行时决定 -> Dog::speak()
     
         a = &c;
         a->speak();   // 运行时决定 -> Cat::speak()
     }
     ```

   比如写了一个 speak() 接口，猫、狗调用它表现都不一样，这就是多态的威力。

   

### 面试问题

1. **`编译时多态`可以代替`运行时多态`吗？**

   答： 不完全可以

   - `编译时多态`（如模板、函数重载）是**在编译期确定函数调用**，适用于参数类型、数量已知的情况。

   - `运行时多态`（虚函数+继承）则是**运行时根据对象真实类型做动态绑定**，适用于“需要统一接口处理不同对象”的情况。

   - <span style="color:red">编译时多态 模拟 运行时多态</span>：

     当对象的真实类型**在编译时就能确定**，并且想避免虚函数开销，可以用**模板+策略模式**模拟运行时多态效果。

     例如：

     - **策略类**：

       ```c++
       // 策略1：冒泡排序
       class BubbleSort {
       public:
           void sort() {
               cout << "Using Bubble Sort" << endl;
           }
       };
       
       // 策略2：快速排序
       class QuickSort {
       public:
           void sort() {
               cout << "Using Quick Sort" << endl;
           }
       };
       ```

     - **模板类**（在编译时绑定策略）

       ```c++
       template <typename SortStrategy>	// 策略在编译时就确定
       class Sorter {
       public:
           void execute() {
               SortStrategy strategy;
               strategy.sort();
           }
       };
       ```

     - 使用：（编译时决定行为）

       ```c++
       int main() {
           Sorter<BubbleSort> s1;
           s1.execute();
       
           Sorter<QuickSort> s2;
           s2.execute();
       }
       ```

2. **虚函数调用的底层机制是怎样的？vtable 和 vptr 是怎么工作的？**

   答：虚函数背后有三样东西：虚函数表，虚指针，动态绑定过程。

   > [!NOTE]
   >
   > vtable 是**类级别**的（多个对象共享），vptr是**对象级别**的

   - `虚函数表（vtable）`：**每个含虚函数的类在编译时**都会生成**一个vtable，里面存的是该类的虚函数地址列表**。

   - `虚指针（vptr）`：**每个对象内部都含一个隐藏的指针（vptr），指向它所属类的vtable**。

   - `动态绑定过程`：

     如：当用 Animal* a = new Dog() 时： 

     创建 Dog对象 时，会设置 a->vptr 指向 Dog类 的 vtable。

     当调用 a->speak()，程序会通过 vptr 找到 Dog类 的 vtable，调用里边的 speak()地址。

3. **能 不用`虚函数` 实现 `运行时多态` 吗？**

   > `运行时多态`：函数调用在运行时才确定**（也就是说不一定要通过虚函数）**

   答：可以，但要用其他技巧，比如`函数指针`、`策略模式`、`std::function`

   - **用 `函数指针` 实现 运行时多态**

     ```c++
     // 两个不同函数
     int add(int a, int b) {
         return a + b;
     }
     
     int multiply(int a, int b) {
         return a * b;
     }
     
     int main() {
         // 定义函数指针
         int (*operation)(int, int);
     
         int choice;
         cin >> choice;
     
         if (choice == 1)
             operation = add;		// 运行时决定
         else
             operation = multiply;	// 运行时决定
     
         cout << operation(3, 4) << endl;
     }
     ```

   - `策略模式`

     ```c++
     class Context {
     private:
         // 函数指针作为策略
         int (*strategy)(int, int);
     
     public:
         void setStrategy(int (*s)(int, int)) {
             strategy = s;
         }
     
         int execute(int a, int b) {
             return strategy(a, b);
         }
     };
     
     // 定义两个函数（多态）
     int add(int a, int b) {
         return a + b;
     }
     
     int multiply(int a, int b) {
         return a * b;
     }
     
     int main() {
         Context ctx;
     
         ctx.setStrategy(add);		// 运行时绑定
         cout << ctx.execute(3, 4) << endl;
     
         ctx.setStrategy(multiply);	// 运行时绑定
         cout << ctx.execute(3, 4) << endl;
     }
     ```

   + **用 `std::function`（现代 C++ 最常用）**

     ```c++
     // 定义两个函数（多态）
     int add(int a, int b) {
         return a + b;
     }
     
     int multiply(int a, int b) {
         return a * b;
     }
     
     int main() {
         function<int(int, int)> operation;
     
         int choice;
         cin >> choice;
     
         if (choice == 1)
             operation = add;
         else
             operation = multiply;
     
         cout << operation(3, 4) << endl;
     }
     ```



## 静态局部变量，全局变量，局部变量的特点，以及使用场景？

- **静态局部变量**：函数**内**定义，用`static`修饰，**生命周期为整个程序**，该变量无法在作用域外修改，**只能被初始化一次**，之后每次调用都保持上以上调用结束时的值，存储在`数据段`。

- **全局变量**：函数**外**定义，生命周期是**整个程序运行区间**，程序中可以在任何地方访问，创建在`数据段`。
  - **用`extern`修饰**：被修饰的变量可以给别的文件使用。extern表示这个变量在别的文件定义，在该文件声明
  - **用`static`修饰**：被修饰的变量只能在当前文件使用

- **局部变量**：函数**内**定义，**作用域和生命周期只能在声明该变量的函数体内或者类内访问**，每次调用重新创建，生命周期随着函数的返回而结束，创建在**栈**上。

**静态局部变量，全局变量，局部变量的使用场景如下表所示：**

| 分类           | 局部变量                                 | 静态局部变量                                         | 全局变量                                         |
| -------------- | ---------------------------------------- | ---------------------------------------------------- | ------------------------------------------------ |
| **作用域**     | 当前函数或者代码块内                     | 当前函数内部（外部不能访问）                         | 整个程序内                                       |
| **生命周期**   | 每次进入函数创建，用完就没               | 程序一运行就存在，一直到程序结束                     | 程序启动时创建，程序结束才销毁                   |
| **初始化行为** | 不赋值的话值不确定（是随机的）           | 初始化一次（默认0），之后值会保留                    | 默认初始化为0                                    |
| **存储位置**   | 栈区（stack），速度快但不持久            | 数据段或 BSS 段（非栈），可长期保存                  | 数据段或 BSS 段，生命周期长                      |
| **适合场景**   | 做临时运算，比如循环里的变量、临时数组等 | 想在函数里“记住之前的值”，如统计次数、递归深度控制等 | 整个程序都需要共享的变量，比如配置信息、缓冲区等 |



## 指针和引用的区别？

- **指针**：

  - 是一个变量，存储另一个变量的内存地址，使用时需要解引用（`*`）访问目标值。
  - 指针**有const**
    - **const int* p**：const修饰的是**指针指向的对象**，不能通过指针修改对象的值，但可以改变指针本身指向的对象。
    - **int* const p**：const修饰的是**指针本身**，不能改变指针指向的对象，但可以改变指针本身。
    - **const int* const p**：const修饰的是**指针指向的对象和指针本身**，不能通过指针修改对象的值，也不能改变指针本身。

  > [!IMPORTANT]
  >
  > `指针`占用**独立内存**（32位系统4字节，64位系统8字节）。

- **引用**：

  - 是变量的别名，引用一旦绑定对象就不能再改变

  - 必须`初始化`，**不能为空**

  - 引用不能嵌套

  - `普通引用`不能绑定const对象。但`const引用`可以绑定const对象

    - 🤔什么意思呢？

      × 假设我现在写：

      ```c++
      const int a = 10;
      int& r = a;		// ❌ 编译报错！因为r可以修改a，但是a又有const修饰，所以编译器禁止修改a
      ```

      √ 但是可以这样写：

      ```c++
      const int a = 10;
      const int& r = a;	// 表示r不能修改a
      
      r = 20;	// ❌ 编译错误！
      ```

      `const引用`还可以绑定`临时对象`：

      ```c++
      const int& r = 10;	// 10是一个临时对象（右值）
      // 编译器会生成一个隐藏变量：
      // temp = 10
      // r → temp
      ```

    - 🤔`const左值引用`的作用？

      `常量左值引用`是一个万能引用类型，它可以接受左值、右值、常量左值和常量右值

      - **避免不必要的拷贝**
      - **防止修改临时对象**

  > [!IMPORTANT]
  >
  > 🤔`引用`是否占内存？
  >
  > - **从C++语言标准看**：引用只是一个别名，所以引用不占内存
  > - **实际编译器实现**：<span style="color:red;">大多数编译器把引用实现为指针</span>，那么这个时候**引用占用的内存**就是**指针占用的内存**。



### 在实际编程中，什么情况下应该使用指针，什么情况下应该使用引用？举例子说明。

- **什么时候用指针？** 

  遇到需要处理可能为**NULL**的情况（如可选参数时）

  遇到需要改变指向的对象（如**遍历链表**时）

  遇到需要**动态内存分配**（new/delete）

  遇到需要**多级间接访问**（如指针的指针）

- **什么时候用引用？** 

  - **函数参数传递**，特别是大型对象时，可以避免`拷贝开销`

    ```c++
    void printVector(const vector<int>& v)  // 用 const 引用。如果改为vector<int> v那么就会变为拷贝，效率极大降低
    {
        for (int x : v)
            cout << x << " ";
    }
    ```

  - 遇到 **必须绑定到有效对象** 的场景时（如类成员引用）

    ```c++
    class Student
    {
    private:
        string& name;   // 引用成员，但是Student类其实并不拥有name，只是引用了外部变量
    
    public:
        Student(string& n) : name(n) {}   // 必须初始化
    
        void print()
        {
            cout << name << endl;
        }
    };
    ```

    使用时：

    ```c++
    string n = "Alice";
    
    Student s(n);	// Student 不拥有 name，只是引用外部变量
    s.print();		// 输出 Alice
    
    n = "Bob";
    s.print();		// 输出 Bob
    ```

  - 实现 **链式调用**（如返回*this引用）

    > `链式调用`：
    >
    > ```c++
    > cout << "hello" << " world";
    > ```

    ```c++
    class Counter
    {
    private:
        int value;
    
    public:
        Counter(int v = 0) : value(v) {}
    
        Counter& add(int x)
        {
            value += x;
            return *this;   // 返回当前对象引用（为了实现链式调用）
        }
    
        void print()
        {
            cout << value << endl;
        }
    };
    ```

    使用：

    ```c++
    Counter c;
    
    // c.add(1) → 返回 c，下一步执行c.add(2)
    // c.add(2) → 返回 c，下一步执行c.add()
    // c.add(3) → 返回 c，下一步执行c.print()
    c.add(1).add(2).add(3).print();
    ```

  - **运算符的重载** 。

    ```c++
    class Test
    {
    private:
        int value;
    
    public:
        Test(int v) : value(v) {}
    	
        // 重载 = 运算符
        Test& operator=(const Test& other)
        {
            value = other.value;
            return *this;   // 返回引用，防止产生额外拷贝
        }
    };
    ```

    使用时：

    ```c++
    a = b = c;
    ```



## 数据类型

### 整型 short int long 和 long long

C++ 整型数据长度标准

short 至少 16 位

int 至少与 short 一样长

long 至少 32 位，且至少与 int 一样长

long long 至少 64 位，且至少与 long 一样长

在使用8位字节的系统中，1 byte = 8 bit

很多系统都使用最小长度，short 为 16 位即 2 个字节，long 为 32 位即 4 个字节，long long 为 64 位即 8 个字节，int 的长度较为灵活，一般认为 int 的长度为 4 个字节，与 long 等长。

可以通过运算符 sizeof 判断数据类型的长度。例如：

```c++
cout << "int is " << sizeof (int) << " bytes. \n";
cout << "short is " << sizeof (short) << " bytes. \n";
```

头文件`climits`定义了符号常量：例如：INT_MAX 表示 int 的最大值，INT_MIN 表示 int 的最小值。

### 无符号类型

即为不存储负数值的整型，可以增大变量能够存储的最大值，数据长度不变。

int 被设置为自然长度，即为计算机处理起来效率最高的长度，所以选择类型时一般选用 int 类型。



### 浮点数相等比较的正确方法

> [!NOTE]
>
> **浮点数在计算机中采用`IEEE 754标准`，存在以下问题**：
>
> - **精度限制**：浮点数有**有限的精度位数**，无法精确表示所有实数
>   - `float`：4字节（32位），其中 1位符号位，8位指数位，23位尾数位
>   - `double`：8字节（64位）
> - **舍入误差**：**运算过程中会产生舍入误差**，累积后可能显著
> - **表示误差**：某些 十进制数 在 二进制 中无法精确表示（如0.1）

- **问题**：由于浮点数的 `精度限制` 和 `表示误差`，直接使用 == 比较通常不可靠。

- **正确方法**：使用`误差容忍度比较`

  - **绝对误差**：适用于**数值范围已知**的情况

    ```c++
    // 误差容忍度：0.00001（1e-5是科学计数法，f表示float型）
    bool almostEqualAbsolute(float a, float b, float absEpsilon = 1e-5f) {
        return std::fabs(a - b) <= absEpsilon;
    }
    ```

  - **相对误差**：适用于**数值范围变化较大**的情况

    ```c++
    // 绝对误差：误差容忍度都是一样的
    // 相对误差：误差容忍度随数值范围改变
    bool almostEqualRelative(float a, float b, float relEpsilon = 1e-5f) {
        float scale = std::max(std::fabs(a), std::fabs(b));
        return std::fabs(a - b) <= scale * relEpsilon;
    }
    ```

  - **结合两者的ULP**：基于**浮点数表示的精度**的比较方法

    ```c++
    // 判断两个浮点数的差值是否在“几个最小可分辨单位（ULP）”以内
    
    static bool almostEqualMachine(float a, float b, int ulp = 2) {
        return std::fabs(a - b) <=
            std::numeric_limits<float>::epsilon()	// float 能表示的最小相对精度
            * std::max(std::fabs(a), std::fabs(b))	// 根据数值大小调整允许误差（相对误差）
            * ulp;									// 允许多少个最小间隔（这里是允许相差 2 个 float 步长）
    }
    ```

  - 结合绝对和相对误差：综合两种方法的优势

    ```c++
    bool almostEqual(float a, float b,float absEpsilon = 1e-5f,float relEpsilon = 1e-5f) 
    {
        float diff = std::fabs(a - b);
    
        // 绝对误差
        // 如果差值很小，直接返回true（处理接近0的情况）
        if (diff <= absEpsilon) {
            return true;
        }
    
        // 相对误差
        // 否则使用相对误差比较
        float scale = std::max(std::fabs(a), std::fabs(b));
        return diff <= scale * relEpsilon;
    }
    ```

![image](./assets/2025110502.png)



#### 面试问题

1. **为什么0.1 + 0.2不等于0.3？**

   因为0.1和0.2在二进制中是无限循环小数，无法在有限精度的浮点数中精确表示。计算过程中会产生舍入误差，累积后导致结果与0.3有微小差异。

2. **什么时候应该直接使用==比较浮点数？**

   在以下情况可以使用==：

   比较整数值的浮点数表示

   检查是否为特定的已知值（如0.0、1.0）

   与无穷大或NaN比较时（但要用isinf()、isnan()更好）

   位模式完全相同的比较

3. **如何处理浮点数的 NaN 和 无穷大？** 

   > `NaN` 和 `无穷大` 都是 浮点数(float)

   使用标准库函数：

   - `std::isnan(x)`：检查是否为NaN

   - `std::isinf(x)`：检查是否为无穷大

   - `std::isfinite(x)`：检查是否为有限数 NaN与任何值（包括自己）比较都返回false。



## 关键字

### const 关键字

> [!NOTE]
>
> - 因为`const`修改的值不能修改，所以**一开始就需要初始化**。
>
>   （如果是const类成员变量，需要在`初始化列表`里初始化，在构造函数中赋值是禁止的）
>
> - `const`只在该文件生效，如果要多个文件共享，需加上`extern`关键字。

- **修饰普通变量**：指向的变量的值不能修改

- **修饰指针**

  - `常量指针`：**指针本身是常量（顶层const）。**

    声明时必须初始化（因为所指的地址不能被修改），且初始化后其值（即存放的地址）不能再改变，不能再指向其他地址。

    但是，可以通过它修改其所指向对象的值（除非该对象本身也是常量）。

    ```c++
    int* const ptr = &some_int_var;
    ```


  - `指针常量`**（指向常量的指针）**：**指针指向一个常量（底层const）。**

    不能通过该指针修改其所指对象的值。

    但指针本身不是常量，可以指向其他地址（只要其他地址的类型兼容即可）。

    ```c++
    const int *ptr = &some_const_int_var;
    ```


- **修饰`非静态成员函数`时**：

  目的是为了保证`类的封装性`。

  在该类的成员函数后加上const之后，该**函数不能修改该类的成员变量**。

- **修饰`函数传参`时**：

  修饰的参数在函数内不能修改。



### static关键字

> [!NOTE]
>
> `static` 在 **不同位置** 使用时，含义和作用完全不同。

四种常见用法：

- 静态局部变量
- 静态全局变量 / 静态函数

- 静态成员变量
- 静态成员函数



#### 静态局部变量（static 局部变量）

- **定义方式**

  ```c++
  void func() {
      static int x = 0;	// 静态局部变量
      x++;
      std::cout << x << std::endl;
  }
  
  // 多次调用 func() 会输出 0 1 2 3 ...
  ```

- 作用：

  - <span style="color:red">仅在第一次调用函数时初始化，后续调用会保留上次修改的值。</span>
  - `生命周期`：贯穿整个程序
  - `作用域`：函数内部

- 与`普通局部变量`对比

  | 特性     | 普通局部变量 | 静态局部变量     |
  | -------- | ------------ | ---------------- |
  | 初始化   | 每次调用     | 只初始化一次     |
  | 生命周期 | 函数调用期间 | 程序整个生命周期 |
  | 存储区   | 栈           | 静态区           |



#### 静态全局变量 / 函数

- **定义方式**：

  ```c++
  // 静态全局函数
  static int a = 10;
  
  // 静态函数
  static void foo() {
      // ...
  }
  ```

- **作用**：
  - `作用域`：**仅限于当前源文件（.cpp），其他文件无法通过 `extern` 声明访问。**<span style="color:red">（明确：该函数只在本文件内部使用）</span>
  - `用途`：避免命名冲突，替代传统头文件中的**全局变量**定义。

- **示例**：

  ```c++
  // a.cpp
  static int add(int a, int b) {
      return a + b;
  }
  ```

  ```c++
  // b.cpp
  int main() {
      add(1, 2); // ❌ 编译错误：找不到 add
  }
  ```

> [!NOTE]
>
> `现代建议`：**匿名命名空间** 通常优于 `static`：
>
> （匿名命名空间的 作用是 将变量和函数的作用域仅限当前**源文件(.cpp)**）
>
> ```c++
> namespace {
>     int add(int a, int b) {
>         return a + b;
>     }
> }
> ```



#### 静态成员变量（static 成员变量）

- **定义方式**：

  - 初始化：

    > 注意区分：
    >
    > **声明**
    >
    > **定义**：**必须在类外定义（C++17 之前）**

    ```c++
    class Counter {
    public:
        static int count;	// 声明一个静态成员变量
    };
    int Counter::count = 0;	// 定义并初始化（可以不初始化，一般系统就会默认初始化为0）
    ```

- **作用**：

  - **不属于某个对象，而属于类本身**

  - 所有对象 **共享同一份数据**



#### 静态成员函数（static 成员函数）

- **定义方式**：

  ```c++
  class Math {
  public:
      static int add(int a, int b) {
          return a + b;
      }
  };
  ```

  调用（直接通过类名调用，无需创建对象）：

  ```c++
  Math::add(1, 2);
  ```

- **作用**：

  - **不依赖于对象实例，无 `this` 指针（属于类而不是对象）**

  - `静态成员函数`只能访问：

    - 静态成员变量
    - 静态成员函数

    （不能直接访问普通成员变量）



#### 四种 static 用法对比总结

| 用法         | 作用范围   | 生命周期     | 核心作用   |
| ------------ | ---------- | ------------ | ---------- |
| 静态函数     | 当前源文件 | 程序生命周期 | 文件级封装 |
| 静态成员变量 | 类         | 程序生命周期 | 类共享数据 |
| 静态成员函数 | 类         | 程序生命周期 | 类级逻辑   |
| 静态局部变量 | 函数       | 程序生命周期 | 状态保持   |

- **static 修饰函数**：限制链接范围

- **static 成员变量**：类级共享数据

- **static 成员函数**：无 this，只能访问静态成员

- **static 局部变量**：只初始化一次，状态可保留



### define 和 typedef 的区别（定义类型别名）

`define`（文本替换）

1. 只是简单的字符串替换，没有类型检查

   ```c++
   #define INT int		// 简单替换int型为INT型
   
   INT a = 10;			// 不受编译器类型检查
   ```

2. 在`预处理阶段`起作用**（预处理阶段 处理所有`#`指令）**

3. 可以用来防止**头文件重复引用**

4. 不分配内存，有多少次使用就进行多少次替换

`typedef`（类型别名）

1. 有对应的数据类型，是要进行判断的，编译器会做 **类型检查**

   ```c++
   typedef int INT;
   
   INT a = 10;      // OK
   INT b = "ABC";   // 错误
   ```

2. 在`编译阶段`起作用

   `typedef` 在 **编译阶段** 被编译器识别。例如：

   ```c++
   typedef int INT;
   ```

   在**编译**时编译器就知道：INT 是 int 的别名。生成的最终程序里 **已经没有 `INT` 这个东西了**，只有 `int`。



### #define宏 和 inline函数 的区别（定义函数）

> [!NOTE]
>
> 现代C++中，优先使用`inline`函数

`define`

**定义 `预处理` 时处理的宏**，只是简单的字符串替换，无类型检查，不安全。

```c++
#define SQUARE(x) x*x

// 如果我这样调用：
SQUARE(1+2)   // 结果是 1+2*1+2 = 5，跟我们预期不符
```

`inline`

> `内联函数核心思想`：在 `编译` 时，把函数调用的位置 **直接替换成函数体代码**，从而减少函数调用的开销。

- **普通函数与内联函数的区别**：

  - `普通函数`：

    普通函数调用时会发生这些步骤：

    （这些步骤都会带来 **函数调用开销**）

    1. 参数压栈
    2. 跳转到函数地址
    3. 执行函数体
    4. 返回调用位置

  - `内联函数`：

     **内联函数** 会在`编译阶段`直接**展开**，如：

    ```c++
    inline int add(int a, int b)
    {
        return a + b;
    }
    ```

    调用该函数：

    ```c++
    int c = add(3, 4);
    ```

    编译器可能会替换为：

    ```c++
    int c = 3 + 4;
    ```

    这样就 **避免了函数调用过程**。

- **内联函数说明**：
  - inline是先将内联函数编译完成生成了函数体直接插入被调用的地方，减少了压栈，跳转和返回的操作。没有普通函数调用时的额外开销；
  - 内联函数是一种特殊的函数，会进行类型检查；
  - 对编译器的一种请求，编译器有可能拒绝这种请求；

- **C++中inline编译限制：**

  1. 不能存在任何形式的`循环语句`

  2. 不能存在过多的`条件判断语句`

  3. `函数体`不能过于庞大

  4. 内联函数声明必须在调用语句之前

| 对比           | inline   | #define                            |
| -------------- | -------- | ---------------------------------- |
| 处理阶段       | 编译阶段 | 预处理阶段                         |
| 是否类型检查   | 有       | 没有                               |
| 是否是真正函数 | 是       | 只是文本替换                       |
| 调试           | 可以调试 | 不好调试，调试时无跟踪             |
| 作用域         | 有       | **不遵循作用域规则**，是**全局**的 |



#### 面试问题

1. inline函数一定会被内联展开吗？

   不一定。**inline只是给编译器的建议**，最终是否内联由编译器决定。

   编译器可能因为函数体太大、包含循环、递归调用等原因拒绝内联。

   相反，没有inline标记的函数也可能被编译器自动内联。

2.  宏的`#`和`##`运算符有什么作用？（***这是inline无法做到的***）

   - `#`运算符将参数转换为字符串字面量：**#x 变成 "x"**

     ```c++
     #define TO_STRING(x) #x
     
     // 使用：
     TO_STRING(hello)	// 预处理后变为 "hello"
     ```

   - `##`运算符用于连接令牌：**a##b 变成 ab**

     ```c++
     // 嵌入式中
     #define REG(name) REG_##name
     
     // 用来 自动生成变量名 / 函数名 / 宏名
     REG(A)	// 就变成了 REG_A
     ```

3. <span style="color:red">在类定义中直接实现的 成员函数 默认 是 inline 吗？</span>

   是的。在类定义内部直接实现的成员函数默认是inline的，不需要显式添加inline关键字。这是C++的语言规则。



### const和define的区别（定义常量）

```c++
const int a = 10;   // const定义常量，编译器知道 a 是 int 类型

#define B 10        // define定义宏常量（因为10是字面量常量），预处理时直接把 B 替换成 10
```

当`const`和`define`都用于定义`常量`时，区别有：

| 对比项         | `const`                                         | `#define`                            |
| -------------- | ----------------------------------------------- | ------------------------------------ |
| 作用           | 用于定义**只读常量**                            | 用于定义**宏**（也可以用来定义常量） |
| 生效阶段       | **编译阶段**                                    | **预处理阶段**                       |
| 是否分配内存   | 在 C 语言中通常**会分配内存**，需要额外存储空间 | **不分配内存**，只是文本替换         |
| 存储形式       | 存储在**内存中**                                | 编译后直接作为**操作数**使用         |
| 是否有数据类型 | **有类型**（如 `int`、`float`）                 | **没有类型**                         |
| 类型检查       | **支持类型检查**，更安全                        | **不支持类型检查**                   |



### constexpr 和 const的区别

> `constexpr` 只能定义`编译期常量`
>
> `const` 可以定义`编译期常量`，`运行期常量`

| 对比                 | `const`                                                | `constexpr`                    |
| -------------------- | ------------------------------------------------------ | ------------------------------ |
| 含义                 | 只读变量                                               | 编译期常量                     |
| 是否必须编译期确定   | 不一定（可能在**运行期**确定）                         | **必须在编译期确定**           |
| 是否一定是常量表达式 | 不一定（可以是`运行期常量`、`常量表达式(编译期常量)`） | **一定是常量表达式**           |
| 是否隐含 const       | 不一定                                                 | **一定是 const**               |
| 使用场景             | 只读变量、参数保护                                     | 编译期计算、数组大小、模板参数 |

- **const 示例**：

  - **定义`运行期常量`**

    `const` 只是表示 **不能修改的变量**，但它的值在 **`运行期`确定**。

    ```c++
    int x = 10;
    const int a = x;   // x 是运行期变量
    ```

    这里：

    ```
    a 是 const
    但不是 constexpr
    ```

    因为 `x` 的值在运行时才能确定。

  - **定义`编译期常量`**

    <span style="color:red">但语言层面并不保证所有场景都能当作常量表达式使用。</span>

    ```c++
    const int b = 20;
    ```

- **constexpr 示例**：

  - **不能定义`运行期常量`！**

    ```c++
    int a = 0;
    constexpr int b = a;	// × 编译报错！
    ```

  - **只能定义`编译期常量`**

    `constexpr` **强制要求值在编译期确定**：

    ```c++
    constexpr int n = 20;
    constexpr int m = n + 1;
    ```

    编译器会在编译期计算：

    ```c++
    m = 21
    ```

    如果初始化不是常量表达式：

    ```c++
    int x = 10;
    constexpr int y = x;   // 编译错误
    ```

    因为 `x` 不是编译期常量。

  - **定义 `constexpr函数`**

    > `constexpr函数`的特点：
    >
    > - **返回类型**必须是 **字面值类型**
    >
    > - **参数类型**必须是 **字面值类型**
    >
    > - 函数体通常很简单
    >
    > - **隐式 inline**

    `constexpr` 还可以修饰函数，使函数 **在编译期求值**。

    ```c++
    constexpr int add(int a, int b)
    {
        return a + b;
    }
    ```
    
    使用：
    
    ```c++
    constexpr int x = add(3,4);
    ```
    
    编译器会在 **编译期计算结果**：
    
    ```c++
    x = 7
    ```
    
    而不是运行时调用函数。
    
  - **constexpr 与指针**
  
    如果 `constexpr` 修饰指针：
  
    ```c++
    constexpr int* p1 = nullptr; // 含义：指针本身是常量
    ```
  
    类似：
  
    ```c++
    int* const p1 = nullptr;
    ```
  
    但是 **constexpr 约束的是指针值，不是指向对象**
  
  - **定义`constexpr 构造函数`**
  
    类的构造函数也可以是 `constexpr`：
  
    ```c++
    class Point {
    public:
        int x, y;
    
        constexpr Point(int a,int b):x(a),y(b){}
    };
    ```
  
    这样对象可以在 **`编译期`创建**：**（好处是减少运行时开销）**
  
    ```c++
    constexpr Point p(1,2);
    ```



### volatile（与const绝对对立）

- **定义**：

  用该关键字声明的变量表示**该变量随时可能发生变化**，与该变量有关的运算，不要进行编译优化；

  会**从内存中重新装载内容**，而不是直接从寄存器拷贝内容。

- **作用**：指令关键字，确保本条指令不会因编译器的优化而省略，且要求每次直接读值，保证对特殊地址的稳定访问

- **使用场合**：在 **中断服务程序** 和 **cpu相关寄存器** 的定义

- **举例说明**：**空循环**：

  ```c++
  for(volatile int i=0; i<100000; i++); // 它会执行，不会被优化掉  
  ```



### extern

> `extern`：这是一个声明，不是定义。
>
> 告诉编译器：这个变量 / 函数 在别的地方已经定义了，这里只是引用该变量而不是创建它

作用

- **跨文件共享全局变量**

  > [!IMPORTANT]
  >
  > - `变量`才需要添加**extern**。`函数`隐式添加了**extern**
  >
  > - 如果多个源文件**定义**了变量x，然后有一个源文件**声明**变量x，
  >
  >   那么在`链接阶段`报错 ！

  例如：

  ```c++
  // fileA.cpp（定义）
  int x = 10;   // 定义（分配内存）
  
  // fileB.cpp（声明）
  extern int x;   // 声明（不分配内存）
  ```

- **C / C++ 混合编程** `extern "C"`

  > `extern "C"`：叫 C++编译器 按 C 的规则编译和链接

  - **问题：C++会修改函数名**

    - **现象**：

      这种现象叫`name mangling（名字修饰）`

      ```c++
      void func(int);	
      // 用C++编译器可能会改名为：_Z4funci
      // 但是C编译器不会
      ```

    - **原因**：

      这是C++为了支持`函数重载`所做的

      例如：

      ```c++
      void func(int);
      void func(double);
      ```

      C++ 需要区分它们，所以会把名字编码进去：

      ```c++
      func(int)     -> _Z4funci
      func(double)  -> _Z4funcd
      ```

  - **解决方法**：`extern "C"`

    ```c++
    extern "C"
    {
        // 按 C 的规则编译和链接 函数c_function
        void c_function();
    }
    ```

    也可以这样写👇

    ```c++
    extern "C" void foo();
    ```

- **模板与extern（C++11）**

  - **显式模板实例化声明**：

    ```c++
    // 声明：告知编译器某个模板实例已在其他文件中定义
    extern template class	// 这里 template 不是定义模板，而是显式实例化
    std::vector<int>;
    
    // 定义（另一个文件中）
    template class 
    std::vector<int>;
    ```

  - **作用**：避免多个 cpp 文件重复实例化同一个模板，从而减少编译时间和生成代码体积。

- **典型用例**：引入C语言库

  - C语言库 中没有 `name mangling（名字修饰）`

    比如你用 `stdio.h`：

    ```c++
    int printf(const char* format, ...);
    ```

    在 **C 编译器** 里：函数名就是 **printf**

    不会变成：**_Z6printfPKcz**

    **所以：C++ 找不到这个函数，就会在`链接`阶段报错**

  - **用法**：

    ```c++
    extern "C"
    {
        #include <stdio.h>	// 按 C 的规则编译和链接
    }
    ```



### static

- `静态局部变量`

  - **生命周期**：存储在`静态存储区`，程序运行期间持续存在，不会因函数返回而销毁。

  - **初始化**：仅在第一次调用函数时初始化，后续调用会保留上次修改的值。



### 前置++ 与 后置++

**重载函数是以参数类型来区分 前后置**，在调用的时候，编译器默默给int指定为一个0

```c++
// 前置++
self &operator++() {
    node = (linktype)((node).next);
    return *this;
}

// 后置++
const self operator++(int) {
    self tmp = *this;
    ++(*this);
    return tmp;
}
```

- **为什么`后置`返回对象，而不是引用**？

  因为后置为了返回旧值创建了一个**临时对象**，在函数结束的时候这个对象就会被销毁。如果返回了这个临时对象的引用，那就是在操作一个野指针！。

- **为什么后置前面也要加`const`？**

  - 这是为了防止`i++++`的情况。如果我们使用`i++++`就会发生：

    编译器把`i++++`变为`(i++)++`

    第一次`i++`，函数中的this指向`原对象`，会返回一个`旧对象tmp`，而不是`原对象`

    第二次`i++`，函数中的this指向`旧对象tmp`，对返回的`临时对象tmp`再做++

  - 如果加上const的话：

    编译器把`i++++`变为`(i++)++`

    第一次`i++`，函数中的this指向`原对象`，会返回一个`const 旧对象tmp`，而不是`原对象`

    第二次`i++`，因为`const 临时对象tmp`不允许`tmp`被修改，所以会报错

- **如果是处理用户的`自定义类型`**

  最好使用前置++，因为他不会创建临时对象，进而不会带来`构造`和`析构`而造成的额外开销。



### auto和decltype的区别

#### 简要回答

auto和decltype都是**C++11**引入的**类型推导**关键字，但工作方式不同。

- `auto` 通过**初始化表达式推导变量类型**
- `decltype` **推导给定表达式的确切类型，包括const和引用限定符**。

#### 详细回答

> [!WARNING]
>
> `左值` 一定是 表达式，但不一定是 变量名
>
> | 写法     | 是不是左值 | 是不是变量名 | 说明     |
> | -------- | ---------- | ------------ | -------- |
> | `x`      | ✅          | ✅            | 变量名   |
> | `(x)`    | ✅          | ❌            | 表达式   |
> | `arr[0]` | ✅          | ❌            | 数组元素 |
> | `*p`     | ✅          | ❌            | 解引用   |
> | `x + 1`  | ❌          | ❌            | 临时值   |
> | `10`     | ❌          | ❌            | 常量     |
> | `++x`    | ✅          | ❌            | 返回引用 |
> | `x++`    | ❌          | ❌            | 返回旧值 |

- 推导机制：

  - **auto**使用模板参数推导规则，**会忽略顶层const和引用**，**除非显式声明**；

  - decltype**直接反映**表达式的**声明类型**，保留所有类型修饰符

    decltype推到规则：

    | 类型   | 结果         |
    | ------ | ------------ |
    | 左值   | T&           |
    | 右值   | T            |
    | 变量名 | 变量声明类型 |

- 表达式处理：
  - auto**只能**用于**变量声明**，必须有初始化表达式；
  - decltype可以**用于任何表达式**，包括函数调用、复杂表达式等

- 引用处理：
  - auto默认**会剥离引用，除非使用auto&；**
  - decltype会**保留表达式的引用性质**
- 使用场景： 
  - auto主要**用于简化变量声明** 
  - decltype主要**用于需要精确类型信息的场景，如返回类型推导**

示例代码：

```c++
// auto示例
int x = 10;
const int& crx = x;

auto y = crx;  // y是int，去掉了const和引用
auto& z = crx; // z是const int&，保留了const和引用

// decltype示例
decltype(crx) a = x;  // a是const int&
decltype(x) b = x;     // b是int

// 表达式类型推导
decltype(x + 1.0) c;   // c是double
decltype((x)) d = x;   // d是int&，(x)是左值表达式
```

#### 面试问题

1. 为什么`decltype((x))`会推导出引用类型，而`decltype(x)`不会？
   - (x)是一个`左值表达式`，而decltype对于左值表达式会推导出`T&`类型。
   - x本身是一个`变量名`，decltype(x)会给出变量的声明类型。

2. auto和decltype在`模板元编程`中各有什么优势？

   > [!NOTE]
   >
   > `模板元编程` = 在编译阶段运行的程序

   - `auto`更适合简化代码和局部变量声明

     - 例1：迭代器

       ```c++
       std::vector<std::string> vec;
       
       // 写出迭代器会很长很丑
       std::vector<std::string>::iterator it = vec.begin();
       
       // 使用auto简化写法
       auto it = vec.begin();
       ```

     - 例2：复杂返回类型（lambda）

       ```c++
       // func 的类型是：std::function<int(int,int)>
       auto func = [](int a, int b) {
           return a + b;
       };
       ```

     - 例3：范围for（现代 C++ 标准用法）

       ```c++
       std::vector<int> nums = {1, 2, 3};
       
       for (auto n : nums)
       {
           std::cout << n << std::endl;
       }
       ```

     

   - `decltype`在**需要`精确类型信息`**、SFINAE、类型特征检查等场景更强大。decltype可以用于编译时类型计算和表达式类型检查。

     - **场景1：获取表达式的返回类型**

       假设：

       ```c++
       int add(int a, int b)
       {
           return a + b;
       }
       ```

       现在写一个模板：

       ```c++
       template<typename T, typename U>
       auto add_wrapper(T a, U b)
       {
           return a + b;
       }
       ```

       这里：

       ```c++
       a + b
       ```

       类型可能是：

       ```c++
       int
       double
       long
       float
       ```

       如果你要显式写返回类型：

       ```c++
       template<typename T, typename U>
       decltype(a + b) add_wrapper(T a, U b)
       {
           return a + b;
       }
       ```

     - **场景2：保持引用类型**

       - 对于auto：遇到 &和const 时会丢弃

         ```c++
         int x = 10;
         int& ref = x;
         
         // 这里 auto 变为 int
         auto a = ref;
         ```

       - 对于decltype：遇到 &和const 时不会丢弃

         ```c++
         int x = 10;
         int& ref = x;
         
         // 这里 decltype 变为 int&
         decltype(ref) b = ref;
         ```

     - <span style="color:red">decltype(auto) 解决了什么问题？</span>

       decltype(auto) 结合了auto的简洁和decltype的精确性。

       它使用decltype的规则推导auto变量类型，**解决了auto会剥离引用和顶层const的问题**，特别适用于`完美转发`和`返回类型推导`。



## 什么是`函数指针`，如何定义和使用场景

- **定义**：

  **函数指针是指向函数的指针变量**。它可以用于**存储函数的地址**，允许在运行时**动态选择要调用的函数**。

  `函数指针`：

  ```c++
  int (*operationPtr)(int, int);
  // 最前面的int ：表示这个函数指针指向的函数 返回一个int类型的变量
  // operationPtr：是一个变量名，是一个指针，将要指向某个函数的地址
  // (int, int)：这个指针指向的函数 需要两个int类型的参数
  ```

  **使用示例**：

  ```c++
  // 返回类型 (*指针变量名)(参数列表)
  int add(int a, int b) {
      return a + b;
  }
  
  int subtract(int a, int b) {
      return a - b;
  }
  
  int main() {
      // 定义一个函数指针，指向一个接受两个int参数、返回int的函数
      int (*operationPtr)(int, int);
  
      // 初始化函数指针，使其指向 add 函数
      operationPtr = &add;
  
      // 通过函数指针调用函数
      int result = operationPtr(10, 5);
      cout << "Result: " << result << endl;	// 输出15
  
      // 将函数指针切换到 subtract 函数
      operationPtr = &subtract;
  
      // 再次通过函数指针调用函数
      result = operationPtr(10, 5);
      cout << "Result: " << result << endl;	// 输出5
  
      return 0;
  }
  ```

  > [!NOTE]
  >
  > **现代C++推荐的写法`using`：**
  >
  > ```c++
  > using Operation = int (*)(int, int);
  > 
  > Operation operationPtr;
  > ```

- 🤔**怎么读懂一个复杂的函数指针**，`螺旋阅读法`：

  - 基本规则：

    1️⃣ **找到变量名**
    2️⃣ **先看右边，再看左边**
    3️⃣ **遇到括号就优先处理括号里的内容**
    4️⃣ **不断`顺时针`向外扩展**

  - 例子：

    - 例1：

      ```c++
      int *p;
      ```

      从 `p` 开始：

      ```
      p
      → *
      → int
      ```

      读作：

      ```
      p 是一个指针，指向 int
      ```

    - 例2：

      ```c++
      int *p[10];
      ```

      从 `p` 开始：

      ```
      p
      → [10]
      → *
      → int
      ```

      读作：

      ```
      p 是一个数组，数组有 10 个元素
      每个元素是 int*
      ```

      所以：

      ```
      p 是一个数组，数组有 10 个元素，每个元素都是指向 int 的指针。
      ```

    - 例3（函数指针）：

      ```c++
      int (*operationPtr)(int, int);
      ```

      从 `operationPtr` 开始：

      ```
      operationPtr
      → *
      → (int, int)
      → int
      ```

      阅读过程：

      ```
      operationPtr
      是一个指针
      指向一个函数，并且函数参数 (int,int)
      函数返回 int
      ```

      最终：

      ```
      operationPtr 是一个指向函数的指针
      函数类型: int (int,int)
      ```

    - `例4（复杂示例）`：

      ```c++
      char *(*x[10])(int);
      ```

      螺旋读法：

      从 `x` 开始：

      ```
      x
      → [10]
      → *
      → (int)
      → *
      → char
      ```

      一步步翻译：

      ```
      x
      是一个数组，并且数组大小 10
      每个元素是指针
      指向函数，并且函数参数 int
      函数返回 char*
      ```

      最终：

      ```
      x 是一个数组
      数组元素是函数指针
      函数类型: char* (int)
      ```

- **使用场景**：

  - **回调函数：** 函数指针常用于实现`回调机制`，允许将函数的地址传递给其他函数，以便在适当的时候调用。

    ```c++
    void repeat(int n, void (*callback)(int))
    {
        for(int i = 0; i < n; i++)
        {
            callback(i);
        }
    }
    
    // 回调函数
    void printNumber(int x)
    {
        std::cout << x << std::endl;
    }
    
    int main()
    {
        repeat(5, printNumber);
        // 输出：
        // 0
        // 1
        // 2
        // 3
        // 4
    }
    ```

  - **函数指针数组：**可以使用函数指针数组实现类似于`状态机`的逻辑，根据不同的输入调用不同的函数。

    ```c++
    void stateA() { std::cout << "State A\n"; }
    void stateB() { std::cout << "State B\n"; }
    void stateC() { std::cout << "State C\n"; }
    
    int main()
    {
        void (*states[3])() = {stateA, stateB, stateC};
    
        int currentState = 1;
    
        states[currentState](); 
    }
    ```

  - **动态加载库（`插件系统`）：**函数指针可用于在运行时动态加载库中的函数，实现动态链接库的调用。

    ```c++
    #include <dlfcn.h>
    #include <iostream>
    
    typedef int (*AddFunc)(int,int);
    
    int main()
    {
        void* handle = dlopen("./libmath.so", RTLD_LAZY);
    
        AddFunc add = (AddFunc)dlsym(handle, "add");
    
        std::cout << add(3,4) << std::endl;
    
        dlclose(handle);
    }
    ```

  - **多态实现：** 在C++中，虚函数和函数指针结合使用，可以实现类似于多态的效果。

  - **函数指针作为参数：** 可以将函数指针作为参数传递给其他函数，实现一种可插拔的函数行为。

  - **实现函数映射表：** 在一些需要根据某些条件调用不同函数的情况下，可以使用函数指针来实现函数映射表。

    ```c++
    #include <iostream>
    #include <map>
    #include <string>
    
    void start(){ std::cout << "Start\n"; }
    void stop(){ std::cout << "Stop\n"; }
    void pause(){ std::cout << "Pause\n"; }
    
    int main()
    {
        std::map<std::string, void(*)()> table =
        {
            {"start", start},
            {"stop", stop},
            {"pause", pause}
        };
    
        std::string cmd = "stop";
    
        table[cmd]();
    }
    ```




## `函数指针`和`指针函数`的区别

- `函数指针`：指向函数的指针变量。可以**存储特定函数的地址**，并在运行时**动态选择要调用的函数**。

  ```c++
  int add(int a, int b) {
      return a + b;
  }
  
  int (*ptr)(int, int) = &add;  // 函数指针指向 add 函数
  int result = (*ptr)(3, 4);    // 通过函数指针调用函数
  ```

- `指针函数`：一个返回指针类型的函数，用于返回指向某种类型的数据的指针。

  ```c++
  int* getPointer() {
      int* p = new int(10);
      return p;
  }
  ```

  > [!WARNING]
  >
  > 指针函数千万不要这样用：
  >
  > ```c++
  > int* getPointer() {
  >     int x = 10;
  >     return &x;  // 返回局部变量地址，但是x是存在于栈的，会在函数结束时就会被销毁
  > }
  > 
  > // p 实际上指向了一块已经失效的内存，所以 p 是 悬空指针
  > // 但是有时 解引用p 还能输出 10，这是因为这块内存暂时还未被覆盖
  > int* p = getPointer();
  > ```



## struct和Class的区别

> **在 C++ 里，`struct` 和 `class` 几乎完全相同，只在两个默认行为上不同：**
>
> 1. 默认成员访问权限：struct是public，class是private
>
> 2. 默认继承方式：struct是public，class是private
>
> 3. 程序员使用习惯不同：
>
>    `struct`一般用来定义一些 **纯数据结构`POD`(plain old data) 类型**
>
>    `class`一般用于**封装**、**继承**等面**向对象编程的特性**

| 项目                     | struct                           | class              | 说明                       |
| ------------------------ | -------------------------------- | ------------------ | -------------------------- |
| 默认成员访问权限         | `public`                         | `private`          | **最核心区别之一**         |
| 默认继承方式             | `public` 继承                    | `private` 继承     | 第二个真正的语言级区别     |
| 是否支持构造函数         | ✅ 支持                           | ✅ 支持             | 完全一样                   |
| 是否支持析构函数         | ✅ 支持                           | ✅ 支持             | 完全一样                   |
| 是否支持成员函数         | ✅ 支持                           | ✅ 支持             | 完全一样                   |
| 是否支持运算符重载       | ✅ 支持                           | ✅ 支持             | 完全一样                   |
| 是否支持继承             | ✅ 支持                           | ✅ 支持             | 完全一样                   |
| 是否支持多态（virtual）  | ✅ 支持                           | ✅ 支持             | 完全一样                   |
| 是否支持模板             | ✅ 支持                           | ✅ 支持             | 完全一样                   |
| 是否自动生成默认构造函数 | 如果没有定义任何构造函数，会生成 | 同样会生成         | 完全一样                   |
| 设计语义（习惯）         | 偏向 **数据结构**                | 偏向 **对象/封装** | 只是编码约定，不是语法规则 |



## struct和union的区别

### 简要回答

- 在C++中，**`结构体(struct)`和`联合体(union)`都是用户定义**的类型，

  但**结构体所有成员同时**存在且占用**独立内存**空间

  而**联合体所有成员共享同一内存空间**，**仅能**存储**一个成员**的值。

- C++11后，**联合体可以包含非POD类型成**员，并**支持成员函数和特殊成员函数**。



### 详细回答

| 维度                 | `struct`（结构体）                                         | `union`（联合体）                                            |
| -------------------- | ---------------------------------------------------------- | ------------------------------------------------------------ |
| 本质                 | 一种类（class）                                            | 一种特殊的类                                                 |
| 默认访问权限         | **public**                                                 | **public**                                                   |
| 是否可以修改访问权限 | ✅ 可以 (`private` / `protected`)                           | ✅ 可以（不是“总是 public”）                                  |
| 内存布局             | 每个成员独立占用空间<br />（大小 = 各成员大小之和 + 对齐） | **所有成员共享同一块内存**<br />（大小 = 最大成员大小 + 对齐） |
| 成员是否可同时存在   | ✅ 可以                                                     | ❌ 同一时刻只有一个有效成员                                   |
| 成员函数             | ✅ 支持                                                     | ✅ 支持                                                       |
| 构造函数 / 析构函数  | ✅ 支持                                                     | ✅ 支持（C++11 后更完整）                                     |
| 继承                 | ✅ 支持                                                     | ❌ 不支持                                                     |
| 作为基类             | ✅ 可以                                                     | ❌ 不可以                                                     |
| 多态（虚函数）       | ✅ 支持                                                     | ❌ 不支持                                                     |
| 虚函数表（vtable）   | 可能存在                                                   | 不允许存在                                                   |
| 引用成员             | ✅ 可以                                                     | ❌ 不允许                                                     |
| 非 POD 成员          | ✅ 支持                                                     | C++11 前 ❌，C++11 后 ✅（需手动管理）                         |
| 生命周期管理         | 自动                                                       | **需要手动管理（重要）**                                     |
| 模板使用             | 完全支持                                                   | 支持，但限制较多                                             |
| 典型用途             | 数据对象 / 类                                              | 节省内存 / 类型复用                                          |



## 两者的使用场景

1. `结构体`

   - **数据传输对象**(DTO)：在系统间传递数据

     > `DTO（Data Transfer Object）`：只存数据，不包含业务逻辑

     示例：用户信息在不同模块之间传递

     ```c++
     struct UserDTO {
         int id;
         std::string name;
         std::string email;
     };
     ```

     **服务层**：

     ```c++
     UserDTO getUser() {
         return {1, "Alice", "alice@example.com"};
     }
     ```

     **调用方**：

     ```c++
     UserDTO user = getUser();
     
     std::cout << user.name;
     ```

   - **策略模式**：作为策略的轻量级实现（struct相比class更轻量化）

     ```c++
     struct AscendingStrategy {
         bool operator()(int a, int b) const {
             return a < b;
         }
     };
     
     struct DescendingStrategy {
         bool operator()(int a, int b) const {
             return a > b;
         }
     };
     ```

     使用：

     ```c++
     std::vector<int> v = {3, 1, 2};
     
     std::sort(v.begin(), v.end(), AscendingStrategy());
     ```

   - **模板元编程**：作为编译期计算工具

     **示例：编译期计算阶乘**

     ```c++
     template<int N>
     struct Factorial {
         static constexpr int value = N * Factorial<N - 1>::value;
     };
     ```

     终止条件：

     ```c++
     template<>
     struct Factorial<0> {
         static constexpr int value = 1;
     };
     ```

     使用：

     ```c++
     constexpr int result = Factorial<5>::value;		// 编译时变为120
     ```

   - **接口简化**：作为多个返回值的容器

   - **内存布局控制**：与硬件或网络协议交互

     **示例：网络数据包结构**

     ```c++
     struct PacketHeader {
         uint8_t type;
         uint16_t length;
         uint32_t id;
     };
     ```

     使用：

     ```c++
     PacketHeader header;
     
     header.type = 1;
     header.length = 100;
     header.id = 42;
     ```

2. `联合体`

   - 



## C++强制类型转换

关键字：`static_cast`、`dynamic_cast`、`reinterpret_cast`和 `const_cast`

### static_cast

> `static_cast` 是一种 **编译期类型转换**，**没有运行时类型检查**，但比 C 风格转换更安全、更明确。

**使用方式**：

- **`基本数据类型`之间的转换**

  例如：

  ```c++
  int a = 65;
  
  char c = static_cast<char>(a);
  ```

  等价于：

  ```c++
  char c = (char)a;   // C 风格
  ```

- **把任何类型的`表达式`转换成`void类型`。**

  也就是相当于把一个表达式的返回值类型变为void，或者说丢弃一个表达式的返回值

  例如：

  ```c++
  int foo()
  {
      return 10;
  }
  
  int main()
  {
      foo();   // 有些编译器可能产生 warning：返回值未使用
  }
  ```

  这时候就可以写：

  ```c++
  // 我故意忽略返回值，请不要发出警告
  static_cast<void>(foo());
  ```



### dynamic_cast

> `dynamic_cast` 用于 **带有虚函数的多态类型之间的安全类型转换**，主要用于 **下行转换（downcast）**，
>
> 具有 **运行时类型检查（RTTI）**：
>
> - `指针`失败返回 nullptr
> - `引用`失败抛出 std::bad_cast

- **`dynamic_cast` 与 `static_cast` 的区别**

  例如：

  ```c++
  class Base {
  public:
      virtual ~Base() {}
  };
  
  class Derived : public Base {};
  
  Base* b = new Base;
  ```

  - 使用 `dynamic_cast`进行强制类型转换（不会报错，因为有`运行时类型检查`）

    ```c++
    // 尝试将 Base*类型的b 转换 为 Derived*类型
    // C++中 父类对象 是不能转换为 子类对象的
    // 所以 d = nullptr（前提是使用了dynamic_cast）
    Derived* d = dynamic_cast<Derived*>(b);
    ```

  - 使用 `static_cast`进行转换（<span style="color:red">报错：未定义行为。</span>因为static_cast没有运行时类型检查）

    ```c++
    Derived* d = static_cast<Derived*>(b);
    ```

- **`dynamic_cast`只能转换这三种类型**

  ```c++
  Derived* d = dynamic_cast<Derived*>(base_ptr);   // 指针
  Derived& d = dynamic_cast<Derived&>(base_ref);   // 引用
  void* v = dynamic_cast<void*>(base_ptr);         // void*
  
  int x = dynamic_cast<int>(y);   // ❌ 非法（dynamic_cast不支持基础类型）
  ```

- `dynamic_cast`支持的转换

  常见转换类型：

  | 转换类型               | 方向        | 是否安全   | dynamic_cast 是否支持 |
  | ---------------------- | ----------- | ---------- | --------------------- |
  | 上行转换（upcast）     | 子类 → 父类 | 总是安全   | ✅ 支持                |
  | 下行转换（downcast）   | 父类 → 子类 | 可能不安全 | ✅ 支持（带检查）      |
  | 横向转换（cross cast） | 兄弟类之间  | 可能不安全 | ✅ 支持（带检查）      |

  - 定义类：

    ```c++
    // 基类
    class Base {
    public:
        virtual ~Base() {}   // 必须有 virtual，才能用 dynamic_cast
    };
    
    // 三个子类
    class Derived : public Base {};
    class A : public Base {};
    class B : public Base {};
    ```

  - `上行转换`：子类 -> 父类（安全）

    ```c++
    int main() {
        Derived d;
    
        Base* b = dynamic_cast<Base*>(&d);
    
        if (b)
            cout << "上行转换成功"<<endl;	
    }
    
    // 程序输出：上行转换成功
    ```

  - `下行转换`：父类 -> 子类（可能不安全，但 dynamic_cast 会检查）

    - 失败示例

      ```c++
      int main() {
          Base base;
      	
          // 父类指针 指向的是 父类对象
          Base* b = &base;
      	
          // C++不允许 父类对象 转换为 子类对象
          Derived* d = dynamic_cast<Derived*>(b);
      
          if (d == nullptr)
              cout << "下行转换失败"<<endl;
      }
      
      // 程序输出：下行转换失败
      ```

    - 成功示例

      ```c++
      int main() {
          Derived obj;
      	
          // 父类指针指向子类对象
          Base* b = &obj;
      	
          // 因为 父类指针b 实际上指的是 子类对象，所以C++允许转换
          Derived* d = dynamic_cast<Derived*>(b);
      
          if (d)
              cout << "下行转换成功"<<endl;
      }
      
      // 程序输出：下行转换成功
      ```

  - `横向转换`：兄弟类（如示例中的A类和B类）之间转换（可能不安全）

    - 失败示例

      ```c++
      int main() {
          A a;
      
          Base* b = &a;
      	
          // 因为 父类指针b 指向的是 A类对象
          // A类对象 不能转换为 B类对象
          B* pb = dynamic_cast<B*>(b);
      
          if (pb == nullptr)
              cout << "横向转换失败"<<endl;
      }
      
      // 程序输出：横向转换失败
      ```

    - 成功示例（`多重继承`）

      ```c++
      class C : public A, public B {};
      
      int main() {
          C obj;
      	
          // 父类A指针 指向 子类C对象
          A* a = &obj;
      	
          // 因为此时 A类指针a 指向的是 子类C对象
          // 而 B类指针 允许 指向 子类C对象（因为 B也是C的父类）
          B* b = dynamic_cast<B*>(a);
      
          if (b)
              cout << "横向转换成功"<<endl;
      }
      
      // 程序输出：横向转换成功
      ```




### reinterpret_cast【危险】

> `reinterpret_cast` 用来在**完全不相关的类型之间**进行转换，仅仅改变**解释方式**，不保证结果有意义，也不保证可移植性。
>
> `核心思想`：按`位`重新解释（reinterpret）内存中的数据，而不做任何实际的数据转换。
>
> 可以理解为：**“我不管原来是什么类型，就把这块内存当成另一种类型来看。”** 

**例如**：

```c++
int a = 10;
int* p = &a;

char* cp = reinterpret_cast<char*>(p);	// 使用char*来看这块内存
```

**用途**：

- **指针类型之间转换（最常见）**

  ```c++
  int a = 0x12345678;
  
  int* p = &a;
  char* cp = reinterpret_cast<char*>(p);	// 把 int* 指针 当作 char* 使用
  ```

  逐字节（因为一个char占用1Byte）访问 `a` 的内存：

  ```c++
  // 在小端系统访问是这样的：
  cp[0]	// 0x78
  cp[1]	// 0x56
  cp[2]	// 0x34
  cp[3]	// 0x12
  ```

- **`整数` 和 `指针` 之间转换**

  ```c++
  int* p = reinterpret_cast<int*>(0x1000);
  // 或者
  uintptr_t addr = reinterpret_cast<uintptr_t>(p);
  ```

**典型用例**：

- **解析`字节流`**

  ```c++
  // 在小端系统中内存排布是这样的：
  /*
   地址        内容(16进制)
   0x1000      78		# 最低字节 (LSB)
   0x1001      56
   0x1002      34
   0x1003      12 	# 最高字节 (MSB)
  */
  uint8_t buffer[4] = {0x78, 0x56, 0x34, 0x12};
  
  // 把 buffer 的地址 当作 int* 使用
  // 如果 buffer 地址 = 0x1000，那么 int* 指向 0x1000
  int value = *reinterpret_cast<int*>(buffer);	// value = 0x12345678，打印的话变为 十进制 就是305,419,896
  ```

  这在以下这几个示例很常见

  - 串口通信
  - ROS message
  - 网络协议
  - 二进制文件解析

  

- **把 `结构体` 转换为 `字节流`（发送）**

  ```c++
  struct Data
  {
      uint16_t hp;	// 2个字节
      uint16_t time;	// 2个字节
      uint8_t mode;	// 1个字节
  };
  
  Data d {100, 200, 1};
  
  uint8_t* bytes = reinterpret_cast<uint8_t*>(&d);	// 把 d 这块内存，当成“字节数组”来看
  ```

  然后就可以往串口写入数据了：

  ```c++
  write(fd, bytes, sizeof(d));
  ```

  🤔思考：为什么可以这样做？

  1. `结构体`在 **内存** 里其实就是 **一串字节**

     在例子中我们的数据是这样的：

     ```c++
     Data d {100, 200, 1};
     // 转换为16进制是：
     // 100 -> 0x0064
     // 200 -> 0x00C8
     // 1 -> 0x01
     ```

     如果我们的机器是`小端机（采用小端存储模式的机器）`（如 Linux / PC / ARM），该`结构体实例`的内存是：

     假设：

     ```c++
     &d = 0x1000
     ```

     那么 `结构体对象d` 在内存中是这样的**（在内存中是连续存储的）**：

     ```bash
     地址        内容(16进制)
     
     0x1000      64    # hp 低字节
     0x1001      00    # hp 高字节
     0x1002      C8    # time 低字节
     0x1003      00    # time 高字节
     0x1004      01    # mode
     ```

  2. `reinterpret_cast `取地址`&d`

     ```c++
     // reinterpret_cast 把 Data* 解释成 uint8_t*
     uint8_t* bytes = reinterpret_cast<uint8_t*>(&d);
     ```

     然后现在`bytes`就能像数组一样用了：

     ```c++
     // 把 结构体 当作 字节数组 访问
     bytes[0]	// 64
     bytes[1]	// 00
     bytes[2]	// C8
     bytes[3]	// 00
     bytes[4]	// 01
     ```

- **访问硬件寄存器（嵌入式）**

  这是 `reinterpret_cast` 最标准用途之一。

  ```c++
  // GPIO 寄存器的物理地址（由芯片手册规定）
  // 例如在某些 MCU（如 STM32）中，0x40020000 可能是 GPIOA 外设的基地址
  #define GPIO_ADDR 0x40020000
  
  // 定义一个指针 gpio：
  // 类型：volatile uint32_t*
  // 含义：指向一个 32 位（4 字节）的硬件寄存器
  //
  // reinterpret_cast<uint32_t*>(GPIO_ADDR) 的作用：
  // 把一个整数地址（0x40020000）“当作”指针使用
  //
  // volatile 的作用：
  // 告诉编译器：这个地址的值可能随时被硬件改变
  // 因此：
  //   - 每次都必须真的去访问内存
  //   - 不能缓存
  //   - 不能优化掉读写操作
  volatile uint32_t* gpio = reinterpret_cast<uint32_t*>(GPIO_ADDR);
  
  // 向该地址写入数值 1
  //
  // 等价于：
  // 在物理地址 0x40020000 处写入 0x00000001
  //
  // 在硬件层面通常表示：
  //   - 打开某个 GPIO 引脚
  //   - 设置寄存器某一位
  //   - 触发某个外设动作
  //
  // 这不是普通变量赋值，而是“操作硬件寄存器”
  *gpio = 1;
  ```

  

### const_cast

> `const_cast`：去掉（或添加）类型的 `const` 或 `volatile` 修饰符。
> 常用于在接口要求非常量指针/引用时，对已有的 const 数据进行适配。

<div style="color:red; text-align:center">核心规则：只有当原对象本来不是 const 时，修改才是安全的。</div>

典型用例：

- **调用接口时去掉 const**

  ```c++
  // 函数接口
  void process(char* data);
  ```

  调用这个函数接口：

  ```c++
  // 此时我只有带 const的值
  const char* msg = "hello";
  
  // 可以在调用函数时把 msg的const去掉
  process(const_cast<char*>(msg));
  ```

- **恢复原本对象的可写权限（安全用法）**

  有时候某个对象本来是可写的，但是被当成const传递时：

  ```c++
  int x = 10;
  
  const int* p = &x;
  ```

  那么我们可以使用`const_cast`去掉const：

  ```c++
  int* q = const_cast<int*>(p);
  
  *q = 20;   // 安全，恢复对原对象的写权限
  ```

- **在类的 `const` 成员函数中修改缓存**

  场景：我的一个类有一个`const`成员函数，但是需要更新缓存

  ```c++
  class Sensor
  {
  public:
      int getValue() const
      {
          if (!valid)
          {
              // 去除const
              Sensor* self = const_cast<Sensor*>(this);
  			
              // 更新缓存
              self->cache = 42;
              self->valid = true;
          }
  
          return cache;
      }
      
  private:
      int cache;
      bool valid;
  };
  ```

- **去掉 `volatile`（嵌入式 / 驱动）**

  硬件寄存器：

  ```c++
  volatile uint32_t* reg;
  ```

  但某个函数只接受普通指针：

  ```c++
  void log(uint32_t* data);
  ```

  可以这样写：

  ```c++
  log(const_cast<uint32_t*>(reg));	// 临时去掉 变量reg 的 volatile 以适配接口
  ```



## 常量指针和指针常量的区别

回答：

- **常量指针**：声明形式为 `int* const ptr`，表示指针 `ptr` 的地址是固定的，不能指向其他地址，但可以通过 `ptr` 修改该地址中的值。

- **指针常量**：声明形式为 `const int* ptr`，表示指针 `ptr` 指向的值是常量，不能通过 `ptr` 修改该值，但 `ptr` 可以指向其他地址。

知识扩展：

- **双重常量**：`const int* const ptr`，表示指针 `ptr` 的地址和指向的值都是常量，既不能改变地址，也不能改变值。
- **应用场景**：`常量指针`常用于保护指针地址不被修改，`指针常量`则用于保护数据不被修改。



## C++中如何使用sizeof`操作符`获取变量或类型的大小？

> **`sizeof`** 是 C++ 中的 **编译时一元操作符**，用于获取变量或类型所占用的字节数。

**`sizeof` 的基本用法**

- **内置类型**：

  ```c++
  sizeof(int);       // 通常为4字节
  sizeof(double);    // 通常为8字节
  sizeof(char);      // 固定为1字节
  ```

- **变量**：

  ```c++
  int x = 10;
  sizeof x;          // 4字节
  sizeof(x);         // 等效写法
  ```

- **数组**：

  ```c++
  int arr[5];
  sizeof(arr);       // 20字节（5×4）
  sizeof(arr)/sizeof(arr[0]); // 计算数组元素个数（5）
  ```

  - **动态数组**：

    ```c++
    int* arr = new int[10];
    sizeof(arr);         // 8字节（指针大小），而非40字节
    ```

  - **函数参数中的数组**：

    ```c++
    void func(int arr[]) {
        sizeof(arr);     // 8字节（数组退化为指针）
    }
    ```

- **指针**：

  ```c++
  int* ptr = nullptr;
  sizeof(ptr);       // 通常为4字节（32位系统）或8字节（64位系统）
  ```

**`sizeof` 与表达式**

- **不执行表达式**：

  **对于表达式，`sizeof`返回的是其`返回值类型`的大小**

  ```c++
  int func() { return 42; }
  sizeof(func());    // 4字节（int类型大小），但不会调用func()
  ```

- **引用类型**：

  > [!WARNING]
  >
  > `引用`只是别名，不占内存！！！

  对于引用，`sizeof(引用)` 其实就是 `sizeof(被引用的变量的类型)`

  ```c++
  int x = 10;
  int& ref = x;
  
  // 因为 ref 就是 x 的别名，所以sizeof(ref) 就是 sizeof(x)
  sizeof(ref);       // 4字节（引用类型的大小等于被引用类型的大小）
  ```

- **空类 / 空结构体**：

  > [!IMPORTANT]
  >
  > `对象`：在 C++ 中，对象（object）就是 **一块具`有类型`并`占用存储空间`的内存区域**
  >
  > **C++ 要保证每个对象都有唯一地址（distinct address）。**

  ```c++
  struct Empty {};
  sizeof(Empty);     // 1字节（C++要求每个对象有唯一地址），这个字节只是占位符，没有实际数据。
  ```

  我们可以想一下，如果空类、空结构的大小都为0，那么也就是说空类对象和空结构体对象**可能是同一个地址**，**不同对象会共享同一地址**，这时候：

  ```c++
  &a == &b
  ```

  那么这就违反了C++的规则：**C++ 要求每个对象必须有唯一地址**。

  因此 `sizeof(Empty)` 至少为 1，因此 sizeof(Empty) 至少为 1，
  这个字节只是占位符，没有实际数据。。

**`sizeof` 与类 / 结构体**

- **成员对齐**：

  ```c++
  struct S {
      char c;        // 1字节
      int i;         // 4字节（通常对齐到4字节边界）
      char d;        // 1字节
  };
  sizeof(S);         // 通常为12字节（因对齐填充）
  ```

- **虚函数表**：

  > `虚函数表(vtable)`：一个“**函数指针数组（是类级别（通常是全局静态））**”，记录了某个类的虚函数实际该调用哪一个实现。（**每个含virtual的类，编译器通常会生成一张`虚函数表`**）
  >
  > `虚函数表的核心机制`：包含虚函数的类对象中，通常会隐式存放一个“虚函数表指针（vptr）”，用于支持运行时多态。

  ```c++
  class Base {
      virtual void func() {}
  };
  sizeof(Base);      // 通常为8字节（包含虚函数表指针，）
  ```

- **常见面试陷阱**

  - **Q**：`sizeof` 是函数还是操作符？ 

    **A**：操作符。编译期计算，不产生运行时代码。

  - **Q**：如何获取动态数组的大小？ 

    **A**：无法通过 `sizeof` 获取，需自行管理大小（如使用 `std::vector`）。
  
  - **Q**：以下代码输出什么？
  
    ```c++
    int arr[10];
    void func(int arr[]) {
        cout << sizeof(arr) << endl;
    }
    int main() {
        cout << sizeof(arr) << endl;
        func(arr);
        return 0;
    }
    ```
  
    **A**：输出 `40` 和 `8`（假设 64 位系统）。`main` 中 `arr` 是数组，`func` 中 `arr` 退化为指针。



# C++面向对象

## C++构造函数有几种，分别什么作用？

![image](./assets/202507191.png)

- **默认构造函数**：

  - 如果**没有显式定义任何构造函数**，**编译器会自动生成**一个默认构造函数。
  - **无参 或 所有参数都有默认值**，用于创建对象时的默认初始化。

  ```c++
  Example() : data(new int(0)) {
      std::cout << "Default constructor\n";
  }
  ```

- **参数化构造函数**：**带参数**，用于创建对象时进行特定初始化。

  ```c++
  Example(int val) : data(new int(val)) {
      std::cout << "Parameterized constructor\n";
  }
  ```

- **拷贝构造函数**：

  - 如果**未定义，编译器会自动生成**一个默认的拷贝构造函数（按成员浅拷贝）。
  - 接受**同类型对象的引用**，用于通过已有对象初始化新对象。

  ```c++
  Example(const Example& other) : data(new int(*other.data)) {
      std::cout << "Copy constructor\n";
  }
  ```

- **移动构造函数**(C++11)：接受同类型对象的**右值引用**，用于**资源的高效转移**。

  ```c++
  Example(Example&& other) noexcept : data(other.data) {
      other.data = nullptr; // 防止析构时释放资源
      std::cout << "Move constructor\n";
  }
  ```

- **委托构造函数**(C++11)：一个构造函数可以**调用同类中的其他构造函数**。

  ```c++
  Example(int a, int b) : Example(a + b) {
      std::cout << "Delegating constructor\n";
  }
  ```

- **继承构造函数**(C++11)：`派生类`可以**直接使用`基类`的构造函数**。

  ```c++
  // 父类
  class Base
  {
  public:
      Base(int i) :m_i(i) {}
      Base(int i, double j) :m_i(i), m_j(j) {}
      Base(int i, double j, string k) :m_i(i), m_j(j), m_k(k) {}
  
      int m_i;
      double m_j;
      string m_k;
  };
  
  // 子类
  class Child : public Base
  {
  public:
      // 使用Base类的所有构造函数（此例子中有3个）
      using Base::Base;
  };
  ```



### 面试问题

1. 为什么需要`移动构造函数`？

   **避免深拷贝临时对象的资源，提升性能**（如 std::vector 的 push_back 使用移动语义）。

2. <span style="color:red">拷贝构造函数参数为什么必须是 const 引用？</span>

   - 为什么必须要 `引用` -> **避免无限递归调用拷贝构造**

     ```c++
     class A {
     public:
         int x;
         A(A other) {  // ❌ 参数不是引用
             x = other.x;
         }
     };
     ```

     **发生了什么？**

     - 调用 `A a2(a1);`
     - 参数 `other` 需要用 `a1` 拷贝构造
     - **拷贝构造函数又需要创建 `other`（因为该类只有一个`other`）**
     - 调用拷贝构造函数 -> 参数 `other` 又需要拷贝 -> 无限递归

   - 为什么加 `const`？ -> **支持`常量对象`的拷贝**

     ```c++
     class A {
     public:
         int x;
         A(A& other) {  // 非 const 引用
             x = other.x;
         }
     };
     
     const A a1;
     A a2(a1);  // ❌ 类型不对，报错
     ```



3. 什么情况下编译器不会生成`默认构造函数`？

   当用户定义了其他构造函数时，**除非显式声明 = default。**



## 什么是构造函数和析构函数？构造函数和析构函数可以是虚函数吗？为什么？

### 回答

- `构造函数`：

  - 在**对象创建时自动调用**，用于**初始化对象状态**

  - **可以重载**（多个不同参数的构造函数）

  - 不能被声明为虚函数

    因为构造期间**虚函数表指针**尚**没有完全建立**，而**虚函数调用需要通过虚表**，而构造期间这个机制不起作用

- `析构函数`：

  - 在**对象销毁时自动调用，用于释放资源**

  - **析构函数可以声明为虚函数**（特别是基类析构函数）

    声明为虚函数可以确保通过基类指针删除派生类对象时调用正确的`析构函数链`，避免资源泄漏和未定义行为

    > **没有虚析构时**：只调用**基类析构**
    >
    > **有虚析构时**：调用完整`析构链`

  - 如果不是虚函数，通过基类指针删除派生类对象会导致派生类部分未被正确销毁

> [!IMPORTANT]
>
> `构造链`：基类的成员对象 -> 基类（成员对象初始化） -> 派生类的成员对象 -> 派生类（成员对象初始化）
>
> `析构链`：派生类自身（调用析构函数） -> 派生类的成员对象 -> 基类自身（调用析构函数） -> 基类的成员对象



### 面试问题

1. 什么情况下必须使用`虚析构函数`？

   当类可能被继承，且可能通过基类指针删除派生类对象时

   > `静态类型 vs 动态类型`
   >
   > 在 C++ 里，每个对象有 **静态类型** 和 **动态类型**：
   >
   > | 名称     | 意思                                 | 例子                                                   |
   > | -------- | ------------------------------------ | ------------------------------------------------------ |
   > | 静态类型 | 编译期知道的类型（编译器看到的类型） | `Base* p` → 静态类型是 `Base*`                         |
   > | 动态类型 | 运行时实际指向的类型                 | `p` 实际指向的是 `Derived` 对象 → 动态类型是 `Derived` |

   **例如：基类没有虚析构函数**

   ```c++
   // 基类
   class Base {
   public:
       ~Base() {
           std::cout << "Base destructor\n";
       }
   };
   
   // 派生类
   class Derived : public Base {
   public:
       ~Derived() {
           std::cout << "Derived destructor\n";
       }
   };
   
   int main() {
       Base* p = new Derived();
       delete p;   // ❌ 会出问题，这里仅输出：Base destructor。也就是说 Derived 的析构函数没有被调用
   }
   ```

   为什么会这样？

   - `delete p;` 调用的是 **p 的静态类型** 的析构函数

   - `p` 的静态类型是 `Base*`

   - 如果 `Base` 的析构函数 **不是虚函数**，C++ **编译器不会去查对象的真实类型**
   - 所以只调用了 `Base::~Base()`

   当基类的析构函数是虚析构函数时

   - 当析构函数是 `virtual` 时，类会生成 **虚函数表（vtable）**
   - 指针通过 vtable 调用 **`动态类型`的析构函数**
   - 所以 `delete p;` 会先调用 Derived 的析构函数，再调用 Base 的析构函数



2. 构造函数中可以调用虚函数吗？

   技术上可以，但会 **静态绑定到当前类的实现** ，但是通常不这么做

   🤔为什么呢？

   > 原因：对象还没完全构造（**构造的顺序：基类->成员->派生类**）

   - 规则：构造函数执行时，对象还在“建造”中

   - 当 Base 的构造函数正在执行时：

     - **对象只属于 Base 部分**

     - Derived 部分还没构造

   - C++ **禁止在 Base 构造阶段调用 Derived 的虚函数**，否则会访问未初始化的成员 -> 崩溃或未定义行为

   例如：

   ```c++
   #include <iostream>
   class Base {
   public:
       Base() {
           std::cout << "Base constructor\n";
           foo();   // 调用虚函数
       }
       virtual void foo() { std::cout << "Base::foo\n"; }
   };
   
   class Derived : public Base {
   public:
       Derived() {
           std::cout << "Derived constructor\n";
       }
       void foo() override { std::cout << "Derived::foo\n"; }
   };
   
   int main() {
       Derived d;
   }
   ```

   输出：

   ```bash
   Base constructor
   Base::foo
   Derived constructor		#调用的是基类的函数（因为编译时就静态绑定了）
   ```



## 重载、重写、virtual、override

- `重载（函数重载）`
  - **概念**：**一个函数名可以用好几次**，只要**参数类型或者个数不一样就行**。
  - **特点**：
    - 发生在同一个类里面
    - 编译器在编译的时候能决定哪个用，叫`编译期多态`，属于`静态绑定`
    - 编译器靠`参数列表（参数类型、参数个数）`来区分重载<span style="color:red">（与返回值无关）</span>
- `重写（函数重写）`：
  - **概念**：重写就是**子类**对**父类里的虚函数**重新写一遍，达到“改写原来功能”的目的。
  - **特点**：
    - 必须有继承关系
    - 父类函数要有`virtual`类型
    - 子类函数和父类一模一样（名字、参数、返回值都不能改）
    - 重写时最好加上`override`



## C++怎么实现多态

> C++多态分为`编译时多态` 和 `运行时多态`

- 多态的概念：

  - `编译时多态`：通过**函数重载和模板**实现

  - `运行时多态`：通过**虚函数和继承**实现

  - `虚函数表(vtable，属于类)`：每个**包含虚函数的类**都有一个**虚函数表**，存储**所有虚函数的地址**

  - `虚指针(vptr，属于对象)`：每个**对象**包含一个**指向其类虚函数表的指针**

  - `动态绑定`：通过vptr在**运行时**确定**调用哪个函数实现**

- 多态调用过程示例：

  ```c++
  Animal* animal = new Dog();
  
  animal->speak();
  ```

  1. 通过 animal指针 找到 Dog对象
  2. 通过 Dog对象的vptr 找到 Dog类的vtable
  3. 在 Dog类的虚函数表 中查找 speak()的地址
  4. 跳转到 Dog::speak() 执行

> [!WARNING]
>
> 如果 类对象 调用了 该类中的虚函数时，**没有发生多态**！！！
>
> ```c++
> class Base {
> public:
>     virtual void foo() { std::cout << "Base::foo\n"; }
> };
> 
> class Derived : public Base {
> public:
>     void foo() override { std::cout << "Derived::foo\n"; }
> };
> 
> int main() {
>     Derived* p = new Derived();
>     p->foo();  // 调用的是本类的函数，没有发生多态，没有动态绑定
>     delete p;
> }
> ```



## C++ 中的虚函数和纯虚函数有什么区别？

| 特性                   | 虚函数 (virtual function)                | 纯虚函数 (pure virtual function)           |
| ---------------------- | ---------------------------------------- | ------------------------------------------ |
| **声明方式**           | `virtual 返回类型 函数名(参数) { … }`    | `virtual 返回类型 函数名(参数) = 0;`       |
| **是否有默认实现**     | 可以有实现（默认行为）                   | 没有实现（必须派生类重写）                 |
| **派生类是否必须重写** | 可以选择性重写                           | 必须重写，否则派生类仍是抽象类             |
| **类是否可以实例化**   | 可以实例化                               | 包含纯虚函数的类是抽象类，不能实例化       |
| **用途**               | 提供运行时多态，可选择重写               | 定义接口规范，强制派生类实现功能           |
| **通俗理解**           | “父类有这个功能，子类可以改也可以不用改” | “父类规定必须有这个功能，子类必须自己实现” |



## 虚函数怎么实现的？

> [!NOTE]
>
> `虚函数`通过“**虚函数表**”（vtable）实现
>
> - 编译器为**含有虚函数的类**生成一个**虚函数表**（vtable）
> - **类对象**中包含一个**虚指针**（vptr）指向该表。
>
> 通过**虚函数表**实现**运行时的动态绑定**，从而**支持多态**。

1. `虚函数表（vtable）`：每个类有一个虚表，**存储该类的虚函数地址列表**。

   如果**某个类有虚函数**，编译器就会**自动生成**这张表。

2. `虚指针（vptr）`： 每个**含虚函数的类对象都有一个隐藏的成员，叫虚指针**，指向当前类的虚表，这个指针用于**运行时确定函数的真实调用目标**。

3. `调用过程`：当通过**基类指针**或**引用**调用一个虚函数时，程序会：
   - 先找到对象里的 vptr；
   - 然后根据 vptr 找到对应类的 vtable；
   - 再从 vtable 中取出正确的函数地址并调用它。

4. `动态绑定（多态）`：这种通过虚表间接调用函数的方式，就是**运行时多态**。它让程序在运行时决定调用哪个类的函数，而不是编译时决定。



### 面试问题

1. vtable 和 vptr 的内存布局是怎样的？

   **vptr 通常是放在对象内存布局的 第一个位置**，这样通过对象首地址就能快速访问虚函数表。

   多继承时，一个对象可能有 多个 vptr（每个继承链一个），对应多个 vtable。

2. 虚函数和普通函数在调用开销上的不同？

   > [!NOTE]
   >
   > 虚函数的**灵活性是以一点性能损耗为代价**换来的。

   虚函数和普通函数在调用机制上的最大区别在于绑定时机和调用方式；

   普通函数是在编译时就完成绑定，调用时**直接跳转**到函数地址，效率较高；

   而虚函数是在运行时通过对象中的虚指针（vptr）查找对应的虚函数表（vtable），再从表中找到目标函数地址进行调用，这种**多了一次`间接寻址`**的过程导致其调用开销相对较大。

   不过，正因为虚函数采用**动态绑定，才支持运行时多态**，而普通函数不具备这种能力。



## 虚函数表是什么

> `虚函数表(VTable)`是C++实现 **运行时多态性** 的核心机制，
>
> - 它是一个**存储类虚函数地址**的**指针数组（一个数组，里面装的都是指针）**。
>
> - **每个包含虚函数的类都有一个虚函数表**，对象通过**隐藏的vptr指针**访问该表来实现**动态绑定**。

`虚函数表`是C++实现`动态多态`的关键数据结构，特点：

- 每个包含虚函数的类都有一个虚函数表

- 虚函数表中 按`声明顺序` 存储该类所有 虚函数的函数指针

  举个例子，假设你有这样一个类：

  ```c++
  class Base {
  public:
      virtual void func1() {}
      virtual void func2() {}
  };
  ```

  在这个类 `Base` 中，虚函数 `func1()` 和 `func2()` 按照它们的**`声明顺序`（注意不是`定义顺序`）**被存储到虚函数表中，即：

  1. `func1()` 的指针会排在虚函数表的第一个位置。
  2. `func2()` 的指针会排在虚函数表的第二个位置。

- **派生类** 会继承 **基类的虚函数表**，并且如果 **派生类重写了基类的虚函数**，那么派生类会在它自己的虚函数表中，**覆盖掉**基类虚函数表中的相应虚函数指针。

  假设有如下的基类和派生类：

  ```c++
  class Base {
  public:
      virtual void func1() { std::cout << "Base func1" << std::endl; }
      virtual void func2() { std::cout << "Base func2" << std::endl; }
  };
  
  class Derived : public Base {
  public:
      virtual void func1() override { std::cout << "Derived func1" << std::endl; }
      virtual void func2() override { std::cout << "Derived func2" << std::endl; }
  };
  ```

  **虚函数表继承与覆盖**

  1. **继承虚函数表**：派生类会继承基类的虚函数表，也就是说，派生类对象中会有一个虚函数表，其中包含了基类的虚函数指针。
  2. **覆盖虚函数指针**：当派生类重写（覆盖）基类的虚函数时，派生类会**在它自己的虚函数表（这个虚函数表是从基类继承过来的）中替换掉基类虚函数表中的相应虚函数指针**。

- 每个对象实例包含一个 **隐藏的vptr指针** 指向 **其类的虚函数表**

- 调用虚函数时通过 **vptr间接寻址**，实现`运行时多态`

  ```c++
  class Base {
  public:
      virtual void func() { std::cout << "Base func" << std::endl; }
  };
  
  class Derived : public Base {
  public:
      void func() override { std::cout << "Derived func" << std::endl; }  // 这里没有虚函数
  };
  ```

  **基类 `func()` 是虚函数**：基类 `Base` 中的 `func()` 是虚函数，这意味着它会通过虚函数表（`vtable`）来支持动态多态性。

  **派生类 `func()` 覆盖了基类的虚函数，但没有声明为虚函数**：这意味着 `Derived` 中的 `func()` 仍然是一个普通函数，并不会被添加到虚函数表（`vtable`）中。

  **`vptr` 和虚函数表的机制**

  - **基类的虚函数表**：`Base` 类的虚函数表中会包含一个指向 `Base::func` 的函数指针，因为 `func()` 是虚函数。
  - **派生类的虚函数表**：在 `Derived` 类中，`func()` 被覆盖了，但由于它没有声明为虚函数，`Derived` 类并不会为 `func()` 建立新的虚函数表指针，**它依然使用基类的虚函数表**，并且派生类**修改（或覆盖）**父类虚函数表中的`func()`函数指针。

- 虚函数表 **在编译期构造，运行期使用，是实现"一个接口，多种实现"的核心机制**。



### 面试问题

1. `虚函数`表在内存中的什么位置？

   答：通常位于程序的`只读数据段(.rodata)`，由编译器在编译期生成

2. **`构造函数`中能调用虚函数吗？**会发生什么？

   可以调用，但会`静态绑定`到当前类的实现，因为派生类构造时vptr还未指向派生类的虚函数表

3. 虚函数与模板多态的区别？

   虚函数是`运行时多态`，模板是`编译时多态`；虚函数有运行时开销但更灵活



## 多重继承的优缺点及菱形继承问题

> `多重继承`：允许 一个类 同时从 多个基类 继承特性和行为。
>
> - 优点：
>   - **接口组合**：可以组合**多个抽象接口，实现更复杂的行为**
>   - **代码复用**：能够复用多个现有类的功能，减少代码重复
>   - **更自然的建模**：对某些现实世界关系建模更直观（如两栖动物既继承自动物又继承自水生生物）
>
> - 缺点：
>   - **菱形继承问题**：当继承层次形成菱形结构时，**会导致最派生类包含多个同一基类子对象**
>   - 对象布局复杂：多重继承的对象内存布局复杂，影响性能和调试
>
> `菱形继承`：导致 **派生类的最派生类**（即最底层的派生类）包含多个同一基类子对象，引发`二义性`和`数据冗余`，需要通过`虚继承`解决

`虚继承`：虚继承是一种特殊的继承方式，用于解决**菱形继承问题**。在传统的多重继承中，存在多个派生类从同一个基类继承的情况，而这些基类本身有相同的父类。这就可能导致同一个父类成员被多次继承，造成冲突和冗余，无法保证单一继承链的正确性和一致性。

> [!IMPORTANT]
>
> 虚继承的类本身不能实例化

```c++
// 基类
class Person {
public:
    std::string name;
    Person(const std::string& n) : name(n) {}
    virtual void introduce() {
        std::cout << "我是" << name << std::endl;
    }
};

// 使用虚继承解决菱形继承问题
class VirtualTeacher : virtual public Person {
public:
    std::string subject;
    VirtualTeacher(const std::string& n, const std::string& s)
        : Person(n), subject(s) {}
};

class VirtualStudent : virtual public Person {
public:
    int grade;
    VirtualStudent(const std::string& n, int g)
        : Person(n), grade(g) {}
};

class VirtualTeachingAssistant : public VirtualTeacher, public VirtualStudent {
public:
    VirtualTeachingAssistant(const std::string& n, const std::string& s, int g)
        : Person(n),  				// 虚基类由最派生类直接初始化
          VirtualTeacher(n, s),		
          VirtualStudent(n, g) 
          {}

    void introduce() override {
        std::cout << "我是助教" << name << "，教授" << subject
                  << "，年级" << grade << std::endl;
    }
};
```

具体初始化顺序：

1. `Person(n)`：`Person` 的构造函数首先被调用，用传入的参数 `n` 来初始化 `name`。

2. `VirtualTeacher(n, s)`：接着 `VirtualTeacher` 的构造函数被调用，用传入的参数 `n` 和 `s` 来初始化 `subject`。（VirtualTeacher 中 的 Person构造函数 不会被调用）

3. `VirtualStudent(n, g)`：最后，`VirtualStudent` 的构造函数被调用，用传入的参数 `n` 和 `g` 来初始化 `grade`。（VirtualStudent 中 的 Person构造函数 不会被调用）



### 面试问题

1. 如何解决多重继承中的名称冲突？ 

   使用`作用域解析运算符(::)`显式指定调用哪个基类的成员。例如，如果类A和类B都有函数func()，派生类C中调用A的func使用A::func()，调用B的func使用B::func()。

2. 虚继承是如何解决菱形继承问题的？ 

   虚继承确保无论虚基类在继承层次中出现多少次，在派生类中都只包含一个共享的虚基类子对象。这是通过虚基类指针和虚基类表来实现的，编译器会安排所有虚继承的类共享同一个基类实例。

3. 多重继承时，析构函数应该怎么写？ 

   派生类的析构函数不需要显式调用基类的析构函数，因为编译器会自动调用基类的析构函数。但是，如果基类的析构函数不是虚函数，那么**通过基类指针删除派生类对象时可能不会调用派生类的析构函数**。因此，通常**将基类的析构函数声明为`虚函数`**。



## 如何禁止一个类被继承

**使用`final`关键字**

- `final`关键字的原理：final通过**编译器**的`静态检查机制`实现，编译器**在解析继承关系**时，若**发现派生类试图继承final类，会立即终止编译并报错**，无需运行时开销。

- 代码

  ```c++
  class Base final { /* 类定义 */ };
  class Derived : public Base { /* 编译错误：Base是final类 */ };
  ```



### 面试问题

Q: **final 关键字在`性能上`有什么好处吗？**

A: 有。编译器如果知道 **一个类是final** 的，或者 **一个虚函数是final** 的，它就可以进行`去虚拟化 (Devirtualization)` 优化。

这意味着编译器可以在`编译时`确定调用的是哪个具体函数，从而将**虚函数调用**优化为**普通的直接函数调用**，甚至**内联调用**。

这**消除了间接跳转的开销**，对性能关键代码非常有益。



## 深拷贝和浅拷贝的区别？

> `双重释放`：在释放同一块内存两次，通常会导致未定义的行为（当释放一个指针后，我们会设这个指针为`nullptr`，这样在之后再次尝试释放时，由于指针已经指向 `nullptr`，**程序不会尝试再次释放内存**）
>
> `悬垂指针`：一个指针指向的内存位置已经被释放或不再有效，但指针本身仍然存在并指向那个地址。

| **维度**          | **浅拷贝 (Shallow Copy)**                                    | **深拷贝 (Deep Copy)**                                       |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **复制深度**      | 仅复制对象的**第一层成员**                                   | `递归复制`对象的所有层级及其引用内容                         |
| **值类型成员**    | 直接复制具体数值                                             | 直接复制具体数值                                             |
| **指针/引用成员** | **仅复制地址**（新旧对象指向同一块内存）                     | **分配新内存**并复制内容（指向独立空间）                     |
| **独立性**        | 修改引用对象会影响另一个对象（相互耦合）                     | 对象完全独立，互不影响                                       |
| **实现方式**      | 编译器默认生成的拷贝构造函数/赋值运算符                      | 必须手动编写拷贝构造函数和赋值运算符                         |
| **风险与开销**    | **风险高**：易引发`双重释放`、`悬垂指针`                     | **开销大**：涉及内存分配与大量数据搬运                       |
| **典型场景**      | 1. 成员全是**基本数据类型** 或 **POD类型**，无堆内存分配<br />2. 明确需要**共享资源**时<br />3. **性能敏感**且确定不会导致问题的情况 | 1. 对象包含**指针或动态分配**的资源<br />2. **多线程**环境下避免共享状态 |



### 面试问题

1. 在STL容器中 **存储自定义对象** 时，`拷贝语义`如何影响容器行为？

   STL容器采用`值语义`存储对象，任何插入操作都会触发`拷贝构造`（如push_back或insert）

   > [!NOTE]
   >
   > `值语义`：在没有显式使用 `std::move()` 或对象的移动构造函数时，编译器会使用值语义。比如，`push_back()` 默认会使用拷贝构造函数。
   >
   > `移动语义`：如果使用 `std::move()`，或者容器（如 `std::vector`）中已经有了合适的移动构造函数，那么编译器会选择移动语义，避免不必要的拷贝。

   若自定义类包含**指针成员**且未实现**深拷贝**，会导致**多个对象共享同一内存**，引发**双重释放问题**。

   例如：

   - vector存储含指针的Person对象时，默认浅拷贝会使容器内指针指向同一地址，析构时重复释放内存而崩溃。

   - 继承场景下，

     向`基类容器（vector<Widget*>）`插入派生类对象会因拷贝丢失派生类特性（`切片问题`）

     要改用 基类指针容器（vector<Widget*>）或 基类智能指针容器（`vector<std::unique_ptr<Widget>>` 或 `vector<std::shared_ptr<Widget>>`）。

     <div style="color: red; text-align: center;">（这是因为 指针 或 智能指针 会指向实际的派生类对象，而不是将对象的内容拷贝到容器中。这样，基类指针会指向派生类对象，从而保留派生类的特性）</div>

     > [!NOTE]
     >
     > `切片问题`：拷贝丢失派生类特性
     >
     > - 当你把 **派生类对象** 插入到 **存储基类对象的容器（如 `std::vector<Widget>`）** 时，**容器中的元素会被视为基类类型**，因此插入时会**丢失派生类的特性**（如额外的成员或方法）。这就是`切片问题`
     >
     > - 例如：假设你有一个 `Button` 对象，它是 `Widget` 的一个派生类。如果你将 `Button` 对象放入 `std::vector<Widget>`，则会发生**对象切片**，只会保留 `Widget` 部分的信息（丢失 `Button` 类中的扩展部分）。这意味着派生类的特性会丢失。
     >
     >   ```c++
     >   // 基类
     >   class Widget {
     >   public:
     >       virtual void display() { std::cout << "Widget\n"; }
     >   };
     >             
     >   class Button : public Widget {
     >   public:
     >       void display() override { std::cout << "Button\n"; }
     >       void specialButtonFunction() { std::cout << "Special Button Function\n"; }
     >   };
     >             
     >   // 派生类
     >   int main() {
     >       std::vector<Widget> vec;	// 基类容器
     >       Button btn;
     >       vec.push_back(btn);  // 切片问题发生
     >             
     >       vec[0].display();  // 输出 "Widget"，而不是 "Button"
     >       //vec[0].specialButtonFunction();  // 编译错误：Widget 类型没有这个方法
     >   }
     >   ```
     >
     >   

2. **如何设计一个既能`深拷贝`又能`共享资源`的灵活类？**

   可通过`引用计数`+`写时复制（COW）`实现：默认共享资源（浅拷贝），仅在修改时触发深拷贝。

   - 在 C++ 中，我们可以利用 `std::shared_ptr` 的引用计数机制来轻松实现。

     核心逻辑是：在**读取**时共享内存，只有在**修改**时，才检查引用计数；如果计数大于 1，说明有多个对象共享该资源，此时才执行真正的“深拷贝”。

   - 示例：

     ```c++
     class CowString {
     private:
         std::shared_ptr<std::string> data;
     
         // 内部辅助函数：执行“写时复制”检查
         void detach() {
             if (data.use_count() > 1) {
                 std::cout << "[COW] 计数为 " << data.use_count() << "，正在触发深拷贝...\n";
                 // 创建一个全新的副本
                 data = std::make_shared<std::string>(*data);
             }
         }
     
     public:
         explicit CowString(const std::string& val) 
             : data(std::make_shared<std::string>(val)) {}
     
         // 1. 读操作：直接返回，不触发拷贝
         void print() const {	// const 函数 承诺这个函数不会修改对象的任何成员变量
             std::cout << "内容: " << *data << " (地址: " << data.get() << ")\n";
         }
     
         // 2. 写操作：修改前必须先 detach
         void set(const std::string& newVal) {
             detach(); 
             *data = newVal;	// 写时复制
         }
     };
     
     int main() {
         CowString s1("Hello COW");
         CowString s2 = s1;	// s1.data 的引用计数： 2
     						// s2.data 的引用计数： 2
     
     
         std::cout << "--- 初始状态 (共享) ---" << std::endl;
         s1.print();
         s2.print();			// s1.data 与 s2.data 完全相同（地址是一样的）
     
         std::cout << "\n--- 修改 s2 (触发 COW) ---" << std::endl;
         s2.set("Modified World"); 	// s2.data 检查引用计数，发现count>1，所以就创建了一个新的 data
     								// s1.data 的引用计数： 1
     								// s2.data 的引用计数： 1（此时s2.data 与 s1.data独立了）
     
         std::cout << "\n--- 最终状态 (独立) ---" << std::endl;
         s1.print(); // s1 保持原样
         s2.print(); // s2 已拥有独立地址
     
         return 0;
     }
     ```



## this指针的原理

- 本质：

  `this`是一个**隐含**的`函数形参`，由编译器**自动添加**到所有**`非静态成员函数`的参数列表**的最前面。

- 存储位置：

  **this指针**本质是一个**函数形参**，因此它和其他**函数参数**一样，存储在`栈区`

  如果我有一个 类对象obj，我通过这个类对象调用函数**obj.func()**时，**对象obj的地址**会作为**实参**传递给**func函数的this形参**。

- 生命周期：

  **this指针的生命周期**与任何**其他函数参数**的**生命周期相同**，即在函数被调用时创建，在**函数返回时销毁**。

- 用途：

  - 解决 **成员变量** 与 **函数参数** **同名**时发生歧义

    ```c++
    void SetValue(int value_) { // 参数名与成员变量名相同，产生歧义
        // value_ = value_; 	// 错误！这只是在给参数自己赋值
        this->value_ = value_; 	// 正确！使用this指针明确指示要赋值给成员变量
    }
    ```

  - 在`链式调用`中，在成员函数中返回对象自身的引用（return *this）

    ```c++
    // 返回对象自身的引用以支持链式调用
    MyClass& Add(int n) {
        value_ += n;
        return *this; // 解引用this指针，返回对象本身
    }
    ```

    使用：

    ```c++
    // 链式调用
    obj.Add(5).Add(10);
    ```



### 知识扩展

- `const成员函数` 中的 this：

  - 在一个被 const修饰的成员函数（如 void func() const;）中，**this指针的类型变为 `const ClassName* const this（this本身是常量指针，不能更改指向的内存；this又是指针常量，所以this指向的对象的成员也不能被修改）`**。

  - 这意味着**不能通过这个this指针来修改对象的数据成员**（除非成员被mutable修饰）。

- `静态成员函数`：

  **静态成员函数**（static member functions）不属于任何一个对象实例，因此它们**没有this指针**，这也是为什么**静态函数不能直接访问类的非静态成员**。

- `继承体系`中的this：

  在继承中，**this指针的类型始终是当前正在执行的成员函数所属类的类型**。

  例如：

  - 在Base类的函数中，this是 Base* const；

  - 在Derived类的函数中，this是 Derived* const。

    这使得多态成为可能。



### 面试问题

1. this指针可以为nullptr吗？

   答：**可以，但行为是未定义的**，如果你通过一个空指针调用成员函数，如 nullptr->func();，在func函数内部，this就是nullptr。

   ```c++
   MyClass* c = nullptr;
   
   c->func();	// 这时候 func函数内部的this就是nullptr
   ```

   > [!WARNING]
   >
   > 这是十分危险的操作，因为**任何对成员的访问**都会导致`解引用空指针`。

2. this指针和智能指针的关系？

   - this指针是`原生裸指针`，只是一个地址，它不拥有**所指向对象的所有权**，也不管理其**生命周期**

   - 如果需要**从一个对象内部**获取一个`指向自身的 shared_ptr`👇

     使用 `std::enable_shared_from_this` 这个基类。

     > `std::enable_shared_from_this`
     >
     > - **作用**：让对象知道：自己已经被某个 `shared_ptr` 管理，并且复用原来的 `control block`
     > - **原理**：**`enable_shared_from_this` 内部保存的是一个 `weak_ptr`，这个 `weak_ptr` 指向对象本身**，而不是指向 `this` 指针本身。
     >
     > ---
     >
     > **为什么这个东西是一个基类？**
     >
     > - 大致结构：
     >
     >   ```c++
     >   template<class T>
     >   class enable_shared_from_this {
     >   private:
     >       mutable std::weak_ptr<T> weak_this;
     >   };
     >   ```
     >
     > - 当我们的类继承`enable_shared_from_this`时
     >
     >   ```c++
     >   class A : public std::enable_shared_from_this<A>
     >   ```
     >
     >   A类 继承了 来自 enable_shared_from_this 的 `weak_ptr`
     >
     > - **什么时候这个 `weak_ptr` 被设置？**
     >
     >   当我们创建：
     >
     >   ```c++
     >   std::shared_ptr<A> p = std::make_shared<A>();
     >   ```
     >
     >   便准库会检测：**A 是否继承 enable_shared_from_this**
     >
     >   如果是，就执行：
     >
     >   ```c++
     >   weak_this = p;
     >   ```
     >
     >   所以 `对象内部保存了一个 weak_ptr 指向自己`

     - 例如：

       ```c++
       class A : public std::enable_shared_from_this<A> {
       public:
           std::shared_ptr<A> getSelf() {
               return shared_from_this();
           }
       };
       ```

       使用：

       ```c++
       int main() {
           auto p = std::make_shared<A>();
       
           auto p2 = p->getSelf();	// p2 是 shared_ptr
       }
       ```

   - **使用场景：`异步回调`**

     ```c++
     class Session : public std::enable_shared_from_this<Session> {
     public:
         void start() {
             auto self = shared_from_this();	// 2.引用计数：2（与p共享同一个控制块）
             								// 因为有self的存在，引用计数>=2，保证对象本身在异步任务执行期间不被销毁。
     
             // 这里lambda 持有 shared_ptr
             // 保证对象不会在任务执行前被销毁!!!
             async_task(
                 [self] {					// 3.lambda捕获的是 shared_ptr<Session> 的一个拷贝，引用计数：3
                     self->do_work();
                 }							// 5.lambda对象被销毁，lambda 内部捕获的 shared_ptr 被释放，引用计数：1
             );
         }									// 4.函数start结束，self离开作用域，所以被销毁，引用计数：2（lambda内部的对象仍然存活，所以lambda继续执行）
     
         void do_work() {
             std::cout << "working\n";
         }
     };
     
     int main(){
         auto p = std::make_shared<Session>();	// 1.引用计数：1
     	p->start();
     }
     ```

     没有使用`shared_from_this`的情况：

     ```c++
     class Session {
     public:
         void start() {
             async_task([this] {   			// 2.捕获裸指针，不增加引用计数
                 do_work();					// 4.lambda 内部仍然持有 this，但是this已经指向被销毁的内存，所以访问 this->do_work()【未定义行为】
             });
         }
     
         void do_work() {
             std::cout << "working\n";
         }
     };
     
     int main() {
         auto p = std::make_shared<Session>();	// 1.引用计数 = 1
         p->start();
         p.reset(); 								// 3.p的shared_ptr被销毁 -> 引用计数：0 -> 对象p被析构
     }
     ```

3. 为什么`静态成员函数`没有this指针？

   答：属于类而不属于对象，所以没有this形参

4. *this是什么？

   答：\*this是对this指针进行解引用，得到了**this所指向的那个对象本身**。

   它的类型是`ClassName&（一个引用）`。返回\*this常用于实现`链式调用`。



# C++内存管理

## C++的内存分布

<img src="./assets/image-20260315191316958.png" alt="image-20260315191316958" style="zoom:33%;" />

C++的内存分为三个模块：

> [!IMPORTANT]
>
> `代码段`和`静态数据区的段名`都是以`.`为前缀，这是因为它们是在编译链接阶段就已确定的可执行文件中的具名段。该命名约定起源自汇编器，用于标记这些由构建工具链管理的特殊名称

- **代码段**`.text`（也称为`文本段`）

- **静态数据区**`Static`：进一步细分为：

  - **只读数据段**`.rodata`：存放**已初始化**的**只读常量**

    ```c++
    const int a = 10;
    ```

    或

    ```c++
    const char* s = "hello";	// 可以修改s要指的方向，但是不能修改指针指向的内容
    s = "world";   // √ 合法
    s[0] = 'H';    // × 不合法
    ```

  - **数据段**`.data`：存放**已初始化**的**非零变量**

    ```c++
    int a = 5;
    static int b = 10;	// 注意：b是一个静态变量而不是常量
    ```

  - **BSS段**`.bss`：为所有**未初始化**或**值为零**的**变量**预留空间

    <span style="color:red;">注意：BSS段不存数据，只记录大小。</span>也就是说在对于一个大数组如 **int big_array[100000000];** bss段只会存放该数据占用多少空间（4Byte*100000000）

    BSS会放入：

    未初始化的全局变量**（程序启动时系统会自动初始化为0）**:

    **（注意：未初始化的局部变量 是放在`栈`区的）**

    ```c++
    int a;
    int b;
    ```

    初始化为 0 的变量：

    ```c++
    int a = 0;
    static int b = 0;
    ```

    未初始化的（**全局**or**局部**）静态变量：

    ```c++
    static int b;	// 未初始化的全局静态变量
    
    void func() {
        static int y;	// 未初始化的局部静态变量
    }
    ```

- **动态数据区**`Dynamic`：

  - **栈**`stack`：

    **栈变量**的特点：

    - **编译器自动管理**

      ```c++
      // 函数调用 → 分配变量a的内存
      // 函数结束 → 自动释放变量a的内存
      void func() {
          int a = 10;   // 变量a在栈上
      }
      ```

    - **生命周期**：栈变量离开函数后就不存在了

      ```c++
      void func() {	// 函数调用 → 创建栈变量a
          int a = 10;	
      }				// 函数结束 → 销毁栈变量a
      ```

    - **空间大小**：较小（几 MB）。那么这就引出了`栈溢出`

      ```c++
      int big[10000000];   // 栈 → 可能栈溢出
      ```

    - **分配速度非常快**。因为每个线程都有一个**栈指针**，专门用于管理栈。对栈中的变量进行操作时只需要移动**栈指针**

  - **堆**`heap`：

    **堆变量**的特点：

    - **程序员手动申请和释放。**如果不释放就会造成`内存泄漏`

      在C和C++的体现在：

      C：

      ```c
      int* p = malloc(sizeof(int));	// 在堆上申请内存
      free(p);						// 手动释放
      ```

      C++：

      ```c++
      int* p = new int(10);  // 在堆上申请内存
      delete p;              // 手动释放
      ```

    - **生命周期**：程序员调用`new`手动创建，调用`delete`释放。否则即使函数结束也不会自动销毁。

    - **空间大小**：较大（接近系统内存），**所以堆不会像栈那样发生`溢出`**

      ```c++
      int* p = new int[10000000];  // 堆 → 可以，不会发生溢出
      ```

    - **分配速度慢**。因为变量在堆中是分块存储（`操作系统`），每当我们要在堆上创建一个变量，如

      ```c++
      int* a = new int(10);
      ```

      系统需要：

      1. 找到一块足够大的空闲内存
      2. 可能拆分内存块
      3. 更新内存管理表
      4. 处理碎片问题

> [!NOTE]
>
> 注意：对于类的成员变量，内存分布遵循一个基本规则：<span style="color:red">成员变量跟着对象走</span>
>
> - 如果我们new了一个对象，new 出来的对象在`堆`上，那么其成员变量也在`堆`
> - 如果我们在`栈`上创建了一个对象，那么其成员变量也在`栈`
>
> 特例：
>
> - `指针成员`：如果指针成员new了一个对象，那么指针指向的数据肯定是`堆`（指针本身跟随类成员）
> - `static 成员变量`：static成员变量属于类，其存放位置在`.bss段`（初始化为0的静态变量）或`.data段`（已初始化的静态变量）



## new/delete 和 malloc/free 的区别

| 对比项                  | `new / delete`                                    | `malloc / free`            |
| ----------------------- | ------------------------------------------------- | -------------------------- |
| 分配失败的处理          | 失败时会抛出 **`std::bad_alloc`** 异常            | 失败时返回 **`NULL`**      |
| 是否需要指定大小        | **不需要**，由编译器根据类型自动计算              | **需要手动指定字节大小**   |
| 是否可以重载            | `operator new` / `operator delete` **可以被重载** | **不能重载**               |
| 是否调用构造 / 析构函数 | 会调用 **构造函数和析构函数**                     | **不会调用构造和析构函数** |
| 所属                    | **C++ 运算符**                                    | **C/C++ 标准库函数**       |
| 内存分配位置            | 从 **自由存储区（free store）** 分配              | 从 **堆（heap）** 分配     |

> [!IMPORTANT]
>
> `自由存储区` 与 `堆`
>
> - 自由存储区**（C++语言级别的概念）**
>   - 是一个C++标准所命名的**抽象概念**，<span style="color:red">表示通过new和delete运算符进行动态内存分配和释放的区域。</span>
> - 堆**（C语言、操作系统级别的概念）**
>   - 堆是操作系统维护的一块动态分配的内存。在**C语言标准**中`malloc / free`就是直接在`堆`上操作的。
>   - `new / delete`很多**编译器**的底层实现都是通过`malloc / free`，所以就导致使用`new / delete`时，对象是创建在`堆`上

- `new / delete` 的使用示例

  - 基本类型

    ```c++
    int* p = new int;   // 分配一个int
    *p = 10;
    
    delete p;           // 释放
    ```

  - 初始化

    ```c++
    int* p = new int(20);
    
    delete p;
    ```

  - 数组

    ```c++
    int* arr = new int[5];
    
    delete[] arr;   // 注意必须使用 delete[]
    ```

  - 类对象

    ```c++
    Test* t = new Test;
    
    delete t;
    ```

    - `new` 会调用 **构造函数**（无参构造、有参构造）
    - `delete` 会调用 **析构函数**

- `malloc / free` 的使用示例

  - 基本类型

    ```c++
    int* p = (int*)malloc(sizeof(int));
    
    *p = 10;
    
    free(p);
    ```

  - 数组

    ```c++
    int* arr = (int*)malloc(sizeof(int) * 5);
    
    arr[0] = 1;
    
    free(arr);
    ```

  - 类对象**（C++不推荐！）**

    ```c++
    Test* t = (Test*)malloc(sizeof(Test));
    
    free(t);
    ```

    - `malloc`不会调用 **构造函数**
    - `free`不会调用 **析构函数**



## placement new 的作用

> `placement new`：C++中一种特殊的 new 表达式。允许在**已分配的内存上**构造对象
>
> 它**不分配内存**，只负责**调用对象的构造函数**来初始化**指定的**内存位置，这用于**需要精确控制对象内存布局和生命周期**的场景，如自定义内存池、高性能计算和避免内存碎片

### new 与 placement new 的区别

1. `new`

   标准 new 操作符做了两件事：

   - **分配内存**：调用 operator new 函数**分配足够大小**的内存。

   - **构造对象**：在分配的内存上调用对象的构造函数。

2. `Placement new`

   Placement new 只做 new 的第二件事，即：

   - **构造对象**：它**假设内存已经**由其他方式**分配好**了，**只负责在这块预先分配好的内存上调用构造函数**。



### 工作原理

- **Placement new 的语法**

  ```c++
  new (ptr) Type (initializer);
  ```

  其中：

  - **ptr**：一个指向已分配内存的指针，指向的内存大小至少是sizeof(Type)

    > [!IMPORTANT]
    >
    > placement new 要求传入的内存必须满足类型 `Type` 的 `内存对齐`要求

  - **Type**：要构造的类型
  - **initializer**：传递给**构造函数**的参数

- **底层实现**

  底层有一个专门的 **operator new 重载**来支持它：

  ```c++
  // 这个函数 直接返回 ptr，不做任何内存分配
  void* operator new(std::size_t count, void* ptr) noexcept;
  ```



### 与`显式析构函数调用`配对使用

> [!NOTE]
>
> 对象的内存不是通过标准 new 分配的，因此也**不能使用标准 delete 来释放**

- 原因：标准 delete 会尝试调用析构函数并释放内存，但**这里的内存并非来自堆分配器**，释放它会导致未定义行为。

- 正确的做法是：

  - **显式调用析构函数：`obj->~Type();`**

  - 以**与分配方式相匹配的方法来释放内存**：

    - 内存 **在栈上分配** 的，它会自动回收；

    - 内存 **在堆上分配** 的，要手动释放内存

      ```c++
      // 从 堆 分配 内存
      void* mem = malloc(sizeof(A));
      
      // 构造对象（placement new）
      A* p = new (mem) A;
      
      // 手动析构
      p->~A();
      
      // 释放内存
      free(mem);
      ```

    - 内存来自 **内存池**，返还给内存池。

      ```c++
      // 从 内存池 分配 内存
      void* mem = pool.allocate(sizeof(A));
      
      // 构造
      A* p = new (mem) A;
      
      // 析构
      p->~A();
      
      // 归还内存（不是 free，而是回池）
      pool.deallocate(mem);
      ```



### 代码示例

```c++
class MyClass {
public:
    int value;

    MyClass(int v) : value(v) {
        std::cout << "Constructor called. Value: " << value << " at address: " << this << std::endl;
    }

    ~MyClass() {
        std::cout << "Destructor called. Value: " << value << " at address: " << this << std::endl;
    }
};

int main() {
    // 1. 预先分配内存（这里在栈上分配，也可以是来自内存池的原始内存）
    // 分配足以容纳 MyClass 对象的原始内存（对齐问题在简单示例中忽略）
    alignas(MyClass) char buffer[sizeof(MyClass)];

    // 2. 使用 placement new 在 buffer 上构造 MyClass 对象
    MyClass* obj = new (buffer) MyClass(42); // 注意：new (buffer) 不是 new(buffer)
    // 现在 buffer 的内存已被初始化，obj 指向一个有效的 MyClass 对象

    // 4. 必须显式调用析构函数来结束对象的生命周期
    obj->~MyClass();
    // 对象生命周期结束，但 buffer 所占的内存本身（栈空间）会在 main 函数结束时自动释放

    return 0;
}
```



### 面试问题

1. 使用 placement new 时需要注意什么？
   - **内存对齐**：确保预先分配的内存地址满足该类型的`内存对齐`要求（alignof(Type)），否则可能导致性能下降或硬件异常。
   - **内存大小**：确保分配的内存至少有 sizeof(Type) 那么大。
   - **显式析构**：必须**手动调用析构函数**，否则会导致`资源泄漏`（如内存泄漏、文件句柄未关闭等）。

2. 为什么不能直接用 memcpy 来初始化对象？

   - memcpy **只是按字节拷贝，它不会调用对象的构造函数**。

   - 对于有虚函数、虚基类或需要复杂初始化逻辑（如打开文件、分配资源）的类，memcpy 无法正确创建对象。

   - Placement new 会正确初始化所有成员并建立虚函数表等机制。

3. 如果使用 placement new 在**堆内存上**，如何**安全地释放**？

   > 在堆内存分配也可以使用 `malloc` 和 `free` 关键字

   ```c++
   // 从堆上分配了原始内存
   char* heap_mem = new char[sizeof(MyClass)];
   
   // 用 placement new 构造对象
   MyClass* obj = new (heap_mem) MyClass;
   
   // 显式析构
   obj->~MyClass();
   
   // 释放原始内存。这里用的是 delete[]，因为原始内存是用 new[] 分配的
   delete[] heap_mem
   ```



# C++ STL

## STL容器了解哪些

![image](./assets/202507241.png)

### 简要回答

C++ STL 中主要有三类容器：

- **顺序容器**（Sequence Containers）：

  - 顺序容器存储元素的顺序就是元素插入的顺序，也就是说容器中元素的排列有先后关系，访问时可以按位置（下标或迭代器）顺序访问。

  - 如 vector, list, deque, array, forward_list

- **有序关联容器**（Associative Containers）：

  - 内部会**自动按键值排序**，并提供按`键`查找的高效方法。

  - 如 set, map, multiset, multimap

- **无序关联容器**（Unordered Containers）哈希容器：

  - 不保证元素的顺序，而是通过哈希表实现查找操作，重在**快速访问**，而不是顺序。
  - 如 unordered_map, unordered_set, unordered_multimap, unordered_multiset


此外，STL 还包括配套的**迭代器、算法、仿函数、适配器**等组件。

### 详细回答

STL容器可分为三大类：

- **序列容器：维护元素的线性序列**
  - `vector`：动态数组，支持**随机访问**，**末尾插入/删除快**，中间插入/删除慢。
  
  - `deque`：双端队列，**两端高效插入/删除**，支持**随机访问**。
  
  - `list`：双向链表，**中间插入/删除快**，但不支持随机访问。
  
  - `forward_list`：单向链表，只能从前向后遍历，空间开销比 `list` 小。
  
  - `array`（C++11 起）：固定大小数组，元素顺序固定。
  
- **有序关联容器：基于`键值对`的有序存储**
  - `set`：不重复的元素集合，自动排序。（在set中，元素=键）
  
  - `multiset`：允许重复元素，自动排序。
  
  - `map`：键值对容器（key → value），键唯一且自动排序。
  
  - `multimap`：允许键重复，自动排序。
  
- **无序关联容器：基于`哈希表`的存储**

  - `unordered_set`：不重复元素集合，通过哈希表快速查找。

  - `unordered_multiset`：允许重复元素。
  
  - `unordered_map`：键值对容器，键唯一，通过哈希表查找。
  
  - `unordered_multimap`：允许键重复，通过哈希表查找。
  

每种容器在时间复杂度、内存布局和适用场景上有所不同。

STL的容器的特点如下

- 顺序容器

  | 容器           | 特点                             |
  | -------------- | -------------------------------- |
  | `vector`       | 动态数组，随机访问快，尾部插入快 |
  | `list`         | 双向链表，任意位置插入/删除快    |
  | `deque`        | 双端队列，头尾都能快速插入/删除  |
  | `array`        | 固定大小数组（C++11）            |
  | `forward_list` | 单向链表（C++11）                |

- 有序关联容器（有序，基于红黑树）

  | 容器       | 特点             |
  | ---------- | ---------------- |
  | `set`      | 唯一元素自动排序 |
  | `multiset` | 元素允许重复     |
  | `map`      | 键值对，键唯一   |
  | `multimap` | 键值对，键可重复 |

- 无序关联容器（基于哈希表，C++11）

  | 容器                 | 特点             |
  | -------------------- | ---------------- |
  | `unordered_set`      | 无序唯一集合     |
  | `unordered_map`      | 无序键值对       |
  | `unordered_multiset` | 无序可重复集合   |
  | `unordered_multimap` | 无序可重复键值对 |



## STL中allocator的作用

> `Allocator`：是STL中**负责内存管理的组件**
>
> - <span style="color:red">它封装了<b>内存分配和释放</b>的细节，实现了<b>数据结构(即容器)与内存管理</b>的解耦。</span>
> - 通过`模板参数`**允许自定义内存分配策略**，**满足特殊的内存需求**（如内存池、共享内存等）。
>
> 
>
> STL 容器（比如 `vector`, `list`, `map`）在内部存储元素时，需要动态分配内存。
>
> - C++ 容器允许用户指定 **分配器（Allocator）**，默认是 `std::allocator<T>`。
> - `分配器` 负责管理内存的申请和释放。

- **核心职责**：

  - **内存分配**：`allocate()` 分配原始内存
  - **内存释放**：`deallocate()` 释放已分配内存
  - **对象构造**：`construct()` 在已分配内存上构造对象
  - **对象析构**：`destroy()` 析构对象但不释放内存

  > [!IMPORTANT]
  >
  > 在`C++20`中，allocator的API全部更改了
  >
  > > C++20 使用 `allocator_traits` 是为了统一 allocator 接口、兼容现代 C++ 特性、简化容器实现、支持自定义 allocator 扩展。
  >
  > | **操作**     | **旧版方法 (C++17 前)**   | **现代推荐方法 (C++20+)**                    |
  > | ------------ | ------------------------- | -------------------------------------------- |
  > | **内存分配** | `alloc.allocate(n)`       | `allocator_traits::allocate(alloc, n)`       |
  > | **构造对象** | `alloc.construct(p, val)` | `allocator_traits::construct(alloc, p, val)` |
  > | **析构对象** | `alloc.destroy(p)`        | `allocator_traits::destroy(alloc, p)`        |
  > | **释放内存** | `alloc.deallocate(p, n)`  | `allocator_traits::deallocate(alloc, p, n)`  |

- **设计理念**：

  - 分离关注点：**容器关注`数据结构`**，**allocator关注`内存管理`**

  - 策略模式：**通过`模板参数`**注入不同的**内存管理策略**

  - 类型安全：通过 `rebind机制` 支持**容器内部数据结构**的分配

    - 语法：

      ```c++
      template <typename U>
      struct allocator<T>::rebind {
          typedef allocator<U> other;
      };
      ```

      其中：

      - `T` 是原本 allocator 的类型。

      - `U` 是你希望 allocator 分配的新类型。

      - `rebind` 提供一个 `other` 类型，就是一个可以分配 `U` 的 allocator。

    - 示例：

      ```c++
      std::allocator<int> alloc;        // 用于分配 int 的 allocator
      std::allocator<int>::rebind<double>::other alloc_double; // 生成分配 double 的 allocator
      ```

- 代码示例：

  - 基本使用示例

    ```c++
    void basic_allocator_usage() {
        // 实例化一个 默认分配器对象 ，它封装了底层内存的申请（allocate）和释放（deallocate）
        std::allocator<int> alloc;
        // 定义 分配器特性类（Traits） 的别名。它为不同的分配器提供统一的接口。
        using traits = std::allocator_traits<std::allocator<int>>;
    
        // 1.分配
        int* ptr = traits::allocate(alloc,1);
    
        // 2.在分配的内存上构造对象（使用Traits）
        for(int i = 0; i < 5; ++i) {
            traits::construct(alloc,ptr + i, i * 10); // 构造对象：0, 10, 20, 30, 40
        }
    
        // 3.使用对象
        for(int i = 0; i < 5; ++i) {
            std::cout << ptr[i] << " "; // 输出：0 10 20 30 40
        }
        std::cout << std::endl;
    
        // 4.析构对象（但不释放内存）
        for(int i = 0; i < 5; ++i) {
            traits::destroy(alloc, ptr + i);
        }
    
        // 5.释放内存
        traits::deallocate(alloc, ptr, 1);
    }
    ```

  - 自定义使用示例

    ```c++
    // 一个简单的内存池分配器（其实就是 malloc/free 的包装）
    // 模板参数 T 表示这个 allocator 要分配的对象类型
    template<typename T>
    class SimplePoolAllocator {
    public:
        // value_type 是 allocator 必须提供的类型别名
        // 作用：告诉 STL 容器：这个 allocator 是用来分配什么类型的对象
        using value_type = T;
    
        // 默认构造函数
        SimplePoolAllocator() = default;
    
        // 跨类型构造函数（allocator 的 rebind 机制基础。）
        // 允许  SimplePoolAllocator<int> 转换为 implePoolAllocator<Node>
        template<typename U>
        SimplePoolAllocator(const SimplePoolAllocator<U>&) {}
    
        // 分配内存（但不构造对象）
        // 注意：这里只是申请原始内存，但没有调用构造函数
        T* allocate(std::size_t n)
        {
            std::cout << "【内存分配】正在申请 " << n << " 个对象，每个对象大小为 " << sizeof(T) << " 字节" << std::endl;
            
            // 使用 malloc 申请内存
            if (auto p = static_cast<T*>( std::malloc(n * sizeof(T))))
            {
                return p;
            }
    
            // 如果分配失败，必须抛出异常
            throw std::bad_alloc();
        }
    
        // 释放内存
        // 注意：这里只是释放内存，不会调用析构函数
        void deallocate(T* p, std::size_t n)
        {
            std::cout<< "【内存释放】正在释放 "<< n<< " 个对象的内存"<< std::endl;
    
            std::free(p);
        }
    };
    ```

    - 使用这个`自定义内存池分配器`

      ```c++
      void manual_allocator_demo() {
          // 实例化一个 自定义分配器对象
          SimplePoolAllocator<int> alloc;
          // 定义 分配器特性类（Traits） 的别名。它为不同的分配器提供统一的接口。
          using Traits = std::allocator_traits<SimplePoolAllocator<int>>;
      
          // 1.分配
          int* p = Traits::allocate(alloc, 3);
      
          // 2.构造
          Traits::construct(alloc, p, 10);
          Traits::construct(alloc, p + 1, 20);
          Traits::construct(alloc, p + 2, 30);
      
          // 3.使用对象
          for (int i = 0; i < 3; ++i){
                std::cout << p[i] << std::endl;      
          }
          std::cout << std::endl;
      
          // 4.析构对象（但不释放内存）
          for (int i = 0; i < 3; ++i)
              Traits::destroy(alloc, p + i);
      
          // 5.释放内存
          Traits::deallocate(alloc, p, 3);
      }
      ```

    - 在 `vector` 中使用：

      ```c++
      void custom_allocator_demo() {
      
          std::vector<int, SimplePoolAllocator<int>> vec;
      
          for (int i = 0; i < 5; ++i)
          {
              vec.push_back(i);
              std::cout<< "当前vector的size: "<< vec.size()
                  	 <<"，当前vector的capacity: "<< vec.capacity()<< std::endl;
          }
      
      }
      ```

      输出：

      ```bash
      【内存分配】正在申请 1 个对象，每个对象大小为 4 字节	# 初始化
      当前vector的size: 1，当前vector的capacity: 1
      【内存分配】正在申请 2 个对象，每个对象大小为 4 字节	# 扩容(*2)
      【内存释放】正在释放 1 个对象的内存
      当前vector的size: 2，当前vector的capacity: 2
      【内存分配】正在申请 4 个对象，每个对象大小为 4 字节	# 扩容(*2)
      【内存释放】正在释放 2 个对象的内存
      当前vector的size: 3，当前vector的capacity: 4	# 没有到容量上限，不需要扩容
      当前vector的size: 4，当前vector的capacity: 4
      【内存分配】正在申请 8 个对象，每个对象大小为 4 字节	# 扩容(*2)
      【内存释放】正在释放 4 个对象的内存
      当前vector的size: 5，当前vector的capacity: 8
      【内存释放】正在释放 8 个对象的内存						# 函数退出，内存释放
      ```

      


### 面试问题

1. "什么情况下应该使用`自定义allocator`？"

   A:需要内存池优化性能时，使用**特殊内存区域（共享内存、GPU内存）**;需要内存使用监控和调试时，实现特定内存布局需求时

2. "自定义allocator需要注意哪些**陷阱**？"

   A:保证异常安全,正确处理对齐要求,实现正确的propagate_on_container_xxx特性,必要的时候**保证线程安全性**



## STL中迭代器失效的场景

> `迭代器失效`：**当容器结构发生变化**时，**之前获取的迭代器指向变得无效**的情况。
>
> 主要发生在**插入、删除操作后**，具体失效规则取决于容器类型和操作位置。
>
> **失效后**继续使用这些迭代器**会导致未定义行为**。

- 失效的根本原因：

  - `内存重新分配`

    - `reallocation`：重新申请一块更大的内存，并把原有元素搬过去。导致迭代器指向原来的内存已经被释放

      对于 `vector / string`：当 `size == capacity` 且**继续插入元素**时，就会发生 reallocation

      对于 `deque` ：因为没有单一的连续内存，所以不会发生`reallocation`

      对于其他的顺序容器也不会

  - `元素移动`：对象仍然在，但是位置改变了

    - `move`：移动对象（使用移动构造函数），例如：

      ```c++
      std::vector<std::string> v;
      
      v.insert(v.begin(), "A");
      ```

      内部：

      ```bash
      原来:
      [ B ][ C ][ D ]
      
      插入 A:
      [ A ][ B ][ C ][ D ]	# 原本迭代器指向B，插入A后，B被移动到新地址，原本的迭代器仍指向旧地址，所以 迭代器失效
      ```

      实现：

      ```bash
      D move 到 新位置
      C move 到 新位置
      B move 到 新位置
      ```

    - `shift`：向前 / 向后平移元素，例如：

      ```c++
      vector.erase(pos);
      ```

      内部：

      ```bash
      原本：
      [ A ][ B ][ C ][ D ]	
      
      erase B 后，变成：
      [ A ][ C ][ D ]		# 原本迭代器指向B，B被销毁后，原本的迭代器指向不包含有效对象的内存，所以 迭代器失效
      ```

      实现：

      ```
      C shift 到 B 的位置
      D shift 到 C 的位置
      ```

  - `结构重排`

    - `rehash`：**哈希表重建**。重新分配 bucket 数组，并把所有元素重新计算 hash 后放进去。

      - **size**：容器里实际存储的元素个数
      - **bucket_count**：哈希表中 bucket（桶）的数量
      - **load_factor**：负载因子。表示平均每个 bucket 里有多少个元素
      - **max_load_factor**： 最大负载因子。允许的最大 `load_factor`。（人为设置的，这是为了满足寻找时的`时间复杂度为O(1)`）

      这三者的关系：

      ```c++
      load_factor = size / bucket_count
      ```

      结构：

      ```bash
      # 有3个桶，bucket_count = 3
      # 一共有3个元素（A，B，C），size = 3
      # 计算得到 load_factor = 3/3 = 1
      old buckets:
      [0] -> A -> B	
      [1]
      [2] -> C
      
      # 有4个桶，bucket_count = 4
      # 一共有3个元素（A，B，C），size = 3
      # 计算得到 load_factor = 3/4 = 0.75
      new buckets:
      [0]
      [1] -> A		
      [2]
      [3] -> B -> C
      ```

      什么时候发生`rehash`？

      👉<span style="color:red">核心规则：当 load_factor > max_load_factor 时，就会发生rehash</span>

    - `tree rebalance`：树重新平衡。通过`旋转`调整树的结构，使其保持平衡。用于基于`红黑树`的容器。

      - `插入节点`时，为了保持树的结构，可能会 tree rebalance。

        但是 迭代器 指向的node的地址不会改变，所以迭代器不会失效

      - `删除节点`时，为了保持树的结构，可能会 tree rebalance。

        如果 迭代器 指向了被删除的node，那么节点析构后，迭代器指向的对象不存在了，所以失效

  - `元素被删除`（iterator 指向对象被销毁）

- 按容器类型分类：

  - `序列容器`

    - **vector/string**：

      **插入**可能引起 **内存重新分配**，导致所有迭代器失效；

      **删除**使删除点及后续迭代器失效

    - **deque**：

      **首尾插入**安全，**中间插入**使所有迭代器失效（发生map重排）；

      **首尾删除**安全，**中间删除**使所有迭代器失效（发生map重排）

    - **list/forward_list**：

      **插入不失效**（因为节点是独立分配的，插入不会移动元素）

      只有**被删除元素**的迭代器失效

  - `关联容器`

    - **set/map**：

      **插入**不失效（因为**红黑树节点地址**不会改变，即使发生了`tree rebalance`，也只是改变指针关系，没有移动节点）

      只有**被删除元素**的迭代器失效

    - **unordered_**：

      - **插入**时，只有触发了 `rehash`，迭代器才会失效

      - **删除**时，只有被删除元素的迭代器失效



### 面试问题

1. 如何在多线程环境中处理迭代器失效？"

   使用**互斥锁**保护容器操作;

   避免在 **遍历容器过程** 中 **修改容器**;

   考虑使用`线程安全容器（在多个线程并发访问（读 / 写）时，能够保证内部状态一致性，而不需要用户额外加锁。例如 Intel TBB, Microsoft 并发容器, Boost）`

2. "调试迭代器失效问题有哪些技巧？"

   使用调试版本的STL

   比如`#define _GLIBCXX_DEBUG`，它会检查迭代器有效性，抛出异常



## c++的map和unordered_map有什么区别和实现原理

> `map`：基于**红黑树**实现的**有序**关联容器，元素**按 key 升序排列**，查找、插入、删除复杂度**为 O(logN)。**
>
> `unordered_map`：基于**哈希表**实现的**无序**关联容器，元素**无序存储**，查找、插入、删除的**平均复杂度为 O(1)，最坏 O(n)**。

| 特性                   | `map`                        | `unordered_map`                        |
| ---------------------- | ---------------------------- | -------------------------------------- |
| 底层结构               | **红黑树**（平衡二叉搜索树） | **哈希表**（通常是开放地址或链式哈希） |
| 键值顺序               | 自动排序（升序）             | 无序                                   |
| 时间复杂度             | **O(logN)** 查找、插入、删除 | **O(1) 平均**，O(n) 最坏               |
| 是否支持自**定义顺序** | **支持**（自定义比较器）     | **不支持**（但**可自定义哈希函数**）   |
| 内存使用               | **较紧凑**                   | **较大**（因哈希表可能有空槽）         |

- 适用场景

  `map`: 当**需要排序遍历所有键值对**时，用map容器，但是此时键值对不支持哈希

  `unordered_map`：当某一个场景下，**只关心快速查找、插入性能**时，使用unordered_map，此时有很多元素频繁查找。



### 红黑树

- `二叉搜索树`：

  - **概念**：一种特殊的二叉树，要满足以下性质：

    对于任意一个节点：
    左子树 所有节点值 < 根节点值
    右子树 所有节点值 > 根节点值

  - **缺点**：可能退化为**链表**，如：

    按顺序插入： 1 2 3 4 5

    那么这个二叉搜索树会变成：

    ```
    1
     \
      2
       \
        3
         \
          4
           \
            5
    ```

- `平衡二叉树（AVL）`：

  - **优点**：AVL树的查找、插入、删除在平均和最坏情况下都是`O(logN)`

  - **缺点**：AVL树在插入或删除节点后，AVL树的平衡状态被破坏，就不再是一棵二叉树（二叉树必须 左右子树 高度之差<=1）。为了让它重新维持在一个平衡状态，就需要对其进行旋转处理, 所以创建一颗平衡二叉树的成本其实不小。

- `红黑树`：
  - **概念**：红黑树是一种`自平衡的二叉搜索树`，效率很高
  - **优点**：查找、增加、删除等操作都是`O(logN)`

#### 为什么需要红黑树？

- 对于`二叉搜索树`

  - 如果插入的数据是随机的，那么它接近`平衡二叉树`，平衡的二叉树，它的操作效率（查询，插入，删除）效率较高，时间复杂度是`O(logN)`

  - 但是会出现一种**极端情况**：

    **插入的数据是有序的（递增或者递减）**，那么所有的节点都会在根节点的右侧或左侧，此时，二叉搜索树就变为了一个链表，它的操作效率就降低了，时间复杂度为`O(N)`

  - 所以**二叉搜索树**的时间复杂度介于`O(logN)`与`O(N)`

- 对于`红黑树`
  - 是**具备了某些特性**的`二叉搜索树`，能解决非平衡树问题
  - 红黑树是一种`接近平衡的二叉树`（说它是接近平衡因为它并没有像AVL树的平衡因子的概念，它只是靠着满足红黑节点的5条性质来维持一种接近平衡的结构，进而提升整体的性能，并没有严格的卡定某个平衡因子来维持绝对平衡）



#### 红黑树的特性

- 红黑树的一些概念：

  - parent：父节点

  - sibling：兄弟节点

  - uncle：叔父节点（ parent 的兄弟节点）

  - grand：祖父节点（ parent 的父节点）

- 红黑树的性质：

  1. 节点是<span style="color:red"><b>红色</b></span>或**黑色**
  2. `根` 是**黑色**
  3. `叶子节点`都是**黑色**，这里的叶子节点指的是**最底层的空节点**（外部节点），即下图中的那些**null节点**
  4. <span style="color:red"><b>红色</b></span>节点的 **子节点** 都是**黑色**
     - <span style="color:red"><b>红色</b></span>节点的 **父节点** 都是**黑色**
     - **从 根节点 到 叶子节点**的所有路径上不能有 2 个连续的<span style="color:red"><b>红色</b></span>节点

  5. **从任一节点到叶子节点** 的**所有路径**都包含相同数目的**黑色**节点

  > 口诀：
  >
  > - `左根右`：左子树<=根节点<=右子树
  > - `根叶黑`：根节点和叶子节点都是黑色
  > - `不红红`：不存在两个相邻的红色节点
  > - `黑路同`：**从任一节点到叶子节点** 的**所有路径**都包含相同数目的**黑色**节点

  ![img](./assets/5f90bd60ae3a399dceb7f9d4031f1303.png)

- 根据红黑树的性质，我们来判断一下下面这课树是不是红黑树：

  ![img](./assets/e4d1a2c570c111ab54bf9c1e50ae1dc7.png)

  满足第1-4条红黑树性质，但是关键在于第5条性质。因为我们说`红黑树`的叶子节点其实是`NULL节点`，所以红黑树的叶子节点是这样的：（我们看第一条和第二条就不符合性质5了）

  ![img](./assets/3b9b9575ae889320f8433770d5816728.png)



### 哈希表

#### 哈希表的若干术语

1. **散列方法（杂凑法）**
   - 选取某个函数，依该函数按关键字计算元素的存储位置，并按此存放
   - `查找`时，由同一个函数对给定值k计算地址，将k与地址单元中元素关键码进行比对，确定查找是否成功

2. **散列函数（杂凑函数）**

   - 散列方法中使用的转换函数
   - 如：`H(key)=key`

3. **散列表（杂凑表）**

   - 按散列方法构造的表

   - **散列长度**：散列表的长度

   - 如：散列函数为`H(key)=k`时，构建的散列表如图

     ![image-20260329181546045](./assets/image-20260329181546045.png)

4. **冲突**

   - 不同的**关键码**映射到同一个**散列地址**，即 **key1!=key2**，但**H(key1) = H(key2)**

   - 例如：

     有6个元素的关键码分别为：（25, 21, 39, 9, 23, 11）

     - 选取关键码与元素位置间的函数为`H(k) = k mod 7`

     - 地址编号从0-6

     - 通过散列函数对6个元素建立散列表：

       <img src="./assets/image-20260329181740718.png" alt="image-20260329181740718" style="zoom: 33%;" />

5. **同义词**

   - 具有 **相同函数值** 的 **多个关键字**

   - 例如：

     关键码为：（25, 21, 39, 9, 23, 11）

     散列函数为：`H(k) = k mod 7`

     得到了散列表如图：（其中 **23与9是同义词**，**39、25与11是同义词**）

     <img src="./assets/image-20260329182057715.png" alt="image-20260329182057715" style="zoom: 33%;" />

#### 散列函数的构造方法

> [!NOTE]
>
> 在散列查找法当中，`冲突`是不可能避免的，只能尽可能减少

##### 直接定址法

$$
Hash(key) = a*key + b \\ a、b为常数
$$

- **优点**：以关键码key的某个线性函数值为散列地址，不会产生冲突
- **缺点**：要占用`连续地址空间`，空间效率低

<img src="./assets/image-20260329182306765.png" alt="image-20260329182306765" style="zoom:33%;" />

##### 除留余数法

$$
Hash(key) = key\; mod\; p \\p是一个整数
$$

- **关键**：如何选取合适的`p`？

- **技巧**：设 **表长为m**，取 **p<=m** 且为 **质数（除了1和它本身以外不再有其他因数的自然数）**

  <img src="./assets/image-20260329182717343.png" alt="image-20260329182717343" style="zoom:33%;" />

#### 处理冲突的方法

##### 开放定址法（开地址法）

`基本思想`：有冲突时就去寻找 **下一个** 空的散列地址，只要散列表足够大，空的散列地址总能找到，并将数据元素存入。 

例如：`除留余数法`$H_i=(Hash(key)+d_i)\; mod\; m \\ d_i为增量序列$

常用方法： 

1. `线性探测法`
   $$
   H_i=(Hash(key)+d_i)~mod~m \\其中1\leqslant i<m
   $$
   其中：

   - $m$：散列表长度

   - $Hash(key)$：散列函数，这里设散列函数为：$Hash(key) = key\; mod\; m$

   - $d_i$：增量序列，取值为$1,2,3,...,m-1$

     （一旦冲突，就找下一个地址，直到找到空地址存入）

   例：`关键码`集为{47, 7, 29, 11, 16, 92, 22, 8, 3}，`散列长度`为$m=11$；`散列函数`为Hash(key) = key mod 11，拟用线性探测法解决冲突

   - 平均查找长度ASL = (1+2+1+1+1+4+1+2+2)/9=1.67

     <img src="./assets/wps1.jpg" alt="img" style="zoom: 50%;" />

2. `二次探测法`
   $$
   H_i=(Hash(key)+d_i)~mod~m \\其中1\leqslant i<m
   $$
   其中：

   - $Hash(key)$：散列函数，这里设散列函数为：$Hash(key) = key\; mod\; 11$

   - $m$：散列表长度
   - $d_i$：增量序列，取值为$1^2,-1^2,2^2,-2^2,...,q^2$

   ![image-20260329184140921](./assets/image-20260329184140921.png)

3. `伪随机探测法`
   $$
   H_i=(Hash(key)+d_i)~mod~m \\其中1\leqslant i<m
   $$
   其中：

   - $m$：散列表长度
   - $Hash(key)$：散列函数，这里设散列函数为：$Hash(key) = key\; mod\; m$
   - $d_i$：<span style="color:red">伪随机数（即没有规律）</span>



##### 链地址法（拉链法）

`基本思想`：相同散列地址的记录链成一单链表。 

`具体实现`：m个散列地址就设m个单链表，然后用一个数组将m个单链表的表头指针存储起来，形成一个动态的结构

![img](./assets/wps3.jpg) 

链地址法 建立 **散列表** 步骤

- Setp1：
  - 取数据元素的关键字key，根据`散列函数`计算其散列函数值（要存放的地址）。 
  - 若该地址对应的链表为空，则将该元素**插入此链表**； 
  - 否则执行Setp2
- Step2：
  - 根据选择的**冲突处理方法（即链地址法）**，计算关键字key的下一个存储地址。
  - 若该地址对应的链表不为空，则利用**链表的前插法或后插法**将该元素插入此链表。 



### 知识扩展

- **多线程**下的性能差异

  - `unordered_map` 插入查找快，但**线程安全性差，需加锁**或使用 **concurrent_unordered_map**（TBB）

  - `map` **插入较慢，但访问结构清晰，适合在多线程并发读的场景下做共享**（读锁+写锁）

  总之在多线程环境下，map 的结构更适合读多写少的场景，配合 **shared_mutex** 可以实现并发读。

  而 unordered_map 虽然查找快，但并不适合直接并发写操作，除非我们通过分桶加锁，或者使用像 TBB 提供的 concurrent_unordered_map 这样的专业并发容器



### 面试问题

1. unordered_map 发生`哈希冲突`会怎么处理？

   当 unordered_map 发生哈希冲突时，会将**多个哈希值相同的元素**存入**同一个`哈希桶`**中，通常通过**`链式地址法`或`开放寻址法`**来解决；

   C++ STL 中一般采用**链式地址法（链表）**方式，即发生冲突的元素会插入到该桶对应链表的末尾，查找时需要遍历该链表，冲**突多时会降低查找性能**。

2. 为什么 unordered_map 最坏情况是 O(n)？

   因为 **unordered_map 底层是`哈希表`结构**，理论上**查找和插入都是 O(1)**

   **但在最坏情况下，所有键的哈希值都一样**（哈希冲突极端严重），所有元素都被插入到同一个桶中，退化成了链表结构

   此时查找、插入、删除都变成了**线性查找**，时间复杂度退化为 O(n)。

3. `map` 和 `unordered_map` 的内存占用对比？

   **`map` 由于基于`红黑树`**实现，**每个节点需要存储指针**（父节点、左右子节点）和**颜色位**，结构更紧凑且稳定；

   `unordered_map` 基于`哈希表`实现，需要额外存储**哈希桶数组（包含大量空位）**、**链表指针**等结构，为了降低冲突还要**预留扩容空间**

   因此在元素量相同时，**unordered_map 的内存占用通常比 map 更高**，但也换来了更快的查找效率（平均 O(1)）。

4. 哈希表的负载因子是啥？扩容机制如何？

   哈希表的**负载因子**是**元素个数**（N）与**桶个数**（B）之比，**公式为**：α = N / B，表示哈希表的“**拥挤程度**”；

   当负载因子**超过某个阈值**（例如 0.75），就会**触发`扩容机制`**，即**重新分配更大的桶数组**并**对所有元素重新哈希**（rehash），以减少冲突、保持插入和查找的效率（但是因为桶以链表的方式存储，所以不会整体移动）；

   但**扩容过程代价较大，会导致性能瞬时下降**。



## map deque list 的实现原理

- Map实现原理

  1. `unordered_map`：

     基于**哈希表**（数组+链表/红黑树）

     **初始容量**和**负载因子**决定扩容时机

     解决哈希冲突：**链表法**（链表长度>8转红黑树）

     **非线程安全**，迭代快速失败(fail-fast)

  2. `map`：

     **基于红黑树**（自平衡二叉搜索树）

     **保持键的有序性**（自然顺序或Comparator）

     插入、删除、查找均为O(log n)



## vector和array的使用场景分别是什么？ （考点：vector与array的使用场景）【简单】

### 一、基本介绍

| 特性       | `std::vector`                        | `std::array`（C++11 引入）           |
| ---------- | ------------------------------------ | ------------------------------------ |
| 大小       | 动态可变（初始化更慢）               | 固定不变（编译时确定）               |
| 内存分配   | `堆`（动态分配）                     | `栈`（静态分配）                     |
| 标准库支持 | C++98 起就有                         | C++11 起引入                         |
| 元素访问   | 支持下标访问和迭代器（访问效率一致） | 支持下标访问和迭代器（访问效率一致） |
| 效率       | 稍慢（涉及动态分配）                 | 更快（在栈上分配，无需额外开销）     |

### 二、`std::vector` 使用场景

> **适用于：高频访问，且需要自动扩容的场景**

```c++
#include <iostream>
#include <vector>

int main() {
    std::vector<int> nums;
    for (int i = 0; i < 10; ++i) {
        nums.push_back(i); // 动态扩容
    }

    for (int n : nums) {
        std::cout << n << " ";
    }
    return 0;
}
```

**应用场景**：

- 动态读取用户输入或文件内容（数据量未知）

- 使用 STL 算法时需要**可变容器**（如排序）

- 实现堆栈、队列、图等动态结构

- 需要与C接口交互`std::vector::data()`

  - `std::vector::data()`得到的是一个指针，而该指针指向的是一个数组

  - C语言风格：数组会退化为指针

    ```c++
    void func(int arr[]);	// arr实际是一个指针
    ```

    

### 三、`std::array` 使用场景

> **适用于：元素数量固定、性能要求高、无需扩容的场景**

```c++
#include <iostream>
#include <array>

int main() {
    std::array<int, 5> nums = {1, 2, 3, 4, 5};

    for (int n : nums) {
        std::cout << n << " ";
    }
    return 0;
}
```

**应用场景**：

- 编译期已知数组大小（如五个方向向量）

  ```c++
  std::array<Vector3d, 5> directions;	// 5个方向向量
  std::array<double, 3> position;		// 三维坐标
  std::array<double, 6> joint_angles;	
  std::array<uint8_t, 8> rx_buffer;	// 串口通讯中的rx
  std::array<float, 5> sensor_offsets;
  ```

- 算法中需要更可预测性能 / 更少开销（array 更容易优化，性能更可预测）

- 嵌入式或高性能场景下使用

**对比传统数组的优势**：

- 支持 STL 算法、迭代器

- 类型安全，避免退化为指针

  对于C语言数组：**数组会退化为指针**

  ```c++
  void func(int arr[]);
  // 这里 arr数组会退化为指针👇
  // 其实是 void func(int* arr)
  
  sizeof(arr)	// 得到的是指针大小（4字节（32位系统）或8字节（64位系统）），而不是数组大小
  ```

  对于array：**不会退化**

  ```c++
  arr.size(); // 得到的是 array数组 的大小
  ```



## 你能描述一下vector是如何保证元素连续存储的吗？ （考点：vector的内存管理）【简单】

- vector内部使用`动态数组`作为底层存储结构，内部使用了一个**单一的内存块**来存储所有的元素，并且管理这个内存块的大小和容量。

- 当vector的内存容量不够时：
  - 重新分配一块更大的内存
  - 旧数据复制到新的内存块
  - 释放旧内存



## 当vector的空间不足以容纳更多元素时，它是如何扩容的？（考点：vector的动态扩容机制）【中等】

- vector在空间不足时，会进行扩容。vector内部实现了一个内存分配函数，内存不够时会申请一块原内存`1.5-2倍`大小的新块，再**把旧的数组复制到新的内存中**

  Q：为什么有时是**1.5倍**，有时是**2倍**？

  A：C++ 标准没有规定具体倍数，这个看具体编译器：

  | 编译器 / STL 实现 | 常见增长策略 |
  | ----------------- | ------------ |
  | GCC (libstdc++)   | ~2 倍        |
  | Clang (libc++)    | ~1.5 倍      |
  | MSVC              | ~1.5 倍      |

- vector扩容时，**优先使用`移动语义`，再者是`复制对象`**。但是这个取决于**对象是否支持移动语义（移动构造函数）**

  例如：支持移动语义：

  ```c++
  class B
  {
  public:
      B()
      {
          std::cout << "默认构造\n";
      }
  
      B(const B&)
      {
          std::cout << "拷贝构造\n";
      }
  
      B(B&&) noexcept // 注意，移动构造函数必须要 noexcept，这样才可以保证vector在扩容时使用移动构造，否则vector会认为移动不安全
      {
          std::cout << "移动构造\n";
      }
  };
  
  ```

  然后我们调用得到：

  ```c++
  int main()
  {
      std::vector<B> v;
  
      v.reserve(1);
  	
      // 此时 v.size() < v.capacity()
      // 1.先创建一个 B类对象（输出：默认构造）
      // 2.然后把这个 对象 移动到 vector（输出：移动构造）
      v.push_back(B());
      
      // 此时 v.size() == v.capacity()
      // 1.vector申请新内存
      // 2.把旧元素从旧内存搬到新内存（输出：移动构造）
      // 3.创建新的 B类对象（输出：默认构造）
      // 4.把 B类对象 插入到 新内存（输出：移动构造）
      v.push_back(B());  // 扩容
  }
  ```

  

## vector的push_back和emplace_back有什么区别？ （考点：vector的元素添加方式）【简单】

### 【简要回答】

std::vector 的 push_back 和 emplace_back 都用于在向量的末尾添加元素，但它们添加元素的方式不同：

- `push_back`：创建一个元素的副本或移动该元素，然后将其添加到向量的末尾。
- `emplace_back`：在向量的末尾就地构造元素，避免了额外的复制或移动。

### 【详细回答】

> [!NOTE]
>
> `push_back`与`emplace_back`触发的 **扩容机制** 是 **一样** 的
>
> - 只有在数组满的时候才会扩容
> - 扩容时都是先分配一块新内存，然后把原来的数组拷贝或移动过去

`push_back`：

- push_back方法接受一个参数，该参数可以是一个值、一个已存在的对象的引用，或者是要添加到向量末尾的元素的右值。
- 如果参数是一个`右值`，push_back将使用`移动构造函数`（如果可用）来移动它；如果参数是一个左值，它将使用`复制构造函数`来复制它。

`emplace_back`：

- emplace_back不接受任何直接的参数，但它接受构造新元素所需的参数，并使用这些参数列表在向量的末尾就地构造一个新元素。
- emplace_back避免了**临时对象的创建和销毁**，因为它直接在向量内存空间内构造对象。

### 【知识拓展】

- **性能**：emplace_back通常比push_back更高效，因为它省去了临时对象的创建和销毁的开销，特别是在构造和析构成本较高时。

- **适用场景**：当你需要传递多个参数来构造向量末尾的元素时，emplace_back是一个很好的选择，因为它允许你直接传递这些参数给构造函数。

- `完美转发`：**emplace_back能够完美转发参数**，这就意味着：

  - **对于左值**，`emplace_back` 会调用元素的 **拷贝构造函数**（如果类型支持），并将该元素存储到容器中。
  - **对于右值**，`emplace_back` 会调用元素的 **移动构造函数**（如果类型支持），并将临时对象的资源转移到容器中，避免了不必要的拷贝操作。

  <span style="color:red">这对于需要区分左值和右值的构造函数非常重要！！！！</span>

  例如：

  ```c++
  class MyClass {
  public:
      std::string value;
  
      // 拷贝构造函数
      MyClass(const std::string& str) {
          value = str;
          std::cout << "Copy constructor: " << value << std::endl;
      }
  
      // 移动构造函数
      MyClass(std::string&& str) noexcept {
          value = std::move(str);
          std::cout << "Move constructor: " << value << std::endl;
      }
  };
  
  int main() {
      std::vector<MyClass> vec;
  
      std::string str1 = "Hello";
  
      // 使用左值
      vec.emplace_back(str1);  // 拷贝构造
  
      // 使用右值（一个字符串字面量）
      vec.emplace_back("Temporary");  // 移动构造
  
      // 使用（一个临时的 std::string 对象）
      vec.emplace_back(std::string("Another temporary"));  // 移动构造
  
      return 0;
  }
  ```



## list和vector有什么区别？ （考点：list与vector的比较）【中等】

**底层数据结构**：

- vector：**动态数组**，在内存中是连续存储的。
- list：**双向链表**，每个元素存储在不连续的内存块中，每个节点包含指向前一个元素和后一个元素的指针。

**随机访问**：

- vector：支持高效的随机访问（O(1)），因为通过索引计算地址是常量时间。
- list：不支持随机访问，访问第n个元素需要遍历链表（O(n)）。

**插入和删除操作**：

- vector：
  - 在尾部插入或删除：平均O(1)
  - 在中间或头部插入或删除：O(n)，因为需要移动元素。
- list：
  - 在任意位置插入或删除：操作是O(1)，因为只需要调整指针。
  - 但是，找到插入位置可能需要O(n)（除非已经拥有该位置的迭代器）。

**迭代器**：

- vector：随机访问迭代器，支持所有迭代器操作（包括加减整数等）。
- list：双向迭代器，只支持前移和后移（++和--），不支持随机访问（如it+5）。

**使用场景**：

- vector：当需要频繁随机访问，或者主要在**尾部**添加/删除元素时使用。
- list：当需要在**容器中间**频繁插入和删除，并且不需要随机访问时使用。

**速度**：

- vector：使用**连续内存**分配，可以利用缓存的优势，提高访问速度。这主要基于计算机系统中缓存的工作原理和局部性原理，局部性原理是如果某个数据被访问，那么不久之后它很可能再次被访问，它相邻的数据也很可能很快被访问。`std::vector`的连续内存布局天然符合空间局部性。当程序访问一个元素时，相邻元素有很大概率也会被访问（例如遍历数组），因此缓存会一次性加载一整个缓存行到高速缓存中，后续访问同一缓存行内的数据时，直接命中高速缓存，速度非常快。
- list：节点**分散在堆内存**各处，访问下一个元素需跳转指针（而且可能跨越不同内存页），每次访问几乎都会导致缓存未命中，要重新访问主存，速度就慢。







