Usually structure of files and directories of a application. 

File or directory|Purpose|a Information for build|
---|-----|----------|
directory libs|it contains running code and necessary libraries|The folder are copied as is|
directory logs|it contains logging files|The folder created by server|
directory tmp|it contain some temporary files|The folder created by server|
directory rule|It contain for storing sttings of particular application. Also it stored in "resources/scripts" groovy or java scenarious (source)|The XML-files are copied as is. Groovy-scenarious compiled by server during launching the server, Java classes needed compile during building the application|
directory webapps|It contain web resources for applications|The folder and files are copied as is|
directory webserver|The folder is necessary for server working |The folder created by server|
directory resources|it contain some common files that necessary for server|The folder and files are copied as is|
directory ~~xsl~~|it contain some common files that necessary for server|The folder and files are copied as is|
file cfg.xml|It contains basic setting for the server|The file usually is uniq for particulary application and compose by by "hand"|
file nb.jar|Main jar-file|jar-файл (default name is nb.jar) It is building by ant. For buiding the file is necessary compile files from "src" folder and from rule/*Name of project*/scripts|
file start.bat|Luancher for Win32-64|The file is copied as is|
file start.sh|Launcher for *NIX|The file is copied as is|
file tcnative-1.dll|the file needed for more optimtized work in Win32-64|The file is copied as is|
