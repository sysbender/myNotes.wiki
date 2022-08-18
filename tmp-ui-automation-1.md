Windows Powershell进阶(52) UI Automation
Original 超速蜗牛 [SpecialPowershell](javascript:void(0);) 2019-07-17 14:48
本文代码截图过多,建议电脑上看,先拉到文章最后,把相关文件下下来.

最近事情太多了,又鸽了一个月o(￣︶￣)o
另外有想来上海找工作的小伙伴,可以联系下我,我们组最近在招人. 外企RPA support/infrastructure/develop岗位,详细私聊.

背景
那今天讲下UI Automation. 这个主要是微软的技术(文末链接UI Automation),用的也是在微软的操作系统上,平时用的场合还真不是太多(主要针对WIN32,WinForm,WPF这3类UI界面,像网易云音乐,QQ这种界面的就不能支持了). 我是工作中有成百上千台机器需要自动登录一个软件,这个软件只能通过图形化界面输入各种value来登录(下面这样的). 结合自己摸索的经验和网上查到的资料,最终总结在今天这篇文章里. 可能有些地方讲的不是太全面或者疏漏之处,还请见谅. 大家也可以自己看下能不能应用到自己的工作生活中.

Microsoft UI Automation is an accessibility framework that enables Windows applications to provide and consume programmatic information about user interfaces (UIs). It provides programmatic access to most UI elements on the desktop. It enables assistive technology products, such as screen readers, to provide information about the UI to end users and to manipulate the UI by means other than standard input. UI Automation also allows automated test scripts to interact with the UI.

Image

我最初找了一圈资料,但是都没有很好的,不是C#就是C++的,都没有powershell的.后来终于在gist上面找到了一个完整的powershell的演示脚本(文末链接uia-sample),于是就照着一行一行把代码分析下来,最终是一个完整的Module,我会上传到码云上.

对了这里提一句,国内貌似把gist给墙了,我在家访问uia-sample的时候是打不开的,网上找了下面解决办法可以了,大家照着做应该就行了(我不是mac所以不清楚mac下怎么改的), 还不行的话我也会把源文件uia-sample.ps1copy一份到我的码云里面.

windows下管理员权限 打开C:\Windows\System32\drivers\etc\hosts文件
编辑器打开，在最后行添加192.30.253.118 gist.github.com
保存,然后重新在浏览器访问。

分析
使用微软的UI Automation, 我们需要先加载下面的2个组件

[void][System.Reflection.Assembly]::LoadWithPartialName("UIAutomationClient")
[void][System.Reflection.Assembly]::LoadWithPartialName("UIAutomationTypes")
UIAutomationClient主要是让我们能够通过API访问到需要操作的UI界面的程序.而UIAutomationTypes主要是让我们能够操作程序里面的各个元素(比如window,button,textbox..),事件,pattern等等.

gist那篇文章里面还加载了另外2个组件,我测试下来其实是不需要的,当然你都加载进来也没影响.

[void][System.Reflection.Assembly]::LoadWithPartialName("UIAutomationProvider")
[void][System.Reflection.Assembly]::LoadWithPartialName("UIAutomationClientsideProviders")
我自己写了一个简单的WinForm(UIAutomationTest.exe)用来测试,接下来的讲解都是基于这个程序.

获取程序主元素
我们人去找一个程序的时候,一般都是从任务栏或者桌面去找,那么相应的自动化寻找也是desktop作为根目录上开始找. 有过使用Process Explorer小伙伴应该晓得,所有我们登录电脑打开的程序都是explorer.exe的子进程.

Image

获取当前用户桌面根目录元素代码如下

[Windows.Automation.AutomationElement]::RootElement
Gets the root AutomationElement for the current desktop.

从这里解释我们要能够看出来,你用A用户运行的程序,当尝试UI自动化时,最好也要用A用户去执行脚本.

这里的Windows.Automation.AutomationElement就是类似上图中的那个tree中的任一元素,然后上面那行代码我们定位到RootElement(详细使用见文末AutomationElement Class链接).

An AutomationElement corresponds to a piece of user interface (UI), regardless of underlying implementation (such as Windows Presentation Foundation (WPF) or Win32).

接下来我们从RootElement试着找到我们要自动化的程序. AutomationElement提供了2个搜索的方法

FindAll(TreeScope, Condition) Returns all AutomationElement objects that satisfy the specified condition.

FindFirst(TreeScope, Condition) Returns the first child or descendant element that matches the specified condition.

这里我们使用第二个方法FindFirst,他们的2个参数都一样,第一个TreeScope是你要怎么去找,比如找当前元素的后面还是前面的,是同级的还是子元素等等,详细见下图.

Image

微软这边已经建议使用Children了,那我们就用这个吧.

[Windows.Automation.AutomationElement]::RootElement.FindFirst([Windows.Automation.TreeScope]::Children,$condition)
When searching from the root element, be sure to specify Children in the scope of the search, not Descendants. A search through the entire subtree of the desktop could iterate through thousands of items and lead to a stack overflow.

第二个参数Condition是我们要找的元素应该符合的条件,其实就是一个filter.

Image

一共有4种condition可以使用,我这篇里主要用的是AndCondition和PropertyCondition.

AndCondition — Two or more subconditions all be true

NotCondition — The condition to negate.

OrCondition — Two or more conditions, any one of which may be true for a match.

PropertyCondition — Represents a Condition that tests whether a property has a specified value.

那么在获取我们主程序窗口时,我们使用PropertyCondition(AutomationProperty, Object)和进程ID作为唯一条件来查找.

2个参数分别是要查询的属性和属性值.

Image

$condition = [Windows.Automation.PropertyCondition]::new([Windows.Automation.AutomationElement]::ProcessIdProperty, $process_id)
这里的进程ID我们作为参数传进来,或者进程名字作为参数传进来,然后我们处理下.最终我自己写了一个如下完整的获取进程主窗口的函数.

Function Get-UIWindow(){
    [CmdletBinding(DefaultParameterSetName='PSName')]param(
        [Parameter(Mandatory=$True,    Position=0,ParameterSetName='PSName')]
        [string]$process_name,
        [Parameter(Mandatory=$True,Position=0,ParameterSetName='PSID')]
        [int]$process_id,
        [string]$process_title,
        [string]$log_file
    )
    If( $pscmdlet.ParameterSetName -eq "PSName" ){
        If( ($process=ps $process_name -ea 4) ){
            If($process.count -gt 1 ){
                If( [string]::IsNullOrWhiteSpace($process_title ) ){
                    throw "Thera are more than one `"$process_name`" process, but process title has not been provided!"
                }
                $process_id=($process|?{$_.MainWindowTitle -imatch $process_title}|select -first 1).id
            }else{
                $process_id = $process.id
            }
        }Else{
            throw "Not found process with name : $process_name"
        }
    }
    if(!(ps -id $process_id -ea 4)){
        throw "Not found process with ID : $process_id"
    }
    Try{
        return `
        [Windows.Automation.AutomationElement]::RootElement.FindFirst(
            [Windows.Automation.TreeScope]::Children,
            ([Windows.Automation.PropertyCondition]::new(
                    [Windows.Automation.AutomationElement]::ProcessIdProperty,
                    $process_id
                )
            )
        )
    }Catch{
        throw $_
    }Finally{}
}
测试一下,可以获取到,没问题!
Image

获取子元素
其实在指定程序里面获取子元素和上面从根目录找到程序主窗口一样,都是给定一个搜索的起始点,然后提供对应搜索的condition.

由于不同开发人员的习惯,每个控件属性可能会有缺失,比如有的没有名字,有的没有ID等等.所以这里我们使用AndCondition来作为搜索过滤器.由于控件的类型(ControlType)是固定的(只能是button,combobox,textbox等中的一个),因此我自己写的函数里面是再加入另一个condition,一共2个condition作为搜索条件.

第一个ControlType的PropertyCondition:

$control_type_pro = [Windows.Automation.PropertyCondition]::new([Windows.Automation.AutomationElement]::ControlTypeProperty, [System.Windows.Automation.ControlType]::$control_type)
第二个condition,默认使用ID作为搜索条件.

$2nd_cond = [Windows.Automation.PropertyCondition]::new([Windows.Automation.AutomationElement]::$2nd_cond, $ui_value)
其中$2nd_cond可以是name,class,id中的一种属性,$ui_value为属性值. 我们将这些需要的变量作为参数传给函数($au_element为搜索的起始元素,可以是程序的主窗口,也可以是别的子元素)

Function Get-UIElement(){
    [CmdletBinding()]param(
        [Parameter(Mandatory=$True,ValueFromPipeline=$true)]
        [Windows.Automation.AutomationElement]$au_element,
        [Parameter(Mandatory=$True)]
        [string]$control_type,
        [Parameter(Mandatory=$True)]
        [string]$ui_value,
        [string]$log_file,
        [switch]$CheckClass,
        [switch]$CheckName
    )
    Try{
        $control_type_pro = [Windows.Automation.PropertyCondition]::new([Windows.Automation.AutomationElement]::ControlTypeProperty, [System.Windows.Automation.ControlType]::$control_type)
        If( $CheckClass ){
            $2nd_cond = "ClassNameProperty"
        }ElseIf($CheckName){
            $2nd_cond = "NameProperty"
        }Else{
            $2nd_cond = "AutomationIdProperty"
        }
        $2nd_cond = [Windows.Automation.PropertyCondition]::new([Windows.Automation.AutomationElement]::$2nd_cond, $ui_value)
        return $au_element.FindAll([Windows.Automation.TreeScope]::Descendants, (New-Object Windows.Automation.AndCondition($control_type_pro, $2nd_cond)))
    }Catch{
        If( [string]::IsNullOrWhiteSpace($log_file ) ){
            $_
        }Else{
            Write-Log Error $_.Exception.Message $log_file
        }
    }
}
当我们需要操作程序里面的各个子元素时,我们往往需要知道这些控件的名字,ID,类名.但是这些要如何获取呢?

我这里推荐2个软件,一个微软自带的inspect.exe,如果你装了VS的话,那你电脑上已经有了,一般就在C:\Program Files (x86)\Windows Kits\10\bin\10.0.17763.0\x64类似的文件夹下(你可以用everything或者listary搜下),没有的话,我会一并上传到码云上,用起来就像下面这样.

Image

另一个叫做UIAutomationSpy,我已经忘了从哪下载的了,用起来下面这样. 点击start,鼠标移动到需要操作的控件上,待程序获取到相应的属性后,点击stop停止获取.

Image

简单测试下获取user input box,没有问题:

PS C:\Users\SPPS> $uiatest  =Get-UIWindow -process_id 3788 # 程序主窗口控件
(Get-UIElement $uiatest "Edit" "UserBox").Current|fl * # 必须是Edit控件, 而且ID是UserBox

ControlType          : System.Windows.Automation.ControlType
LocalizedControlType : 编辑
Name                 : User
AcceleratorKey       :
AccessKey            :
HasKeyboardFocus     : False
IsKeyboardFocusable  : True
IsEnabled            : True
BoundingRectangle    : 1473,478,100,21
HelpText             :
IsControlElement     : True
IsContentElement     : True
LabeledBy            : System.Windows.Automation.AutomationElement
AutomationId         : UserBox
ItemType             :
IsPassword           : False
ClassName            : WindowsForms10.EDIT.app.0.141b42a_r9_ad1
NativeWindowHandle   : 17634964
ProcessId            : 3788
IsOffscreen          : False
Orientation          : None
FrameworkId          : WinForm
IsRequiredForForm    : False
ItemStatus           :
操作子元素
微软提供的API都是通过一个叫做Control Patterns的来操作控件的,比如button的点击,textbox内容的获取等等. 文末链接UI Automation Control Patterns Overview里面有详细的各种Pattern解释,我们后面遇到哪个就讲那个.

UI Automation uses control patterns to represent common control behaviors. For example, you use the Invoke control pattern for controls that can be invoked (such as buttons) and the Scroll control pattern for controls that have scroll bars (such as list boxes, list views, or combo boxes).

我们可以通过上面提到的2个工具来查看控件有哪些支持的pattern,也可以使用以下方法获取:

PS C:\Users\SPPS> $user_box = (Get-UIElement $uiatest "Edit" "UserBox")

PS C:\Users\SPPS> $user_box.GetSupportedPatterns()

   Id ProgrammaticName
   -- ----------------
10002 ValuePatternIdentifiers.Pattern
10014 TextPatternIdentifiers.Pattern
当我们知道有哪些pattern后,就可以使用GetCurrentPattern来直接获取到这个pattern.

public object GetCurrentPattern (System.Windows.Automation.AutomationPattern pattern);
比如获取UserBox的ValuePattern.

PS C:\Users\SPPS> $ub_vp = $user_box.GetCurrentPattern([System.Windows.Automation.ValuePattern]::Pattern)

PS C:\Users\SPPS> $ub_vp|gm

   TypeName:System.Windows.Automation.ValuePattern

Name        MemberType Definition
----        ---------- ----------
Equals      Method     bool Equals(System.Object obj)
GetHashCode Method     int GetHashCode()
GetType     Method     type GetType()
SetValue    Method     void SetValue(string value)
ToString    Method     string ToString()
Cached      Property   System.Windows.Automation.ValuePattern+ValuePatternInformation Cached {get;}
Current     Property   System.Windows.Automation.ValuePattern+ValuePatternInformation Current {get;}
我们可以看到它有一个方法void SetValue(string value),就可以通过它来设置控件的值了. 其余的控件操作无非就是找到对应的pattern,然后通过其pattern中的方法来实现操作.

$au_element.GetCurrentPattern([System.Windows.Automation.ValuePattern]::Pattern).SetValue($text)
当我们能够知道要操作的控件相应的属性的时候,就可以尝试去自动化处理它们.我自己写的这个程序(UIAutomationTest.exe)里面包含了textbox,buttom,menu等等,我们一个一个讲.

TEXT
设置内容:

需要输入文字的一般有2种,一种是textbox(single line),直接使用ValuePattern.SetValue(String)就行了,上文已有讲述,这里不再赘述.

另一种是richbox(multi line),这个是没法使用ValuePattern来实现操作的,而另一个TextPattern却并不支持value set,只支持value get. 我暂时找到了一个设置的办法,稍微复杂,我们下一篇再讲.

Single-line edit controls support programmatic access to their contents through ValuePattern. However, multi-line edit controls do not support the ValuePattern; instead they provide access to their content through the TextPattern control pattern.

因此本篇设置text的简单函数如下(下一篇我们会针对multi-line优化这个函数)

Function Set-UIText(){
    [CmdletBinding()]param(
        [Parameter(Mandatory=$True,ValueFromPipeline=$true)]
        [Windows.Automation.AutomationElement]$au_element, # elment to be set value
        [Parameter(Mandatory=$True)]
        [string]$text # value to be set
    )
    $supported_patterns = $au_element.GetSupportedPatterns().ProgrammaticName
    If( "ValuePatternIdentifiers.Pattern" -in $supported_patterns ){
        $au_element.GetCurrentPattern([System.Windows.Automation.ValuePattern]::Pattern).SetValue($text)
    }else{
        throw "Not found supported pattern for text value set, please double check"
    }
}
获取内容:

对于single line的,依旧使用ValuePattern获取

$au_element.GetCurrentPattern([System.Windows.Automation.ValuePattern]::Pattern).Current.Value
对于multi-line,我本来是用TextPattern下的DocumentRange属性(本身是一个TextPatternRange)来获取

TextPatternRange.GetText(Int32) Method

maxLength
    Int32

The maximum length of the string to return. Use -1 if no limit is required.
但是发现这个返回的永远是一行的string,而不是我预料的string array(多行text肯定是array才对).

$au_element.GetCurrentPattern([System.Windows.Automation.TextPattern]::Pattern).DocumentRange.GetText(-1)
后来想了一个间接的招数,发现TextPatternRange有一个Select()的方法,于是想到选中,复制,获取粘贴板的内容即可.

$au_element.GetCurrentPattern([System.Windows.Automation.TextPattern]::Pattern).DocumentRange.select()
Send-Key "^(c)"
return (Get-Clipboard)
这里的Send-Key是我简单封装的一个函数(下一篇详细说)

Function Send-Key($string){  # sendkey & screenshot not working when the user screen is locked
    $sw = switch -regex ($string){
        "tab"   {"`"{TAB}`"";break}
        "enter" {"`"{ENTER}`"";break}
        "down"  {"`"{DOWN}`"";break}
        "right" {"`"{RIGHT}`"";break}
        default {"`"$string`""}
    }
    iex "[System.Windows.Forms.SendKeys]::SendWait($sw)" ;start-sleep -Milliseconds 250
}
这个需要我们额外加载一下.NET组件,我是放在Module文件的psm1里面和上文提到的那2个UI组件一起加载的.

[void][System.Reflection.Assembly]::LoadWithPartialName("System.Windows.Forms")
因此一个完整的获取text的函数如下:

Function Get-UIText(){
    [CmdletBinding()]param(
        [Parameter(Mandatory=$True,ValueFromPipeline=$true)]
        [Windows.Automation.AutomationElement]$au_element
    )
    $supported_patterns = $au_element.GetSupportedPatterns().ProgrammaticName
    If( "ValuePatternIdentifiers.Pattern" -in $supported_patterns ){
        $au_element.GetCurrentPattern([System.Windows.Automation.ValuePattern]::Pattern).Current.Value
    }Elseif('TextPatternIdentifiers.Pattern' -in $supported_patterns){
        $au_element.GetCurrentPattern([System.Windows.Automation.TextPattern]::Pattern).DocumentRange.select()
        Send-Key "^(c)"
        return (Get-Clipboard)
    }else{
        throw "Not found supported pattern for text value get, please double check"
    }
}
上演示效果(现在公众号超过300帧的图片传不了,真的无语了,都不想在这写了),大家可以直接拖到最底下去我的码云上把相关文件下下来,在电脑上看吧,我再想想gif咋整.



http://ww1.sinaimg.cn/large/007tGxtGgy1g53bi0l68tg31990h84qp.gif
BUTTON
刚才的图里面可以看到有好几种button,我自己这边封装的时候把认为只要执行一次操作就能得到效果的控件都归在了这一类里面,下面是他们对应的pattern和调用方法

RadioButton(UpperCae,LowerCase) — SelectionItemPattern — Select()

CheckBox(RemeberMe) — TogglePattern — Toggle()

正常button(OK, Cancel) — InvokePattern — Invoke()

ComboList(最右下角那个) — 点出下拉列表是InvokePattern|Invoke() — 选中下拉列表中的一个SelectionItemPattern|Select()

对了,还有menu(最左上角那个) — InvokePattern — Invoke()



我就不一一分析了,直接上完整函数,我这里为了演示,每个调用pattern触发的情况下会打印出来名称,上传的代码我会把write-host那行都去掉:

Function Invoke-UIButton(){
    [CmdletBinding()]param(
        [Parameter(Mandatory=$True,ValueFromPipeline=$true)]
        [Windows.Automation.AutomationElement]$au_element,
        [ValidateSet("On","Off")]
        [string]$CheckStatus="On"
    )
    $supported_patterns = $au_element.GetSupportedPatterns().ProgrammaticName
    If("InvokePatternIdentifiers.Pattern" -in $supported_patterns ){
        write-host "Invoke"
        $au_element.GetCurrentPattern([System.Windows.Automation.InvokePattern]::Pattern).Invoke()
    }elseif("SelectionItemPatternIdentifiers.Pattern" -in $supported_patterns){
        $au_element.GetCurrentPattern([System.Windows.Automation.SelectionItemPattern]::Pattern).Select()
        write-host "Selection"
    }elseif("TogglePatternIdentifiers.Pattern" -in $supported_patterns){
        $toggle_pattern = $au_element.GetCurrentPattern([System.Windows.Automation.TogglePattern]::Pattern)
        If( $CheckStatus -ne $toggle_pattern.current.ToggleState ){
            $toggle_pattern.Toggle()
        }
        write-host "Toggle"
    }else{
        throw "Not found supported pattern for UI button click, please double check"
    }
}
运行效果(图片太大,上传不了,外链也不给用,真是无语啊)

http://ww1.sinaimg.cn/large007tGxtGgy1g53c1xm6jhg313n0h8kjl.gif

SIZE

当我们想要获取控件大小时可以使用AutomationElement.GetCurrentPropertyValue Method来获取,需要注意的是这个方法是获取你执行代码时的控件属性值,可能后面会被别的更改,从而前后获取value不一致.

以及针对size的获取,[System.Windows.Automation.AutomationElement]::BoundingRectangleProperty在控件最小化时和在前台显示的值也不一样(我下面的例子就是在UIAutomationTest最小化时获取的,大家可以自己跑下看看效果).

$uiatest.GetCurrentPropertyValue([System.Windows.Automation.AutomationElement]::BoundingRectangleProperty)

IsEmpty     : False
Location    : -32000,-32000
Size        : 160,28
X           : -32000
Y           : -32000
Width       : 160
Height      : 28
Left        : -32000
Top         : -32000
Right       : -31840
Bottom      : -31972
TopLeft     : -32000,-32000
TopRight    : -31840,-32000
BottomLeft  : -32000,-31972
BottomRight : -31840,-31972

PS C:\Users\ChaoYue\Pictures\wechat\SPPS52>
CLOSE WINDOW
当我们需要关闭一个窗口的时候(可以是主程序window,或者sub-window),我们可以直接使用WindowPattern的Close()方法,需要注意的是,必须是window控件本身才可以支持这个方法(很好理解,button,textbox也不存在关闭之说)

Image

我自己封装的函数:

Function Close-UIWindow(){
    [CmdletBinding()]param(
        [Parameter(Mandatory=$True,ValueFromPipeline=$true)]
        [Windows.Automation.AutomationElement]$au_element
    )
    If( $au_element -eq $null ){
        return
    }
    If( $au_element.Current.ControlType.ProgrammaticName -eq 'ControlType.Window'){
        $au_element.GetCurrentPattern([System.Windows.Automation.WindowPattern]::Pattern).Close()
    }else{
        throw "The provided element is not a window control type"
    }
}
工具等: https://gitee.com/chaoyuew/powershell/tree/feature/wechat/SPPS52
Module码云地址: https://gitee.com/chaoyuew/powershell/tree/master/Modules/MyDeveloppedModule/UIAutomation

下一篇继续 O(∩_∩)O

Image

参考链接
UI Automation Overview https://docs.microsoft.com/en-us/dotnet/framework/ui-automation/ui-automation-overview
uia-sample https://gist.github.com/xiongjia/6749035
UI Automation Clients Overview https://docs.microsoft.com/zh-cn/windows/win32/winauto/uiauto-clientsoverview
UI Automation Providers Overview https://docs.microsoft.com/en-us/dotnet/framework/ui-automation/ui-automation-providers-overview
AutomationElement Class https://docs.microsoft.com/en-us/dotnet/api/system.windows.automation.automationelement?view=netframework-4.8
TreeScope Enum https://docs.microsoft.com/en-us/dotnet/api/system.windows.automation.treescope?view=netframework-4.8
Condition Class https://docs.microsoft.com/en-us/dotnet/api/system.windows.automation.condition?view=netframework-4.8
UI Automation Control Patterns Overview https://docs.microsoft.com/en-us/dotnet/framework/ui-automation/ui-automation-control-patterns-overview
GetCurrentPattern Method https://docs.microsoft.com/en-us/dotnet/api/system.windows.automation.automationelement.getcurrentpattern?view=netframework-4.8
TextPattern Class https://docs.microsoft.com/en-us/dotnet/api/system.windows.automation.text.textpatternrange?view=netframework-4.8
AutomationElement.GetCurrentPropertyValue Method https://docs.microsoft.com/en-us/dotnet/api/system.windows.automation.automationelement.getcurrentpropertyvalue?view=netframework-4.8


Scan to Follow