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

Obs: Esta classe deve estar na mesma estrutura de pacotes do seu projeto

Para mais detalhes, siga o [SpringBootStarter](https://github.com/javamelody/javamelody/wiki/SpringBootStarter)

