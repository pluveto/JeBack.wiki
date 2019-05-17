# Bipubipu Api 是如何运转的?

## 路由原理

我们假定你已经把 Bipubipu Api 部署在了本地, 或者使用了其他方式(如 LiveShare)运行的本 Api.

> **注意** 你会注意到我设置了端口和子目录, 这是为了避免程序员疏忽, 导致最终系统只能跑在80端口或者根目录.
> **注意** 建议你跟着我们一步一步做, 不要光看.

我们访问下面的链接

```
http://127.0.0.1:2330/project/public/auth/nonce
```
将看到如下返回:
![](https://pluvet-1251765364.cos.ap-chengdu.myqcloud.com/IMAGES/20190517091356.png)

来我们看看发生了什么:

访问之后, 服务器通过 Apache 或 Nginx 的重写规则重写为 `http://127.0.0.1:2330/project/public/index.php?r=/auth/nonce`

> 重写规则, 你可以简单地理解为替换, 比如你访问 /abc 重写为 /index.php?q=abc, 就相当于一个替换. 想要了解得更准确, 可以参考[这里](https://blog.csdn.net/HobHunter/article/details/75635407). 我们甚至还可以把请求链接的一部分重写为 GET/POST 参数, 这个特性可以用来编写 RESTFUL API.

在本例中, 我们的重写规则如下:
`/public/.htaccess`
```apache
RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*)$ index.php?r=$1 [QSA,PT,L]
```
> PS: 如果你连接了我们的 Live Share 但是看不到文件夹, 请点击左侧这个图标: ![](https://pluvet-1251765364.cos.ap-chengdu.myqcloud.com/IMAGES/20190517093148.png)
> 如果不知其它人在哪个文件, 可以点 VSCODE 状态栏几个人样子的那个图标.

之后, 这个参数(`r=/auth/nonce`)被转发给 FastRoute, FastRoute 把 `/auth/nonce` 映射为对应的服务(`auth.getNonce'`):
`/config/app.php`
```php
    'FastRoute' => array(
        'routes' => array(
            ['POST', '/', 'site.index'],

            // auth
            ['POST', '/auth', 'auth.index'],
            ['POST', '/auth/nonce', 'auth.getNonce'],
```
这里相当于是一个路由表, 也可以认为这个地址被再次重写. 你会发现数组的0元素都是 POST, 这表示只允许 POST 方法. 浏览器直接访问前面提到的地址默认是以 GET 方式, 因此你刚才访问会出错. 现在我们试试以 POST 方式访问. 由于某些原因, 我们没有完全依照 Restful 的标准使用 POST/GET/DELETE/PUT/PATCH 的组合, 而是规定访问一律以POST调用.

安装[Restlet Client - REST API Testing](https://chrome.google.com/webstore/detail/restlet-client-rest-api-t/aejoelaoggembcahagimdiliamlcdmfm)插件, 创建一个如图所示的请求:

![](https://pluvet-1251765364.cos.ap-chengdu.myqcloud.com/IMAGES/20190517093908.png)

然后发送请求, 滚动到页面下半部分, 可以看到返回结果:

![](https://pluvet-1251765364.cos.ap-chengdu.myqcloud.com/IMAGES/20190517094013.png)

没错, 已经正常返回了

> 这里是的nonce请求属于nonce+ts防止重播攻击策略的一部分, 具体的可以参考 https://blog.csdn.net/koastal/article/details/53456696 等文

>PS: 对于Firefox浏览器, 可以按下`Ctrl-Shift-Q`, 转到 `Firefox -> Developer Tools -> Network Tab`, 点击右上角的小门图标, 可以直接编辑请求并重发

## 返回体的结构

我们先看返回的内容, 可以看到返回体有四个部分(其中debug部分在生产环境不会显示), 返回体的定义在 vendor\phalapi\kernal\src\Response.php

```php
public function getResult()
    {
        $rs = array(
            'ret'   => $this->ret,
            'data'  => is_array($this->data) && empty($this->data) ? (object)$this->data : $this->data, // # 67 优化
            'msg'   => $this->msg,
        );

        if (!empty($this->debug)) {
            $rs['debug'] = $this->debug;
        }

        return $rs;
    }
```
`ret(urn)` 是我们的返回码, `data, msg` 是返回的数据和消息
**注意** 我们约定 除非出错, 否则msg返回为空

> 注: 实际的测试时, 我们不使用这些工具, 因为满足不了我们的需要, 我们使用自动化测试
> ![](https://pluvet-1251765364.cos.ap-chengdu.myqcloud.com/IMAGES/20190517093842.png)

## 三层架构

前面提到, `/auth/nonce` 映射为了 `Auth.getNonce`, 现在, 经过 Phalapi 的一系列处理, 这个请求被提交给 `src\app\Api\Auth.php` 的 `getNonce()` 方法处理. `Auth` 对应 `Api/Auth.php`, `getNonce` 对应其中的 `getNonce()` 方法. 这里就属于API层.

* 就是说整个 Auth.php 文件都是 Api 层的定义吗?
* 是的, 我们不妨转到它的头部, 可以看到 `namespace App\Api;` 命名空间大致相当于这个文件的路径, 可以看到本文件属于 Api 命名空间.

Api 层能让验证(指对用户输入的验证)产生不同流向, 控制业务场景的主流程. 我们以用户登录为例吧:
`src\app\Api\Auth.php`
```php
    public function loginByEmail()
    {
        $domain = new Domain();

        /** ------- email validating ------- */
        // 检查格式
        $this->email = trim($this->email);
        if (!\App\Helper\Validator::checkEmailFormat($this->email)) {
            throw new BadRequestException('邮箱格式错误');
        }
        // 检查可用性(重复)
        if ($domain->isEmailAvailable($this->email)) {
            throw new BadRequestException('邮箱尚未注册');
        }
        // TODO: 登录次数记录, 防止暴力破解. 多次错误之后要求验证码登录.
        /** ------- nonce validating ------- */
        if (!$domain->checkNonce($this->nonce)) {
            throw new BadRequestException('请求随机串错误');
        }
        /** ------- 密码检查 ------- */
        if (!$domain->checkLoginSignByEmailAndNonce($this->email, $this->nonce, $this->sign)) {
            throw new BadRequestException('请求签名错误');
        }

        return array(
            'token' => $domain->setUpTokenByEmail($this->email, $this->nonce)
        );
    }
```
首先给你一个整体概念: 你会发现这里调用了各个检查函数, 这些检查函数都在Domain层, Domain层称为领域业务层, 而Domain操作了Model层, Model层就是直接操作外部数据(比如数据库, 缓存服务器)的层. 每层只能调用其下一层或同级层, 不能跨级调用. Api 则是可认为暴露给用户的, 之间相互隔离, 只能让外部访问, 不能互相调用.

**注意** Api本来还负责登录检测, 权限判断, 但是我为了再降低复杂度, 把这些又抽离了一层, 在那一层直接决定了用户是否能接触到你写的 Api. **也就是说如果你要编写 Api 层, 请不要判断用户是否登录, 有没有权限.**

我们继续谈API层, 一般来说API的代码缩进不会超过三级, 为什么? 不如看上面看邮箱登录的代码, 你会发现, **每次检查到一个不过关的就抛出错误跳出, 最后成功经过检验的请求被允许执行业务操作, 然后返回结果**. 这里的判断只要一层缩进, 加上类和函数的两层缩进, 正好一共三层缩进. 如果超过三级, 则可能是你的代码过于臃肿或者逻辑混乱了.

我们看一个 API 的内部, 其检查的顺序大致和复杂度相同, 比如, 我们先检查格式, 再检查合法性, 这是因为检查格式的性能开销小, 有利于提高性能. 检查格式我们用正则表达式直接验证.












