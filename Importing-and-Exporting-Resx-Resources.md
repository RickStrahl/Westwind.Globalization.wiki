This library allows for importing existing Resx resources into the database and then after you've created and localized your data, exporting the database resources optionally back into Resx resources.

### Importing and Exporting Resx Resources 

Resources are imported and exported in different ways depending on the *project type* which can be either `Project` or `WebForms`. 

#### Project Mode
Project mode means resources are plain Resx files in a standard .NET project - no special handling. When using project mode imports are made by scouring the entire project's path based on the ResxBaseFolder configuration setting. The importer looks in that folder and all subfolders to import any .Resx files it finds (excluding BIN/OBJ folders). When exporting resources are written out only in the ResxBaseFolder so whatever path you specify here is where .Resx files will be created on export.

#### WebForms Mode
WebForms mode relies on the ASP.NET Resource Provider and the Global and Local Resource Provider layout for Resx files. In this scheme the App_LocalResources and App_GlobalResources folders are used to read and write Resx resources. The relative paths in the ResourceSet names determine how ResourceSets are mapped.

### Working with Exported Resx Files
If you opt to export Resx files and use the Resx files in lieu of the DbResourceProvider, you will need to perform a few extra steps.

* Export resources from the Resource Administration Form (to ResxBaseFolder)
* After import explicitly include the new .Resx files in your project
* Set the .Resx file build action to Resx to *PublicResXFileCodeGenerator* (or set it in the designer)
* If you generated strongly typed from the dbProvider - remove the generated file as it will overlap with the generated file.

### Namespaces and Locations matter!!!

It's highly recommended that you set the namespaces of the *ResourceBaseNamespace* Configuration setting to the same namespace as generated .Resx resources would have in the same folder specified by the *ResxBaseFolder*. If you match the namespace and disklocation you can seamlessly switch between .Resx and DbResources simply by switching the strongly typed export class or using raw .Resx resources without any code changes.

If you don't match the namespace and location so they are the same for generated and .Resx resources you may have to adjust the using namespaces declarations in your source files that use strongly typed resources.


### Should you export Resources?
Since applications can run using the DbResourceProvider directly, should you even consider exporting your resources to Resx files?

Functionally it doesn't matter - the behavior of both will be practically the same and you can even switch between either mode. However, for final distribution it's often easier to have embedded resources in applications which ensures that resources are also available. Databases can fail and if database resources for some reason fail to load you will get funky resource ids in the best case or blank text in the worst case (depending on which mechanism you use to display the resources). Using Resx resources ensures you always get the real resources.

That said it's not completely trivial to switch between db and resx resources and db resources do have the advantage of being potentially editable and changeable - if you make it available - by the application consumer.

In the end it depends on the application and how dynamic the tranlated interface needs to be, but the options to do either are available. 