#### go语言设计模式

#### 一 、介绍

##### 1. way

方便交流

提高代码质量

面试需要

##### 2. 是面向对象语言吗

- go并不是一个纯面向对象编程语言
- 但是go可以可以进行面向对象编程

#### 二、OOP基础

##### 1， Go中的类与对象

- 用结构体模拟类与对象

##### 2， go中的三大基本特性

- 封装：首字母大小写方式代表公有私有权限

  ```
  type Person struct {
  	name string
  }
  
  func (p *Person) Walk() {
  	fmt.Println(p.name + "warking")
  }
  ```

- 继承：使用内嵌的方式，对结构体struct进行组合

  ```
  // 组合的方式
  type Cheiness struct {
  	p    Person
  	skin string
  }
  
  func (c *Cheiness) GetSkin() string {
  	return "yellow"
  }
  ```

  

- 多态：使用interface来实现

  ```
  type American struct {
  	name string
  	Language string
  }
  
  func (a *American)Speak() {
  	fmt.Println("speak")
  }
  
  type Japan struct {
  	name string
  	Language string
  }
  
  func (j *Japan)Speak() {
  	fmt.Println("speak")
  }
  ```

  

##### 3，五大基本原则

- 单一功能原则
- 开闭原则
- 里式替换
- 接口隔离原则
- 依赖反转原则

#### 三 设计模式

##### 1 简单工厂模式

- 属于创建型模式，又叫静态工厂方法模式，但不属于23种GOF设计模式之一

- 在简单工厂模式中，可以根据**参数的不同**返回不同类的实例
- 简单工厂模式**专门定义一个类来负责创建其他类的实例**，被创建的实例通常都具有**共同的父类（通常是接口）**
- 优点：实现解耦
- 缺点：违背“开闭原则”----工厂类中通常根据参数进行条件判断，新的类需要进行修改
- 适合：创建的对象比较少

##### 2 工厂方法模式

- 工厂方法模式又称为工厂模式，也叫虚拟构造器模式或者多态工厂模式，他属于类创建型模式

- 在工厂方法模式中，工厂父类负责定义创建产品对象的公共接口，而工厂子类则负责生成具体的产品对象

  ![image-20200705164354112](images/oop/image-20200705164354112.png)





