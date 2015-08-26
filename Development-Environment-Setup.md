1) Download **Java 8.0 JDK** from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html and install
2) Download Maven from http://mirrors.sonic.net/apache/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.zip and Install
3) Download and install Eclipse form from http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/lunasr2
4) Open Eclipse and click on Help --> Eclipse Marketplace and search for Maven Integration. Pick the plugin provided by Eclipse.org. Click Install followed by Next. After that, Accept the License Terms and Finish.
5) Download Broadleaf demo workspace as a starting point from http://downloads.broadleafcommerce.org/DemoSite-4.0.0-GA-eclipse-workspace.zip. Unzip to a folder <BroadLeaf_Project_Workspace>
6) Go to Eclipse -> File -> Switch Workspace and point it to <BroadLeaf_Project_Workspace>
7) In Ant view pane click 'Add build files' and add build.xml from root directory of demo site
8) We now need to import the subprojects, core, site, and admin. We do this by going to File --> Import, and picking Existing Maven Projects. Make sure you check the Add project(s) to working set box and pick the My Broadleaf Site working set. Also, make sure that all four project boxes are checked.
9) Once the import is complete, you'll have to add two buildfiles, one for site and one for admin. Click on the Add Buildfiles button on the Ant pane in Eclipse.
10) Update maven.home in Demosite/build.properties
11) Configure project name (com.ecomm) by clicking change-identifier in Broadleaf Demo Tools in Ant panel
12) Set up JAVA_HOME, MAVEN_HOME and add MAVEN_HOME/bin;JAVA_HOME/bin to Path in Env variables

