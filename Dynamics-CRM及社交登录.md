一. 说明
---

### 1. Dynamics CRM的登录方式
Dynamics CRM提供了多种认证用户的方式，你可以在这片[文章](https://msdn.microsoft.com/en-us/library/gg328497.aspx)中看到详细的说明。

默认的Dynamics CRM服务器使用`Windows登录`来认证用户，需要繁琐的域配置。作为替代方案，Dynamics CRM允许通过`Claims-Based Authentication`来使用外部认证服务（[详细说明](https://msdn.microsoft.com/en-us/library/gg334502.aspx)），以提供更加安全和灵活的认证方法。

`Claims-Based Authentication`是一种常用的外部认证方案。在这个方案下，参与者被分为三个部分，如下。

![Claims-Based Authentication](https://raw.githubusercontent.com/rapidhere/dynamics-crm-social-login-sts/master/pic/claims-based-authentication.png)

客户(Client)是要被认证的一方，Dynamics CRM（Relaying Party, RP）是认证资料(Claims)的消费方，使用Claims, Dynamics CRM可以获取客户的相关信息，并且以此确定是否让相关用户登录，以及用户登录后的权限。而我们将主要实现认证资料的生产方，也就是Security Token Service(STS)。为了让Dynamics CRM可以相信并使用我们的STS产生的认证资料，双方还必须建立信任关系，这部分在后面会讲到。通常来说，我们不需要自己实现STS，而是使用完整并且详细测试过的，有安全保障的STS(比如官方在文章中推荐的AD FS)，但是AD FS并没有提供社交账号接入的方法，我们只能自己实现一个STS。

需要注意的是，如果没有特别的需求，我们依然推荐你使用AD FS作为STS，不仅仅是因为安全性，而且可以免去**很多麻烦**:)

一个典型的`Claims-Based Authentication`的登录过程也在图中显示，主要有以下三个过程

  1. 客户向RP(在这里就是Dynamics CRM)发起登录请求。
  2. RP本身没有认证用户的能力，于是拒绝这次请求，并且发起一个重定向回复，使得用户的请求被定位到STS上。
  3. STS和用户进行交互，认证用户后将用户的认证资料（可能包括姓名，性别，身份证号等）生成，并且通过某种格式（比如SAML1.1协议）表示出来，返回给RP,RP读取这些资料，将用户登录到自己的系统中。在这个过程中，为了防止认证资料泄露而产生安全漏洞，我们可以使用加密方法来加密这些资料，但是对于Claims-Based Authentication，这不是必须的，我们的代码中也不会涉及到加密这一块。**但是，在生产环境中，请务必加密这些信息，以免发生资料泄露。**

Dynamics CRM的用户系统是基于Active Directory的，任何一个Dynamics CRM在注册前必须事先存在于Active Directory中。Dynamics CRM为了通过Active Directory获取用户信息，必须获取以下基本的认证资料

* User Principal Name(UPN) 以username@domain的方式呈现
* Account Name 以DOMAIN\username的方式呈现
* Primary SID 一个长的以数字和短横线(-)组成的字符串

(Primary SID这个Claim在MSDN提供的文档中不是必须的，但是在实际操作过程中我们发现没有这个信息Dynamics CRM不能正常完成认证，这可能是由于文档过期造成的)

这些信息可以从Active Directory中直接获得，但是需要专门的SDK，这会使得我们的示例变得复杂。在这里，我们使用一个预定义的账号来完成登录的演示，并使用一个变通的方法来完成注册的演示，以避开在代码中与Active Directory交互。

### 二. 实现Security Token Service

可以看出，在`Claims-Based Authentication`的架构下，所有的认证任务被移交到了外部的STS上，这使得我们在遵循协议的情况下，可以为Dynamics CRM接入自己的认证方式，其中就包括社交账号认证。

目前最方便的实现Security Token Service的方式是通过`.NET WIF`组件，而从4.5开始，这个组件被完整地整合到了`.NET 4.5`当中，所以在任何一台安装了`.NET 4.5`环境的机器上，你都可以方便的编写和部署自定义的STS。

STS主要由两部分组成

第一部分是STS的说明，一份`FederationMetadata.xml`,这份说明文件说明了STS的标示信息，以及STS提供的认证资料内容。这些信息中同时包含一份X.509标准的公钥信息，这个信息同STS的标示信息一起，提供RP的信任信息。这份文件的含义和格式在OASIS中有详细的说明，但是一般而言，我们并不需要完全理解。你可以在代码中找到一份示例的说明文件，关于这份文件的详细说明将在[下一部分](https://github.com/rapidhere/dynamics-crm-social-login-sts/wiki/%E4%BB%A3%E7%A0%81%E8%AF%B4%E6%98%8E%E5%8F%8Abuild%5BTODO%5D)提及。

STS的第二部分就是认证的终结点(End Points)，终结点信息在`FederationMetadata.xml`中定义，RP通过这些定义来获取访问`End Points`的途径。

关于通过WIF实现STS请阅读[下一部分](https://github.com/rapidhere/dynamics-crm-social-login-sts/wiki/%E4%BB%A3%E7%A0%81%E8%AF%B4%E6%98%8E%E5%8F%8Abuild%5BTODO%5D)

### 三. 社交登录

目前绝大部分的社交平台都已经支持了OAuth 2.0的认证登录接口，国内的社交平台，像微博，qq，微信等都已经完整地支持了OAuth标准。

如果你不了解OAuth 2.0，你可以通过阅读阮一峰的这篇[Blog](http://www.ruanyifeng.com/blog/2014/05/oauth_2_0.html)来学习。

我们将以github的OAuth作为示例，因为github的开放登录申请配置简单，不需要审核，同时，也是完整的一个流程。

在整合了github后我们的登录过程大致如图。

![Claims-Based Authentication With Github](https://raw.githubusercontent.com/rapidhere/dynamics-crm-social-login-sts/master/pic/claims-based-auth-with-github.png)


  1. 客户向RP(在这里就是Dynamics CRM)发起登录请求。
  2. RP本身没有认证用户的能力，于是拒绝这次请求，并且发起一个重定向回复，使得用户的请求被定位到STS上。
  3. STS为了确认用户身份，需要用户的Github信息，因此STS重定向用户到Github。Github服务器发现用户没有登录Github，于是引导用户登录并且确认授权信息。在用户正常登录并且授权STS（在Github上表现为一个Application，请参考[部署](https://github.com/msopentechcn/dynamics-crm-social-login-sts/wiki/%E9%83%A8%E7%BD%B2%E5%8F%8A%E7%A4%BA%E4%BE%8B%E6%BC%94%E7%A4%BA)章节）。
  4. 在用户正确登录并且授权之后，Github生成一个短时限的code，并将code写入重定向url中，然后重定向用户返回STS。
  5. STS利用code，同Github交换获得长时限的`Access Token`，这是一个长时限的标示，利用这个标示STS将有能力获得用户在Github上授权STS可以访问的信息。STS利用`Access Token`从Github上获取到用户的`Open ID`，这个ID是用户在Github上的唯一标示。获取了ID之后，STS在自己维护的一张表中查找ID对应的UPN,Primary SID,Name等认证资料。如果没有找到，用户不属于Dynamics CRM，不能继续登录。否则，进入下一步。
  6. STS将查找到的认证资料按照`SAML 1.1`协议生成`Claims`，并且返回给RP。RP确认资料及其合法性后，登录用户到Dynamics CRM。

至此，我们利用Github的OAuth确认了用户身份，并将其登录到Dynamics CRM上。可以看到两个关键点，首先是整个过程中,Github和Dynamics CRM双方互不可见。其次，从Github账号到Dynamics CRM账号的绑定关系，需要我们自己在STS上维护。