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
#### 2.1.2.1 Notes
![Math sets notes](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/math_sets_notes.jpg)




