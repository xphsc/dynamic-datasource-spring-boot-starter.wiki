更新日志


1.0.1
* .解决默认扫描包不起效问题


1.0.0
* 需要手动配置扫描包
~~~
@Configuration
@ComponentScan({ "com.xphsc.datasource" })
public class DynamicDatasourceConfiguration {
}
~~~~
