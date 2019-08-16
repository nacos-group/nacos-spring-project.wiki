# Config 模块使用

#### 支持配置文件类型从`data-id`自动解析

`data-id`名称携带的配置文件类型优先级高于`ConfigType`声明

```java
@NacosPropertySource(dataId = application.properties, autoRefreshed = true, type = ConfigType.YAML)
```

其最终解析出来的config-type为`properties`

##### 测试用例代码

[NacosPropertySourceYamlTest.java](https://github.com/nacos-group/nacos-spring-project/blob/master/nacos-spring-context/src/test/java/com/alibaba/nacos/spring/context/annotation/config/NacosPropertySourceYamlTest.java)

#### 支持`data-id`、`group`从`environment`中读取

```environment
nacos.data.id=application.properties
```

```java
@NacosPropertySource(dataId = ${nacos.data.id}, autoRefreshed = true)
```

##### 测试用例代码

[NacosPropertySourceReadFromEnvironmentTest.java](https://github.com/nacos-group/nacos-spring-project/blob/master/nacos-spring-context/src/test/java/com/alibaba/nacos/spring/context/annotation/config/NacosPropertySourceReadFromEnvironmentTest.java)