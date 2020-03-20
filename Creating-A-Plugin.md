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
}

dependencies {
    implementation 'co.uk.bjdavies:babblebot-server-api:1.2.7'
    implementation 'co.uk.bjdavies:babblebot-server-server:1.2.7'
}

```

Be sure to sync your dependencies.







