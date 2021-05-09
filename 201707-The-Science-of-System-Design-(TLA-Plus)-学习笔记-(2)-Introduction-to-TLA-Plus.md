<!-- TOC -->

- [2 Introduction to TLA+](#2-introduction-to-tla)
  - [2.1 A Simple Math](#21-a-simple-math)
    - [2.1.1 Propositional Logic](#211-propositional-logic)
      - [2.1.1.1 Definition](#2111-definition)
      - [2.1.1.2 Formula of Propositional Logic](#2112-formula-of-propositional-logic)
      - [2.1.1.3 Tautology](#2113-tautology)
    - [2.1.2 Sets](#212-sets)
      - [2.1.2.1 Concepts](#2121-concepts)
      - [2.1.2.2 Operations on Set](#2122-operations-on-set)
    - [2.1.3 Predicate Logic](#213-predicate-logic)
    - [2.1.4 Tautologies](#214-tautologies)
    - [2.1.5 Set Constructor](#215-set-constructor)
    - [2.1.6 The Mathematical Definition of GCD](#216-the-mathematical-definition-of-gcd)
    - [2.1.7 Review](#217-review)
  - [2.2 TLA+ Syntax](#22-tla-syntax)
    - [2.2.1 ASCII Representation](#221-ascii-representation)
    - [2.2.2 CHOOSE](#222-choose)
      - [2.2.2.1 Definition](#2221-definition)
      - [2.2.2.2 Application](#2222-application)
    - [2.2.3 Integers](#223-integers)
    - [2.2.4 TLA+ Toolbox](#224-tla-toolbox)
      - [2.2.4.1 New Spec](#2241-new-spec)
      - [2.2.4.2 Typical Spec](#2242-typical-spec)
      - [2.2.4.3 TLC](#2243-tlc)
    - [2.2.5 Simple Operators](#225-simple-operators)
    - [2.2.6 Exercise 1](#226-exercise-1)
    - [2.2.7 Higher-order Operators](#227-higher-order-operators)
    - [2.2.8 IF/THEN/ELSE](#228-ifthenelse)
    - [2.2.9 CASE](#229-case)
    - [2.2.10 LET-IN](#2210-let-in)
    - [2.2.11 Exercise 2](#2211-exercise-2)
    - [2.2.12 Tuples](#2212-tuples)
    - [2.2.13 Sequences](#2213-sequences)
    - [2.2.14 Exercise 3](#2214-exercise-3)
    - [2.2.15 Sets of Tuples](#2215-sets-of-tuples)
    - [2.2.16 Structures/Records](#2216-structuresrecords)
    - [2.2.17 Sets - Filtering](#2217-sets---filtering)
    - [2.2.18 Sets - Mapping](#2218-sets---mapping)
    - [2.2.19 Exercise 4](#2219-exercise-4)

<!-- /TOC -->
# 2 Introduction to TLA+
在前面的内容中，用Init和Next描述一个序列，对于简单的系统这样描述没有问题，对于复杂的系统是远远不够的，Init和Next里并没有时序逻辑，只是简单的序列公式。TLA是对Init和Next再做一个提升，更加优雅，能够以简单的方式去描述更复杂的系统。TLA只关心序列、序列的形态，但不关心一个Si里有哪些状态、这些状态如何描述，"+ (Plus)"就是解决这个问题的。TLA+一方面关注整个行为的描述，一方面关注一个Si里的状态如何定义，静态的，如何表达堆栈、如何表达复杂的业务数据结构等。其中"+ (Plus)"选用一阶逻辑、集合论、函数这样一些简单的概念，基于这些概念可以表达任意复杂的业务上所需要的数据结构。

这一部分主要讲"+ (Plus)"，Data Logic和Data Operation。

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
永真式(重言式)。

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
1. 集合(set)

![Math sets concepts](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_sets_concepts.jpg)

"集合(set)"这个概念不能讲，一讲就会动摇基础。我们就认为"集合(set)"是一个非常基础的、已经定义好的概念。但我们要知道有些东西不是集合。如果一个东西太大，肯定不是集合。什么是太大？后面会讲到。

2. 属于(∈)
"属于(∈)"是一个relation。如果x∈S，那么x与S之间有数学关系，代表x是S中的一个元素，通常称为"x in S"。

3. 集合可以有有限或无限个元素。
所有自然数集合的元素是无限的，所有小于3的自然数集合的元素是有限的，即{0, 1, 2}。

4. 一个集合完全由它的元素决定。
元素唯一且顺序无关。两个集合相等当且仅当它们拥有相同的元素，不用考虑顺序。{1, 2, 3}和{2, 1, 3}相等。

#### 2.1.2.2 Operations on Set
![Math sets operations](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_sets_operations.jpg)

* ∩：intersection，交集
* ∪：union，并集
* ⊆：subset，子集
* \：set difference，差集

### 2.1.3 Predicate Logic
![Math predicate logic 1](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_predicate_logic_1.jpg)

在命题逻辑的基础上增加了两个修饰符(量词)就变成了谓词逻辑。
* ∀：for all，全称量词，任给，对于集合中的所有元素，后面的命题逻辑为真
* ∃：there exists，存在量词，存在，集合中至少存在一个元素，后面的命题逻辑为真

因为是定义在一阶逻辑上，所以任给和存在只能修饰值(value)，任给和存在里面不能再出现谓词。只能说，存在一个值；不能说，存在一个谓词P。

![Math predicate logic 2](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_predicate_logic_2.jpg)

* ```∀x∈S : F```：F是命题逻辑的公式。对于S中的每一个元素，用这个元素替换F中的x，F都为真。
  * F是x > 2，S是{1, 2, 3}，那么"任给x属于S、F为真"这句话为假。
  * ```∀n∈Nat : n+1>n```，"任给n属于自然数(Nat)，n+1>n"这句话为真。

* ```∃x∈{} : F```："存在x属于空集，F(不管F是什么)"为假。因为空集合没有任何元素。
* ```∀x∈{} : F```："任给x属于空集，F(不管F是什么)"为真。因为空集合没有任何元素，找不到元素，找不出来反例，肯定是任意的、所有的。

### 2.1.4 Tautologies
![Math tautologies](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_tautologies.jpg)

永真式(重言式)。我们写的大部分Spec都没有这么复杂，只是给大家介绍一下，不用害怕，根本在于我们对于系统的理解。

* ```(∀x∈S : F) ≡ (∀x : (x∈S) => F)```：任意x属于S、F为真 等价于 任意x，x属于S蕴含F
* ```(∃x∈S : F) ≡ (∃x : (x∈S) ∧ F)```：存在x属于S、F为真 等价于 存在x，x属于S合取F
* ```(∃x : F) ≡ ┐(∀x : ┐F)```：存在x、F为真(肯定有个x使得F为真) 等价于 "任给x，F都为假"为假。再理解一下，存在x使得F为真，任意x使得F为假是不对的，所以再"not"一下。

"存在"和"任给"、"与"和"或"等称之为"对偶"关系。"对偶"是一种非常有趣、优美的结构，它将两个看似无关的东西通过一个触发器(比如第三个式子里的not)关联起来，，用"任给"定义"存在"。

【Faye】试着从直觉上理解一下第一个和第二个式子。
第一个式子左边的含义是"任给x属于S，使得F都为真"，式子右边的含义是"任给x，x属于S蕴含了F为真"。implies的真值表如下：
```
任给x   x ∈ S  F为真   x ∈ S => F为真
        TRUE   TRUE           TRUE
        TRUE  FALSE          FALSE
       FALSE   TRUE           TRUE
       FALSE  FALSE           TRUE
```
上面两行好理解。下面两行稍微解释一下，"任给x，x属于S"为FALSE的含义是"存在x，x不属于S"，这种情况下F可能为真也可能为假，蕴含关系始终为真。

第二个式子左边的含义是"存在x属于S，使得F为真"，式子右边的含义是"存在x，使得x属于S和F同时为真"。

![Math tautologies examples](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_tautologies_examples.jpg)

以上是两个例子。这两个公式要了解一下，后面会用到。这样可以把一个很长的"与"或者"或"表达式，用"任给"或者"存在"就搞定了。

### 2.1.5 Set Constructor
如何构造一个集合。

![Math set constructor](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_set_constructor.jpg)

都很简单，缺的只是我们如何把它们用好，用来解决实际问题。

* {}是空集合，{1,2,3}是字面值作为元素。
* ```{x∈S : P}```是过滤(filter)，对于S中的每一个x，如果P为真，就把x返回回来。
  * ```{n∈Nat : n%2 = 1}```是所有奇数的集合。
* ```{E : x∈S}```是真正的List Comprehension，List Comprehension来自于集合论。E是一个表达式，对于S中的任意x，用x的值代替E中的x得到新值，就是Map。
  * ```{2*n+1 : n∈Nat}```也是所有奇数的集合。

### 2.1.6 The Mathematical Definition of GCD
做一个练习，由简单到复杂，否则把学习过程和问题本身搅在一起会造成障碍。

最大公约数(GCD)的数学定义。欧几里得(Euclid)很早之前就发明了、现在一直在用的一个很著名的算法。

![GCD wikipedia definition](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/gcd_wikipedia_definition.jpg)

在数学层面上，两个或多个都不等于0的整数，这些整数的所有因子里最大的，就是它们的最大公约数。

![GCD wikipedia example](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/gcd_wikipedia_example.jpg)

能不能用数学语言把这个定义表达出来？注意这不是算法，是数学定义。这是一种很重要的训练。

GCD的数学定义的思考过程：
1. 什么叫整除(divide)？
N和P两个数，N是P的一个因子，即P除以N是一个整数，如何定义？存在另外一个整数，乘以N，等于P。

2. 什么叫一个整数的所有因子？
这是一个集合，filter，一个一个看，所有整数都过一遍，是整数的因子就过滤出来。这样可以得到两个整数各自所有因子的集合。

3. 什么叫两个数的共同因子？
两个整数各自所有因子的集合的交集。

4. 什么叫共同因子里的最大值？
假设集合S，找到一个数x属于S，任给y属于S，y都小于等于x。

这不是算法，是数学定义。为什么会有算法呢？因为算法效率、性能更高。数学定义是不管性能的，对于某些大规模M、N，实用性会打折扣，但肯定是对的。

![GCD informal mathematics](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/gcd_informal_mathematics.jpg)

### 2.1.7 Review
```
Writing is nature's way of letting you know how sloppy your thinking is.
                                                            Dick Guindon

Mathematics is nature's way of letting you know how sloppy your writing is.

... Formal mathematics is nature's way of letting you know how sloppy your mathematics is.
                                                       Leslie Lamport, Specifying Systems
```

再来回顾一下这几句话，我们写出来的到底是什么意思呢？不用数学表达出来不见得真地想清楚了，能用数学表达出来说明真地想清楚了。先不用考虑性能，先保证正确性才能谈性能。

## 2.2 TLA+ Syntax
TLA+就是数学，不是编程语言，它就是数学概念。

### 2.2.1 ASCII Representation
![TLA+ ascii representation](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_ascii_representation.jpg)

数学符号的ASCII表示法。

* == 是definition。
* \div 是整数除。
* -> Function Set会提到。

### 2.2.2 CHOOSE
#### 2.2.2.1 Definition
![TLA+ CHOOSE](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_choose.jpg)

```CHOOSE x∈S : P(x)```：假设一个集合S，CHOOSE一个x属于S，然后P(x)，很像"存在"。CHOOSE的意思是，如果集合里有一个或多个值，能够让P为真，就选一个出来。

```CHOOSE x∈{1, 2, 3} : x > 1```：2和3都可以，选哪一个呢？CHOOSE会选2或3，但它是一个确定性的，永远选2或者永远选3，不会一会儿选2、一会儿选3。

CHOOSE名字起得不好，可以认为CHOOSE是一个sum，有一个拿出来就行。

用CHOOSE实现求解GCD问题中的max，假设一个集合S：
```
CHOOSE x∈S : ∀y∈S : y <= x
```
这样CHOOSE会返回一个值。"存在"是一个布尔判断，CHOOSE是得到一个值，注意区分。

Choose Axiom(公理)：
```
"存在x属于S，P(x)为真" 蕴含着
    "CHOOSE x属于S，P(x)为真，返回一个值，值属于S"
 且 "CHOOSE x属于S，P(x)为真，返回一个值，值是满足P的"。
```

两个恒等式：
* 第一个恒等式好理解。
* 第二个恒等式的意思是CHOOSE永远选一样的值。这里体现了Right Uniqueness(右向唯一性)，就是说，CHOOSE不是一个非确定性的，是确定性的，可能有多个值，CHOOSE永远返回同样一个值。

CHOOSE是TLA里的一个Operator，是找值的，用来从集合里选出一个值。

#### 2.2.2.2 Application
![TLA+ CHOOSE app](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_choose_app.jpg)

1. ```ChooseOne(S, P(_))```是一个Definition，定义了一个Operator。有两个参数，一个是集合S，一个是谓词P。"CHOOSE一个x属于S，P(x)为真"并且"任给y属于S，P(y)为真"蕴含"y = x"。ChooseOne表示从S中选出唯一一个满足P为真的元素。

举例：
* ```S: {2, 3, 5} P```: 选出集合里唯一的偶数，ChooseOne(S, P)返回2。
* ```S: {2, 3, 4, 5} P```: 选出集合里唯一的偶数，```y = x```是FALSE，"蕴含"的状态是"如果是TRUE，但是是FALSE"的意思是FALSE，可以写为```CHOOSE x∈S : FALSE```，或者写为```CHOOSE x∈{}```，ChooseOne(S, P)返回Undefined，什么都不是。

可以用这个技巧来定义不属于某个集合的值。

2. AnyOf(S)
能选出一个确定的值，不用关心值具体是什么。具体选出哪一个值依赖于实现，但保证是确定的。

3. NotAnS
会选出一个值，但这个值肯定不属于S，不用关心值具体是什么。

4. Error
其实不是Error。找到一个不是Int的值。

这都是一些技巧，在建模的时候定义一些特殊的值来表示概念。

### 2.2.3 Integers
![TLA+ integers](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_integers.jpg)

在TLA里，1、2、3这些数都是有定义的。其实深挖一下，我们认为1、2、3是value，其实都是set，任何值都是set，这里不深究，我们认为它们都是值就行了。

如果我们想用1、2、3这些值，并且用+、-、*、÷这些操作符的话，TLA里自带了Integers module，用"EXTENDS"引进来才能用。

* Int是所有整数的集合。
* Nat是所有自然数的集合。
* ..是set的快捷构造器，m..n是指大于等于m、小于等于n的整数的集合。
* ÷是整数除，返回还是整数，用"\div"表示。
* %是模。

前面的求解GCD问题需要EXTENDS Integers。

### 2.2.4 TLA+ Toolbox
#### 2.2.4.1 New Spec
![TLA+ toolbox addnewspec](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_toolbox_addnewspec.jpg)

打开TLA+ Toolbox，点击"File->OpenSpec->Add New Spec..."菜单项，找个目录，起个名字"Exam"，点击"Finish"后，如下图所示：

![TLA+ toolbox exam 1](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_toolbox_exam_1.jpg)

图中的"-"和"="都是4个就够了，要求至少4个，写这么长是为了好看。MODULE是关键字，后面是Module的名字，名字必须跟文件名一样。目前是一个空的spec。

#### 2.2.4.2 Typical Spec
![TLA+ toolbox typical spec](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_toolbox_typical_spec.jpg)

一个典型的Spec由以下几部分组成：
* EXTENDS：引入一些Module，例如Integers、TLA工具库或者自己定义的模块。
* CONSTANTS：对于序列来说，序列不允许变化，就是CONSTANTS。
* VARIABLE：地球围着太阳转，一个position这样的量，在不同的时刻有不同的值。
* ASSUME：假设，帮助我们做一些TLA的Check。如果定义了CONSTANTS C1，可以ASSUME C1是整数、C1是自然数或者C1属于某个集合。不写不影响，写了更清楚，可以知道这些常量有什么要求。
* TLA里没有类型：这里也是有争议的，很多人认为写规格说明的语言没有类型是不可接受的，但Lamport觉得有类型完全搞复杂了。类型有好处，但对于Spec来说，首先整个Spec不会很大，其次增加类型后会影响表达力，要通过增加复杂性来提升表达力，很别扭，得不偿失。Lamport认为类型其实也是Invariant。举个例子，我们说x1是整数，就是说可以定义一个Invariant：x1∈Int，可以Check"x1永远属于Int"。可以用这种方式解决类型的问题。
* Definition：可以认为就是简便写法。可以有参数，可以没参数。也叫Operator，但Operator感觉更面向编程。在任何地方，"=="左边的都用右边的替换，而且替换是发生在Spec运行之前，可以大概认为是"宏"。而且Operator支持递归。
* Function：可以认为是完全数学意义上的Function，不是编程语言里的Function，完全不是一个概念。f\[\]中的S是函数的定义域(Domain)。函数有定义域(Domain)和值域(Range或Image)。两个集合S1、S2，f是从S1到S2映射，对f来说，S1就是定义域，S2就是值域。f有很多种：单射、满射、双射。例如：```f[x \in {1, 2, 3}] == x + 2```就是一个函数，其实是一种关系，1跟3有关、2跟4有关，3跟5有关。定义域里的值跟值域里的值是一个pair。
* \\\*是单行注释，(*...*)是块注释。
* TLA+的所有关键字或保留字都是全大写的。

#### 2.2.4.3 TLC
TLA+ toolbox里包含了TLC，TLC是TLA+的Model Checker工具。可以不用写任何Spec，点击"TLC Model Checker->New Model..."菜单项，输入Model名字(名字随意，缺省Model_1)，新建一个Model。

![TLA+ toolbox newmodel](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_toolbox_newmodel.jpg)

会产生一个Model_1的Tab页。选择"Model_1"的第一个子Tab页"Model Overview"：

![TLA+ toolbox model overview](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_toolbox_model_overview.jpg)

"Model Overview"中的Init、Next看着很熟悉，勾上"No Behavior Spec"(缺省就是勾上的)，不需要任何Spec。

再选择"Model Checking Results"Tab页，找到"Evaluate Constant Expression"，在"Expression:"中可以写TLA+表达式，例如"2+2"，点击"Run"按钮，就会在"Value:"中显示运行结果。像一个Shell。需要注意的是，由于"+"属于Integers，需要在Spec里写"EXTENDS integers"，否则会报错。

![TLA+ toolbox exam 2](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_toolbox_exam_2.jpg)

![TLA+ toolbox exam 3](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_toolbox_exam_3.jpg)

还可以再试几个表达式：
```
Expression                  Value
\A x \in {1,2,3} : x > 2    FALSE
\E x \in {1,2,3} : x > 2    TRUE
```

### 2.2.5 Simple Operators
![TLA+ simple operators](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_simple_operators.jpg)

就是前面讲过的Definition。

```
id ≜ a + b
Op(a) ≜ b * a + c
F(x) ≜ ∃i∈S : x + 1 > i
```
1. 没有参数，算术表达式
2. 一个参数a，算术表达式
3. 逻辑表达式。

### 2.2.6 Exercise 1
```
Write an operator that tests if two numbers are not equal.
```
写一个Operator测试两个值是否相等。

```
not_eq(a, b) == a /= b
not_eq_2(a, b) == ~ (a = b)
```
这里的"="就真的是数学的等号，不是赋值。

![TLA+ simple operators noteq](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_simple_operators_noteq.jpg)

现在还没有behavior spec，只有mathematic definition。

用TLC测试：
```
Expression      Value
not_eq(1, 2)    TRUE
not_eq(2, 2)    FALSE
```

### 2.2.7 Higher-order Operators
![TLA+ high order operators](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_high_order_operators.jpg)

在定义Operator的时候，它接受的参数还可以是一个Operator，但一定要写上Operator接受几个参数。

Operator支持递归。SetReduce是对集合进行reduce操作。首先要用"RECURSIVE"声明一下。因为是对集合的元素进行操作，所以SetReduce()的第一个参数是一个Operator，第二个参数是集合，第三个参数是初始值/累积值。如果集合已经是空集合了，就是value。如果集合不为空，...。

先介绍一下LET...IN操作。Sum和Do这种Operator有点类似于全局性的、Global的Operator，但有些Operator只是针对一些局部的运算，避免写重复代码，这时就会引入LET...IN，用LET定义在IN后面的Fomula中要用到的一些局部的操作符。图中的LET...IN的意思是，从集合S中选出一个元素s，谓词逻辑是TRUE，就是从集合中选出一个，CHOOSE是一个确定性的操作，就是说只要是同样的集合，返回的都是同一个元素。S \ {s}是利用集合相减从集合S中去除元素s，Op(s, value)是在累积值value上做Op操作。

需要注意的是，LET...IN的LET中是定义局部操作符，所以是两个等号"=="。

### 2.2.8 IF/THEN/ELSE
![TLA+ if then else](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_ifthenelse.jpg)

这里的"="就是真的等号，含义是相等，不是赋值。

Operator的名字无所谓大小写，但大小写不一样。

### 2.2.9 CASE
![TLA+ case](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_case.jpg)

OTHER是缺省分支。中括号一定要加，是否对齐没关系。

### 2.2.10 LET-IN
![TLA+ let-in](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_letin.jpg)

前面High-order Operators已经讲过了，LET-IN定义局部Operator，可以定义多个，还可以嵌套。

### 2.2.11 Exercise 2
![TLA+ operators exercise 2](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_operators_exercise_2.jpg)

```
IsCommutative(f(_,_), a, b) == f(a, b) = f(b, a)
```

IsCommutative是High-order Operator，注意占位符。

用TLC测试时，注意用可以交换的测试一下，再用不能交换的测试一下。

Operator一定要定义在Module中，不能定义在Constants Expression中，但运行时可以在Constants Expression中调用Operator。

### 2.2.12 Tuples
![TLA+ tuples](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_tuples.jpg)

* Tuple可以认为是一个顺序的列表，只不过长度是固定的，元素允许重复。前面讲的Set是没有顺序的、且元素不能重复。
* 访问元素下标从1开始，不是从0开始。
* 支持DOMAIN(定义域)操作符，返回Tuple的下标集合，即1..Tuple Length的Set。
* Tuple可以认为是语法糖，它其实是函数，Tuple的定义域是1..Tuple Length的Set，值域是Tuple中的值。DOMAIN是一个Operator，接受一个f，返回这个函数的定义域。
* 函数应用到定义域的某个值上，也是f\[x\]这种写法，注意是中括号。

```
<<"hello", "world", "!">>

f[1] = "hello"
f[2] = "world"
f[3] = "!"
```

* Tuple，例如```<<"hello", "world", "!">>```，在TLA中就是一个函数(Function)f，Function是从定义域Domain到值域Range的映射。这个函数给1返回"hello"、给2返回"world"、给3返回"!"。
* DOMAIN也是一个Operator，这个Operator接受一个函数，它会把函数的定义域作为一个集合返回回来。对函数的调用是"函数名\[参数\]"，返回一个到值域的映射。

### 2.2.13 Sequences
![TLA+ sequences](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_sequences.jpg)

EXTENDS Sequences以后，就可以引入表格中的Operator。

### 2.2.14 Exercise 3
![TLA+ operators exercise 3](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_operators_exercise_3.jpg)

```
Reverse(Twople) == IF Len(Twople) = 2
                       THEN <<Twople[2], Twople[1]>>
                       ELSE Assert(FALSE, "invalid tuple")
```

使用Assert需要引入TLC，如果是raise一个error，Assert第一个参数一定是FALSE。在调试Spec的时候特别有用。

### 2.2.15 Sets of Tuples
![TLA+ sets of tuples](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_sets_of_tuples.jpg)

由Tuples组成的Sets。

* chessboard_squares定义了一个国际象棋的棋盘。
* "\X"是集合的笛卡尔积。
* "1..8"要加上圆括号，即"(1..8)"。
* 笛卡尔积的括号可能会导致不同的结果。

关于集合的笛卡尔积，百度百科定义如下：
```
笛卡尔乘积是指在数学中，两个集合X和Y的笛卡尔积(Cartesian product)，又称直积，表示为X×Y，第一个对象是X的成员而第二个对象是Y的所有可能有序对的其中一个成员。

假设集合A={a, b}，集合B={0, 1, 2}，则两个集合的笛卡尔积为{(a, 0), (a, 1), (a, 2), (b, 0), (b, 1), (b, 2)}。

笛卡尔积的符号化为：
A×B={(x,y)|x∈A∧y∈B}

例如，A={a,b}, B={0,1,2}，则
A×B={(a, 0), (a, 1), (a, 2), (b, 0), (b, 1), (b, 2)}
B×A={(0, a), (0, b), (1, a), (1, b), (2, a), (2, b)}
```

### 2.2.16 Structures/Records
![TLA+ structures records](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_structures_records.jpg)

* Structures和Records也是TLA中的Function。
* 注意"|->"符号。
* 可以用".属性名"访问属性，也可以用函数式的访问，即"\[定义域的值\]"，返回值域的值。
* 因为它们是函数，所以也可以用DOMAIN返回定义域。
* 注意应该没有";"，纯的TLA不要";"，PlusCal有";"。

如果在TLA中写，"="要换成"=="，如果直接在CONSTANTS Expression中写，要写成```[a |->1, b-> {2, 3}].a```。

```
x = [a : {1}, b : {2, 3}]
x = { [a |-> 1, b |-> 2], [a |-> 1, b |-> 3]}
```
* 第一个式子中，是":"，":"右边必须是Set。
* 第一个式子返回的是第二个式子，首先最外层是{}，说明返回的是一个Set，Set中每一个都是前面提到的Function(中括号都是Function)，也是Record。
* 所以，第一个式子返回的是从定义域到值域的所有可能的函数的组成的集合。

### 2.2.17 Sets - Filtering
![TLA+ sets filtering](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_sets_filtering.jpg)

### 2.2.18 Sets - Mapping
![TLA+ sets mapping](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_sets_mapping.jpg)

### 2.2.19 Exercise 4
![TLA+ exercise 4](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_operators_exercise_4.jpg)

