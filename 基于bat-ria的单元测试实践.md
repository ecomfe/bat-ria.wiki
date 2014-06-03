本文档旨在分享在基于bat-ria的业务端开发的MVC项目中利用edp-test工具进行单元测试实践的经验和感想。单元测试需要有一定的时间和经验积累，不排除有一些不对的地方，因此本文档会不定时更新，也欢迎大家提出自己的见解，使之成为组内在项目中实践单元测试的统一的方法论。

## 为什么要单元测试

相信单元测试这个词大家都不会陌生，包括和单元测试相关的各种词汇，比如`TDD`，`BDD`，`Jasmine`，`Qunit`等。但是真正在做的人却很少，总结了一下可能有以下几个原因：

* 没搞过，不知道怎么搞
* 项目排期紧张，没时间
* web前端搞单元测试不那么容易
* 没有相关工具，或者工具太多不知道用哪个，也不知道孰好孰坏
* 我的代码没问题，通过自测和联调，完全不需要什么单测
* ...

相信大家都或多或少会有上面列举的一些感受，有些问题确实是客观存在的，但是相比于单测让我们付出的时间和努力，她给你带来的好处远大于她的实施成本。本文档也是想让大家明白单测是有价值的，等到你负责的项目日趋复杂，当你要重构或者有新人加入的时候，你会发现你之前的投资是值得的。

我们来分析一下我们现在还没怎么做单测的原因，我觉得有以下几点可以说服我们可以开始了，这些困难都不算什么。

* 这是本文的目的
* 两方面，1.提高单测的开发效率。2.在排期中加入这个时间
* 用户界面的自动化测试确实不好做，那我们先做UI无关的，ER3.0的设计使这个成为可能
* edp-test 很好很强大
* 自测和联调其实是一种集成测试，不是单测..

这样看来，你是不是能说服自己开始为你的项目实施单测呢，那好，我们马上开始。

## 基于bat-ria项目的单元测试框架

单元测试一般都是基于框架来实施，这样会大大降低我们做单测的门槛。我们采用edp-test工具作为我们的测试框架。如何搭建测试环境这里就不展开了，这里是[传送门](https://github.com/ecomfe/edp/wiki/Test)。

edp-test是基于jasmine的测试框架，这里是[jasmine](http://www.cnblogs.com/frostbelt/archive/2012/08/03/2622302.html)的相关介绍。

## 在项目中实践

工具已经就绪，接下来我们就可以开始在项目中开展单元测试了。不过可能你马上就会有疑惑，到底应该怎么做呢，我是先写测试还是先写实现呢？
按照`TDD`的理论是先写测试，再写实现。这里有一篇简要介绍[`TDD`](http://www.cnblogs.com/Joseph/articles/1888263.html)的文章，大家可以参考。
但是本人不推荐实践`TDD`,有几个原因。

* 个人感觉需要有一定的单测经验后再尝试实践`TDD`更好些，否则可能会无所适从
* `TDD`如果需要实施的好，首先需要有一个良好的设计，如果没有一个良好的设计甚至根本没有设计，那实施起来会非常痛苦，甚至起反作用

本人是比较推崇`TDD`的理念的，因为现在大家在做项目的时候或多或少的会有“过度设计”的现象，`TDD`的实施会完全避免这个问题，保证每一行实现都是“需要的”，并且也能很好的推动前期的项目架构设计。因为`TDD`就意味着在项目代码实现之前，接口都已经完全订好了。但是现在据我说知组内外好像还没有实践过，因此实施起来的风险比较大，希望等以后单测实施一段时间后，会尝试实践下`TDD`，或者如果有同学已经实践过，也欢迎补充此文档。

接下来介绍的图腾2.0阿凡达的单测实践，是在项目已经实现后补充的单测。希望能够抛砖引玉，一起讨论下在项目中如何更好的开展单测，并使他真正能起到作用，而不是一个形式。

## 图腾2.0商业阿凡达的单测实践

由于项目是基于bat-ria的，因此业务代码基本上一系列的`*Action.js`,`*Model.js`,`*View.js`的集合。考虑到`*View.js`的单测比较难实现，因此现阶段没有对该模块进行测试，这样我们有理由对业务代码所有的`*Action.js`,`*Model.js`模块进行单测100%覆盖率的。接下来分开介绍这两种模块如何测试。

### *Model.js的测试

业务`*Model.js`模块基本上是从`bat-ria`的`ListModel`和`FormModel`这2个类继承而来，因此测试用例里都会有一个验证是否是从这2个基类继承而来的断言，下面是一个例子

![](http://ecma.bdimg.com/adtest/ea1a938194b93705f958a6cfdde4db89.jpg)

ListModel有个重要的逻辑是每个继承于该模块的子模块的构造函数都要指定她的数据源，比如

![](http://ecma.bdimg.com/adtest/e075c1fee808bb97c03240afd862dec6.png)

接下来我们自然而然的想到测试这个逻辑，实例化这个模块，然后调用该模块的`load`方法，然后验证数据是不是我们期望的。但是当我们写完spec执行之后会发现这是行不通的，原因是`this.listRequester = api.avatarMaterialList;`这段代码中的`api.avatarMaterialList`的值是字符串，那这是为什么呢？原因是这个值的转化是在`bat-ria/main`模块的`initApiConfig`方法中完成的，而我们的单测代码是没有执行这个方法的。所以我们必须要引入“桩”。

“桩”是什么？简单来讲“桩”就是一个方法的`mock`，是带有预先编制好的行为的测试替身。不论输入参数是什么，它们可能都返回特定的值，或者抛出异常。由于桩被用来代替真实的对象和函数，所以它们也可以用来避免造成不便的接口。

因此引入桩之后的测试用例是这样的：

![](http://ecma.bdimg.com/adtest/38b1b799b06e7d6cffd30921d604e997.png)

这样我们就可以顺利的进行断言了。如果该模块里有对数据的整理操作，比如format什么的，那就能很轻松的写出断言。

顺便说一句，其实这是异步操作(ER3.0的Action和Model都是基于Promise的)，因此测试用例是要用jasmine的异步写法的，但是这样写起来比较麻烦，所以我们为了简单，在单测的时候会把ER框架调节到同步模式，这样我们就可以不用异步的写断言了。
具体的话是在一个测试环境初始化的模块`test/prepareSpec`里实现的，地位类似于`bat-ria/main`，负责一些测试环境的配置，这个最后会展开。

这样的验证策略是不是已经完备了呢？还不全，因为我们还没有验证发送的参数是否正确。因此第三个测试用例是这样的：

![](http://ecma.bdimg.com/adtest/56da2a21d73d3311edcb287239df9f51.png)

这3个基本上是每个`*Model.js`的需要有的测试用例，基本上能够覆盖大部分情况了。
继承`FormModel`模块的`*Model.js`基本类似。

### *Action.js的测试

按照`ER3.0`的设计，`*Action`模块的职能是负责监视`*Model`和`*View`的变化，继而执行相应变化的逻辑。由于这个原因，`*Action`的单测逻辑大部分都是一些事件的监听、派发、调用`*Model`和`*View`相应api这些操作。

下面以在某个业务端的一个编辑业务实体的一个action为例来说明

和之前`*Model`一样，第一个单测还是断言是不是该实例是不是从`bat-ria`继承而来

![](http://ecma.bdimg.com/adtest/78bba7bde5098b36bf268704d5a213dc.png)

这里顺便说一下`beforeEach`和`afterEach`，这个在`xUnit`里叫做`setUp`(设置)和`tearDown`(拆除)，顾名思义，一般我们会在`beforeEach`里会为那些特定的case准备好环境，而在`afterEach`里会对之前的环境做清理工作，这样可以使每个单测都独立于其他单测，互不干扰，保证了测试结果的正确性。

如图上，该测试集的设置逻辑是实例化一个`*Action`实例，并调用它的`enter`方法开始它的生命周期，这样我们就可以写出想要的测试代码了。而在拆除阶段的逻辑是释放了该实例的内存，这样就保证了测试之间的实例都是互不干扰的。但实际上设置阶段的工作还不只这些，我把一些常规化的逻辑移到了之前提到过的`test/prepareSpec`里了，这个最后会讲。

接下来是`*Action`的核心方法`initBehavior`的测试了。业务代码一般都会覆盖该方法从而实现自己的业务逻辑。基于`*Action`的职能，它负责`*Model`和`*View`的事件监听和相应的逻辑调用，因此我们的思路就是手动触发`*Model`和`*View`的相关事件，然后检查`*Action`监听这些事件后相应的逻辑有没有执行，执行的次数是否正确，以及参数是否正确。下图是该模块的`initBehavior`的测试代码：

![](http://ecma.bdimg.com/adtest/77a83d810489ce92280b76ad3e34ca25.png)

这里解释下`spyOn`这个api，顾名思义，它的作用就像是一个间谍打入了这个方法的内部，从而为我们提供“情报”。在底层，其实是jasmine会修改我们的方法，在方法内部植入计数等一些逻辑，从而满足我们比较输入参数，输出结果，以及计算代码覆盖率等需求。这个在edp-test启动之后，打开那个测试站点页面，点击`debug`按钮都能看到。

接下来的事情就简单了，我们可以根据源代码的逻辑，执行一些断言，比如方法调用与否，调用次数，输入参数等。至于被调用的方法是否正确，我们不用关心，因为这是其他模块应该做的(但是目前为止还没有针对`*View`的方法做测试)。

这样，大部分`*Action`模块都可以这么来做，所以这样看来，业务模块的`*Model`和`*Action`模块执行单测是可行的。至于`*View`模块的单测，本文没有涉及，如果有同学有兴趣或者想法，欢迎补充。

最后说明一下之前几次提到过的`test/prepareSpec`模块，它相当于是一个基于`bat-ria`的单测入口文件，其中大致包含以下几个工作：

* 自定义断言
* 给待测试`*Action`模块设置近似于真实ER环境的环境
* 把环境设置到同步的环境，方便写单测`spec`
* 一些数据桩
* ...

    :::javascript
    define(function (require) {
    beforeEach(function () {
        //自定义断言
        this.addMatchers({
            toBeLager: function (num) {
                return this.actual > num;
            },
            //一个对象是另一个对象的子集
            toBeContain: function (obj) {
                var flag = true;
                for (var p in obj) {
                    if (obj[p] !== this.actual[p]) {
                        return false;
                    }
                }
                return flag;
            }
        });

        //因为不是正常的er环境，需要覆盖一些实现
        var Model = require('er/Model');
        var Observable = require('er/Observable');
        var Action = require('er/Action');
        var BatRiaListModel = require('bat-ria/mvc/ListModel');
        var Deferred = require('er/Deferred');
        var api = require('common/config').api;

        Deferred.prototype.syncModeEnabled = true;//让ER运行在同步模式下，方便写断言

        Action.prototype.createModel = function () {
            return new Model();
        }
        Action.prototype.createView = function () {
            var view = new Observable();
            //mock view的方法
            view.render = function () {};
            view.get = function () {};
            view.afterUpload = function () {};
            view.showDlg = function () {};
            view.refreshList = function () {};
            view.renderTabAction = function () {};
            return view;
        }

        //业务数据请求mock
        spyOn(api, 'avatarKeywordPackSearch').andCallFake(function () {
            return Deferred.resolved({
                "success" : true,
                "message" : 'avatarKeywordPackSearch',
                "result": {}
            });
        });
        spyOn(api, 'avatarKeywordPackList').andCallFake(function () {
            return Deferred.resolved({
                "pageNo" : 1,
                "pageSize" : 10,
                "orderBy" : 'id',
                "order" : 'desc',
                "totalCount" : 100,
                "result" : [
                    {
                        "title": "奔驰E200", //关键词+查询编号
                        "enableDownload": "true" //是否可以下载
                    }
                ]
            });
        });
        spyOn(api, 'avatarPromotionUpdate').andCallFake(function () {
            return Deferred.resolved({
                "success" : true,
                "message" : 'avatarPromotionUpdate',
                "result" : {}
            });
        });
        spyOn(api, 'avatarPromotionCreate').andCallFake(function () {
            return Deferred.resolved({
                "success" : true,
                "message" : 'avatarPromotionCreate',
                "result" : {}
            });
        });
    });

    });