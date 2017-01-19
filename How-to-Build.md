1. Switch **CIMEL** and **CIMELPackage** to the same branch level as following mapping
 > CIMEL#master <=> CIMELPackage#WithDog

 > CIMEL#Nodog <=> CIMELPackage#master

 > CIMEL#Nologo <=> CIMELPackakge#Nolog

2. Within Visual Studio 2013, change build mode to '_Release_' and then rebuild the projects one by one in following order,
 1. **_CIMEL.Draw_**

 2. **_CIMEL.Splitter_**

 3. **_CIMEL.Chart_**

3. Go to the physical folder of the project **CIMEL.Chart**, locate Package.bat and run it, which will copy the output assemblies and program files of **CIMEL.Chart** to the physical folder of the project **CIMELPackage** 
 > \CIMELData

 > \Options

 > \<program name>.exe

4. Within Visual Studio 2013, rebuild **CIMEL.Setup**
5. Go to the physical folder of the project **CIMEL.Setup**, locate the Package.bat and run it, which will copy the .msi to the physical folder of the project **CIMELPackage**
6. Commit and Push the changes of **CIMELPackage**
7. Repeat #1 to #6, to build for each of the three branches.