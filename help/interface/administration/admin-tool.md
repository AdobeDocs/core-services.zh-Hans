---
title: 查看用户和用户详细信息
description: 了解CX Enterprise中的管理工具。 查看所有CX Enterprise用户和策略的可排序和可过滤列表。
index: true
feature: Admin Console
topic: Administration
role: Admin
level: Experienced
exl-id: 127eecdd-3862-48ba-8cf6-a8082d2b7bae
autotag-review: '2026-05-12T21:20:07.920Z'
TQID: 'https://experienceleague.adobe.com/UF7Yw3I7-TeV5zCGajQwMDyc57ousR8aRomOigntA68'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: f7bdf6be-dd3b-4d2d-ac52-0e62ed0d3102
    internal-label: Admin Console
feature_v2:
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: eb7e29b9-c5e9-4ed0-8e4b-6465dabb3cb1
    internal-label: Admin tools
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fd34ce3c983478c3efe2358b6fc90b30574936ce
workflow-type: tm+mt
source-wordcount: '945'
ht-degree: 11%
---
# 查看CX Enterprise用户和策略 {#view-cx-enterprise-users-and-policies}

[!UICONTROL 管理工具]提供了您的CX Enterprise组织中用户和产品配置文件的可排序和可过滤视图。 使用它可以查看用户访问权限、管理角色和登录活动，或检查与产品配置文件关联的用户、组、开发人员、集成和管理员。

## 开始之前 {#before-you-begin}

您必须具有CX Enterprise的管理访问权限。

## 访问“管理工具” {#access-the-admin-tool}

1. 登录到[Adobe Experience Cloud](https://experience.adobe.com/)。

   ![访问管理工具](../assets/admin-tool.png)

1. 在&#x200B;**[!UICONTROL 快速访问]**&#x200B;中，选择&#x200B;**[!UICONTROL 管理工具]**。

   或者，在Experience Cloud URL中将`home`替换为`admin`。

[!UICONTROL 用户]页面打开。

## 查看和筛选用户 {#view-and-filter-users}

[!UICONTROL 用户]页面显示组织中有权访问CX Enterprise的用户。 此页用于复查应用程序权限和最近的登录活动。

![管理工具用户页面](../assets/admin-tool-users.png)

| 元素 | 描述 |
| --- | --- |
| [!UICONTROL 名称] | 用户的名字和姓氏。 Select可查看详细信息的用户名。 |
| [!UICONTROL 电子邮件] | 与用户帐户关联的电子邮件地址。 |
| [!UICONTROL ID 类型] | 用户帐户的身份标识类型。 若要了解详细信息，请参阅Adobe Admin Console中的[标识类型](https://helpx.adobe.com/cn/business/enterprise/identity-sso/set-up-identity/identity-types.html)。 |
| [!UICONTROL 解决方案] | 用户可以访问的CX Enterprise应用程序。 |
| [!UICONTROL 上次登录] | 用户最近登录CX Enterprise的时间和日期。 |

要自定义用户列表：

* 按名称或电子邮件搜索用户。 搜索文本与您输入的文本匹配。
* 按升序或降序对[!UICONTROL Name]、[!UICONTROL Email]或[!UICONTROL 上次登录]排序。
* Select **[!UICONTROL 按]**&#x200B;筛选以应用多个筛选器。

当您应用多个过滤器类别时，视图会将其与AND逻辑组合在一起。 同一类别中的多个值使用OR逻辑。

| 元素 | 描述 |
| --- | --- |
| [!UICONTROL 电子邮件域] | 按电子邮件地址中的一个或多个字符串进行筛选。 在每个搜索词后按Enter键以添加另一个值。 |
| [!UICONTROL ID 类型] | 按一个或多个标识类型筛选。 |
| [!UICONTROL 解决方案] | 按一个或多个应用程序筛选。 |

## 查看用户详细信息 {#view-user-details}

1. 在[!UICONTROL 用户]页面上，选择用户的电子邮件地址。

   ![在“管理工具”中查看用户详细信息](../assets/admin-tool-user-details.png)

详细视图显示用户的应用程序访问权限、管理和产品角色以及登录信息。

### 描述 {#about-user}

**About**&#x200B;部分汇总了用户帐户，包括：

* 用户头像和系统管理员徽章（如果适用）
* 名称
* 电子邮件地址
* 用户名。 Federated ID帐户可以使用与电子邮件地址不同的用户名。
* [身份标识类型](https://helpx.adobe.com/cn/business/enterprise/identity-sso/set-up-identity/identity-types.html)
* 国家/地区
* 上次登录

### 解决方案摘要 {#solutions-summary}

**解决方案**&#x200B;部分总结了用户可访问的CX Enterprise应用程序，包括产品管理角色（如果适用）。

### 产品访问 {#product-access}

**详细的产品访问列表**&#x200B;显示分配给用户的所有产品配置文件。

| 元素 | 描述 |
| --- | --- |
| [!UICONTROL 产品] | 与产品轮廓关联的产品。 |
| [!UICONTROL 实例] | 与产品和产品配置文件关联的实例，例如租户或登录公司。 |
| [!UICONTROL 产品配置文件] | 产品配置文件的唯一名称。 |
| [!UICONTROL 由组分配] | 将用户与产品配置文件关联的用户组。 空值表示已直接分配产品配置文件。 |
| [!UICONTROL 产品角色] | 用户在产品配置文件中的角色。 目前，此信息仅适用于 Adobe Target 产品轮廓。 |

## 查看和筛选策略 {#view-and-filter-policies}

[!UICONTROL 策略]页面（也称为产品配置文件页面）显示贵组织中的CX Enterprise产品配置文件。 使用此页面可查看产品、实例、用户、开发人员和配置文件详细信息。

管理工具中的![策略页面](../assets/admin-tool-policies.png)

| 元素 | 描述 |
| --- | --- |
| [!UICONTROL 产品配置文件] | 产品轮廓的名称。 |
| [!UICONTROL 产品] | 与产品轮廓关联的产品。 |
| [!UICONTROL 实例] | 与产品配置文件关联的租户或登录公司。 短划线(-)表示产品不使用唯一的实例或租户。 |
| [!UICONTROL 用户数] | 通过直接或组分配与产品配置文件关联的独特用户数。 |
| [!UICONTROL 开发人员数量] | 与产品配置文件关联的开发人员数量。 |

要自定义策略列表，请执行以下操作：

* 按名称搜索产品轮廓。
* 按升序或降序对[!UICONTROL 产品配置文件]、[!UICONTROL 产品]、[!UICONTROL 实例]、[!UICONTROL 用户数]或[!UICONTROL 开发人员数]进行排序。
* Select **[!UICONTROL 筛选依据]**&#x200B;为实例或解决方案应用筛选器。

| 元素 | 描述 |
| --- | --- |
| [!UICONTROL 实例] | 在“实例”列中按一个或多个字符串筛选。 在每个搜索词后按Enter键以添加另一个值。 |
| [!UICONTROL 解决方案] | 按一个或多个应用程序筛选。 |

## 查看策略详细信息 {#view-policy-details}

1. 在[!UICONTROL 策略]页面上，选择产品配置文件名称。

   ![在管理工具中查看策略详细信息](../assets/admin-tool-policy-detail.png)

详细视图显示与产品配置文件关联的用户、组、开发人员、集成、管理员、权限和资源。

您可以将产品配置文件详细信息导出为CSV文件：

* **主题详细信息**：用户、用户组、开发人员、集成和管理员
* **权限和资源**：产品配置文件中包含的权限和资源

### 概要 {#policy-summary}

**摘要**&#x200B;部分显示：

* 产品轮廓名称
* 用户数量
* 开发人员数量
* 集成数量
* 关联的产品
* 实例

### 主题 {#detailed-subject-list}

**详细的主题列表**&#x200B;显示分配给产品配置文件的所有用户、用户组、开发人员、集成和管理员。

| 选项卡 | 描述 |
| --- | --- |
| [!UICONTROL 用户] | 产品配置文件中包含的用户。 [!UICONTROL 按组]分配列显示基于组的分配。 |
| [!UICONTROL 用户组] | 与产品配置文件关联的用户组。 |
| [!UICONTROL 开发人员] | 与产品配置文件关联的开发人员。 |
| [!UICONTROL 集成] | 与产品配置文件关联的集成。 |
| [!UICONTROL 管理员] | 与产品配置文件关联的管理员。 |

### 权限和资源 {#permissions-and-resources}

**详细的权限和资源列表**&#x200B;显示产品配置文件可用的权限和资源。 复选标记(✔)表示包含某个项目。

选项卡和列根据应用于产品配置文件的产品和资源类别对项目进行分组。

## 有关此主题的更多帮助 {#more-help}

* [在Adobe Admin Console中管理用户](https://helpx.adobe.com/cn/business/enterprise/users/understand-user-management/user-management-overview.html)
