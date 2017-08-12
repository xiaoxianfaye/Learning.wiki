# The Science of System Design 
## using TLA+, PlusCal and TLC

# 1 Preface
## 1.1 Introduction
老师在课程简介中写到：

我们都知道，随着系统复杂性的升高，人在设计、编码和运维方面发生错误的概率也会随之升高。这些隐藏在系统核心中的错误会伤害系统的可用性，造成极大的经济损失，并增加系统的开发、维护成本。尽管我们花费大量努力避免那些不必要的复杂性，但是系统的固有复杂性可能依然很高。并且，我们还必须要在交付新特性、发布新服务时，对系统核心的正确性抱有极大的信心。

这些信心从哪里来呢？一般来讲，我们会采用很多方法，包括：编写设计文档、进行设计评审、静态代码检查、代码评审、压力测试、故障注入测试等等。这些技术都是必要的，但是对于高度复杂的系统(比如：并发和分布式系统)来讲，还远远不够。由于这类系统的固有复杂性很高，一些隐藏在系统设计核心中的微妙错误是很难通过这些方法发现的。

软件系统设计文档往往不能做到精确，一般都用自然语言和一些图示进行表达，因此无法通过工具自动检查设计的正确性。从精确性方面来讲，只有代码才是精确的(这也是有人说“源代码就是设计”的原因)。但是，编程语言编写的代码中混杂了很多实现层面的决策和细节，无法清晰的呈现出设计层面的规范，因此会造成设计难以理解，难以保证实现的正确性，并且对于一些微妙的错误也难以调试。在这种情况下，为了提升对正确性信心，只能采用强化条件、加强测试等方法，而这则会增加不必要的设计复杂性和成本。因此，越来越多的软件领导企业开始寻找新的设计表达方法。

我们希望可以清晰、准确地描述系统的行为而又不陷入繁杂的细节，可以用几百行代码就可以表达极其复杂的设计。我们希望有工具可以在设计层面快速地检查出各种失败条件，并自动给出导致失败的用例。我们希望表达方法和工具能解决真实世界的问题，并对一线设计师、程序员友好。这样的表达方法和工具存在吗？答案是：存在！表达方法是TLA+和PlusCal，工具是TLC。

TLA+是Leslie Lamport (2013年图灵奖得主) 近半个世纪的研究成果，和其他类似技术(dependent type，Coq等)相比，TLA+更加简单和注重实效，它一开始就把目标人群定位成解决现实复杂问题的工程师，而不是做学术研究的数学家和逻辑学家。这和Lamport一直投身工业，以解决工业界实际问题为目标密不可分。目前的整个互联网、云计算系统的核心基础都建立在Lamport的两篇论文(一篇是关于分布式系统中的时间问题的，一篇是关于分布式系统中数据一致性问题的)之上就是最好的证明。

TLA+的核心是时态逻辑加上集合论和一阶逻辑(都是一些初等数学)，是Lamport在时态逻辑基础上的天才发明。那些让绝大多数软件从业人员带着敬畏避而远之的复杂系统(比如：分布式系统、并发并行系统、拜占庭系统等等)，都可以用很少的几个布尔逻辑原语进行表达、验证和证明，而这类系统仅靠测试是无法发现设计层面的一些微妙错误的。有了TLA+来保证和维持设计的正确性，就可以大胆弱化条件、简化设计，可以采取创新性的优化手段来消除瓶颈、提升性能，可以省去很多不必要的测试工作，可以极大地提升DevOPS的可靠性。总之，这个正确性的保证为软件生产、交付环节的各种创新提供了坚实的基础。目前业界很多知名公司(微软、Intel、Oracle、Amazon等)使用TLA+的案例都很好地证明了这一点。
    
在本次培训中，我们将教授大家如何在更高的维度做思考、如何从数学的视角理解定义计算、如何用数学语言清晰地表达思考并写出高层次的系统规格说明、如何自动生成模型去验证规格说明的正确性、如何去证明规格说明的正确性等。所采用的工具正是是TLA+、
PlusCal(可以看作是TLA+的语法糖，供患有数学恐惧症的程序员使用)和TLC(模型检查器，可以根据specification自动生成模型验证specification的正确性)。

很多人一听到数学就觉得恐惧，造成这个结果的主要原因是教育。在本课程中，希望能消除大家对数学的误解，我们会通过深入浅出的讲解和大量实战，让大家领略到数学之美，喜欢上数学，我们对此抱有信心。通过本课程的训练，你的抽象能力、思考的深度和清晰性、表达能力都会得到大幅的提升。即使你在工作中不使用TLA+，通过本课程的训练，也会让你写出更加简单、高效、正确而富有逻辑美的代码，而这是你之前学习的那些设计技巧远不能做到的。一旦你学会了TLA+，你的工作就更加接近科学家，因为用数学公式表达对问题的理解和认识，用数学工具解决问题是所有科学工作的共性。

当然，这不是一件容易的事情，本次培训充满挑战，同时充满乐趣 ... ...

Happy Learning!

## 1.2 Preparation

安装JDK1.8.0以上版本和TLA Toolbox1.5.3版本，Toolbox的安装方法见如下链接：

[http://lamport.azurewebsites.net/tla/toolbox.html](http://lamport.azurewebsites.net/tla/toolbox.html)

安装完毕后，确认安装目录中有toolbox.exe文件(Windows系统)，点击确认能正常运行。 

下面两个链接是对Leslie Lamport的两个简短采访：
* [http://video.tudou.com/v/XMjI5MjI5NzY4NA==.html](http://video.tudou.com/v/XMjI5MjI5NzY4NA==.html)  (Faye：链接貌似失效了，可以在优酷上搜索Leslie Lamport)
* [https://channel9.msdn.com/Series/Microsoft-Research-Luminaries/Leslie-Lamport-ACM-2014-A-M-Turing-Award-Winner](https://channel9.msdn.com/Series/Microsoft-Research-Luminaries/Leslie-Lamport-ACM-2014-A-M-Turing-Award-Winner)

其中谈到了他的工作对计算机科学的影响，他当前的兴趣所在(如何让人更好地思考)以及他对数学的热爱。

## 1.3 Outline

本次课程的授课时间从2017年7月20日到7月23日，共三天半。在这次课程中，

TODO 待整理补充
* 7月20日上午 什么是计算：数学的视角
* 7月20日下午 TLC介绍、TLA+简介和训练
* 7月21日上午 时态逻辑：safty、liveness等
* 7月21日下午 时态逻辑实战和正确性的关键
* 7月22日上午 PlusCal介绍和实战练习
* 7月22日下午 编写TLA+ spec的要点和原则、实战练习
* 7月23日上午 答疑和探讨

根据授课内容，整理出本次课程的学习笔记。

# 2 Backgroud Knowledge & Course Overview
## 2.1 computer "SCIENCE"
天生对数学有一种恐惧，觉得数学难、没用、距离实际工作比较远？Lamport在很多场合采访中经常吐槽数学的教育，尤其在计算机科学领域，认为计算机科学领域的数学教育做得太糟糕了，如果做得好一点，整个计算机系统的可理解性会更高。

## 2.2 The heliocentric thoery
先来讲讲“computer science”。“SCIENCE(科学)”这个词，大家肯定会认为这是一个褒义词，崇尚“科学”，但“科学”的历程远远没有想象中那么美好。

![The heliocentric theory](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/the_heliocentric_theory.jpg)

每一次科学的进步，都可能有人会付出惨痛的代价，并以此为驱动。因为每一次科学的进步会引起当前社会里权利、利益财富的再分配。一方面，当权者或者利益运维者会阻碍科学的发展，让大家了解真相的话，就没有办法垄断他们已有的利益。另一方面，就我们个体而言，对科学的接受也是一个比较痛苦的过程。几万年以来，大部分情况下，人类跟动物是没有区别的，生活资源比较匮乏，到处充满了危险。能在衣食无忧的情况下有时间做理性思考也就是最近几百年的事情，最近一个世纪是比较密集的。我们的大脑对于整个科学的接受存在一个冲突。人的大脑分为两部分，一部分是动物大脑，之前人类在野外生存的时候，物质匮乏充满危险，接受科学知识需要深入、理性的思考，必须把逻辑关系想清楚了才知道这是合理的，但这种思考是非常消耗能量的。你正在思考的时候，动物大脑会提出反对，太耗能量了停止思考吧，要把能量保存下来，以适应野外生存。另一部分是理性大脑，理性大脑在思考的时候，会被动物大脑打断。所以说，对于个体来讲，接受科学是非常困难的，这是人类大脑结构的进化跟不上目前科学的发展造成的结果。

但是，人类大脑还有一个比较独特的地方：我们有元认知能力，我们知道我们在想什么。大部分情况下，元认知能力都是被压抑的，没有得到充分利用。我们在思考一个问题的时候，我们的动物大脑说：“停下来，不要想了，因为食物匮乏，这会消耗太多能量。”，这时我们的元认知会告诉我们：“旁边的冰箱里有食物，不用怕。”。通过元认知能力的调动，经过几万年进化的动物大脑会被压制。如果我们有意识地做这些训练，元认知能力会被慢慢唤醒，可以长时间理性思考，理性思考会带来非常深远的成就感和愉悦感。

布鲁诺因为日心说被烧死。当时的宗教并不是不知道地球不是中心，只是如果承认的话，他们的权威就会被打破，所以会阻碍日心说的流行。

我们的工作也是一样的。我们在设计系统的时候，有机械动作和清晰思考。清晰思考可能被压抑住了，要通过训练把清晰思考调动起来，我们思考清楚了，我们设计的系统自然就好理解多了。

## 2.3 Leslie Lamport

![Leslie Lamport](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/leslie_lamport.jpg)

![Leslie Lamport wikipedia](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/leslie_lamport_wikipedia.jpg)

这个课程的核心TLA+是Leslie Lamport发明的。Leslie Lamport目前是微软首席研究员，2013年获得图灵奖。云计算、云平台最核心的部分都是基于他的两篇论文，一篇是关于事件时间顺序，一篇是Paxos算法(容错、数据一致性)。Lamport是一位应用数学家，但他的研究领域则是在计算机科学领域。他有一个特点，不像其他学者，他的研究课题都来自于软件工业里的实际问题。一个实际的问题，经过他的思考，把问题的细节剥掉，把最本质的地方拿出来，来做研究。他自己也说，我并不是说对这个问题能给出多么好的解决方案，而是说我能识别出最好的问题。这得益于他的清晰思考，他一直把他的这种能力归结于自己能够长时间地深入地做清晰思考。这也是为什么他的文章即使过了四十年、五十年，完全不过时的原因。他能够剥掉问题纷繁的细节得到最本质的东西呈现出来。

[http://lamport.azurewebsites.net/pubs/pubs.html](http://lamport.azurewebsites.net/pubs/pubs.html)

![Leslie Lamport writings](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/leslie_lamport_writings.jpg)

这个网站列出了Leslie Lamport的所有论文(180+)。他的论文每一篇都是精品。他的写作有一个特点，他的文章高中生就能看懂，但博士生也能从中受益，非常清晰流畅，可以作为写作范本。而且随着你的成长，可以重复去看，随着你经验的丰富，看出来的东西越来越多。

孙鸣老师推荐阅读其中的两篇论文：
* Computation and State Machines  
[http://lamport.azurewebsites.net/pubs/state-machine.pdf](http://lamport.azurewebsites.net/pubs/state-machine.pdf)
* The Temporal Logic of Action  
[http://lamport.azurewebsites.net/pubs/lamport-actions.pdf](http://lamport.azurewebsites.net/pubs/lamport-actions.pdf)

我们这个课程的内容就是从这些论文里提炼出来的。

## 2.4 CORRECTNESS
我们的课程内容是关于“正确性”的。

软件行业发展迅猛，各种各样的技术、语言和方法蓬勃发展，还有各种系统设计。也有很多会议分享，有可伸缩性、容错、性能、高可用性等，但你会发现很少有分享“正确性”的。在写设计文档时，文档模板中有很多项目，我们会写去掉状态(无状态)可提升伸缩性，数据复制策略可保证可用性，用错误重试策略做不同的可用性的组合，把某个点消除掉提升并发性性能，在资源单点用无锁的方法提升性能，会有很多这样的设计在文档里。唯独“正确性”这一节怎么写呢？

有些系统，本身很复杂，例如编译器，但即使再复杂，它就是一个函数，输入输出是确定的。但有些系统，本身很简单，比如时钟Tick、Tick、Tick ……，每秒钟Tick一次，但却无法用一个纯函数表达。如果一个系统能用一个纯函数表达，就可以用一些目前已有的数学理论推导来做。况且还有涉及I/O的、Reactive、并发、分布式系统等，是完全没有办法用纯函数表达的。大部分系统都是无法用纯函数表达的，能用纯函数表达的系统，要么是一个小模块，要么是一个类似编译器的独立的系统。那么，这些无法用纯函数表达的系统怎么来写正确性呢？

正确性是基础。没有正确性，其他都是零。

为了保证正确性，我们会做如下工作：
* Design Review
* Code Review
* Simple Design
* Test
* ... ... 

Design Review，设计完了之后，找同行来看一下是否有问题。Code Review，实现出来之后，找同行来看一下是否有问题，代码是最精确的。强调简单设计，因为设计简单的话，容易看出来错误。复杂性有两种：固有复杂性和偶然复杂性，固有复杂性是问题本身内在的，偶然复杂性是开发工具、开发方法和设计方法引入的。通过简单的设计尽量减少偶然复杂性，减少问题。再来说测试，可以把系统当成一个黑箱，它很像一个贝叶斯模型。假设系统中有很多点是独立分布的，测试点测试通过越多，正确率越高。单纯从黑箱来看，测试其实这样一件事情。

但从设计软件系统来讲，它的正确性并不是一个概率问题。越是重要的系统，我们越是希望它百分之百正确，否则一旦出问题代价非常高。而光靠测试是达不到这个效果的。最终还是要在设计系统的时候，知道它是正确的，那么如何知道它是否正确呢？

简单设计亦是如此。怎么知道“简单”不会引入错误？举个例子，把某个条件简化一下，这样简单，但简化完之后会有什么后果呢？首先应该有一个正确性的保证，然后才能做简单设计。假设我们知道如何做正确的设计或者知道如何把握设计的正确性，只有在这个前提下，我们才能说可以做一些简化后，还是正确的并且简单。盲目简化，特别是对于并发系统，是一场灾难。

**Foundation of Software Engineering**  
现在的软件工程看起来很热闹，各种方法和语言层出不穷，但软件工程的基础是正确性。正确性方面一个微小的进步就可以为整个软件开发带来巨大的推进。可以看到，在软件正确性方面的理论层面的一点进步，就会出来很多图灵奖得主。

这次不讲设计方法，而是讲如何做正确性的设计。或者说，如何用科学的方法表达出你希望系统做什么东西。需求文档和UseCases都是不正式的，因为没有办法证明系统是否按期望运行，没法检查。

On the Proof of Correctness of a Calendar Program  
[http://lamport.azurewebsites.net/pubs/calendar.pdf](http://lamport.azurewebsites.net/pubs/calendar.pdf)

![Paper calendar fragment about correctness](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/paper_calendar_fragment_about_correctness.jpg)

这篇论文是Lamport在1979年写的，证明一个日历程序的正确性。很多编程语言编程方法被鼓吹得怎么好怎么好，感觉好像这些方法能够自动产生好的程序。其实不然。有一个算法设计，如何对它进行推导推理，证明它是正确的？这些方法是做不到的。“结构化编程”也不会让欧几里得发现他的算法。Lamport并不是否认这些方法，软件工程有很多维度，软件正确性或者说如何表达软件系统想干什么跟如何更加清晰地组织代码、更加高效地组织团队是正交的，是两件事情，不能混为一谈。好的设计方法、好的语言是不是能提高正确性呢？其实两者并没有本质的联系。

(Faye：But，我在这篇论文里并未找到这段话？)

## 2.5 The Art of Debugging
关于正确性，我们其实很少正式地去思考这个问题，做一些Design Review、Code Review和测试来保证。但是如果系统已经开始运行，出问题了怎么办？最有效的方法是调试(Debug)。调试工具的强大是我们喜欢的，那我们是怎么调试的呢？对这个问题的深入思考，可以得到此课程主题的框架。

看哪里出错了，想一想，先有一个猜测。这个猜测并不是猜测，是你对系统行为的一种期望。举个例子，x变量的值应该永远是3；如果执行到这条语句，那么下条语句一定要执行到，否则就是Bug；假设一个并发系统，如果程序要进入到临界区了，那么它一定要进入到临界区，否则就是死锁、出错了。我们会有一些期望，这些期望是基于我们设计的系统的行为做出来的，跟实例化无关，不管是用C/C++、Erlang或是Haskell语言写，不管是用面向对象还是函数式，这是问题本身内在蕴含的。

![Formal debug](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/formal_debug.jpg)

图中右上角是基于我们对系统的理解提炼一些属性(Property)。举个例子，某个变量x，x永远等于3；假设程序进入到某一行(Label X)，那么它一定执行到另外一行(Label Y)，跟日志打印是一样的，before xxx line...，这也是一种属性。我们可以基于对业务朴素的理解提炼很多属性，现在是放在我们脑子里的。

图中下方是我们的程序(Program)。系统跑起来以后，加断点调试，但断点肯定也不是随便加的，不会所有地方都加断点。图中虚线表示程序的执行序列，运行的程序是一个离散系统，但“步”非常小，断点加上以后是大“步”。图中○表示断点，每个断点断下来以后，看到的是系统的状态，变量很多，但肯定不是所有的变量全看，假设是变量x、y、z...，还有一些是程序里没有的，Call Stack。我们基于对业务的理解，关注这些状态和特点。

图中上方是我们脑子里认为的东西，先不起名字，只关心x和y，z觉得没用、不看。

在Program部分的执行序列上采样状态快照S1(x、y、z...Call Stack)、S2(x、y、z...Call Stack) ……，在Brain部分也对应有状态快照S1(x、y)、S2(x、y) ……。在每个点上都会提炼出来一个东西，Program部分S1到S2是一个变化，Brain部分S1到S2也是一个变化。基于Brain部分中的判断，根据Program部分的值，看是否有问题，如果Program部分的值不满足Brain部分的判断，就可以定位出来哪里出了问题。这就是我们平时的调试方法。

但并发程序加断点是没有用的，因为一加断点，race condition就没有了，结果就不出现了。那么就加日志，日志也不是随便加的，肯定也是找点，跟断点无本质区别，断点会把程序停下来，日志也是把程序停下来，只是对于并发程序来说，日志一般不影响原来每个步骤之间的交错顺序，可能不会影响到race condition，问题可以复现。

并发程序很难调试，因为问题不是那么容易出现。可能这次CPU跑得慢，问题不出现；可能这次CPU跑得快，问题出现等。但顺序调试和并发调试并没有本质区别。后面会讲到，并发的本质是什么。

图中的Program部分是“实现(Implementation)”，写出代码，里面涵盖了各种各样复杂的状态，包括程序里有的(x、y、z)和程序里没有的(Call Stack)，状态快照S1、S2、S3……是系统实现的。Brain部分是我们脑子里的东西，称之为“抽象(Abstract)”，在理解程序正确性的时候，并不一定要关心所有细节，关心这个错误所涉及的状态信息,状态快照S1、S2、S3……是脑子抽象的。Brain部分的S1、S2、S3……序列代表了系统的行为，我脑子里其实是有一个我觉得系统应该干什么事情的东西的，只是说我把它全放到代码里去了，但出问题的时候，强迫我反向把它搞出来。那我如何知道有没有问题或有没有违反什么东西呢？我必须知道Property，必须知道本来期望它要满足什么性质。

形式化方法(Formal Method)的核心就是这个框架，只是说如何形式化。上图中Property的写法是很含糊的、手工的。如何形式化正式地描述呢？什么是x always等于3？什么是执行了Label X一定要执行Label Y呢？这些都是脑子里的描述，如何形式化表达出这些概念呢？同理，如何形式化表达Brain部分的状态、状态之间的关系(S1怎么到S2)？

编程语言也是一种形式化，但它的目标是产生高效的代码，并不是为了让你验证程序的正确性，所以它很复杂。如果想要验证程序的正确性，可以用别的方法，并不一定要用编程语言这么复杂的方法。这里的选择很多，如何定义Property和Abstract决定了很多不同形式化方法的不同道路。还有一个关键点在于，Abstract是一个简化，如果我发现Abstrac违反了property，那么如何可以肯定Implementation一定有同样的问题呢，因为Implementation要复杂得多。Abstract和Implementation之间是蕴含(Imply)关系(Implementation => Abstract)，如果Property中关于x、y的论断在Abstract中是正确的，那么在Implementation中一定是正确的。

这是一个框架。首先，希望通过一套方法把系统的行为通过状态序列描述出来，状态序列中的状态是提炼出来的，不是所有的，甚至可能包含pc、Call Stack等这些程序中看不见的状态，但很多Bug是隐藏在这些状态中的，不通过这些状态的验证，很难知道问题出在哪里，光看代码看不出来的。然后，希望有一种方法表达这些状态、迁移、属性，而且能够做到Abstract的问题一定是Implementation的问题(保证蕴含关系)，否则发现Abstract有问题但Implementation没问题，就白做了。所有形式化的方法都是解决这个问题，TLA解决得非常优雅。基于这样的认识，并发和非并发就没有区别了。很多形式化方法在解决一个顺序程序问题时做得非常好，但一遇到并发程序就不行了，没法表述了，要换一套方法来解决，TLA则不然，后面会讲到。

上图就是Debug的一个形式化，里面有一些严格的关系，非常重要，要时刻放在心里。

## 2.6 Alan Turing
An Early Program Proof by Alan Turing
[https://pdfs.semanticscholar.org/dfd7/34b2de2cbcce6ac07e909011b0ed6ba32b01.pdf](https://pdfs.semanticscholar.org/dfd7/34b2de2cbcce6ac07e909011b0ed6ba32b01.pdf)

![Alan Turing paper fragment](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/alan_turing_paper_fragment.jpg)

Alan Turing在很早以前就写了一篇论文《Checking a Large Routine》，如何检查一个大的例程(Routine)，可以认为是一个过程(Procedure)。如何能够从正确性的方面来检查一个例程呢？一个人去检查例程，为了让他的工作不那么困难，程序员应该定义一些assertion(本质上是对属性的断言)，这些assertion可以单独check，这些assertion合在一起形成了对于正确性的支撑，这些assertion都对就肯定是对的。这样验证程序就会简单很多。这篇论文写得很早，而且思想性很深远，却没有引起任何反响。

计算机科学有两派：计算派和语言派。Alan Turing发明了图灵机，是计算派的创始人，另一个计算派创始人是发明了Lambda Calculus的丘奇。

这篇论文之所以没有广泛流行，是因为Alan Turing在写这篇论文的时候数字都是反着写的，1234写成4321，看起来头疼。Alan Turing早期编程的机器叫Manchester Machine，这个计算机的数字表示全是反的，他很习惯了。

![Manchester computers](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/manchester_computers.jpg)

## 2.7 Robert Floyd & Tony Hoare
受这篇论文影响的两个人物：Robert Floyd和Tony Hoare，也是两位图灵奖得主。他们是语言学派的，在Turing的思想上发明了Floyed Hoare Logic，用这个逻辑来表达Turing的思想，也因此获得图灵奖，但这不是我们的主题。GO语言的CST模型也是Hoare提出来的。

![Floyd Hoare](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/floyd_hoare.jpg)

## 2.8 Lamport, 1977
Lamport是1970年开始进入形式化领域的，刚开始跟随Robert Floyd和Tony Hoare，但后面出现了分歧。在分歧之前，他写了一篇文章给ACM杂志。

![Lamport 1977 letter](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/lamport_1977_letter.jpg)

大意是说：数学家在发表论文的时候肯定不会说这是我的猜想，光漂亮没用，一定要证明出来为什么是对的。程序写出来根本就不提这回事，只谈设计多么优美，这么来说，程序只是一个猜想，程序不能保证正确性。他非常认可程序一定要检查正确性。

后来出现了分岔，Lamport选择了一条跟Floyd和Hoare完全不同的道路。

![Lamport contention](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/lamport_contention.jpg)

分岔还是源于两派：语言派和计算派。Floyd和Hoare发明的Floyd Hoare Logic是基于语言的，语言能描述的东西我才能看得见，如果语言不能描述，这个东西不存在。编程语言里其实没有Call Stack，那这个形式化方法就不存在。好处在于解决问题会非常漂亮，坏处在于会增加很多困难。如果不让看Call Stack，直接形式化推演错误，是非常痛苦的，非常复杂。Lamport是个务实派，他一直在解决工业问题，他觉得不要拘泥于这些东西，关注计算层面的概念，这个概念只要存在就拿过来用，如果它能让自动化验证简单的话就更要用，因为这个事情本来就很难。如果选一个为了解决这个问题而增加难度的方法，得不偿失。

这是一个非常重要的区别，从语言层面的视角，程序的Control State、Call Stack、pc指针语言里没有，就不存在、不能看到，但从计算层面的视角，如果让Control State等能够显式化，那么可以把并发程序、分布式程序、批处理程序、I/O 、Reactive全部统一在一个简单框架。

如果没有Control State、Call Stack、pc指针，但正确性还依赖于它们，又没有显示化表达，就只能通过复杂的观察者去看它们，观察它们的反应推断一个东西，这会带来很大的复杂性。

Lamport说：
* The fundamental problem facing computer engineers is complexity.
* Good engineering means making systems as simple as possible.
* The math needed to describe computer systems is simple.
* Programming languages are complicated.
* You don't achieve simplicity by thinking in terms of complicated languages.

如果所选择的描述系统的语言很复杂，肯定不会简单。因为不可能用一个复杂的东西去描述一个很简单的东西，肯定搞复杂了。Lamport认为数学(小学数学、高中的初等代数、本科离散数学、逻辑、集合论等)很简单，编程语言很复杂。走语言派是很困难的，但如果做成，可以做end-to-end的验证，可以从最高层的规格说明到最低层的code统一验证，因此很有吸引力。但Lamport认为，首先这在目前是不现实的，而且目前必要性也不大，因为如果能在高层把算法验证好就已经很好了。他做了一个权衡，牺牲了end-to-end的验证。而且高层可以选的，可以把状态降到CPU、寄存器层面，也可以放到很高的算法、高层的系统设计层面，并不是说，只能做高层，不能做低层。一个真实的系统，用编程语言写完程序后，可以compile成机器代码，做end-to-end的验证，他没有选择这条道路，这也是TLA+伸缩性比较好的原因，没有编程语言复杂，而且可以统一各类系统，不管是并发的、分布式的、Reactive的、I/O、有无副作用的，完全都一样，都可以用同样的公式，只是不同的解释。后面会讲到并发跟顺序没有任何本质区别。

## 2.9 Amir Pnueli, temporal logic, 1977
TLA的TL是Temporal Logic(时态逻辑)。Amir Pnueli在1977年发明了Temporal Logic(时态逻辑)，为Lamport开创了一条新的道路。

## 2.10 TLA (Tmploral Logic of Action), 1994
Lamport一直觉得没有必要为了解决问题的工具的正确性而增加额外的复杂性。问题在那儿，解决问题的工具很复杂，忘了问题，这是不对的。但Temporal Logic也很复杂。Lamport一直希望开发一种方法能够给一线程序员使用，Temporal Logic是很难理解的，所以他在这个基础上抛掉Temporal Logic的很多东西。如果仅仅只是想解决Abstract层面的正确性问题，而不考虑Abstract和Implementation之间的直接翻译(但正确性的属性是可以映射的)，那么可以对Temporal Logic做很大的简化，所以Lamport做了TLA，A是Action，用TLA来描述Abstract层面，同样描述Property。这也是TLA的优点，Abstract部分可以认为是设计的行为描述本身，对行为的描述跟对行为的属性的描述是一样的，而且从高层到低层都可以用TLA描述，它们之间的蕴含关系就是逻辑推导关系，统一到一个框架里。

TLA+的Plus是什么意思？每个状态S都有x、y状态，这些称为TLA的静态部分。TLA本身是描述行为，是动态的，每个点上都有一个状态，TLA对这些状态如何定义是不管的，怎么定义都行。Plus是指如何描述静态状态。Lamport在TLA+里选择集合论和一阶逻辑来描述静态状态。

The Temporal Logic of Actions  
[http://lamport.azurewebsites.net/pubs/lamport-actions.pdf](http://lamport.azurewebsites.net/pubs/lamport-actions.pdf)

Lamport1970年进入形式化领域，1977年开始接触Temporal Logic，到1994年写了《Temporal Logic of Action》论文。Lamport写了两篇TLA的论文，第一篇写完后，过了几年又写了一篇，说第一篇搞错了，现在彻底搞懂了再写一篇。这篇论文写得非常好，建议精读。如果想彻底理解并发控制系统的话，这篇论文是必读的。

![Lamport TLA paper title](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/lamport_tla_paper_title.jpg)

Temporal Logic of Action (TLA)是一个逻辑框架，用来描述和推导并发系统，分布式等其他系统也是一样的。用同样的逻辑来表达系统和系统的属性，Debug图中的Abstact部分和Implementation部分都是系统，Property是属性。对系统是否满足一个属性的断言等同于一个系统实现了另外一个系统的断言，后面会举例子。

TLA的语法和语义都很简单，一页纸可以搞定。但TLA并不是逻辑学家的玩具，它非常强大，而且在工业里确实是可以用的，证明它是有实际用途的。

![Lamport TLA paper fragment 1](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/lamport_tla_paper_fragment_1.jpg)

他认为Temporal Logic太复杂，他有同事为了使用Temporal Logic描述一个FIFO的队列，描述了两页纸，完全不能用。现在描述一个FIFO的队列只要几行。Temporal formula时态公式比普通的一阶逻辑要难理解得多，而且对它的推演非常困难。能把逻辑学好是非常困难的，逻辑一不留神就出错，而且错误非常微妙。要选择简单的语言——数学，数学里最简答的就是集合论和一阶逻辑，这样保证推演没什么问题，这样来描述复杂性真的可以做到简单。

![Lamport TLA paper fragment 2](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/lamport_tla_paper_fragment_2.jpg)

这是Lamport的哲学选择，elegance不是我们追求的核心目标(语言派追求elegance)，而是以真实世界算法问题的需要来作为驱动力。严格推理是唯一避免微妙错误的手段。我们想让推理通过底层形式化的手段变得非常简单。

Temporal Logic很复杂，要规避掉，Lamport加了A，A封装了很多细节，不用关系。初衷是解决实际问题，让形式化尽量简单，这样推理也简单了，也实用化。

## 2.11 Examples of Application
### 2.11.1 Use of Formal Methods at Amazon Web Services
Use of Formal Methods at Amazon Web Services  
[http://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf](http://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf)

![Amazon paper fragment 1](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/amazon_paper_fragement_1.jpg)

这是TLA在工业中的应用实例。第一次在公众视野里出现的大规模应用TLA的企业是亚马逊，源于亚马逊的一篇论文。亚马逊是做云服务的，里面有很多基础设施，并发的分布式系统，非常复杂。系统复杂到如果不用形式化方法质量难以保证，而且重启的代价非常高。亚马逊花了很长时间去找这种方法，后来发现了TLA，非常成功。

![Amazon paper fragment 2](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/amazon_paper_fragement_2.jpg)

![Amazon paper fragment 3](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/amazon_paper_fragement_3.jpg)

大部分formal method确实很难，只有逻辑学家和数学家才能看懂，而且只能解决很小的一部分问题，没有伸缩性。但TLA+可以描述整个系统，可以把整个Amazon的Dynamo机器全部描述出来，也可以描述Paxos算法或者一个很小的Euclid算法。

![Amazon paper fragment 4](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/amazon_paper_fragement_4.jpg)

对正确性有把握的情况下，可以大胆优化，只要正确性没有被破坏。代码其实很难改，代码改本身很容易，但代码改了不出错是很难的。如果把正确性当作第一位的话，视角完全不一样。

![Amazon media report](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/amazon_media_report.jpg)

上图是媒体的报道，亚马逊通过这种方法极大地提升了的质量、性能和效率，keep up if you can!

### 2.11.2 A real-time operating system designed using TLA+
The previous version flew on the Rosetta spacecraft  
![Rosetta and Philae at comet](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/rosetta_and_philae_at_comet.jpg)

欧洲航天局有一个实时操作系统，原来用C语言写的，后来的新版本里用了TLA+，用TLA+定义Spec，系统做了大量简化，代码量减少了10倍，而且更清楚，更容易保证正确性。写了本书，这本书里专门讲了这个方法。

![Book formal development RTOS](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/book_formal_development_rtos.jpg)

```
The TLA+ abstraction helped a lot in coming to a much clean architecture.

One of the results was that the code size is about 10x less than the previous version.
```

引文中提到的“抽象”跟我们平时所说的抽象完全不一样，不是一个维度。引文中提到的“抽象”主要是基于正确性的。

### 2.11.3 Cosmos DB
[https://techcrunch.com/2017/05/10/with-cosmos-db-microsoft-wants-to-build-one-database-to-rule-them-all/](https://techcrunch.com/2017/05/10/with-cosmos-db-microsoft-wants-to-build-one-database-to-rule-them-all/)

![CosmosDB report title](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/cosmosdb_report_title.jpg)

![CosmosDB report fragment](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/cosmosdb_report_fragment.jpg)

Cosmos DB是微软为下一个时代准备的数据库系统。核心部件全部是用TLA+写的。

### 2.11.4 Good Summary
![TLA+ good summary](https://github.com/xiaoxianfaye/Learning/blob/master/CodeComplete/The%20Science%20of%20System%20Design%20(TLA%2B)/Images/tlaplus_good_summary.jpg)

Chris Newcombe是写那篇亚马逊的论文的作者之一，他在Google groups上写了上面的一段话，表达了他用了那么多TLA+后对TLA+的看法。在他的整个职业生涯里，TLA+最有价值的是，改变了他如何工作，给了他一个很强大的工具，在系统设计层面就发现微妙的缺陷，这时系统尚未构建。一般我们编个软件出来，主要验证功能和性能，很少验证正确性。改变了他如何思考，给了他一个强大的框架，构建新的mental-model。揭示出系统设计和正确性之间精确的关系，这个关系非常重要，只有把握住这个关系，才能在后面的实现出问题时快速定位。从一个看上去好像可行的描述(例如设计文档)变成更精确的描述。在软件设计阶段就可以非常精确地把正确性定义出来。

以上是TLA+在工业界比较有代表性的反响。

# 3 CORRECTNESS driven Design
从正确性来思考设计。用“科学”driven design，以前都是“猜想”driven design。

先来做几个小练习，人脑来做，加深对思路的理解。

Informal Reasoning是非形式化的推理。这个逻辑人能理解，但是计算机不能check。Formal Reasoning是计算机能check。

## 3.1 Insertion Sort


## 3.2 Coffee Can Problem



----------------------------------------------------
# 2 Introduction to TLA+

# 3 Essence of Concurrency

# 4 PlusCal

# 5 Summary

# 6 Readings








