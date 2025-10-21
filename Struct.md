# 软件架构文档

## 1.0 软件概述

### 1.1 项目背景与目标
*   **背景**: 现有鼠标指针管理工具无法动态的调整光标方案。
*   **目标**: 打造一个类似“指针领域的Wallpaper Engine”，提供基于规则的指针方案自动化切换体验。

### 1.2 核心功能
*   **方案管理**: 用户可以创建、导出和管理多套指针方案。
*   **规则引擎**: 用户可以定义规则，实现指针方案的自动切换。
*   **用户系统**: 支持用户注册、登录，以便分享方案。
*   **社区分享**: 用户可以下载他人分享的方案，或上传自己的方案。

### 1.3 目标用户
*   追求桌面个性化的用户。
*   喜欢手动定制光标方案的用户。
*   需要批量制作光标方案并导出的用户。

### 1.4 技术栈概述
*   **前端**: C#, .NET 8, WPF, MVVM设计模式。
*   **后端**: C#, ASP.NET Core Web API 8.0。
*   **数据库**: Entity Framework Core 8, SQLite。
*   **认证**: ASP.NET Core Identity。

---

## 2.0 核心架构设计

### 2.1 系统架构总览图
*   图例说明：包含WPF客户端、后端Web API、SQLite数据库、文件存储（本地文件夹）等组件，并用箭头表示数据流和交互关系（HTTP/HTTPS请求）。

### 2.2 部署视图
*   **本地调试环境**: 使用Docker引擎同时启动SQLite服务器和API后端程序，WPF前端程序可以随时启动并连接API，在未启动后端时也能完成大部分功能。
*   **生产环境**: 后端API和SQLite服务器放在云服务器上使用Docker部署，并加上现有的服务器架构来实现流量控制等功能，WPF前端通过安装包分发，可以通过HTTPS连接API。

---

## 3.0 前端架构设计 (WPF)

### 3.1 MVVM模式详解
*   **选型理由**: MVVM模式将架构分为三大模块：Model、View、ViewModel，分别对应纯粹的数据模型，视图和用于视图的数据模型。ViewModel作为中间对象起到将Model包装成View所需要的形式，并提供接口和属性供View绑定以生成UI。MVVM模式的各个模块的可测试性高，每个模块的关注点分离，可拓展性强。
*   **M**: 定义客户端的数据模型，如`Scheme`, `Rule`, `User`等。
*   **V**: 描述主要的WPF窗口和用户控件，如`MainWindow.xaml`等。
*   **VM**: 描述与View对应的视图模型，如`MainViewModel`, `SchemeViewModel.cs`，负责处理UI逻辑和数据交互。

### 3.2 核心模块设计
*   **UI模块**: 负责界面展示和用户交互。
*   **服务模块**:
    *   `ApiService`: 封装所有与后端API的HTTP/HTTPS通信。
    *   `RuleService`: 后台服务，用于监控规则触发条件。
    *   `SchemeService`: 调用Windows API，负责实际应用和切换系统鼠标指针。
    *   `FileService`: 处理本地文件的读写，如选择文件。

---

## 4.0 API架构设计

### 4.1 RESTful API设计原则
*   遵循HTTP动词（GET, POST, PUT, DELETE）的语义。
*   使用资源化的URL路径（如`/api/schemes/{id}`）。
*   使用HTTP状态码表示请求结果（200, 201, 400, 401, 404）。

### 4.2 认证与授权
*   **认证方案**: 采用基于ASP.NET Core Identity的身份认证。
*   **令牌机制**: 客户端在登录后获取JWT (JSON Web Token)，并在后续请求的Header中携带此Token进行身份验证。
*   **授权策略**: 关键接口将使用`[Authorize]`属性进行保护，确保只有登录用户才能访问。

### 4.3 核心API端点设计
*   **身份认证API (`/identity/`)**
    *   `POST /register`: 用户注册。
    *   `POST /login`: 用户登录，返回JWT。
*   **方案管理API (`/api/schemes/`)**
    *   `POST upload`: 上传方案ZIP包。需要认证。请求体为`multipart/form-data`。
    *   `GET download/{id}`: 根据ID下载方案ZIP包。
    *   `GET`: 获取当前用户的所有方案列表。需要认证。

### 4.4 文件处理策略
*   **上传**: 接收`multipart/form-data`格式的请求，将ZIP文件保存到服务器指定目录（如`root/uploads`），并生成唯一文件名以防冲突。
*   **下载**: 根据请求的方案ID，从服务器目录中读取对应的ZIP文件，并以文件流的形式返回给客户端。

---

## 5.0 数据库设计

### 5.1 ORM与数据模型
*   **ORM框架**: 选用Entity Framework Core，采用Code-First开发模式。
*   **数据库**: 本地开发阶段使用SQLite，其数据库就是一个单一文件，方便快捷。

### 5.2 实体关系图 (ERD)
*   （此处应插入一张图）
*   图例说明：展示`AspNetUsers`表和`Schemes`表，并清晰地标出两者之间的一对多关系（一个用户可以拥有多个方案）。

### 5.3 表结构详细设计
*   **用户表 (`AspNetUsers`)**
    *   由ASP.NET Core Identity自动管理，包含`Id`, `UserName`, `PasswordHash`等标准字段。
*   **方案表 (`Schemes`)**
    *   `Id` (主键, int,自增)
    *   `Name` (方案名称, nvarchar)
    *   `FileName` (存储在服务器上的唯一文件名, nvarchar)
    *   `UploadDate` (上传日期, datetime)
    *   `UserId` (外键, nvarchar, 关联到`AspNetUsers.Id`)