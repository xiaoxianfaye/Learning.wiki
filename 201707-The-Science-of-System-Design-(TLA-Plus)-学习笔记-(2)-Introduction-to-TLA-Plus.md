# 2 Introduction to TLA+
在前面的内容中，用Init和Next描述一个序列，对于简单的系统这样描述没有问题，对于复杂的系统是远远不够的，Init和Next里并没有时序逻辑，只是简单的序列公式。TLA是对Init和Next再做一个提升，更加优雅，能够以简单的方式去描述更复杂的系统。TLA只关心序列、序列的形态，但不关心一个Si里有哪些状态、这些状态如何描述，“+ (Plus)”就是解决这个问题的。TLA+一方面关注整个行为的描述，一方面关注一个Si里的状态如何定义，静态的，如何表达堆栈、如何表达复杂的业务数据结构等。其中“+ (Plus)”选用一阶逻辑、集合论、函数这样一些简单的概念，基于这些概念可以表达任意复杂的业务上所需要的数据结构。

这一部分主要讲“+ (Plus)”，Data Logic和Data Operation。

```
Writing is nature's way of letting you know how sloppy your thinking is.
                                                            Dick Guindon

Mathematics is nature's way of letting you know how sloppy your writing is.

... Formal mathematics is nature's way of letting you know how sloppy your mathematics is.
                                                       Leslie Lamport, Specifying Systems
```

Dick Guindon是一个漫画家，但Lamport很推崇他说的这句话。《Specifying Systems》是Lamport写的一本好书，看前80页就够了。

如果不写你不知道你自己想得有多糟糕。  
如果不学数学你不知道你自己写得有多糟糕。  
如果不用形式化的数学你不知道你的数学有多糟糕。

用自然语言加公式描述其实也不清晰，只有形式化地写出来才真正的清楚了。

首先要写，其次要用数学写，还要用formal形式化地写，这才是清晰的思维，思考的程度越来越高。

![TLA+ quixotic attempt](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_quixotic_attempt.jpg)

TLA+是规格说明的语言，它是一种堂吉诃德式的尝试，帮助工程师克服对数学的恐惧和厌恶。把长期以来根深蒂固的情绪化的反应能够稍微压制一下。TLA+本身确实非常优美、简单、易于理解，而且确实能解决实际问题。

![TLA+ Math and programming language](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_math_and_programming_language.jpg)

数学也可以运行起来，而且可以验证一些更深入的东西。大家可以体会一下用数学解决问题跟用编程语言解决问题的区别。

## 2.1 A Simple Math
下面把一阶逻辑和集合论的知识快速地过一遍。

### 2.1.1 Propositional Logic
#### 2.1.1.1 Definition
![Math propositional logic definition 1](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_propositional_logic_definition_1.jpg)

一阶命题逻辑。初等代数里有数和数的操作。一阶命题逻辑也是一门数学，有值和值的操作，值比代数简单，只有TRUE和FALSE两个。操作符有5个，如上图所示。初等代数和一阶命题逻辑可以做一个同构映射。

![Math propositional logic definition 2](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_propositional_logic_definition_2.jpg)

F和G是一阶逻辑表达式，TRUE、FALSE也是表达式，是原子表达式，表达式可以组合。and、or、not、is equivalent to的语义很简单。重点看一下implies(蕴含)。

F=>G，F为假或者G为真(包括F和G均为真)。implies(蕴含)的真值表如下图所示：  
![Math propositional logic implies truth table](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_propositional_logic_implies_truth_table.jpg)

【Faye】我在网上搜索了一下资料，有些说法可以帮助理解记忆。  
* 只有在F为真、G为假时，F=>G才为假；或者，(要想F=>G为真，那么)F为真时，G必须也为真。
* 如果F=>G，当F为真，G一定为真；当F为假，G可能为真也可能为假；当G为真，F可能为真也可能为假；当G为假，F一定为假。

举个例子，如果整数x大于4，那么x一定大于2，即(x > 4) => (x > 2)这句话永远是对的。如果x=5，因为x大于4，那么x一定大于2。如果x=3，因为x小于4，那么x可能大于2可能小于2，这里x大于2。

【Faye】我根据implies的真值表计算如下：
```
F: x > 4  G: x > 2  F => G: (x > 4) => (x > 2)

        x > 4   x > 2   (x > 4) => (x > 2)
x = 5    TRUE    TRUE          TRUE
x = 3   FALSE    TRUE          TRUE
x = 1   FALSE   FALSE          TRUE
         TRUE   FALSE (IM)    FALSE

IM: Impossible
```

【Faye】再举个例子，如果他去过法国，他就一定去过欧洲。如果他没去过法国，他有可能去过欧洲，也有可能没去过。我根据implies的真值表计算如下：
```
F：France  G: Europe  F => G: France => Europe

         France   Europe   France => Europe
France    TRUE     TRUE          TRUE
England  FALSE     TRUE          TRUE
China    FALSE    FALSE          TRUE
          TRUE    FALSE (IM)    FALSE

IM: Impossible 
```

#### 2.1.1.2 Formula of Propositional Logic
![Math propositional logic formula](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_propositional_logic_formula.jpg)

跟代数一样，也可以用标识符来表示一个值，例如x。

#### 2.1.1.3 Tautology
永真式。

![Math propositional logic tautology 1](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_propositional_logic_tautology_1.jpg)

(x = 2) => (x + 1 = 3) 这句话对吗？  
逻辑的表达式只是语法，它没有任何意义，只要是满足语法的合法表示即可，它的意义是靠我解释的。跟编程语言一样，用编程语言写的程序本来没有任何意义，它的意义是为Compiler服务的，如果换另外一个Compiler，意义可能就变了。所以我们在谈一个公式的真假时一般会蕴含一个上下文。上面这个例子中的x如果是整数，按这样解释，这个表达式为真。但如果换一种解释，定义另外一个整数系统，x + 1 = 5，这个表达式就为假。不同的解释下表达式的值不一样。

【Faye】在整数系统的上下文里，我根据implies的真值表计算如下：  
```
F: x = 2  G: x + 1 = 3  F => G: (x = 2) => (x + 1 = 3)

         x = 2    x + 1 = 3    (x = 2) => (x + 1 = 3)
x = 2     TRUE      TRUE              TRUE
x = 2     TRUE     FALSE (IM)        FALSE
x ≠ 2    FALSE     FALSE              TRUE
x ≠ 2    FALSE      TRUE (IM)         TRUE

IM: Impossible
```
去掉两种不可能的情况，在整数系统里，(x = 2) => (x + 1 = 3)为真。

再来看(x = 2) => (x = 2) \/ (y > 7)，这个表达式无论怎么解释都为真。  
在某种解释下，x = 2要么真要么假，如果x = 2为假，(x = 2) \/ (y > 7)可能为真也可能为假，表达式为真；如果x = 2为真，(x = 2) \/ (y > 7)肯定为真，表达式为真。

【Faye】以整数系统的上下文为例，我根据implies的真值表计算如下：  
```
F：x = 2  G: (x = 2) \/ (y > 7)  F => G: (x = 2) => (x = 2) \/ (y > 7)

                x = 2    (x = 2) \/ (y > 7)    (x = 2) => (x = 2) \/ (y > 7)
x = 2 y = any    TRUE           TRUE                  TRUE
x = 2 y = any    TRUE          FALSE (IM)            FALSE
x ≠ 2 y = 6     FALSE          FALSE                  TRUE
x ≠ 2 y = 8     FALSE          TRUE                   TRUE
```
去掉一种不可能的情况，无论怎么解释，(x = 2) => (x = 2) \/ (y > 7)永远为真。

这种在任何情况下都为真的表达式，称为Tautology(永真式)。

![Math propositional logic tautology 2](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_propositional_logic_tautology_2.jpg)

这个式子很有用。

【Faye】可以对应到前面的解释：F=>G，F为假或者G为真(包括F和G均为真)；或者，只有在F为真、G为假时，F=>G才为假。

### 2.1.2 Sets
#### 2.1.2.1 Concepts
![Math sets concepts](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_sets_concepts.jpg)

* “集合(set)”这个概念不能讲，一讲就会动摇基础。我们就认为“集合(set)”是一个非常基础的、已经定义好的概念。
* “∈(属于)”是一个relation，x∈S是x与S之间的关系，代表x是S中的一个元素，也称为“x in S”。
* 集合(set)可以有有限或无限个元素。所有自然数集合的元素是无限的，所有小于3的自然数集合的元素是有限的，{1, 2}。
* 集合(set)完全由它的元素决定。元素唯一且顺序无关。如果两个集合相等当且仅当它们的元素完全一样(不用考虑顺序)。

#### 2.1.2.2 Operations on Set
![Math sets operations](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_sets_operations.jpg)

### 2.1.3 Predicate Logic
![Math predicate logic 1](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_predicate_logic_1.jpg)

在命题逻辑的基础上增加两个修饰符就变成了谓词逻辑。
* 任给：对于集合中的所有元素，...命题为真
* 存在：集合中至少有一个元素，...命题为真
因为是一阶逻辑，所以任给和存在只能修饰值(Value)，任给和存在里不能再出现谓词。例如，不能说存在一个谓词P，只能说存在一个值V。

![Math predicate logic 2](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_predicate_logic_2.jpg)

上图中的F就是前面讲的命题逻辑里的公式。

* 对于S中的每一个元素，用元素替换F中的x，F都为真。
    - F是x > 2，S是{1, 2, 3}，“任给x属于S、F为真”这句话为假。
    - “任给n属于自然数(Nat)，n + 1 > n”这句话为真。
* S中至少有一个元素，用元素替换F中的x，F为真。
    - “存在n属于自然数(Nat), n * n = 2”这句话为假。因为无理数。
* “存在x属于空集，F(不管F是什么)”为假。因为空集合没有任何元素。
* “任给x属于空集，F(不管F是什么)”为真。因为空集合找不到元素，找不到反例。

### 2.1.3 Tautologies
看几个永真式。

![Math tautologies](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_tautologies.jpg)

第三个式子相对好理解一点。存在x使得F为真，任意x使得F为假是不对的，所以再“not”一下。

“存在”和“任给”、“与”和“或”，称之为“对偶”关系。“对偶”是一种非常有趣的结构，把两个看似无关的东西通过触发器关联起来，例如，第三个式子中的not是触发器，用任给定义存在。

【Faye】试着从直觉上理解一下第一个和第二个式子。  
第一个式子左边的含义是“任给x属于S，使得F都为真”，式子右边的含义是“任给x，x属于S蕴含了F为真”。implies的真值表如下：
```
任给x   x ∈ S  F为真   x ∈ S => F为真
        TRUE   TRUE           TRUE
        TRUE  FALSE          FALSE
       FALSE   TRUE           TRUE
       FALSE  FALSE           TRUE
```
上面两行好理解。下面两行稍微解释一下，“任给x，x属于S”为FALSE的含义是“存在x，x不属于S”，这种情况下F可能为真也可能为假，蕴含关系始终为真。

第二个式子左边的含义是“存在x属于S，使得F为真”，式子右边的含义是“存在x，使得x属于S和F同时为真”。

![Math tautologies examples](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_tautologies_examples.jpg)

这两个公式要了解一下，后面会用到。例如第二个式子，我们可以把很长的“或”用“存在”就搞定了。

### 2.1.4 Set Constructor
如何构造一个集合。

![Math set constructor](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_set_constructor.jpg)

都很简单，关键是如何用好，解决实际问题。

* {}：空集合。
* {1,2,3}：字面值作为元素。
* {x∈S, P}：filter。
* {E: x∈S}：map。真正的、原生的List Comprehension，List Comprehension来自于集合论。

### 2.1.5 The Mathematical Definition of GCD
GCD，最大公约数。

![GCD wikipedia definition](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/gcd_wikipedia_definition.jpg)

![GCD wikipedia example](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/gcd_wikipedia_example.jpg)

这是Euclid在很早以前发明并且现在还在用的算法。

GCD的数学定义的思考过程：  
1) 什么叫整除(divide)？N和P两个数，N是P的因子，P除以N是一个整数，如何定义？  
存在一个整数，乘以N，等于P。

2) 什么叫一个整数的所有因子？  
filter，所有整数过一遍，是整数的因子就过滤出来。  
这样可以得到两个整数各自所有因子的集合。

3) 什么叫两个数的共同因子？  
两个整数各自所有因子的集合的交集。

4) 什么叫共同因子里的最大值？  
假设集合S，找到一个数x属于S，任给y属于S，y都小于等于x。

![GCD informal mathematics](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/gcd_informal_mathematics.jpg)

这不是算法，是数学定义，肯定是对的。为什么会有算法呢？因为算法效率性能更高。数学定义不管性能的，对于某些大规模M、N，实用性会打折扣，但肯定是对的。

再来回顾一下这三句话：
```
Writing is nature's way of letting you know how sloppy your thinking is.
                                                            Dick Guindon

Mathematics is nature's way of letting you know how sloppy your writing is.

... Formal mathematics is nature's way of letting you know how sloppy your mathematics is.
                                                       Leslie Lamport, Specifying Systems
```

先不要急于考虑性能，先保证正确性。

## 2.2 TLA+
开始进入TLA。TLA就是数学。它不是编程语言，就是数学概念。

### 2.2.1 ASCII Representation
数学符号的ASCII表示法。

![TLA+ ASCII representation](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_ascii_representation.jpg)

== 是definition。  
\div 是整数除。  
-> Function Set会用到。

### 2.2.2 CHOOSE
![TLA+ CHOOSE](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_choose.jpg)

假设一个集合S，CHOOSE一个x属于S，然后P(x)，很像“存在”。CHOOSE的意思是，如果集合里有一个或多个x，能够让P为真，就选一个出来。

例如：  
```
CHOOSE x ∈ {1, 2, 3} : x > 1
```
2和3都可以，选哪一个呢？CHOOSE会选2或3，但它是一个确定性的，永远选2或者永远选3，不会一会儿选2、一会儿选3。

CHOOSE名字起得不好，可以认为CHOOSE是一个sum，有一个拿出来就行。

用CHOOSE实现求解GCD问题中的max，假设一个集合S：  
```
CHOOSE x \in S : \A y \in S : y <= x
```
这样CHOOSE会返回一个值。“存在”是一个布尔判断，CHOOSE是得到一个值。

图片上方是Choose公理：  
“存在x属于S，P(x)为真” 蕴含着   
    “CHOOSE x属于S，P(x)为真，返回一个值，值属于S”
 且 “CHOOSE x属于S，P(x)为真，返回一个值，值是满足P的”。

图片下方是两个恒等式：  
第一个式子好理解。  
第二个式子：CHOOSE永远选一样的值。  

Right Uniqueness (右向唯一性)，就是说，CHOOSE不是一个非确定性的，是确定性的，可能有多个值，CHOOSE永远返回同样一个值。

CHOOSE是TLA里的一个Operator，用来从集合里选出一个值。

接下来看一下应用。
![TLA+ CHOOSE app](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_choose_app.jpg)

* ChooseOne(S, P(_))  
定义了一个Operator，是一个Definition，有两个参数，一个是集合S，一个是谓词P。CHOOSE x属于S，“P(x)为真”并且“任给y属于S，P(y)为真”蕴含“y = x”。ChooseOne表示从S中选出唯一一个满足P为真的元素。

举例：  
S: {2, 3, 5} P: 选出集合里唯一的偶数，ChooseOne(S, P)返回2。
S: {2, 3, 4, 5} P: 选出集合里唯一的偶数，ChooseOne(S, P)返回Undefined，或者写为“CHOOSE x ∈ S : FALSE”。

可以用这个技巧来定义不属于某个集合的值。

* AnyOf(S)  
能选出一个确定的值，不用关心值具体是什么。具体选出哪一个值依赖于实现，但保证是确定的。

* NotAnS  
会选出一个值，但这个值肯定不属于S，不用关心值具体是什么。

* Error  
其实不是Error。找到一个不是Int的值。

这都是一些技巧，在建模的时候定义一些特殊的值来表示概念。

### 2.2.3 Integers
![TLA+ integers](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_integers.jpg)

在TLA里，1、2、3这些数都是有定义的。其实深挖一下，我们认为1、2、3是value，其实都是set，任何值都是set，这里不深究，我们认为它们都是值就行了。

如果我们想用1、2、3这些值，并且用+、-、*、÷这些操作符的话，TLA里自带了integers module，用“EXTENDS”引进来才能用。

Int是所有整数的集合。Nat是所有自然数的集合。..是set的快捷构造器，m..n是指大于等于m、小于等于n的整数的集合。÷是整数除，返回还是整数，用“\div”表示。

前面的求解GCD问题需要EXTENDS integers。

## 2.3 TLA+ Practice
实际操作。









