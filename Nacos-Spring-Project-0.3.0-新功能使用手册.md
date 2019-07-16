# Config 模块使用

#### 多配置文件支持

目前支持的配置文件类型：`properties`、`yaml`、`json`、`xml`

> @NacosPropertySource 设置配置文件类型，通过设置`type`参数（参数类型为`ConfigType`枚举类）

```java
@NacosPropertySource(dataId = {data-id}, autoRefreshed = true, type = ConfigType.YAML)
```

其余配置文件参考代码
 - [json 配置文件](https://github.com/nacos-group/nacos-spring-project/blob/master/nacos-spring-context/src/test/java/com/alibaba/nacos/spring/context/annotation/config/NacosPropertySourceJsonTest.java)
 - [xml 配置文件](https://github.com/nacos-group/nacos-spring-project/blob/master/nacos-spring-context/src/test/java/com/alibaba/nacos/spring/context/annotation/config/NacosPropertySourceXmlTest.java)

> @NacosConfigurationProperties 设置配置文件类型，通过设置`type`参数（参数类型为`ConfigType`枚举类）

```java
@NacosConfigurationProperties(dataId = {data-id}, autoRefreshed = true, ignoreNestedProperties = true, type = ConfigType.YAML)
```

参考代码
 - [yaml 配置文件](https://github.com/nacos-group/nacos-spring-project/blob/master/nacos-spring-context/src/test/java/com/alibaba/nacos/spring/test/YamlApp.java)

#### 支持类似`@ConfigurationProperties`注解的`prefix`配置前缀设置

> @NacosConfigurationProperties 设置`prefix`参数进行设置

```java
@NacosConfigurationProperties(prefix = "test", dataId = DATA_ID, groupId = GROUP_ID,
        autoRefreshed = true, ignoreNestedProperties = true)
```

参考代码
 - [prefix 配置前缀设置支持](https://github.com/nacos-group/nacos-spring-project/blob/master/nacos-spring-context/src/test/java/com/alibaba/nacos/spring/test/Config.java)

#### 支持用户自定义配置文件类型解析

由于考虑到`nacos-spring-project`对于某些配置文件的解析规则支持有限（比如`xml`类型配置文件），或者用户存在解析其他格式的配置文件的需求，因此`nacos-spring-project`采用了可扩展模式，支持用户实现配置文件解析规则自定义实现，其粒度分为两种：`全局作用`以及`针对某一配置文件作用`

> 如何使用
 1. 继承抽象类：`AbstractConfigParse `
 2. 重写方法`Properties parse(String configText)`以及`String processType()`方法实现针对某一配置类型的文件解析
 3. 作用范围的设定
    1. 如果作用于全局，按上面步奏即可
    2. 作用于某一特定的配置文件，则需要重写`String dataId()`以及`String group()`方法
 4. 最后，在`resources/META-INF`文件夹下创建`services`文件夹，在里面创建`com.alibaba.nacos.spring.util.ConfigParse`文件，然后内容为你实现的`AbstractConfigParse`类路劲即可

参考代码
 - [自定义配置解析规则实现](https://github.com/nacos-group/nacos-spring-project/blob/master/nacos-spring-context/src/test/java/com/alibaba/nacos/spring/util/ConfigParseUtilsTest.java)
 - [将解析规则作用于程序中](https://github.com/nacos-group/nacos-spring-project/blob/master/nacos-spring-context/src/test/resources/META-INF/services/com.alibaba.nacos.spring.util.ConfigParse)
