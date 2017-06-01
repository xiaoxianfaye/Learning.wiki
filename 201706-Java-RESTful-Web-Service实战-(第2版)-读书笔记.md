![Cover](https://raw.githubusercontent.com/feuyeux/jax-rs2-guide-II/master/cover.png)

本书系统、深度地讲解了如何基于Java标准规范实现REST风格的Web服务。不仅深刻解读了最新的JAX-RS标准和其API设计，以及Jersey的使用要点和实现原理，还系统讲解了REST的基本理论，更重要的是从实践角度深度讲解了如何基于Jersey实现完整的、安全的、高性能的REST式的Web服务。

全书共10章，包括JAX-RS2入门、REST API设计、REST请求处理、REST服务与异步、REST客户端、REST测试、微服务、容器化、JAX-RS调优、REST安全等内容。

# 第1版序——REST开发的理想与现实(李琨)
REST是一种分布式应用的架构风格，也是一种大流量分布式应用的设计方法论。REST是由(构成了Web基础架构的)HTTP、URI等规范的主要设计者Roy Fielding博士在其2000年博士论文(中文版名为《架构风格与基于网络应用软件的架构设计》)中提出的。到目前为止，关于REST最系统、最全面的论述，仍然是Fielding的博士论文。

REST就是Web(World Wide Web，简称Web或WWW)本身的架构风格，是设计、开发Web相关规范、Web应用、Web服务的指导原则。不符合REST风格要求的架构和技术，很难在Web这个生态系统中得到繁荣发展。在序作者看来，Roy Fielding博士就是15年以来对于分布式应用架构设计理论贡献最大的人。Fielding在HTTP规范的设计过程中，并没有采用当时大行其道的DO(Distributed Object，分布式对象)风格，而是另辟蹊径，提出了一整套新的设计方法论。Fielding的开创性工作，极大地推动了分布式应用设计理论的发展。

有趣的是，其实基于SOAP/WSDL的“大Web Service”(以下简称Web Service)，几乎是与REST同时发展起来的。虽然在Web Service中也使用了对象，但是Web Service其实是RPC风格的，而不是DO风格的。Web Service在最初几年发展很快，很大原因是它解决了DO风格难以解决的异构系统(不同的硬件系统、不同的操作系统、不同的编程语言，等等)之间的互操作性的问题。

然而遗憾的是，设计Web Service协议栈的核心人员，几乎都是来自于企业应用阵营的，尤其是来自于IBM和微软两家公司的人。这些企业应用的专家们没有充分认识到Web基础架构的巨大优点，甚至可以说没有理解HTTP协议就究竟是用来做什么的、为何要如此设计。在Web Service协议栈的设计之中，仍然有着深深的企业应用痕迹。Web Service虽然宣称能够很好地支持互操作，然而因为协议栈的复杂性很高，在实战中互操作性并不好(例如升级过程困难而且复杂)。此外，Web Service仅仅将HTTP协议当做一种传输协议来使用，还依赖XML这种冗余度很高的文本格式，导致Web Service应用性能低下。在面向互联网的大流量Web应用(包括Web服务在内)这种运行环境中，Web Service在复杂性、互操作性、性能、可伸缩性等短板更加突出。因此，设计今日面向互联网的API，已经很少有人会考虑Web Service。这使得Web Service的使用被局限在企业应用运行环境之中。

在Java世界中，与大Web Service相对应的规范就是JAX-WS。在大Web Service已经成为明日黄花之后，Java世界急需一套新的规范来取代JAX-WS。这套新的规范就是JAX-RS：Java世界开发RESTful Web Service(与RESTful API含义相同，可混用)的规范。

从Java EE 6开始，JAX-RS在Java EE版图中，作为最重要的组成部分之一，逐步取代了JAX-WS的地位。在所有Java EE相关规范中，JAX-RS是有点很突出的一个。例如，完全基于POJO、很容易做单元测试、将HTTP作为一种应用协议而不是可替代的传输协议(因此提高了性能)、优秀的IDE集成，等等。可以说，在大多数场合，JAX-RS完全可以取代JAX-WS，作为Java Web Service开发的主要技术。JAX-RS同样也可以完全取代Hessian等基于HTTP协议的RPC风格远程调用协议。毕竟HTTP本身就是一种REST风格的应用协议，以REST风格来使用HTTP，才是最高效的使用方式。

Jersey、CXF等支持JAX-RS规范的REST开发框架还支持输出WADL(Web Application Description Language，Web应用描述语言)。WADL支持客户端代码自动生成，还可以将WADL导入到SoapUI等测试工具中，然后做自动化集成测试。从开发Java企业应用、取代JAX-WS的角度来看，JAX-RS已经做得很棒了。

尽管如此，不可不提的是，JAX-RS这套规范，仍然存在着很多遗憾。需要特别指出的是，JAX-RS规范并不等于REST架构风格本身，REST的内涵要比JAX-RS广泛得多。学会了使用JAX-RS了，并不等于就完全理解了REST，开发者仍然需要下功夫认真学习一下本源的REST究竟是什么。

例如，JAX-RS规范对于应该如何定义一个资源，以及应该如何使用HTTP作为一个统一接口来操作资源，显然缺乏必要的指导。虽然开发者使用了JAX-RS规范，但开发方式完全是RPC风格的，可以说于REST风格没有任何关系。

此外，JAX-RS规范目前尚不支持HATEOAS(将超文本作为应用状态的引擎，REST风格的核心特征之一)，从著名的Richardson成熟度模型(由《RESTful Web APIs》的作者Richardson提出)来衡量，基于JAX-RS规范实现的RESTful API仅仅能够达到成熟度模型的第二级，即支持资源抽象、统一接口的“CRUD式Web服务”。

可以这样说，JAX-RS规范与真正的REST风格，覆盖的范围其实是不同的。JAX-RS覆盖的是简单基于HTTP协议(没有使用SOAP/WSDL)的各种远程调用需求，很多需求对于可伸缩性、松耦合的要求并不高，仅仅是希望使用HTTP本身来取代大Web Service作为一种轻量级、容易测试的远程调用协议。REST架构风格的严格要求，在这些场合并不是非常重要。

如果按照Roy Fielding博士的严格要求(REST APIs must be hyper-text driven)，那么包括JAX-RS规范在内都不能算是真正的RESTful。然而，从实战角度，序作者认为革命部分先后，只要能够达到Richardson成熟度模型第一级，即有清晰的资源抽象，就可以认为是RESTful了。如果连第一级都达不到，所涉及的架构根本就不是面向资源的，那八成还是RPC风格的，就没有必要非要往RESTful API阵营里面挤了。RPC在企业应用的大多数场合其实都非常有效，只是不适合面向互联网的大流量Web应用而已。

因此，能够完美支持HATEOAS，攀登到成熟度模型第三级，是一种理想情况(当然也是值得追求的)。而通过部分拥抱REST风格的要求，来更好地解决手头的问题，是更多开发者所面对的现实情况。JAX-RS反映的正是这种现实情况，从实战的角度，它是一套非常有用也很好用的规范。

# 第1版序二(RedHat 姜宁)
Apache CXF作为JAX-WS以及JAX-RS规范的实现框架，已经成为很多Web服务开发者必选的开发框架。序作者作为这一框架的开发维护者之一，他的日常工作经常需要熟悉这些JSR规范，并实现JSR所定义的API，解决最终用户的使用问题。

熟悉Java的人大多都听说过JSR(Java Specification Requests)、JCP(Java Community Process)，通过JSR可以就Java某一方面的应用定义一组标准的API或者服务。对于最终用户来说，他们的代码只需要调用JSR定义的标准API，不做任何修改就可以调用不同的JSR实现。之类常见的例子就是Java Servlet应用，用户开发的Web应用可以不做任何修改就部署到Tomcat、JBoss等不同的容器中。

JAX-RS是JCP为Java RESTful Web Service定义的一套API。由于Web服务的描述模型与Java类和接口有一定的差距，JAX-RS定义了很多annotation，通过这些annotation我们可以很方便地将Java类描述成为相关的REST服务。由于RESTful Web Service通常需要部署到Web容器中，JAX-RS也定义了相关服务来发现部署到容器中的JAX-RS应用。

如果我们想要对JAX-RS规范有一个比较快速并且全面的了解应该怎么办呢？一般来说我们可以通过JSR的相关的参考实现入手，我们不但可以通过运行相关的参考实现的例子快速入门，还可以通过跟踪相关的代码对实现细节有一个全面的了解。韩陆的这本新作以JAX-RS的参考实现Jersey为蓝本，由浅入深地向大家介绍了JAX-RS的由来，以及与RESTful Web服务开发的相关API，并结合实例分享了作者的实战经验。

# 第1章 JAX-RS2入门
REST概念、REST服务、JAX-RS标准和Jersey项目这四者之间的联系是：REST是一种跨平台、跨语言的架构风格；REST式的Web服务是对REST在Web领域的实现；JAX-RS标准是Java领域对REST式的Web服务制定的实现标准，Jersey是JAX-RS标准的参考实现，是Java EE参考实现项目GlassFish的成员项目。

## 1.1 解读REST
REST(Representational State Transfer)翻译为表述性状态转移，源自Roy Thomas Fielding博士在2000年就读加州大学欧文分校期间发表的一片学术论文《Architectural Styles and the Design of Network-based Software Architectures》。REST之父在该论文中提出了REST的6个特点，分别是：客户端-服务器的、无状态的、可缓存的、统一接口、分层系统和按需编码。

REST具有跨平台、跨语言的优势。从其诞生开始，就得到了诸多语言的快速支持，最著名的是ROR(Ruby on Rails)框架。新兴的语言(比如NodeJs、Golang)、工具平台(Docker、Spark)和公有云，更是将REST默认为服务的开放形式。

### 1.1.1 一种架构风格
REST是一种架构风格。在这种架构风格中，对象被视为一种资源(resource)，通常使用概念清晰地名词命名。

表述性状态是指资源数据在某个瞬时的状态快照。资源可以有多种表述(representation)，表述状态具有描述性，包括资源数据的内容、表述格式(比如XML、JSON、Atom)等信息。

REST的资源是可寻址的，通过HTTP1.1协议(RFC 2616)定义的通用动词方法(比如GET、PUT、DELETE、POST)，使用URI协议(RFC 3305)来唯一标识某个资源公布出来的接口。

请求一个资源的过程可以理解为访问一个具有指定性和描述性的URI，通过HTTP协议，将资源的表述从服务器“转移”到客户端或者相反方向。

【REST不是一种技术(technology)，也不是一个标准(standard)/协议(protocol)，而是一种使用既有标准：HTTP+URI+XML (XML似乎成为了数据格式的借指，不仅代表XML本身)来实现其要求的架构风格。因此，与之对应的不是SOAP协议，而是像RPC这样的架构风格。】

### 1.1.2 基本实现形式
HTTP+URI+XML是REST的基本实现形式，但不是唯一的实现形式。REST一开始便使用已有的HTTP协议(RFC 2616)、URI协议(RFC 3305)来描述其特征，而对如何使用一种编程语言来实现，并没有进行任何描述和规定，甚至应该包含哪些传输类型或者数据格式也没有描述，但通常的实现至少包含XML格式。

具体而言，HTTP协议和URI用于统一接口和定位资源，文本、二进制流、XML和JSON等格式用来作为资源的表述。正如采用已有技术XMLHttpRequest+JavaScript+XML(XML后来几乎被JSON替代)实现Ajax一样，使用HTTP+URI+XML实现REST的好处是让开发者持有这些已知的技术来开发REST的入门门槛较低，关注点更容易放到REST的核心概念和业务逻辑上。

【以HTTP+URI+XML实现的应用并不一定是REST服务，但对于Ajax，这个逆命题是城里的。因为Ajax是一种技术，而REST是一种架构风格。学习和使用REST的关键是掌握这种思想，而不是具体的实现形式。】

## 1.2 解读REST服务
RESTful对应的中文是REST式的，RESTful Web Service的准确翻译应该是REST式的Web服务，我们通常简称为REST服务。RESTful的应用或者Web服务是最常见的两种REST式的项目部署、存在的方式。

### 1.2.1 REST式的Web服务
RESTful Web Service是一种遵守REST风格的Web服务。REST服务是一种ROA(Resource-Oriented Architecture，面向资源的架构)应用。其主要特点是方法信息存在于HTTP协议的方法中(比如GET、PUT)，作用域存在于URI中。例如，在一个获取设备资源列表的GET请求中，方法信息是GET，作用域信息是URI中包含的对设备资源的过滤分页和排序等条件。

### 1.2.2 对比RPC风格
相比Web服务领域广为流行的RPC(Remote Procedure Call Protocol，远程过程调用协议)风格，REST风格更轻量和快速。从方法信息角度看，REST采用标准的HTTP方法，而RPC请求都是HTTP协议的POST方法，其方法信息包含于SOAP协议包或HTTP协议包中，方法名称不具有通用性。从作用域角度看，REST采用URI显式定义作用域，而RPC的这一信息同样包含于协议包中，不能直观呈现。

RPC风格的开发关注于服务器-客户端之间的方法调用，而不关注基于哪个网络层的哪种协议。也就是说，RPC是面向方法调用过程的，相比而言，REST是面向资源状态的。RPC风格的两个代表是XML-RPC和大Web服务。

1. XML-RPC
XML-RPC是一种使用XML格式封装方法调用，并使用HTTP协议作为传送机制的RPC风格的实现。XML-RPC请求方法都是HTTP协议的POST方法，请求和响应的数据格式均为XML。

XML-RPC的数据格式和使用XML作为资源的表述的REST的外观上很相似，但数据的内容则大相径庭。REST格式的XML信息的主体是对一个资源状态的表达，无须包含方法信息，因为其请求的HTTP方法就已经决定了这一点。XML-RPC的请求数据结构额外包含方法调用信息和参数信息。

对于响应信息的内容两者也截然不同。REST式通常会包含响应实体信息，以及HTTP状态码和可选的异常信息，而XML-RPC的返回信息仅仅是对方法调用的响应信息。

XML-RPC作为一种遗留技术，已经被SOAP取代。在Java领域，JAX-RPC标准已经并入JAX-WS2标准。XML-RPC的应用依然存在。

2. 大Web服务
大Web服务(Big Web Service)是Leonard Richardson和Sam Ruby在其所著的《RESTful Web Services》一书中，对基于SOAP+WSDL+UDDI+WS-标准栈等技术实现RPC风格的大型Web服务的统称。事实上，“大Web服务”这一说法也被Java EE 7的布道者在多次演讲中使用。在Java领域，对应的标准主要是JAX-WS 2.0/2.1/2.2 (JSR 224)。相较REST式的Web服务，大Web服务功能更强大，设计更复杂。大Web服务同样是跨平台、跨语言的，对复杂的数据类型的支持也非常好。大Web服务是基于RPC风格的重量设计，因此方法和作用域无法通过直观断定，需要在定义的消息中，而且方法名不是同一和通用的。同时，大Web服务走HTTP协议时，请求都是基于POST方法的。

对比RPC风格的Web服务，REST式的Web服务形式更简单、设计更轻量、实现更快捷。REST无须引入SOAP消息传输层，无须注册服务，也没有客户端stub的概念等。但是，REST式的Web服务并没有像大Web服务那样提供诸如安全策略等全面的标准规范。

大Web服务和REST式的Web服务各有优势，并不是一种替换关系。在实际开发中，两者共存于一个项目中也是一种解决方案。

### 1.2.3 对比MVC风格
MVC风格的出现将模型、视图、控制解耦，其亮点是从前到后的一致性，其结构整洁、逻辑清晰，易于扩展和增强。MVC在Java领域的普遍实现方式是在Web前端使用标签库来对应服务端的模型类实例和控制类实例，标签库和服务端依赖库可以是松散的耦合，比如Spring生态系统，也可以是全栈式的统一体系，比如JSF体系。但无论如何实现，在Web前端的开发过程中，必须时刻考虑页面标签和服务端的映射关系，包括模型类的匹配和转换、数据结构、控制类的输入和输出的参数类型和数量等。

因此，MVC风格偏重于解决服务器端的逻辑分层问题，以及客户端是逻辑分层的延伸问题。MVC的标签库虽然其形态已经和HTML页面融合，但本质上还是Java编写的装饰模式的类实例，对应的是服务器端使用Java编写的模型类或者控制器类，因此MVC很难实现跨语言解耦。而REST风格偏重于统一接口，因此具体实现就可以跨平台和跨语言。REST推动了Web开发的新时代，使用平庸的纯HTML作为客户端，没有服务器端和客户端的耦合。显而易见，使用纯HTML开发的REST客户端和使用Java开发的REST服务器端不存在语言上的耦合。

MVC和REST式并不是互斥的，如Spring的MVC模块已经开始支持REST式的开发。Jersey作为JAX-RS标准的实现，也实现了MVC的功能，请参考相关模块：jersey-mvc、jersey-mvc-freemarker和jersey-mvc-jsp。

## 1.3 解读JAX-RS标准
JAX-RS是Java领域的REST式的Web服务的标准规范，是使用Java完成REST服务的基本约定。

### 1.3.1 JAX-RS2标准
Java领域中的Web Service是指实现SOAP协议的JAX-WS。直到Java EE 6(发布于2008年9月)通过JCP(Java Community Process)组织定义的JSR311，才将REST在Java领域标准化。

JSR311名为The Java API for RESTful Web Service，即JAX-RS，其参考实现是Glassfish项目中的Jersey1.0。伺候，JSR311进行了一次升级(2009年9月)，即JAX-RS1.1。JAX-RS诞生后，时隔5年(2013年5月)发布的Java EE 7包含了JSR339，将JAX-RS升级到JAX-RS2。JAX-RS 2.0在前面版本的基础上增加了很多实用性的功能，比如对REST客户端API的定义，异步REST等，对REST的支持更加完善和强大。

表1-1 JAX-RS标准和Jersey版本信息
| JSR标准 |   JSR名称  | 标准发布时间  |  JSR实现  |
|:-------:|:----------:|:-------------:|:---------:|
| JSR311  | JAX-RS 1.0 | 2008年9月8日  | Jersey1.x |
| JSR311  | JAX-RS 1.1 | 2009年9月17日 | Jersey1.x |
| JSR339  | JAX-RS 2.0 | 2013年5月22日 | Jersey2.x |

### 1.3.2 JAX-RS2目标
要掌握一项技术，先要掌握它背后标准的定义。

JAX-RS2标准(即JSR339)中定义了目标、非目标和元素等内容。首先来看看JAX-RS2的目标。
1. 基于POJO：JAX-RS2的API提供一组注解(annotation)和相关的接口、类，并定义了POJO(Plain Ordinary Java Object)对象的生命周期和作用域。规定使用POJO来公布Web资源。
2. 以HTTP为中心：JAX-RS2采用HTTP协议，并提供清晰的HTTP和统一资源定位(URI)元素来映射相关的API类和注解。JAX-RS2的API不但支持通用的HTTP使用模式，还对WebDAV和Atom等扩展协议提供灵活的而支持。
3. 格式独立性：JAX-RS2对传输数据(HTTP Entity)的类型/格式的支持非常宽泛，允许在标准风格之上使用额外的数据类型。
4. 容器独立性：JAX-RS2的应用可以部署在各种Servlet容器中，比如Tomcat/Jetty，也可以部署在支持JAX-WS的容器中，比如GlassFish。
5. 内置于Java EE：JAX-RS2是Java EE规范的一部分，它定义了在一个Java EE容器内的Web资源类的内部，如何使用Java EE的功能和组件。

【WebDAV(Web-based Distributed Authoring and Versioning，基于Web的分布式创作和版本控制)是IETF组织的RFC2518协议。WebDAV基于并扩展了HTTP1.1，在HTTP标准方法以外添加了一下内容。
* Mkcol：创建集合。
* PropFind/PropPatch：针对资源和集合检索和设置属性。
* Copy/Move：管理命名空间上下文中的集合和资源。
* Lock/Unlock：改写保护，支持文件的版本控制。
针对在REST风格的Web服务中是否应该使用WebDAV，业内的声音并不一致，持反对意见的主要观点是WebDAV带来了非统一的接口，这违背了REST的初衷。】









