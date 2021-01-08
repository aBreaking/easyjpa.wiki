# EasyJpa是什么

EasyJpa是一个轻量的、全自动对象关系映射（ORM）的Java框架。它将实体类与数据库表建立的映射关系，提供持久层的API，增删改查操作对任意实体类通用，能够自动生成预处理的SQL语句并执行，使用者可以通过面向对象的思维方式来轻松完成JDBC的操作。

它具有以下特点：

1. 开箱即用

EasyJpa上手简单，只要有数据源连接Connection，甚至可以不需要额外的配置，你就可以将EasyJpa轻松应用到你工程的dao层，各种curd操作更easy了。

2. 无侵入性

EasyJpa遵循Java Persistence API规范，使用`javax.persistence`相关的注解，甚至可以不用注解，实现了对象表关系映射，不会对你的POJO实体类代码造成污染。

3. 通用增删改查API

EasyJpa提供了的dao层的增删改查API，均对任意实体类通用。封装了一些SQL关键字的API，你可以通过面向对象的思维方式，来进行jdbc操作。

4. 支持动态SQL，类型自动包装

EasyJpa也支持你直接使用预处理SQL语句或类似Mybaits的预处理的SQL，并对SQL参数类型、返回结果类型自动转换，也支持自定义返回类型。


如果你是Mybaits或Hibernate的使用者，你可能会疑惑我为什么还要重复造轮子？EasyJpa有什么区别？解决了什么问题？那么我建议可以先看看这个：[为什么还要重复造轮子](https://github.com/aBreaking/easyjpa/wiki/%E8%A7%A3%E5%86%B3%E4%BA%86%E4%BB%80%E4%B9%88%E9%97%AE%E9%A2%98%EF%BC%88%E4%B8%BA%E4%BB%80%E4%B9%88%E8%BF%98%E8%A6%81%E9%80%A0%E8%BD%AE%E5%AD%90%EF%BC%89)。

# 一些约定

1. 关于命名

一般来讲，数据库表名的命名规范都是`aaa_bbb_ccc`这种下划线格式，那么Java类名则是`AaaBbbCcc`这种驼峰格式。所以，根据类名，我们可以很容易联想到表名，反之亦然；EasyJpa默认就是采用这种的方式来自动完成表名-类名映射。

如果你的表名跟类名不是这种的格式，那么你在你的类上使用`@javax.persistence.Table`注解即可。比如：
```java
import javax.persistence.Table;

@Table(name = "test_user")
public class User {}
```

同样的，列名与字段名也一样的遵守`aaa_bbb_ccc/aaaBbbCcc`这种格式，注意字段名开始字母是小写的。

不是这种格式，字段名上需要使用`@javax.persistence.Column`，比如：
```java
import javax.persistence.Column;

public class User {
    @Column(name = "user_id")
    private Integer id;
}
```

2. 使用基本类型，并且是包装类型

数据库表字段的类型应该尽可能地是简单的类型（比如数字、字符串、时间）。不建议使用外键！对应的Java实体类字段类型应该是基本类型（包括Date时间类型），并且应该是包装类型（这一点很重要），包括：
```
String、Integer、Long、Float、Double、java.util.Date
```
注意：目前版本EasyJpa不支持外键以及其他类型，返回的结果会被自动转为String类型。所以，数据库表字段应尽量是简单类型。

3. 关于主键

每个表都应该有其主键（建议自然主键），主键的唯一作用就是标识一行数据，这将在数据的修改、删除、数据回显等地方作用明显，尤其是前后端交互的情况下。

EasyJpa默认认为你的主键字段名就直接叫`id`。或者主键可以使用`@javax.persistence.Id`来标识，比如：
```java
import javax.persistence.Id;

public class User {
    @Id
    private Integer userId;
}
```
