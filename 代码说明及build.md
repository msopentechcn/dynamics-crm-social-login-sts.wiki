环境依赖
--

#### 构建依赖

* VS 2015
* .NET 4.5

#### 运行时依赖

* .NET 4.5
* IIS 7

如何运行
--

在安装了VS 2015（及以上版本）的计算机上，打开`mysts.sln`，之后build，VS将会自动寻找所需要的依赖。

单独地运行这个示例是没有意义的，但是你依然可以通过修改部分代码和配置来让其在本地成功运行。修改和配置部分将在本章说明，而如何运行这个demo将会在[部署](https://github.com/msopentechcn/dynamics-crm-social-login-sts/wiki/%E9%83%A8%E7%BD%B2%E5%8F%8A%E7%A4%BA%E4%BE%8B%E6%BC%94%E7%A4%BA)章节详细说明。

代码说明
--

所有的代码都在`mysts`目录下

这个工程直接修改于默认生成的`.NET 4.5 MVC`项目，并且删去了多余的部分。接下来的说明假设你对`.NET 4.5 MVC`已经有基本的了解，如果没有，你可以在MSDN和其他网站上阅读相关的文章，它很容易上手:)。

好消息是这个示例只使用了`.NET MVC`非常基本的功能，你只需要对其有基本的了解就可以正常理解代码的功能。接下来，除了我们说明的文件，其他的文件基本都由VS自动生成，并且和我们的议题关系不大。

### 代码结构

* `mysts/Controllers` 包含STS的控制逻辑部分，目前我们只有一个`Home`部分
* `mysts/Views` 几个基本的页面
* `mysts/FederationMetadata` 包含`FederationMetadata.xml`，即上一节提及的STS的说明文件
* `mysts/AccountHelper.cs` 一个简单的管理Github账号到Dynamics CRM账号对应关系的工具类
* `mysts/Constants.cs` 一些常量，为了正确运行，你可能需要修改其中一部分内容
* `mysts/CustomSecurityTokenService.cs` 一个自定义的STS
* `mysts/Utility.cs` 一些辅助工具

### FederationMetadata.xml

这个文件被置于`mysts/FederationMetadata/2007-06/FederationMetadata.xml`，并且被设置为通过静态URL访问。这个文件说明了STS将会如何工作，其中包含以下重要信息:

#### [Line 2](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/FederationMetadata/2007-06/FederationMetadata.xml#L2)
```xml
<EntityDescriptor ID="_70a250d5-e3e1-494a-a392-7ed1736f3180" entityID="sts.crm-test.chinacloudapp.cn" xmlns="urn:oasis:names:tc:SAML:2.0:metadata">
```

entityID定义了STS的名称，也被称作`Issuer Name`。这个名称会被RP(Dynamics CRM)注册到信任的STS中，作为识别发送给RP的Claims是否受信的凭证之一。注意这个ID要与`Constants.cs`中的[`IssuerName`](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Constants.cs#L16)保持一致。


#### [Line 7-9](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/FederationMetadata/2007-06/FederationMetadata.xml#L7-L9)
```xml
<X509Data> 
    <X509Certificate>MIIDTjCCAjagAwIBAgIQbhOHatgodKdFu4MT44hX+TANBgkqhkiG9w0BAQUFADAmMSQwIgYDVQQDDBsqLmNybS10ZXN0LmNoaW5hY2xvdWRhcHAuY24wHhcNMTYwMjE0MDMzMDIzWhcNMTcwMjE0MDM1MDIzWjAmMSQwIgYDVQQDDBsqLmNybS10ZXN0LmNoaW5hY2xvdWRhcHAuY24wggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCTiqPWioihFYNFJG//OtNgC4GMOupiWLnh2ve9PG1dgicYtDHVYqId26PLma6qRKtPT/4fprE10OE/1ypRD8q65YRyHrywR4TCZAz85zGehhGqX+Ind+g2MDpPT9tb8Oyp6BdtReimPJZTEL7IdClJ0ARS3f/tnomRqAvyapVzL6tqmxYZzohZyjzgH7n/VnegeAJ5baYuTfLGG9mZz+AXDkikeG/N25ECfWlHIigz8/BoBIRMNJoqq4njJxP4DOn8shIH3nOoLC+81aN0/W1kKIt5WJQ1av3dwyTp8GTw7Ckx98CedLgGCrb1oXRpLUHusKRwPY+Y+2fFol6GClihAgMBAAGjeDB2MA4GA1UdDwEB/wQEAwIFoDAdBgNVHSUEFjAUBggrBgEFBQcDAgYIKwYBBQUHAwEwJgYDVR0RBB8wHYIbKi5jcm0tdGVzdC5jaGluYWNsb3VkYXBwLmNuMB0GA1UdDgQWBBTD2A3LIfCSr1zOG1654ulHFI4D1jANBgkqhkiG9w0BAQUFAAOCAQEAMilF/lF4ZXf4lI7PkOG/pMXlK3VmlMkQ/vWw4I+8nQt6SNP2DOkLxM8J5aD5psgBhbbGBAFvZI3oSn3AGquZnrWU8LGxG4nU4FRn5/eToVD86FFc5Rfz6v1OhuMidw7Ouk49gI3oVKn4jTS+VN/ADLnG6aAl/ldzzAckXuHaWgxGhLJCULFhHDcqB+YZ/V+L7yThYGove8gKgkpQOQHlezGSbHb/X1zkLdZTEt653JYo6HnGDrZRzVEuPsBe9SW0a7ymnq1dzM+OneBNVEBXlUGFPLilua6c5vkABDCi1ZFTPtLnJcWka8OCnrMaX7pqafjA3uGwmdDGeH2caxBfKQ==</X509Certificate>
</X509Data>
```
STS使用的公钥，这个公钥可以从上下文获知，用于对生成的SAML进行签名，这也是验证Claims合法性的一部分。这个公钥要和你用于签名的[证书](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Constants.cs#L19)保持一致

#### [Line 15-28](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/FederationMetadata/2007-06/FederationMetadata.xml#L15-L28)

这部分说明了STS提供了哪些Claims，对于Dyamics CRM，我们只需要UPN,Primary SID和Name

#### [Line 29-37](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/FederationMetadata/2007-06/FederationMetadata.xml#L29-L37)

定义了Dynamics CRM将会在这些`EndPoints`寻找进行`Claims-Based Authentication`的入口。

### 各页面说明

#### `/federationmetadata/2007-06/federationmetadata.xml`
获取`FederationMetadata.xml`

#### `/`,`/Home/Index`

* [Controller](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Controllers/HomeController.cs#L13-L23)

认证的入口点，同`FederationMetadata.xml`中的`EndPoints`配置相同。DynamicsCRM在发现用户没有登录后，会重定向到这个URL上面。而这之后STS将会引导用户到Github授权。

#### `/Home/GetAccessToken`
* [Controller](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Controllers/HomeController.cs#L25-L55)

在用户登录Github并且授权之后，Github将会携带code重定向到这个url上。这个页面将会拉取用户的`Access Token`，并且利用其验证`Open ID`，生成SAML 1.1协议下的Claims

#### `/Home/GeneratingBindingUrl`
* [Controller](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Controllers/HomeController.cs#L57-L60)
* [View](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Views/Home/GenerateBindingUrl.cshtml)

这部分用于注册用户。管理员登录这个页面后，将在Dynamics CRM中新添加的用户的信息输入表单，并且生成URL,发送给用户，用户将会完成剩下的绑定Github账号的工作。关于这部分信息请阅读[部署](https://github.com/msopentechcn/dynamics-crm-social-login-sts/wiki/%E9%83%A8%E7%BD%B2%E5%8F%8A%E7%A4%BA%E4%BE%8B%E6%BC%94%E7%A4%BA)章节

#### `/Home/Binding`
* [Controller](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Controllers/HomeController.cs#L62-L72)

这部分用于注册用户。这个URL由管理员生成并发送给用户，用户点开这个URL后将会引导用户登录Github以获得`Open ID`,然后将会重定向到`/Home/DoBinding`URL上。关于这部分信息请阅读[部署](https://github.com/msopentechcn/dynamics-crm-social-login-sts/wiki/%E9%83%A8%E7%BD%B2%E5%8F%8A%E7%A4%BA%E4%BE%8B%E6%BC%94%E7%A4%BA)章节

#### `/Home/DoBinding`
* [Controller](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Controllers/HomeController.cs#L74-L92)
* [View](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Views/Home/DoBinding.cshtml)

这部分用于注册用户。这一步完成最后的账号绑定，并且提示用户绑定完成。关于这部分信息请阅读[部署](https://github.com/msopentechcn/dynamics-crm-social-login-sts/wiki/%E9%83%A8%E7%BD%B2%E5%8F%8A%E7%A4%BA%E4%BE%8B%E6%BC%94%E7%A4%BA)章节

### 利用.NET 4.5自定义STS

阅读[`GetAccessToken`](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/Controllers/HomeController.cs#L25-L55)的代码可以发现，生成Claims的工作实际被委托于`FederatedPassiveSecurityTokenServiceOperations.ProcessSignInRequest`函数完成，而这个函数实际利用一个自定义的`SecurityTokenService`类的实例完成。在我们的代码中，这个类实际为[`CustomSecurityTokenService`](https://github.com/msopentechcn/dynamics-crm-social-login-sts/blob/master/mysts/CustomSecurityTokenService.cs)

这也是.NET 4.5实现自定义STS的方法。`CustomSecurityTokenService`继承自.NET的`SecurityTokenService`类，并且实现其`GetScope`和`GetOutputClaimsIdentity`方法。这部分内容实际是`WIF`组件提供的功能，关于这部分的详细说明请阅读MSDN上的[相关专题](https://msdn.microsoft.com/en-us/library/hh377151(v=vs.110).aspx)

### 其他说明

#### 预定义账号

我们的示例中内置一个预定义账号，对应于Dynamics CRM中的部署管理员账号。部署管理员账号在Dynamics CRM完成安装后由其自动创建，作为系统管理员。而我们的STS同样需要一个管理员角色，这就是这个预定义账号的作用。你可以在`Constants.cs`中修改这个预定义账号的相关信息。

#### Github Application

为了使用Github的OAuth功能，我们必须在Github上创建一个Application。这部分信息同样定义于`Constants.cs`中，你可以修改以对应自己的需求。关于Github的OAuth功能，请阅读相关[文档](https://developer.github.com/v3/oauth/)

#### Account Helper

这个类被实现为单件，并且会自动加载预定义账号。这个类没有做数据持久化，所有的信息记录于内存中，这意味着重启STS会导致所有的注册信息丢失（当然，除了预定义账号）

#### Utility

包含一些辅助工具，通过简单的阅读应该不难理解这些函数的作用。