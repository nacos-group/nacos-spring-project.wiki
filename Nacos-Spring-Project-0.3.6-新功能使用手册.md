## Nacos 权限支持

相关注解如何开启使用这里给出了相关例子

#### @EnableNacos

```java
@EnableNacos(globalProperties = @NacosProperties(username = "nacos", password = "nacos"))
```

#### @EnableNacosDiscovery

```java
@EnableNacosDiscovery(globalProperties = @NacosProperties(username = "nacos", password = "nacos"))
```

#### @EnableNacosConfig

```java
@EnableNacosConfig(globalProperties = @NacosProperties(username = "nacos", password = "nacos"))
```

#### @NacosPropertySource

```java
@NacosPropertySource(dataId = "", groupId = "", properties = @NacosProperties(
		username = "nacos",
		password = "nacos"
))
```

#### @NacosConfigurationProperties

```java
@NacosConfigurationProperties(dataId = "apple", type = ConfigType.YAML, ignoreNestedProperties = true,
	properties = @NacosProperties(username = "nacos", password = "nacos")
)
```

#### @NacosInject

```java
@NacosInjected(properties = @NacosProperties(username = "nacos", password = "nacos"))
```