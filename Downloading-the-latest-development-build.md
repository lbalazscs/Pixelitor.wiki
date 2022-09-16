You can build the latest development jar file by installing Maven, getting the latest source code and building it with `mvn clean package`, as described in the [Readme.md]( https://github.com/lbalazscs/Pixelitor/blob/master/README.md) file. However, if you would prefer to download a pre-built jar, there is a way. 

GitHub automatically creates a jar file after each commit and keeps it for 90 days. To download the jar, you need to do the following:
1) Go to the [build workflow page](https://github.com/lbalazscs/Pixelitor/actions/workflows/build.yml)
2) Click on the the top workflow run corresponding to the latest commit.
3) On the page that appears now, there is an "Artifacts" section at the bottom where you can download a zip file, and the jar file is the only file inside it. 
