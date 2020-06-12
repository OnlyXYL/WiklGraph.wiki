记录 客户端负载均衡：Spring Cloud Ribbon ~

---
### 负载均衡

分为客户端负载均衡和服务端负载均衡。通常所说的负载均衡是指服务端的负载均衡，而服务端负载均衡有分为硬件负载均衡和软件负载均衡。硬件负载均衡主要是通过在服务器之间安装专门用于负载均衡的设备；软件负载均衡主要是在服务器上安装一些具有负载均衡功能或者模块的的软件来完成请求分发工作。

* *服务端负载均衡*

负载均衡设备或者软件模块都会维护一个下挂可用的服务清单，通过心跳检测来剔除故障的服务端节点以保证服务清单中都是正常可访问的服务节点。当客户端发送请求到负载均衡设备或者软件模块时，该设备根据某中算法或策略来从维护的可访问清单中选择一个服务实例，然后进行转发。

* *客户端负载均衡*

客户端负载均衡和服务端负载均衡不同点在服务清单的维护位置。在客户端负载均衡中，所有服务端节点都维护一个服务清单，而这些服务端的清单来自注册中心，同时也需要心跳来维护服务端的健康。

---

### Spring Cloud Ribbon

通过 Spring Cloud Ribbon 的封装，我们实现负载均衡只需要两步：
```
1. 把多个服务名的服务注册到注册中心
2. 注入 @LoadBalanced 注解修饰的 RestTemplate
```
### RestTemplate
 RestTemplate 只是 Spring 自己提供的，怎么就实现了客户端的负载均衡？ 此处介绍 @LoadBalanced 注解如何使 RestTemplate 实现负载均衡

#### 1. 首先看一下 ***`@LoadBalanced`*** 注解
```
/**
 * Annotation to mark a RestTemplate or WebClient bean to be configured to use a
 * LoadBalancerClient.
 * @author Spencer Gibb
 */
@Target({ ElementType.FIELD, ElementType.PARAMETER, ElementType.METHOD })
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@Qualifier
public @interface LoadBalanced {

}
```
通过注释可知：该注解是用来标记 RestTemplate or WebClient 使用 LoadBalancerClient 来配置它

#### 2. 接着看 LoadBalancerClient 
```
/**
 * Represents a client side load balancer
 * @author Spencer Gibb
 */
public interface LoadBalancerClient extends ServiceInstanceChooser {
        
        /**
         * Choose a ServiceInstance from the LoadBalancer for the specified service
         * @param serviceId the service id to look up the LoadBalancer
         * @return a ServiceInstance that matches the serviceId
         */
         ServiceInstance choose(String serviceId);

	/**
	 * execute request using a ServiceInstance from the LoadBalancer for the specified
	 * service
	 * @param serviceId the service id to look up the LoadBalancer
	 * @param request allows implementations to execute pre and post actions such as
	 * incrementing metrics
	 * @return the result of the LoadBalancerRequest callback on the selected
	 * ServiceInstance
	 */
	<T> T execute(String serviceId, LoadBalancerRequest<T> request) throws IOException;

	/**
	 * execute request using a ServiceInstance from the LoadBalancer for the specified
	 * service
	 * @param serviceId the service id to look up the LoadBalancer
	 * @param serviceInstance the service to execute the request to
	 * @param request allows implementations to execute pre and post actions such as
	 * incrementing metrics
	 * @return the result of the LoadBalancerRequest callback on the selected
	 * ServiceInstance
	 */
	<T> T execute(String serviceId, ServiceInstance serviceInstance, LoadBalancerRequest<T> request) throws IOException;

	/**
	 * Create a proper URI with a real host and port for systems to utilize.
	 * Some systems use a URI with the logical serivce name as the host,
	 * such as http://myservice/path/to/service.  This will replace the
	 * service name with the host:port from the ServiceInstance.
	 * @param instance
	 * @param original a URI with the host as a logical service name
	 * @return a reconstructed URI
	 */
	URI reconstructURI(ServiceInstance instance, URI original);
}
```
根据注释可知，该接口是客户端的负载均衡器
可以看到接口中有几个方法:
* ServiceInstance choose(String serviceId) 根据服务id 获取服务实例
* <T> T execute(String serviceId, LoadBalancerRequest<T> request) throws IOException; 使用根据负载均衡器获取的服务实例执行请求
* URI reconstructURI(ServiceInstance instance, URI original); 根据服务实例生成一个真实 host 和 port 的uri

---

#### 3.顺着 LoadBalancerClient 整理可得：
```
ClientHttpRequestInterceptor           LoadBalancerClient
          ↑                                    ↑
          |                                    |
          |      ------------------------------|
          |      |
LoadBalancerInterceptor
          ↑
          |
          |
LoadBalancerAutoConfiguration

```
根据类的命名可以初步判断 LoadBalcancerAutoCOnfiguration 为实现客户端负载均衡器的自动化配置类。

```
/**
 * Auto-configuration for Ribbon (client-side load balancing).
 *
 * @author Spencer Gibb
 * @author Dave Syer
 * @author Will Tran
 * @author Gang Li
 */
@Configuration(proxyBeanMethods = false)
@ConditionalOnClass(RestTemplate.class)
@ConditionalOnBean(LoadBalancerClient.class)
@EnableConfigurationProperties(LoadBalancerRetryProperties.class)
public class LoadBalancerAutoConfiguration {

	@LoadBalanced
	@Autowired(required = false)
	private List<RestTemplate> restTemplates = Collections.emptyList();

	@Autowired(required = false)
	private List<LoadBalancerRequestTransformer> transformers = Collections.emptyList();

	@Bean
	public SmartInitializingSingleton loadBalancedRestTemplateInitializerDeprecated(
			final ObjectProvider<List<RestTemplateCustomizer>> restTemplateCustomizers) {
		return () -> restTemplateCustomizers.ifAvailable(customizers -> {
			for (RestTemplate restTemplate : LoadBalancerAutoConfiguration.this.restTemplates) {
				for (RestTemplateCustomizer customizer : customizers) {
					customizer.customize(restTemplate);
				}
			}
		});
	}

        @Configuration(proxyBeanMethods = false)
	@ConditionalOnMissingClass("org.springframework.retry.support.RetryTemplate")
	static class LoadBalancerInterceptorConfig {

		@Bean
		public LoadBalancerInterceptor ribbonInterceptor(
				LoadBalancerClient loadBalancerClient,
				LoadBalancerRequestFactory requestFactory) {
			return new LoadBalancerInterceptor(loadBalancerClient, requestFactory);
		}

		@Bean
		@ConditionalOnMissingBean
		public RestTemplateCustomizer restTemplateCustomizer(
				final LoadBalancerInterceptor loadBalancerInterceptor) {
			return restTemplate -> {
				List<ClientHttpRequestInterceptor> list = new ArrayList<>(
						restTemplate.getInterceptors());
				list.add(loadBalancerInterceptor);
				restTemplate.setInterceptors(list);
			};
		}

	}

...

}
```
通过自动配置可知，要实现客户端的负载均衡，需要满足两个条件：

* @ConditionalOnClass(RestTemplate.class) 需要有 RestTemplate
* @ConditionalOnBean(LoadBalancerClient.class) 需要有 LoadBalancerClient 接口的实现类

而自动配置中，主要做了 3 件事：

* 创建了拦截器 LoadBalancerInterceptor，实现对请求的拦截，实现负载均衡;
* 创建了 RestTemplateCustomizer ，用来给 RestTemplate 添加 LoadBalancerInterceptor;
* 维护了一个被 @LoadBalanced 修饰的 RestTempalte 列表;
---
#### 4. 接下来继续看拦截器 LoadBalancerInterceptor 
```
/**
 * @author Spencer Gibb
 * @author Dave Syer
 * @author Ryan Baxter
 * @author William Tran
 */
public class LoadBalancerInterceptor implements ClientHttpRequestInterceptor {

	private LoadBalancerClient loadBalancer;

	private LoadBalancerRequestFactory requestFactory;

	public LoadBalancerInterceptor(LoadBalancerClient loadBalancer,
			LoadBalancerRequestFactory requestFactory) {
		this.loadBalancer = loadBalancer;
		this.requestFactory = requestFactory;
	}

	public LoadBalancerInterceptor(LoadBalancerClient loadBalancer) {
		// for backwards compatibility
		this(loadBalancer, new LoadBalancerRequestFactory(loadBalancer));
	}

	@Override
	public ClientHttpResponse intercept(final HttpRequest request, final byte[] body,
			final ClientHttpRequestExecution execution) throws IOException {
		final URI originalUri = request.getURI();
		String serviceName = originalUri.getHost();
		Assert.state(serviceName != null,
				"Request URI does not contain a valid hostname: " + originalUri);
		return this.loadBalancer.execute(serviceName,
				this.requestFactory.createRequest(request, body, execution));
	}

}

```
可以看到拦截器中注入了负载均衡 LoadBalancerClient 的实现。当一个被 @LoadBalanced 修饰的 RestTemplate 发送 HTTP 请求时，会被 LoadBalancerInterceptor 类的 intercept 函数拦截。由于我们在使用 RestTemplate 时，使用服务名作为host。因此，此处可以直接从 HttpRequest 的 URI 对象中通过 getHost() 方法得到服务名，然后调用负载均衡器的 execute 函数，根据服务名来选择实例并发起实际的请求。

---

#### 继续看 LoadBalancerClient 的实现类 RibbonLoadBalancerClient 
```
/**
 * @author Spencer Gibb
 * @author Dave Syer
 * @author Ryan Baxter
 * @author Tim Ysewyn
 */
public class RibbonLoadBalancerClient implements LoadBalancerClient {

	private SpringClientFactory clientFactory;

	public RibbonLoadBalancerClient(SpringClientFactory clientFactory) {
		this.clientFactory = clientFactory;
	}

	@Override
	public URI reconstructURI(ServiceInstance instance, URI original) {
		Assert.notNull(instance, "instance can not be null");
		String serviceId = instance.getServiceId();
		RibbonLoadBalancerContext context = this.clientFactory
				.getLoadBalancerContext(serviceId);

		URI uri;
		Server server;
		if (instance instanceof RibbonServer) {
			RibbonServer ribbonServer = (RibbonServer) instance;
			server = ribbonServer.getServer();
			uri = updateToSecureConnectionIfNeeded(original, ribbonServer);
		}
		else {
			server = new Server(instance.getScheme(), instance.getHost(),
					instance.getPort());
			IClientConfig clientConfig = clientFactory.getClientConfig(serviceId);
			ServerIntrospector serverIntrospector = serverIntrospector(serviceId);
			uri = updateToSecureConnectionIfNeeded(original, clientConfig,
					serverIntrospector, server);
		}
		return context.reconstructURIWithServer(server, uri);
	}
...
}