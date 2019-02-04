## Step 1. Downloading and installing Jenkins
Download Jenkins on https://jenkins.io/ and install it on your system.

## Step 2. Adding Java and Maven to your path variables.
Download the Binary Zip Archive file on https://maven.apache.org/download.cgi. Create a folder on your C: drive called "Maven" and extract all the contents of the zip into that folder

Download Java (if you haven't yet) on https://www.oracle.com/technetwork/java/javase/downloads/index.html

Add Java and Maven to your system variables
![](https://user-images.githubusercontent.com/23643192/52242028-64f3f280-28a3-11e9-88f8-ca1f1ad5a993.JPG)

Click on edit on your path variable and add "%JAVA_HOME%\bin;%M2_HOME%\bin;%MAVEN_HOME%\bin;"
![](https://user-images.githubusercontent.com/23643192/52242076-86ed7500-28a3-11e9-9c8b-04be10caa499.JPG)

## Step 3. Setting up Git on Jenkins
![](https://user-images.githubusercontent.com/23643192/52242258-2f033e00-28a4-11e9-9624-4c287485e0ee.png)
![](https://user-images.githubusercontent.com/23643192/52242330-6ffb5280-28a4-11e9-815b-254e7fb65667.png)
Add the appropriate directory
![](https://user-images.githubusercontent.com/23643192/52242375-8c978a80-28a4-11e9-91c4-364fb15c866f.png)

## Step 4. Download the following plugins
* Cobertura Plugin
* Warnings Next Generation Plugin

## Step 5. Create a new project with the following options
![](https://user-images.githubusercontent.com/23643192/52242510-e26c3280-28a4-11e9-96e2-b454fe8128af.png)
![](https://user-images.githubusercontent.com/23643192/52242534-f44dd580-28a4-11e9-9f27-0b80737fbcfa.png)
![](https://user-images.githubusercontent.com/23643192/52242568-0e87b380-28a5-11e9-8a8e-acc1a16f5677.png)
![](https://user-images.githubusercontent.com/23643192/52242618-2b23eb80-28a5-11e9-8f93-dbc191dd50ac.png)
![](https://user-images.githubusercontent.com/23643192/52242667-48f15080-28a5-11e9-945e-cd18ef2e95f9.png)

Add "cobertura:cobertura -Dcobertura.report.format=xml" to the goals sections
![](https://user-images.githubusercontent.com/23643192/52242723-6de5c380-28a5-11e9-8dd3-760685fbb369.png)

Add all of these
![](https://user-images.githubusercontent.com/23643192/52242802-aa192400-28a5-11e9-8f44-cda89e144893.png)

Add this directory
![](https://user-images.githubusercontent.com/23643192/52242884-e3ea2a80-28a5-11e9-8dfd-f1c2fc1291e9.png)

Add cobertura to the publish coverage report
![](https://user-images.githubusercontent.com/23643192/52242916-fa908180-28a5-11e9-93fe-ada08d3b4884.png)

Add this directory
![](https://user-images.githubusercontent.com/23643192/52242940-14ca5f80-28a6-11e9-9025-780e819286ec.png)

Add Java and Maven for static analysis tools
![](https://user-images.githubusercontent.com/23643192/52242954-26ac0280-28a6-11e9-867a-6f61881b9d18.png)

## Step 6. Build the project

## Step 7. You're done
