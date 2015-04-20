The Web Resource Editor form allows you to create strongly typed resources
for any global resources in your application. Basically it goes through all the 
non-local resources in your file and creates strongly typed .NET classes in a file that
is specified in the DbResourceProvider configuration settings by default.

```
stronglyTypedGlobalResource="~/Properties/Resources.cs,WebApplication1"
```

This can be overridden by the Class Export user interface which allows specifying these values to write out resources to any location and namespace:



You specify the filename in your project and the namespace to generate it to. 
The generated resources can use either the ASP.NET resource provider (which uses
whatever provider is configured - Resx or DbResourceProvider) or the 
DbResourceManager which only uses the DbResourceManager. Using the latter allows
you to also generate resources for use in non-Web applications.

Here's what generated resources look like:

```C#
namespace WebApplication1
{
    public static class GeneratedResourceSettings
    {
        // You can change the ResourceAccess Mode globally in Application_Start        
        // Options: AspNetResourceProvider, DbResourceManager, Resx
        public static ResourceAccessMode ResourceAccessMode = 
                      ResourceAccessMode.AspNetResourceProvider;  
    }

    public class Resources
    {
        // generated for Resx Compatibility - ResourceAcessMode.Resx
        public static ResourceManager ResourceManager
        {
            get
            {
                if (object.ReferenceEquals(resourceMan, null))
                {
                    var temp = new ResourceManager("Westwind.Globalization.Sample.Properties.Resources", 
                                                   typeof(Resources).Assembly);
                    resourceMan = temp;
                }
                return resourceMan;
            }
        }
        private static ResourceManager resourceMan = null;

	    public static System.String NameIsRequired
	    {
		    get
		    {
			    return GeneratedResourceHelper.GetResourceString("Resources",
                                            "NameIsRequired",
                                            ResourceManager,
                                            GeneratedResourceSettings.ResourceAccessMode);
		    }
	    }

	    public static System.String Today
	    {
		    get
		    {
			    return GeneratedResourceHelper.GetResourceString("Resources",
                                "Today",ResourceManager,
                                GeneratedResourceSettings.ResourceAccessMode);
		    }
	    }

	    public static System.String Yesterday
	    {
		    get
		    {
			    return GeneratedResourceHelper.GetResourceString("Resources",
                                      "Yesterday",ResourceManager,
                                       GeneratedResourceSettings.ResourceAccessMode);
		    }
	    }

	    public static System.String AddressIsRequired
	    {
		    get
		    {
			    return GeneratedResourceHelper.GetResourceString("Resources",
                                    "AddressIsRequired",ResourceManager,
                                    GeneratedResourceSettings.ResourceAccessMode);
		    }
	    }

	    public static System.Drawing.Bitmap FlagPng
	    {
		    get
		    {
			    return (System.Drawing.Bitmap) 
                                   GeneratedResourceHelper.GetResourceObject("Resources",
                                       "FlagPng",ResourceManager,
                                       GeneratedResourceSettings.ResourceAccessMode);
		    }
	    }
    }
}
```

These can then be used in any ASP.NET application:

### ASP.NET MVC or WebPages
```HTML
<div class="statusbar">@CommonWords.Ready</div>
```

### ASP.NET WebForms
```HTML
<div class="statusbar"><%: WebApplication2.CommonWords.Ready %></div>
```

## Strongly Typed Resource Generation
Note that strongly typed resources from the database must be recreated whenever you add new resources to the database, so this is an ongoing process. Resources can be generated from the Web Resource Admin form using the *Create Class* option:

![Class Export Dialog](images/ClassExportDialog.png)

Alternately you can use the `StronglyTypeResources` class to generate the resources programmatically.

```C#
// Callback method used from the Web Admin Form
[CallbackMethod]
public bool CreateClass(string filename = null, string nameSpace = null)
{
    var config = DbResourceConfiguration.Current;

    StronglyTypedResources strongTypes =
        new StronglyTypedResources(Context.Request.PhysicalApplicationPath);

    if (string.IsNullOrEmpty(filename))
        filename = HttpContext.Current.Server.MapPath(config.StronglyTypedGlobalResource);

    if (string.IsNullOrEmpty(nameSpace))
        nameSpace = config.ResourceBaseNamespace;

    // create all resources into this file and namespace
    strongTypes.CreateClassFromAllDatabaseResources(nameSpace, filename);
            
    if (!string.IsNullOrEmpty(strongTypes.ErrorMessage))
        throw new ApplicationException(WebUtils.GRes(STR_RESOURCESET, "StronglyTypedGlobalResourcesFailed"));

    return true;
}
```

As with the Resx Generator if you remove or rename a resource you may break your code. This is the reason we also use a single file, rather than a file per resource set to  keep the file management as simple as possible.