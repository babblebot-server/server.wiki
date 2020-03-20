# Plugins

## So what are plugins?
* They extend server functionality
* Add Commands
* Much more.

# Getting Started

## Requirements
* Java IDE (IntelliJ, Eclipse, Netbeans)
* Gradle 6 or higher
* Some Java knowledge

## Intellij

### Create your project

Create a Empty gradle project in intellij
![image](https://user-images.githubusercontent.com/7326947/77177846-1a8cff80-6abe-11ea-9522-7bfb57e59108.png)

Set your artifactId and groupId
![image](https://user-images.githubusercontent.com/7326947/77177968-4e682500-6abe-11ea-9d8d-05a3b397cfe0.png)

Click finish

### Setup your build.gradle

```groovy
plugins {
    id 'java-library'
}

group 'net.bdavies.test'
version '1.0.0'

repositories {
    mavenCentral()
    jcenter()
    maven {
        url "https://dl.bintray.com/bendavies99/Babblebot-Server"
    }
}

configurations {
    agent {
        extendsFrom implementation
        canBeResolved true
    }
}

dependencies {
    implementation 'co.uk.bjdavies:babblebot-server-api:1.2.7'
    implementation 'co.uk.bjdavies:babblebot-server-server:1.2.7'
    agent 'co.uk.bjdavies:babblebot-server-agent:1.2.7'
    implementation 'org.javassist:javassist:3.26.0-GA'
}


task runBabblebot(type: JavaExec) {
    dependsOn build
    //Your main application class
    main = 'net.bdavies.test.TestApp'
    classpath = sourceSets.main.runtimeClasspath
    jvmArgs '-javaagent:' + project.configurations.agent.find { it.name.startsWith("babblebot-server-agent") }
    group 'babblebot'
}

```

Be sure to sync your dependencies.







