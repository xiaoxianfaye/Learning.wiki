# 0 Preface
这一讲的主要内容有：课程内容总览、procedure和process、替换模型。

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

为什么说“Computer Science”和“Geometry”有同样的误导意义呢？认为“Geometry”描述的是测绘工具，而“Computer Science”描述的是计算机。计算机最早开始是为了去解决一些复杂的数值运算。在我们做很多事情之初，我们往往会混淆做这件事情的本质和做这件事情所使用的工具。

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
What is true “knowledge”?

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


# 2 Procedure & Process

# 3 替换模型
