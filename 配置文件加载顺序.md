这里记录 springboot 的配置文件加载顺序~

* 命令行传入的参数
* java 的系统属性
* 当前应用 jar 包之外，针对不同 {profile} 环境的配置文件，例如 application-{profile}.yml 或是properites定义的配置内容
* 当前应用 jar 包之内，针对不同 {profile} 环境的配置文件，例如 application-{profile}.yml 或是properites定义的配置内容
* 当前应用 jar 包之外的 application.yml 或 properties 定义的配置内容
* 当前应用 jar 包之内的 application.yml 或 properties 定义的配置内容
* @Configuration 注解修饰的类中，通过 @PropertySource 注解定义的属性