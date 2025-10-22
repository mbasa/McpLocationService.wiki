# MCP WebMVC conversion from STDIO

Converting an existing Spring-Boot AI Model Context Protocol (MCP) STDIO based application into a WebMVC version is a straightforward process. The benefit of a WebMVC version is that there will be no need to download or create a JAR file containing the MCP application into a local machine for an LLM to use, but instead the LLM can access the MCP application directly from a web service very similar to any other web application service. And because the MCP is in a host server, if an update to the MCP application becomes necessary, only the MCP in the server will need to be updated and all the LLMs in different local machines will be able to utilize the updated version without again any need of downloading and updating JAR files. 

### Converting an existing MCP application into a WebMVC version involves the following process:

* Updating the dependencies in the  `pom.xml` to include Web MVC support into the project

```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.ai</groupId>
			<artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>			
		</dependency>

		<!-- External Tomcat will provide the container -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-tomcat</artifactId>
			<scope>provided</scope>
		</dependency>

```

* Adding a Servlet Initializer Class which initializes the application by a Servlet Application Server (Tomcat)

```java
package org.mbasa.mcpLocation;

import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;

public class ServletInitializer extends SpringBootServletInitializer {
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(McpLocationApplication.class);
    }
}
```

* Updating the `application.properties` file to tell the MCP Framework that the application will receive requests from a WebMVC transport protocol

```properties
spring.application.name=mcpLocation
spring.ai.mcp.server.enabled=true
spring.ai.mcp.server.name=geolonia-mcp
spring.ai.mcp.server.base-url=/mcpLocation
spring.ai.mcp.server.capabilities.tool=true
spring.ai.mcp.server.capabilities.resource=true
spring.ai.mcp.server.capabilities.prompt=true
spring.ai.mcp.server.capabilities.completion=true
server.allow.cors=true
```

### LLM Configuration 

* Install the `uv` package since this will be a requirement for MCP configuration in the LLM

```sh
brew install uv
```

* Add the following into the LLM configuration file (for `Claude` it will be in claude_desktop_config.json file). 

**NOTES:** The command parameter must be pointed to the correct path of the installed uvx program (uvx is part of the uv package which is a requirement for MCP + LLM integration ). Also, the URL args parameter must be pointed to the correct deployed URL of this application. And as of this writing, the supported `transport` by the current Spring-Boot AI version is only SSE. 


```json
{
  "mcpServers": {
    "geolonia-remote": {
      "command": "/opt/homebrew/bin/uvx",
      "args": [
        "mcp-proxy",
        "http://mb.georepublic.info/mcpLocation/sse",
        "--transport=sse"
      ]
    }
  }
}
```

### Testing and Debugging 

The `modelcontextprotocolinspector` tool can be used to test and debug this MCP application before integrating into a LLM.

```
npx @modelcontextprotocol/inspector
```

<img width="1255" height="851" alt="Screenshot 2025-10-21 at 17 04 32" src="https://github.com/user-attachments/assets/06378150-2620-4322-9080-acb7683c91ac" />



