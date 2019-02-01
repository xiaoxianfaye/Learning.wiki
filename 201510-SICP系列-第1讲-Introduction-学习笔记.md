<!-- TOC -->

- [0 Preface](#0-preface)
- [1 Courses Overview](#1-courses-overview)
    - [1.1 Geometry & Computer Science](#11-geometry--computer-science)
        - [1.1.1 Not About Science](#111-not-about-science)
        - [1.1.2 Not About Computer](#112-not-about-computer)
        - [1.1.3 Geometry](#113-geometry)
        - [1.1.4 What is Computer Science?](#114-what-is-computer-science)
        - [1.1.5 Declarative Knowledge & Imperative Knowledge](#115-declarative-knowledge--imperative-knowledge)
            - [1.1.5.1 Declarative Knowledge](#1151-declarative-knowledge)
            - [1.1.5.2 Imperative Knowledge](#1152-imperative-knowledge)
            - [1.1.5.3 Describing “How to” knowledge](#1153-describing-how-to-knowledge)
            - [1.1.5.4 Scheme & Erlang](#1154-scheme--erlang)
        - [1.1.6 Why Computer Science?](#116-why-computer-science)
        - [1.1.7 Techniques for controlling Complexity](#117-techniques-for-controlling-complexity)

<!-- /TOC -->
# 0 Preface
这一讲的主要内容有：课程内容总览和几个编程练习。

![SICP book cover](https://github.com/xiaoxianfaye/Learning/blob/master/SICP/Lecture_1/Images/sicp_book_cover.jpg)

上图是《SICP》这本书的封面。中间的符号是“λ”，《SICP》是MIT大学的课程，这个课程的前导课就是《λ演算体系》的课程，这里的“λ”就是Alonzo Church的λ演算体系，整个《SICP》这本书中所有的设计思想都是基于Alonzo Church的λ演算体系(函数式编程)。巫师手中拿的水晶球上画了“Eval”和“Apply”，“求值”和“应用”是LISP程序的求值器的两个互相规约的过程，你中有我，我中有你。这本书是一本教授“魔法”的书。

这本书的作者是Harold Abelson、Gerald Jay Sussman、Julie Sussman。前面两位都是MIT的教授，第三位是一个独立撰稿人、类似于技术专家。

计算机内部是如何工作的？它为什么这样工作？是谁把它设计成这样子？我们平常编写的程序让计算机执行起来，为什么有时候结果符合预期，而有的时候结果是“烫烫烫…”？

# 1 Courses Overview
## 1.1 Geometry & Computer Science
* Not About Science
* Not About Computer
* Geometry not really about measuring devices, but rather about declarative knowledge
* CS is actually about the kind of knowledge that computer makes available to us

### 1.1.1 Not About Science
“Computer Science (计算机科学)”这个词我们很熟悉，但这个提法容易引起误导。

**首先，“Computer Science”不是一门科学**。为什么呢？想一下我们编程的过程。我们有一个问题(Problem)，思考(Thinking)以后，得到一个解决方案(Solution)，但这个过程无法形式化和自动化。如果我们能够做到把这个问题直接描述给计算机(Computer)、让计算机帮助我们得到解决方案的话，并且把这个过程形式化、自动化，只有这样才可能称为科学。从这个角度来说，我们现在没有办法做到：对着计算机说些什么、描述些什么，它就自动地帮我们生成解决方案，所以“编程”这个工作本身并不能称之为“科学”。

![CS not science](https://github.com/xiaoxianfaye/Learning/blob/master/SICP/Lecture_1/Images/cs_not_science.jpg)

当然，在某些特定领域，参与的人非常了解这个领域，所以他们能够针对这些特定领域写出一些Domain Spec，经过较为复杂的Interpreter(解释器)，最终生成Solution(解决方案)。这其实也是我们追求的目标。但这样的一种解决方式并不具有普适性，也不是所有领域都能这样去做，而且不同的人、不同的经验、不同的技能所产生的解决方案千差万别。

![CS not science domain-spec](https://github.com/xiaoxianfaye/Learning/blob/master/SICP/Lecture_1/Images/cs_not_science_domainspec.jpg)

### 1.1.2 Not About Computer
**其次，“Computer Science”和计算机也没有关系**。就像当我们谈到物理学，我们不能说物理学就是粒子加速器、反应堆；当我们谈到生物学，我们不能说生物学就是显微镜和培养皿；当我们谈到几何学，我们不能说几何学就是圆规、尺子等这样一些工具。

### 1.1.3 Geometry
“Geometry”和“Computer Science”这两个词在误导性上有一定的相通性。先来看一下“Geometry”这个单词：

![Geometry](https://github.com/xiaoxianfaye/Learning/blob/master/SICP/Lecture_1/Images/geometry.jpg)

我们提到“Geometry”的时候，会马上想到圆规、尺子等测量测绘仪器或者工具。为什么会有这种说法呢？“Geometry”这个词最早起源于人类文明的发源地古埃及，古埃及靠近尼罗河流域，尼罗河每年都会发生洪水泛滥，古埃及人需要精确地知道洪水何时到来、何时退去，洪水到来时到达的田地边界，所以古埃及人发明了利用太阳的参照体系和天王星的参照体系一起来对时间做一个日历的估算，并发明了一些测绘工具，能够对田地进行一些测绘。这些就是我们说的一些测绘工具。

为什么说“Computer Science”和“Geometry”有同样的误导意义呢？认为“Geometry”描述的是测绘工具，而“Computer Science”描述的是计算机。计算机最早开始是为了去解决一些复杂的数值运算。在我们做很多事情之初，我们往往会**混淆做这件事情的本质和做这件事情所使用的工具**。

![Essence not equals tool](https://github.com/xiaoxianfaye/Learning/blob/master/SICP/Lecture_1/Images/essence_not_equals_tool.jpg)

就像几千年前古埃及人不知道他们自己做的到底是一件什么样的事情，以为自己就是拿着一些测绘工具看看太阳、看看星星，然后知道洪水明天来或不来。也像几十年前我们的前辈们摆弄那些计算机的小的部件去做那些复杂的数值运算的时候，他们其实也并不清楚他们做的是一件什么样的事情。很多事情的本质，是在这件事情不断地在做、随着时间的发展、随着我们对问题的不断深入，需要回过头再来去看的这样一件事情。

“Geometry(几何学)”形式化了时间跟空间的概念，最重要的是它形式化了在数学意义上“是什么”、什么是“真”，并提供了一个精确的描述方法或者说提供了一个精确的框架去描述声明性的知识(declarative knowledge)。

![Geometry declarative knowledge](https://github.com/xiaoxianfaye/Learning/blob/master/SICP/Lecture_1/Images/geometry_declarative_knowledge.jpg)

几何学是形式化了数学意义上什么是“真”这样一个概念。由于工具的出现，几何学是那些通过工具得以被具象化、得以被我们能够去了解清楚、并且能够为我们所用的知识。同理，由于计算机的出现，计算机科学是那些通过计算机得以被具象化、得以被我们能够去了解清楚、并且能够为我们所用的知识。

### 1.1.4 What is Computer Science?
* How to formalize intuitions about process
* How to do things
* Developing a way to talk precisely about how to knowledge – Imperative Knowledge

那么，计算机科学到底是什么呢？计算机科学形式化了我们头脑中对process这样一个词的概念。什么叫process？计算机如何去做、如何去执行、如何完成要做的事情(How to do things)。

Geometry是“什么是真、是什么”，而Computer是“How to do、怎么去做”。前面的方法是能够精确地描述声明性的知识(Declarative Knowledge)，这里的方法是能够精确地描述命令性的知识(Imperative Knowledge)。

### 1.1.5 Declarative Knowledge & Imperative Knowledge
#### 1.1.5.1 Declarative Knowledge
**What is true “knowledge”?**

![True knowledge](https://github.com/xiaoxianfaye/Learning/blob/master/SICP/Lecture_1/Images/true_knowledge.jpg)

提供了“是什么”的定义。例如，什么是x的平方根？有一个数y，y的平方等于x且y大于等于0，就说明y是x的平方根。

这个定义没有提供任何方法或步骤告诉我们怎么才能找到这样一个数，这个数恰巧就是x的平方根。这就是声明性的知识。

#### 1.1.5.2 Imperative Knowledge
**“How to” Knowledge**

Imperative Knowledge是描述如何做、怎么做、一些具体的步骤。

To find an approximation of square root of x.
* Make a guess G
* Improve the guess by averaging G and x/G
* Keep improving the guess until it is good enough

牛顿法求平方根。可以看到，前面的“Declarative Knowledge”只可能是给定一个数，我能判断这个数是不是x的平方根，但是无法知道如何求解出x的平方根。这里的步骤告诉了我如何做可以求解出x的平方根，这就是“Imperative Knowledge”。

**Why “how to knowledge”**
* A series of steps to be followed to deduce a particular value
  - A recipe
  - Call this a procedure
* Actual evolution of steps inside machine for a particular version of the problem – called a process

计算机科学是精确地描述“How to”、命令性的知识。process是存在于计算机里面、看不见摸不着但又实实在在存在着的东西。因为它能帮助我们完成我们想要完成的事情，就像计算机里面有一群小精灵，我写了程序让小精灵去做，小精灵就帮我做了，但它们怎么做的我目前还不清楚，但我知道怎样去指挥那些小精灵。我指挥这些小精灵的是一些按一定模式组织起来的规则，这些规则叫做procedure。

![Procedure patten of rules](https://github.com/xiaoxianfaye/Learning/blob/master/SICP/Lecture_1/Images/procedure_patten_of_rules.jpg)

因为process和procedure翻译成中文都叫“过程”，所以再强调一下。process是在计算机中、由小精灵帮助我完成的一些事情。我要用按一定模式组织起来的规则(procedure)来指挥这些小精灵完成我想要做的事情。procedure就像巫师下的咒语或魔法，在procedure中描述了我们对于计算机中的那个process的期望。process虽然看不见摸不着，但它是计算机中的一个计算的过程或机器执行的步骤。procedure是对“How to Knowledge”如何进行的一个描述性的步骤，在我们这个课程里，可以认为是λ的函数过程。

procedure是我们要施行的魔法，process是魔法起效后在计算机里做的那个过程。procedure是函数过程，process是机器中的计算过程。procedure是描述性的步骤，process是真正在去做的执行性的步骤。

“How to”是一步一步地，按照每一步来做就能得到最终想要的那个特定的结果，就像菜谱(recipe)一样。

#### 1.1.5.3 Describing “How to” knowledge
* Need a language to describing process
  - Vocabulary
  - Rules for writing compound expression – syntax
  - Rules for assigning meaning to constructs – semantics
  - Rules for capturing process of evaluation – procedures

用一定形式组织起来的规则procedure去描述我们对process的期望，去指挥小精灵工作，所以需要一个程序语言来帮助我们把这些规则写出来，去描述我们对process的期望。

程序语言要包括：
* 首先，要有一些基本的“词汇(Vocabulary)”。这些词汇描述出一些基本的、简单的“How to”knowledge，简单的一些过程、内置的一些东西。
* 只描述一些简单的“How to”，威力还不够大，希望能够描述一些更加复杂的“How to”。所以希望会有一些规则，这些规则能够把一些简单的表达式、简单的“How to”规则有机地组合起来，去描述一些更加复杂的复合表达式。这就是“语法(Syntax)”。
* 有了“语法(Syntax)”以后，我们需要给程序语言中的一些特定的构造赋予一定的语义。语法组织起来还不够，到底是什么样的语义呢，这样的语法代表什么样的一个事情呢，所以还要有一些规则对这些语法构造给予一定的含义。这就是“语义(Semantics)”。
* 最后我们还需要有一些规则能够捕获或者描述出我们对process的执行步骤、求值过程的每个规则的描述。这就是“函数过程(Procedure)”。

#### 1.1.5.4 Scheme & Erlang
《SICP》书中选择了Scheme语言，Scheme是Lisp语言的方言之一。“Lisp”的意思是“表处理(List Processor)”。Lisp是20世纪60年代由John McCarthy设计的，最早是用来做符号运算的，正因为如此，在Lisp语言中有当时比较新的两个数据结构：原子和表。Scheme语言是MIT为了教学由Harold Abelson在1975年设计出来的。

Lisp语言的语法规则简单、一致，只有很少的特殊规则，但却能有无穷的变换。而且Lisp语言中有着非常强大的一点：我们通常会说传统意义上过程(函数过程)是主动的、数据是被动的，但在Lisp语言中，过程就是数据，可以把过程当作数据一样来进行操作。这使得Lisp语言的元编程能力非常强大。正是由于这个特性，很多强大的语言设计技术正是因为模糊了过程和数据的界限催生出来的。

在我们的课程里，我们会使用Erlang语言。Erlang和Scheme语言有一些相通之处，它们都是符号化的语言，元编程能力都非常强，够柔软。好的语言有这样一个特性：每个人都会觉得这个语言就是为我量身打造的。

但要注意的是，虽然语言简单、规则简单，但要理解规则背后的深意，并且要能够巧妙地运用这个深意，是自己成为一个好的程序员、master，这是一个非常难的过程。

### 1.1.6 Why Computer Science? 
* The key of CS
  - Techniques of control complexity
* Complexity of Physics System
* Computer science is like an abstract form of engineering

我们研究计算机科学，就是希望能够用计算机为我们现实世界中那些非常大的、超大规模的系统建模，帮助我们完成我们想让它去做的事情。但要知道，当系统特别大的时候，有没有一个人能够把所有代码都放在头脑中，并且还能在头脑中非常清楚地知道整个系统运行起来的动态视图和静态视图，整个流程是否还能够想得清楚？没有人能做到。如果我们做不到的话，又怎么去指挥计算机中的小精灵，让它们正确地为我们做事情呢？答案就在于**计算机科学里有很多技术，这些技术能够帮助我们控制构建大型软件系统的复杂性**。这个课程也会教授控制大型系统复杂性的这些技术。

控制复杂性在现实世界中无处不在，桥梁、轮船、火箭、电子线路等，为什么要专门成立一个计算机科学这样一个学科来控制复杂性呢？
* 桥梁、轮船、火箭、电子线路等这些都是真实的物理系统。这些物理系统的复杂性来自于自然规律的约束，这些约束都是实实在在存在的，可以预见、可以列举出来的。
* 而在软件系统中则不是这样的。在软件系统中，我们要处理的领域的复杂性、多样性和可能性远远超过现实中实实在在存在的物理系统。
* 如果说物理系统中存在的那些约束来自于自然规律的约束的话，那么在软件系统中，构建大型软件系统的约束来自于程序员，受限于程序员的思维。因为在软件系统中，在软件世界中，在计算机的世界中，你所能想到的跟你实际能构建出来的，没有任何差别。你面对的都是理想化的组件，不受任何自然规律约束。

不管你的梦想有多大，你的思想都要能hold住。——孙鸣

计算机科学不是科学，更像是工程，更像是艺术，要有一点点魔法，才能去做。**计算机科学是抽象化形式的工程，不受物理界自然规律的约束**。

### 1.1.7 Techniques for controlling Complexity

