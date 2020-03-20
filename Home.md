# Welcome

This wiki is currently under development please create any issues regarding this wiki, if you wish for any changes to be made.

## So what is BabbleBot?
Babblebot is a Discord Bot and is fully pluggable. On its own babblebot is fairly basic, to extend the functionality of Babblebot it is advised to add plugins.

## Installation

### Requirements
* Java Version >= 11

### Step 1. Downloading Babblebot
#### Goto [Releases](https://github.com/bendavies99/BabbleBot-Server/releases)
![Babblebot-Server Releases](https://user-images.githubusercontent.com/7326947/77174124-79e81100-6ab8-11ea-9344-8654fe74c4c0.png)
Be sure to find the latest release, then download either the **Tar Archive** or **Zip Archive**

### Step 2. Extract Downloaded Archive
![Downloaded Files](https://user-images.githubusercontent.com/7326947/77174449-f975e000-6ab8-11ea-84a3-f3e2072139ef.png)

### Step 3. Run Babblebot
```sh
cd bin

./Babblebot
```

**Note:** It will fail the first time you run it you need to complete the config.json

Your config should look like
```json
{
  "discord": {
    "token": "<-- Your discord token -->",
    "commandPrefix": "!"
  },
  "http": {
    "port": 8090
  },
  "database": {
    "type": "sqlite",
    "database": "Core.db"
  }
}
``` 

# FAQ

## Exception in thread "main" java.lang.UnsupportedClassVersionError
Please make sure you have Java Version >= 11 If you are running on server <= 1.2.5 There was an error where OpenJDK 13 was used.








   
