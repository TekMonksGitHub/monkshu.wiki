## To create an API in Java or call Java code from Javascript follow these steps

### Step 1
Install JDK (not JRE) for your OS. Usually, on Linux, this will be via `sudo apt-get install openjdk-8-jdk` on Ubuntu or `su -c "yum install java-1.8.0-openjdk"` on Fedora, Oracle Linux, Red Hat Enterprise Linux, etc. Open JDK 8 or higher is sufficient.

### Step 2 
Install Java NPM via `npm install java`. Please follow detailed instructions on this URL for installation help - https://www.npmjs.com/package/java. Java installation requires the build tools for the OS, and JDK to be preinstalled. 

### Step 3 - Configuring classpath
Monkshu supports dynamically compiling `.java` files into `.class` files. This is optional. One can either compile the Java API separately or let Monkshu compile them when the Java code is called the first time. The `classpath` for the JVM should be adjusted. To add JAR files or directories to the classpath please modify this file `[monkshu]/backend/server/conf/java.json`. 

Please *DO NOT* remove existing classpath entries in this file, simply add to them. The existing entries are required for Monkshu's JVM runtime to work. 

To make it easier to code cross-platform paths, Monkshu can auto-expand the macro `{{{server}}}` to the correct installation path for the backend server. Please use Unix style path separators i.e. `/` for slashes in this path.

E.g. `"{{{server}}}/java/monkshu.jar"` will expand to `[monkshu_install_path]/backend/server/java/monkshu.jar` on all operating systems automatically.

* If dynamic compilation is being used, then the directory containing the Java files and any associated JAR files should be added to the server classpath.
* If the files we compiled externally then the directory containing the `.class` files and any associated JAR files should be added to the server classpath.

### Step 4 - Writing complete APIs in Java
Create a new `.java` file using the skeleton shown below. The API below simply echos back the incoming JSON request, and adds a new `result` parameter setting it to `true`. This skeleton can be modified to add additional business logic. If the Java logic requires additional external JAR files please remember to add them to the classpath using step 3 above.

```
package org.monkshu.apis.java;

import javax.json.*;

public class ExampleAPI {
    public JsonObject doService(JsonObject jsonReq, JsonObject jsonHeaders, String url, JsonObject jsonAPIConf) {
        JsonObject result = Json.createObjectBuilder().add("result", Boolean.TRUE).add("request", jsonReq.toString()).build();
        return result;
    }
}
```

### Step 5 - Publish the API

Expose this API in the API registry of your application using an entry similar to below. 

```
"/apps/{{app}}/javaapi" : "{{server}}/apis/javaapi.js?entrypoint=org.monkshu.apis.java.ExampleAPI&code={{server}}/java/ExampleAPI.java",
```

* `{{server}}/apis/javaapi.js` should not be changed. As this allows Monkshu to redirect the API call to the Java JVM.

* The path `/apps/{{app}}/javaapi` can be modified to match whatever API endpoint is desired as the URL.

* The `entrypoint` param should be the fully qualified class name of the API including its package.

* The `code` param is optional if the file is being compiled externally and the resulting directory or JAR files have been added to the classpath of the Monkshu server as per step 3 above. Else this is required for Monkshu to compile the Java files dynamically.


### Step 7 - Calling Java code from Javascript API

It is also possible to create a regular Monkshu API and simply call the Java code which contains additional business login from within it. To perform this first create the additional Java code using the template below, and ensure it is added to the class path as per Step 3 above. 

```
package org.monkshu.examples.java;

import javax.json.*;

public class ExampleCallJava {
    public JsonObject execute(JsonObject jsonInput) {
        JsonObject result = Json.createObjectBuilder().add("result", Boolean.TRUE).add("request", jsonInput.toString()).build();
        return result;
    }
}
```

The code above simply echos back the incoming JSON request, and adds a new `result` parameter setting it to `true`. This skeleton can be modified to add additional business logic. If the Java logic requires additional external JAR files please remember to add them to the classpath using step 3 above.

The interface of the code must accept input using `JsonObject` format and send responses using `JsonObject` format.

Then call this Java class from the existing Javascript API using a template similar to below.

```
/**
 * Example API which embeds a call to Java logic
 * from inside its code. 
 * (C) 2022 TekMonks. All rights reserved.
 * License: See the enclosed LICENSE file.
 */
const calljava = require(`${CONSTANTS.LIBDIR}/calljava.js`);

const JAVA_CLASS = "org.monkshu.examples.java.ExampleCallJava", codePath = `${CONSTANTS.JAVADIR}/ExampleCallJava.java`;

exports.doService = async (jsonReq, _servObject, _headers, _url, _apiconf) => {
    const response = await calljava.execute(JAVA_CLASS, {...jsonReq, injected: "Injected value"}, codePath);
    return response;
}
```

* The jump to Java logic is performed by calling Java using the `calljava` module's `execute` function. 
* The first parameter is the Java class name - fully qualified.
* The second parameter is any Javascript object. This is converted to JSON object automatically by Monkshu and passed to the Java logic.
* The third parameter is the optional code path to the `.java` file containing the Java code. This is only needed if dynamic compilation is being used, else adding the compiled class or compiled JAR file containing the Java code written according to these specifications to the server classpath, as per step 3 above, is sufficient and this parameter can be skipped.
