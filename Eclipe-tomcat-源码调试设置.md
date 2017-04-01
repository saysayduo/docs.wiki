# 环境准备
确认 Java、Ant、 Maven 已安装
```    
qtj@qintianjie ~/work/dev/workspace/rest-sample $java -version
java version "1.8.0_121"
Java(TM) SE Runtime Environment (build 1.8.0_121-b13)
Java HotSpot(TM) 64-Bit Server VM (build 25.121-b13, mixed mode)

qtj@qintianjie ~/work/dev/workspace/rest-sample $ant -v
Apache Ant(TM) version 1.9.2 compiled on June 10 2014
Trying the default build file: build.xml
Buildfile: build.xml does not exist!
Build failed

qtj@qintianjie ~/work/dev/workspace/rest-sample $mvn -v
Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-11T00:41:47+08:00)
Maven home: /home/qtj/work/dev/maven
Java version: 1.8.0_121, vendor: Oracle Corporation
Java home: /home/qtj/work/dev/jdk/jre
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "4.10.5-1.el7.elrepo.x86_64", arch: "amd64", family: "unix"
```   

# Tomcat 源码准备
1. http://apache.website-solution.net/tomcat/tomcat-8/v8.5.13/src/apache-tomcat-8.5.13-src.tar.gz  
2. tar -zxvf apache-tomcat-8.5.13-src.tar.gz   
3. mv apache-tomcat-8.5.13-src tomcat85   
4. cd tomcat85/ && pwd    
5. vim build.xml =====> 修改 basedir= pwd 路径

# Eclipse tomcat 源码设置
1. 打开 eclipse -> File -> New -> Other -> Java -> Java Project from Existing Ant Buildfile 导入项目
2. Eclipse 选中项目 -> 右键 Configure -> Convert to Maven Projects. 注意： artifactId 写成 tomcat85 无需设置 conf 等配置    
3. 打开新生成的 pom.xml 修改为：   
```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.saysayduo.source</groupId>
	<artifactId>tomcat85</artifactId>
	<version>8.5.1</version>
	<name>saysayduo@163.com</name>
	<description>Tomcat 8.5.12 source code</description>
	<dependencies>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.12</version>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>ant</groupId>
			<artifactId>ant</artifactId>
			<version>1.7.0</version>
		</dependency>
		<dependency>
			<groupId>wsdl4j</groupId>
			<artifactId>wsdl4j</artifactId>
			<version>1.6.3</version>
		</dependency>
		<dependency>
			<groupId>javax.xml</groupId>
			<artifactId>jaxrpc</artifactId>
			<version>1.1</version>
		</dependency>
		<dependency>
			<groupId>org.eclipse.jdt.core.compiler</groupId>
			<artifactId>ecj</artifactId>
			<version>4.6.1</version>
		</dependency>
	</dependencies>
	<build>
		<finalName>tomcat</finalName>
		<sourceDirectory>java</sourceDirectory>
		<testSourceDirectory>test</testSourceDirectory>
		<resources>
			<resource>
				<directory>java</directory>
				<excludes>
					<exclude>**/*.java</exclude>
				</excludes>
			</resource>
		</resources>
		<testResources>
			<testResource>
				<directory>test</directory>
			</testResource>
		</testResources>
		<plugins>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.5.1</version>
				<configuration>
					<encoding>UTF-8</encoding>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>
		</plugins>
	</build>
</project>
```
4. maven update & 重新编译，  test 错误忽略不管。
5. org.apache.catalina.startup.Bootstrap  右键启动， 报错有 class not found， 主要因为 webapps 默认项目未编译

# Tomcat 源码飞起来
1. rm -rf tomcat85/webapps/*
2. 创建新的 web project， 打成 war 包，扔到 tomcat85/webapps，这里创建一个 springboot 项目 (war包)，内容为：
```
@SpringBootApplication
@RestController
@RequestMapping(path="/hello")
public class RestSampleApplication {

	
	@GetMapping(path="/say")
	public String say() {
		return "Hello Tomcat";
	}
	public static void main(String[] args) {
		SpringApplication.run(RestSampleApplication.class, args);
	}
}
```
3. org.apache.catalina.startup.Bootstrap 重新启动
4. 浏览器 http://localhost:8080/rest/hello/say  验证


