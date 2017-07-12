Welcome to the ng2-study wiki!

<html>
<head>
<META http-equiv="Content-Type" content="text/html; charset=UTF-8">
<meta content="text/html; charset=utf-8" http-equiv="Content-Type">
<meta content="text/css" http-equiv="Content-Style-Type">
<title>中心主题</title>
</head>
<body>
<h1 align="center" class="root">
<a name="4oi774o656mgpakq7ceq7v2c98">中心主题</a>
</h1>
<div align="center" class="globalOverview">
<img src="%E4%B8%AD%E5%BF%83%E4%B8%BB%E9%A2%98_files/images/%E4%B8%AD%E5%BF%83%E4%B8%BB%E9%A2%98.jpg"></div>
<h2 class="topic">
<a name="2902te09nlpapbeaq1euv13jos">AngularJS2核心知识点：</a>
</h2>
<h3 class="topic">
<a name="7f6526cuogbj5ut9kec0o5vm35">&nbsp;组件 (component)</a>
</h3>
<h3 class="topic">
<a name="384j5ko53oa6u3e3n8rd54vi0h">&nbsp;&nbsp;@Component</a>
</h3>
<h3 class="topic">
<a name="47t0q5ko4rnk7k81i47t6nsn03">&nbsp;模块 (module)</a>
</h3>
<h3 class="topic">
<a name="6bj8jrlal37u7v5draj92ik1dn">&nbsp;&nbsp;定义</a>
</h3>
<h3 class="topic">
<a name="7416t72gniggqmah3ba9cvsrq3">&nbsp;&nbsp;&nbsp;能把应用组织成多个内聚的功能块</a>
</h3>
<h3 class="topic">
<a name="3lo6kpdv6dksh73lthnhirv8v2">&nbsp;&nbsp;&nbsp;带有@NgModule装饰器函数的类，@NgModule接收一个元数据对象，该对象告诉Angular如何编译和运行模块代码</a>
</h3>
<h3 class="topic">
<a name="0rfmgfrnnjoqq3nv41872qqke7">&nbsp;&nbsp;&nbsp;JS模块</a>
</h3>
<h3 class="topic">
<a name="5e8snj657vn3pi065fqdpr1umm">&nbsp;&nbsp;&nbsp;&nbsp;JS模块用来管理一组JS对象，与Angular的模块系统完全不同且完全无关</a>
</h3>
<h3 class="topic">
<a name="66pb2j09usf6at8bt7eha9rks4">&nbsp;&nbsp;&nbsp;&nbsp;API：export/import</a>
</h3>
<h3 class="topic">
<a name="40i982srlr3vgcsmk2ir734dcc">&nbsp;&nbsp;使用</a>
</h3>
<h3 class="topic">
<a name="42968glh1m10ku720bliepc6ch">&nbsp;&nbsp;&nbsp;根模块</a>
</h3>
<h3 class="topic">
<a name="1r67o26ukuokn32vmt5rjmrsli">&nbsp;&nbsp;&nbsp;&nbsp;每个应用都有一个根模块类（习惯上命名为AppModule），通过引导根模块来启动应用</a>
</h3>
<h3 class="topic">
<a href="http://majing.io/questions/642" name="3fbarc33t1bv3jsafp1u6u4fpf">&nbsp;&nbsp;&nbsp;&nbsp;引导：通过引导根模块来启动应用</a>
</h3>
<h3 class="topic">
<a name="7ic6abs7m5v62m1dv8gn1ii0hf">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;通过即时（JiT）编译器动态引导（开发阶段使用）</a>
</h3>
<h3 class="topic">
<a name="5jml8mi5qv4nqls2ulnrh5v93p">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;使用预编译器进行静态引导：可生成更小、启动更快的应用（建议优先，上线使用）</a>
</h3>
<h3 class="topic">
<a name="7skmu36c889iileuh99ducr66i">&nbsp;&nbsp;&nbsp;@NgModule</a>
</h3>
<h3 class="topic">
<a name="7noqpvk7tpvahu5slrd2oujiqp">&nbsp;&nbsp;&nbsp;&nbsp;declarations数组：声明本模块中拥有的视图类（组件、指令和管道）</a>
</h3>
<h3 class="topic">
<a name="3jcqimg087kls7dshdbn0ar50j">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;指令</a>
</h3>
<h3 class="topic">
<a name="7835l2c79jveo0prcs3bg0q7i8">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;组件：拥有模板的指令</a>
</h3>
<h3 class="topic">
<a name="5ol0lnjjg1cm0g42vvm58anbid">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;结构型指令：通过添加和移除DOM元素改变DOM布局的指令</a>
</h3>
<h3 class="topic">
<a name="5nqpckvf4crpg44ofjuimh7sbp">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;属性型指令：改变元素、组件或其它指令的外观和行为的指令</a>
</h3>
<h3 class="topic">
<a name="7dqb11sj44iegq61srre1i3c75">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;管道</a>
</h3>
<h3 class="topic">
<a name="4q9rutkmkkd1e8tcc25gil585p">&nbsp;&nbsp;&nbsp;&nbsp;imports数组：应用特性需要加载的模块</a>
</h3>
<h3 class="topic">
<a name="3pg2n829f0d46e9b7qpb02822b">&nbsp;&nbsp;&nbsp;&nbsp;exports：declarations 的子集，可用于其它模块的组件模板</a>
</h3>
<h3 class="topic">
<a name="29j0b952m922dhuqtlbmndd9h1">&nbsp;&nbsp;&nbsp;&nbsp;providers：服务的创建者，并加入到全局服务列表中，可用于应用任何部分</a>
</h3>
<h3 class="topic">
<a name="48crp54tbno9vbfu32g83h2mj6">&nbsp;&nbsp;&nbsp;&nbsp;bootstrap数组：指定应用的主视图（称为根组件），它是所有其它视图的宿主。只有根模块才能设置bootstrap属性。</a>
</h3>
<h3 class="topic">
<a name="417hkib56f1eusc1k2tlv5nu2o">&nbsp;&nbsp;常用模块</a>
</h3>
<h3 class="topic">
<a name="4992laij6n6rkusqg5vpkmhnrs">&nbsp;&nbsp;&nbsp;BrowserModule</a>
</h3>
<h3 class="topic">
<a name="45u960ls5f428nkefntggos4ls">&nbsp;&nbsp;&nbsp;&nbsp;每个运行在浏览器中的应用都必须导入</a>
</h3>
<h3 class="topic">
<a name="5evitg4c52upic7n9gn25g3dvh">&nbsp;&nbsp;&nbsp;&nbsp;注册了一些关键的应用服务提供商以及通用的指令（如NgIf和NgFor--CommonModule）</a>
</h3>
<h3 class="topic">
<a name="4odglsnjvcufit9l6hmrrab00j">&nbsp;&nbsp;&nbsp;FormsModule：表单管理模块</a>
</h3>
<h3 class="topic">
<a name="3fg0aut62ak6hl3rkkqgk8cusn">&nbsp;&nbsp;&nbsp;RouterModule：路由管理模块</a>
</h3>
<h3 class="topic">
<a name="446gtph4j3m98p8dtu92pkliol">&nbsp;服务 (service)</a>
</h3>
</body>
</html>
