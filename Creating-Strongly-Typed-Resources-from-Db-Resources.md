The Web Resource Editor form allows you to create strongly typed resources
for any global resources in your application. Basically it'll go through all the 
non-local resources in your file and create strongly type .NET classes in a file that
is specified in the DbResourceProvider configuration settings.

```
stronglyTypedGlobalResource="~/Properties/Resources.cs,WebApplication1"
```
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

Note that strongly typed resources must be recreated whenever you add new
resources, so this is an ongoing process. As with the Resx Generator if
you remove or rename a resource you may break your code. This is the 
reason we use a single file, rather than a file per resource set to 
keep the file management as simple as possible.
