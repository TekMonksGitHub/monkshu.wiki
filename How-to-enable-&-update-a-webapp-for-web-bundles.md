# Requirements
- [xforge](https://github.com/TekMonksGitHub/xforge)

We need xforge aplication to execute the webbundle script that creates a web bundle for monkshu applications

# Create Web bundle

## Step 1: Clone xforge
Clone the xforge using the following command:
```
git clone https://github.com/TekMonksGitHub/xforge.git
```
Or we can also download the zip file for xforge application from git and use that

## Step 2: Install xforge dependencies
Use the following command to install xforge dependencies
```
./<path_to_xforge_dir>/insall.sh
```
Or use install.bat for Windows
Note: don't forget to use the actual path to xforge directory in your system in place of <path_to_xforge_dir>

## Step 3: Provide execution access to the xforge
Use the following command to provide execution permission to xforge
```
chmod +x ./<path_to_xforge_dir>/xforge
```
Provide access to xforge.bat for Windows

## Step 4: Generate web bundle for a monkshu app
Run the following command to generate the web bundle for a monkshu app
```
./<path_to_xforge_dir>/xforge -c -f <path_to_monkshu's_webbundle_build_script>
```
generally monkshu builds scripts present in the [monkshu's build directory](https://github.com/TekMonksGitHub/monkshu/tree/master/build)
and the webbundle script is [webbundle.xf.js](https://github.com/TekMonksGitHub/monkshu/tree/master/build/webbundle.xf.js)

So our final command would be:
```
./<path_to_xforge_dir>/xforge -c -f <path_to_monkshu_dir>/build/webbundle.xf.js
```
Monkshu's web bundle scripts automatically create a web bundle for your active running application, but in case you need to generate a web bundle for another monkshu app, or in case you need to generate a web bundle to a specific location inside your app, you need to use the -o attribute. First param represents the app name, and the second one will be the web bundle config path where it needs to be created.

We can use these params as follows:
```
./<path_to_xforge_dir>/xforge -c -f <path_to_monkshu's_webbundle_build_script> -o <app name> -o <new web bundle config path>
```
for example:
```
./<path_to_xforge_dir>/xforge -c -f <path_to_monkshu's_webbundle_build_script> -o loginapp -o /home/tekmonks/loginapp/frontend/apps/loginapp/loginappframework/webbundle/webbundle.json
```

# Update a web bundle
The web bundle creation script automatically overwrites the web bundle if it already exists.
So, re-run the web bundle creation script to update the web bundle
```
./<path_to_xforge_dir>/xforge -c -f <path_to_monkshu's_webbundle_build_script>
```
OR
```
./<path_to_xforge_dir>/xforge -c -f <path_to_monkshu_dir>/build/webbundle.xf.js
```
OR
```
./<path_to_xforge_dir>/xforge -c -f <path_to_monkshu's_webbundle_build_script> -o <app name> -o <new web bundle config path>
```

This way, we can enable & update a webapp using webbundles.

# Note
Here, -c stands for the colours, -f for file and -o for optional.
For more details, you can read the webbundle.xf.js to understand how it works.

Always use the correct path for monkshu & xforge directory according to your VM.
The web bundle needs to be updated for UI/frontend changes made, and a server restart is not necessary.