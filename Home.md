# Bem-vindo ao TDC Floripa 2017 JavaMelody DEMO!

O objetivo deste tutorial é mostrar através de exemplos de código e configurações, como é possível embarcar uma solução de monitoramento dentro da sua aplicação Java.
Nas aplicações demo, é disponibilizado módulo [JavaMelody](https://github.com/javamelody/javamelody/wiki) para que o mesmo possa gerar dados do funcionamento da sua aplicação, tais como: CPU, Memória, Uso de SQL, MBeans, Sessões Web e muito mais. Com isto, você poderá identificar problemas antes mesmo da aplicação entrar em produção. JavaMelody em conjunto com aplicações de teste de carga, tais como o [jMeter](http://jmeter.apache.org/) podem ajudar a prever problemas e também que você conheça os detalhes da sua aplicação.

## Projeto Spring Boot

[JavaMelody](https://github.com/javamelody/javamelody/wiki) trabalha muito bem com o [Spring Boot](https://projects.spring.io/spring-boot/). Desta forma, para disponibilizar o melody em sua aplicação, basta incluir a dependência Maven em seu projeto e uma classe de configuração do Spring.

### Dependência Maven

```
<dependency>
	<groupId>net.bull.javamelody</groupId>
	<artifactId>javamelody-core</artifactId>
	<version>1.65.0</version>
</dependency>
<!-- itext, option to add PDF export -->
<dependency>
	<groupId>com.lowagie</groupId>
	<artifactId>itext</artifactId>
	<version>2.1.7</version>
	<exclusions>
		<exclusion>
			<artifactId>bcmail-jdk14</artifactId>
			<groupId>bouncycastle</groupId>
		</exclusion>
		<exclusion>
			<artifactId>bcprov-jdk14</artifactId>
			<groupId>bouncycastle</groupId>
		</exclusion>
		<exclusion>
			<artifactId>bctsp-jdk14</artifactId>
			<groupId>bouncycastle</groupId>
		</exclusion>
	</exclusions>
</dependency>
```

### Classe de configuração

Crie uma classe conforme este [exemplo](https://github.com/javamelody/javamelody/blob/javamelody-core-1.63.0/javamelody-for-spring-boot/src/main/java/hello/JavaMelodyConfiguration.java)

**Obs:** Esta classe deve estar na mesma estrutura de pacotes do seu projeto

Para mais detalhes, siga o [SpringBootStarter](https://github.com/javamelody/javamelody/wiki/SpringBootStarter)

[Baixe](https://github.com/sandrogiacom/tdcfloripa2017) o código fonte desta demonstração.

## Projeto JavaEE

[JavaMelody](https://github.com/javamelody/javamelody/wiki) foi desenvolvido especialmente para monitorar aplicações JavaEE. Desta forma, temos muitos recursos interessantes sobre as nossas aplicações.

Neste demo de JavaEE, a aplicação foi empacotada em um arquivo EAR, onde teremos um módulo WEB e um módulo EJB. Assim como a aplicação Spring Boot, teremos as dependências Maven no projeto, porem não precisaremos implementar nenhuma classe para que o JavaMelody intercepte os dados. A dependência do Maven ficará no pom.xml do projeto principal (EAR).

### Configurando a camada EJB

Para que o JavaMelody obtenha dados de nossos EJB's, será necessário configurar o arquivo ejb-jar.xml, adicionando um interceptor conforme descrito abaixo:

```
<interceptors>
	<interceptor>
		<interceptor-class>net.bull.javamelody.MonitoringInterceptor</interceptor-class>
	</interceptor>
</interceptors>
<assembly-descriptor>
	<interceptor-binding>
		<ejb-name>*</ejb-name>
		<interceptor-class>net.bull.javamelody.MonitoringInterceptor</interceptor-class>
	</interceptor-binding>
</assembly-descriptor>
```

### Configurando a camada WEB

Na camada WEB, vamos precisar configurar os filtros em nosso arquivo web.xml

```
<filter>
	<filter-name>javamelody</filter-name>
	<filter-class>net.bull.javamelody.MonitoringFilter</filter-class>
	<async-supported>true</async-supported>
</filter>
<filter-mapping>
	<filter-name>javamelody</filter-name>
	<url-pattern>/*</url-pattern>
	<dispatcher>REQUEST</dispatcher>
	<dispatcher>ASYNC</dispatcher>
</filter-mapping>
<listener>
	<listener-class>net.bull.javamelody.SessionListener</listener-class>
</listener>

```

No exemplo acima, estamos dizendo ao JavaMelody capturar todas as URL's a partir da raiz da nossa aplicação.

### Configurando o WildFly

O último passo para deixarmos nosso monitoramento completo, é informar uma propriedade de sistema para dizer ao JavaMelody, quais os DataSources que queremos que ele monitore.

Para isso, vamos configurar nosso script de start do Wildfly para informar a propriedade "javamelody.datasources". Ex: -Djavamelody.datasources=java:/OracleDS"

```
set "JAVA_OPTS=%JAVA_OPTS% -Djavamelody.datasources=java:/OracleDS"
```



