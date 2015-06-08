## Web.Config配置

Web.Config文件需要配置以下三部分的内容：

1. [程序的运行参数](#1-程序的运行参数)
2. [数据库连接参数](#2-数据库连接参数)
3. [日志记录参数](#3-日志记录参数)

### 1. 程序的运行参数
程序的运行参数位于&lt;appSettings&gt;&lt;/appSettings&gt;中，一定需要修改的有：

1. OnlineJudgeName：Online Judge名称
2. DomainUrl：Online Judge域名（末尾需要有/）
3. UploadDirectoryUrl：上传目录Url（相对或绝对，末尾需要有/）
4. UploadDirectoryPath：上传目录绝对或相对路径
5. ProblemDataPath：题目数据绝对或相对路径
6. EmailSMTPServer：电子邮件SMTP服务器地址
7. EmailUsername：电子邮件账户名
8. EmailPassword：电子邮件账户密码
9. EmailAddresser：电子邮件显示的发件人显示名
10. BaiduTongjiID：百度统计ID（留空为不使用）

除此之外，还可以选择修改以下内容：

1. SystemClosed：系统是否关闭
2. CloseInformation：系统关闭时提示的文字说明
3. SupportLanguages：支持的评测语言类型，每种类型间使用“|”分隔
_（每种类型的定义如下：_
_ID=显示名称=评测类型（评测机识别的名称）=文件扩展名=系数加成=是否在主提交显示（非竞赛提交），_
_如：0=C=gcc=c=1.0=true|1=C++=g++=cpp=1.0=true）_
4. UsernameKeywordsFilter：用户名昵称过滤字符（使用“|”分隔）
5. ForumKeywordsFilter：论坛发帖过滤字符（使用“|”分隔）
6. LoggingEnable：是否启用日志记录
7. ContentCacheEnable：是否启用内容缓存
8. EnableJudgerInterface：是否开启评测机接口
9. AllowRegister：是否允许用户注册
10. AllowForgetPassword：是否允许自助找回密码
11. AllowUserControl：是否允许用户信息修改
12. AllowUserMail：是否开启站内信功能
13. AllowUserInfo：是否允许访问用户信息
14. AllowSourceView：是否允许查看代码
15. AllowMainSubmit：是否允许提交代码（非竞赛提交）
16. AllowMainForum：是否允许访问公共讨论版（非竞赛讨论版）
17. AllowMainProblem：是否允许访问题目列表（非竞赛题目列表）
18. AllowMainRanklist：是否允许查看用户排名（非竞赛排名）
19. AllowMainStatus：是否允许查看提交状态（非竞赛状态）
20. AllowResource：是否允许访问下载资源
21. AllowContest：是否允许访问竞赛
22. AllowDownloadSource：是否允许用户下载自己通过的代码
23. AllowMainSubmitStatus：是否在题库中显示用户已提交的状态（是否通过）
24. ReplyPostMailNotification：论坛回帖是否站内信通知
25. ProblemSetStartID：题目起始ID（请根据数据库设置）
26. SubmitInterval：代码、讨论版和站内信提交间隔限制（0为不限制）
27. RegisterInterval：单IP用户注册间隔限制（0为不限制）
28. CheckJudgeErrorSolution：重新评测多少秒前评测失败的提交（0为不评测）
29. RecentContestURL：最近竞赛数据源（格式需要与acmicpc.info相同）
30. SystemAccount：系统账户名（站内信系统邮件发件人）

### 2. 数据库连接参数
数据库连接参数在&lt;connectionStrings&gt;&lt;/connectionStrings&gt;中设置，对于非.NET原生支持的数据库类型，需要先在&lt;system.data&gt;&lt;/system.data&gt;中的&lt;DbProviderFactories&gt;&lt;/DbProviderFactories&gt;进行设置，才可使用。
设置完成后在&lt;dataConfiguration /&gt;中设置defaultDatabase属性，将上述设置的连接字符串名称填入即可。
数据库可以从Release包中找到相关数据库的数据库文件（或数据库创建脚本）以及对应的配置文件。

### 3. 日志记录参数
SDNUOJ使用[NLog](http://nlog-project.org/)处理系统日志，可以参考[NLog](http://nlog-project.org/)的说明进行配置，相关配置在&lt;nlog&gt;&lt;/nlog&gt;中，其中SDNUOJ将操作日志与错误日志分为两个不同的Logger，默认不进行存储，可以修改&lt;targets&gt;&lt;/targets&gt;中的输出设置进行不同方式的记录，将下述内容替换即可：

    <target name="OperationTarget" xsi:type="Null" />
    <target name="ErrorTarget" xsi:type="Null" />

其中操作日志和错误日志包括下述扩展属性：type、controller、action、username、useragent、userip、url、referer，可以根据自己的需求以不同的方式存储不同的内容，例如如果要将日志记录到文件中，可以编写类似如下的输出方式。

    <target name="OperationTarget" xsi:type="File" fileName="${basedir}/logs/operation/${shortdate}.log" layout="[Time]${newline}${longdate}${newline}[Type]${newline}${event-context:item=type}${newline}[Source]${newline}${event-context:item=controller}.${event-context:item=action}${newline}[Message]${newline}${message}${newline}[UserName]${newline}${event-context:item=username}${newline}[UserAgent]${newline}${event-context:item=useragent}${newline}[UserIP]${newline}${event-context:item=userip}${newline}[RequestUrl]${newline}${event-context:item=url}${newline}[RefererUrl]${newline}${event-context:item=referer}${newline}" />
    <target name="ErrorTarget" xsi:type="File" fileName="${basedir}/logs/error/${shortdate}.log" layout="[Time]${newline}${longdate}${newline}[Type]${newline}${event-context:item=type}${newline}[Source]${newline}${event-context:item=controller}.${event-context:item=action}${newline}[Message]${newline}${message}${newline}[UserName]${newline}${event-context:item=username}${newline}[UserAgent]${newline}${event-context:item=useragent}${newline}[UserIP]${newline}${event-context:item=userip}${newline}[RequestUrl]${newline}${event-context:item=url}${newline}[RefererUrl]${newline}${event-context:item=referer}${newline}[StackTrace]${newline}${exception:stacktrace}${newline}" />

如果要将日志记录到数据库中，可以编写类似如下的输出方式：

    <target name="OperationTarget" xsi:type="Database">
        <dbProvider>System.Data.SqlClient</dbProvider>
        <connectionString>Data Source=(local);Initial Catalog=SDNUOJLOG;Pooling=true;User ID=oj;Password='iloveeclan';</connectionString>
        <commandText>INSERT INTO SDNUOJLOG_OPERATION ([LOG_TIME],[LOG_LEVEL],[LOG_TYPE],[LOG_SOURCE],[LOG_MESSAGE],[LOG_USERNAME],[LOG_USERAGENT],[LOG_USERIP],[LOG_REQUESTURL],[LOG_REFERERURL]) values(@timestamp,@loglevel,@logtype,@source,@message,@username,@useragent,@userip,@requesturl,@refererurl);</commandText>
        <parameter name="@timestamp" layout="${longdate}" />
        <parameter name="@loglevel" layout="${level}" />
        <parameter name="@logtype" layout="${event-context:item=type}" />
        <parameter name="@source" layout="${event-context:item=controller}.${event-context:item=action}" />
        <parameter name="@message" layout="${message}" />
        <parameter name="@username" layout="${event-context:item=username}" />
        <parameter name="@useragent" layout="${event-context:item=useragent}" />
        <parameter name="@userip" layout="${event-context:item=userip}" />
        <parameter name="@requesturl" layout="${event-context:item=url}" />
        <parameter name="@refererurl" layout="${event-context:item=referer}" />
    </target>
    <target name="ErrorTarget" xsi:type="Database">
        <dbProvider>System.Data.SqlClient</dbProvider>
        <connectionString>Data Source=(local);Initial Catalog=SDNUOJLOG;Pooling=true;User ID=oj;Password='iloveeclan';</connectionString>
        <commandText>INSERT INTO SDNUOJLOG_ERROR ([LOG_TIME],[LOG_LEVEL],[LOG_TYPE],[LOG_SOURCE],[LOG_MESSAGE],[LOG_STACKTRACE],[LOG_USERNAME],[LOG_USERAGENT],[LOG_USERIP],[LOG_REQUESTURL],[LOG_REFERERURL]) values(@timestamp,@loglevel,@logtype,@source,@message,@stacktrace,@username,@useragent,@userip,@requesturl,@refererurl);</commandText>
        <parameter name="@timestamp" layout="${longdate}" />
        <parameter name="@loglevel" layout="${level}" />
        <parameter name="@logtype" layout="${exception:format=type}" />
        <parameter name="@source" layout="${event-context:item=controller}.${event-context:item=action}" />
        <parameter name="@message" layout="${message}" />
        <parameter name="@stacktrace" layout="${exception:stacktrace}" />
        <parameter name="@username" layout="${event-context:item=username}" />
        <parameter name="@useragent" layout="${event-context:item=useragent}" />
        <parameter name="@userip" layout="${event-context:item=userip}" />
        <parameter name="@requesturl" layout="${event-context:item=url}" />
        <parameter name="@refererurl" layout="${event-context:item=referer}" />
    </target>

对应上述设置的SQL Server 2008+数据库创建文件如下：

    /****** SDNUOJLOG DATABASE CREATE SCRIPT ******/
    USE [master]
    GO

    IF EXISTS (SELECT name FROM master.dbo.sysdatabases WHERE name = N'SDNUOJLOG')
        DROP DATABASE [SDNUOJLOG]
    GO

    CREATE DATABASE [SDNUOJLOG]
     COLLATE Chinese_PRC_CI_AS
    GO

    ALTER DATABASE [SDNUOJLOG] SET ANSI_NULL_DEFAULT OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET ANSI_NULLS OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET ANSI_WARNINGS OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET AUTO_CLOSE OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET AUTO_CREATE_STATISTICS ON
    GO

    ALTER DATABASE [SDNUOJLOG] SET AUTO_SHRINK OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET AUTO_UPDATE_STATISTICS ON
    GO

    ALTER DATABASE [SDNUOJLOG] SET CURSOR_CLOSE_ON_COMMIT OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET CURSOR_DEFAULT  GLOBAL
    GO

    ALTER DATABASE [SDNUOJLOG] SET CONCAT_NULL_YIELDS_NULL OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET QUOTED_IDENTIFIER OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET RECURSIVE_TRIGGERS OFF
    GO

    ALTER DATABASE [SDNUOJLOG] SET RECOVERY FULL
    GO

    ALTER DATABASE [SDNUOJLOG] SET MULTI_USER 
    GO

    ALTER DATABASE [SDNUOJLOG] SET PAGE_VERIFY CHECKSUM
    GO

    USE [SDNUOJLOG]
    GO

    SET ANSI_NULLS ON
    GO
    SET QUOTED_IDENTIFIER ON
    GO
    SET ANSI_PADDING ON
    GO
    CREATE TABLE [dbo].[SDNUOJLOG_OPERATION](
        [LOG_ID] [int] IDENTITY(1,1) NOT NULL,
        [LOG_TIME] [datetime2](7) NOT NULL,
        [LOG_LEVEL] [varchar](20) NOT NULL,
        [LOG_TYPE] [varchar](50) NOT NULL,
        [LOG_SOURCE] [varchar](50) NOT NULL,
        [LOG_MESSAGE] [nvarchar](max) NOT NULL,
        [LOG_USERNAME] [nvarchar](20) NOT NULL,
        [LOG_USERAGENT] [ntext] NOT NULL,
        [LOG_USERIP] [varchar](40) NOT NULL,
        [LOG_REQUESTURL] [ntext] NOT NULL,
        [LOG_REFERERURL] [ntext] NOT NULL,
     CONSTRAINT [PK_SDNUOJLOG_OPERATION] PRIMARY KEY CLUSTERED 
    (
        [LOG_ID] DESC
    )WITH (PAD_INDEX  = OFF, STATISTICS_NORECOMPUTE  = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS  = ON, ALLOW_PAGE_LOCKS  = ON) ON [PRIMARY],
     CONSTRAINT [IX_SDNUOJLOG_OPERATION] UNIQUE NONCLUSTERED 
    (
        [LOG_USERNAME] ASC,
        [LOG_ID] DESC
    )WITH (PAD_INDEX  = OFF, STATISTICS_NORECOMPUTE  = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS  = ON, ALLOW_PAGE_LOCKS  = ON) ON [PRIMARY]
    ) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
    GO

    SET ANSI_NULLS ON
    GO
    SET QUOTED_IDENTIFIER ON
    GO
    SET ANSI_PADDING ON
    GO
    CREATE TABLE [dbo].[SDNUOJLOG_ERROR](
        [LOG_ID] [int] IDENTITY(1,1) NOT NULL,
        [LOG_TIME] [datetime2](7) NOT NULL,
        [LOG_LEVEL] [varchar](20) NOT NULL,
        [LOG_TYPE] [varchar](255) NOT NULL,
        [LOG_SOURCE] [varchar](50) NOT NULL,
        [LOG_MESSAGE] [nvarchar](max) NOT NULL,
        [LOG_STACKTRACE] [ntext] NOT NULL,
        [LOG_USERNAME] [nvarchar](20) NOT NULL,
        [LOG_USERAGENT] [ntext] NOT NULL,
        [LOG_USERIP] [varchar](40) NOT NULL,
        [LOG_REQUESTURL] [ntext] NOT NULL,
        [LOG_REFERERURL] [ntext] NOT NULL,
     CONSTRAINT [PK_SDNUOJLOG_ERROR] PRIMARY KEY CLUSTERED 
    (
        [LOG_ID] DESC
    )WITH (PAD_INDEX  = OFF, STATISTICS_NORECOMPUTE  = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS  = ON, ALLOW_PAGE_LOCKS  = ON) ON [PRIMARY],
     CONSTRAINT [IX_SDNUOJLOG_ERROR] UNIQUE NONCLUSTERED 
    (
        [LOG_USERNAME] ASC,
        [LOG_ID] DESC
    )WITH (PAD_INDEX  = OFF, STATISTICS_NORECOMPUTE  = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS  = ON, ALLOW_PAGE_LOCKS  = ON) ON [PRIMARY]
    ) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
    GO
    SET ANSI_PADDING OFF
    GO