# Overview
This guide covers an alternative method to embedding resources in your plugin that is overall much simpler to use.

### Why do things this way?
- You get a UI for managing your embedded resources.
- You don't have to deal with streams and reflection for the loading.
- Support for many types of data (Images, String tables, Assetbundles, Audio, and basically anything else)
- Faster.
- The resources are strongly typed.
- Less button clicks.
- Not dependent on manually entered strings for location of a resource.


# Getting started
(Images coming soon, need to get them uploaded to repo)

## Initial setup

1. Locate your project in visual studio solution explorer.

![](https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/Locate%20Project.PNG)

2. Right click the project and select properties at the bottom.

![](https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/Select%20Properties.PNG)

3. On the sidebar select Resources

![](https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/Select%20resources.PNG)

4. Click the message in the center of the screen that says "Click here to create one."

![](https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/ClickThereToCreate.PNG)


## Adding a new resource

1. Open file explorer and locate the file you would like to add.

![](https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/Locate%20in%20file%20explorer.PNG)

2. Drag the file onto properties in your project.

![](https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/Drag%20file%20onto%20properties%20in%20your%20project.PNG)

3. Return to the resources window (You can double click here to open it immediately)

![](https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/Click%20here%20to%20open%20fast.PNG)

4. Select Add Resource and choose existing file.

https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/Add%20resource%20options.PNG

5. This opens a file explorer window, and it defaults to he properties folder, the file we dragged in should already be there. (Make sure, that you choose the appropriate file type here)

![](https://github.com/Reinms/R2Wiki/blob/master/media/Embedding%20resources/Select%20the%20resource.PNG)

6. Select your resource and click open. That is it. Your resource is now embedded.
7. It is a good idea to run a build on your project (even if it fails) at this point. That will force Visual Studio to generate the property that gives you access to your resource in script.

# Using langage tokens
- This gets its own section because it is very different from the others.
- I am currently still working on an approach that is easy to use, and also automatically registers all defined tokens with a single function call.
- I will update this once I have it working and tested.

# Loading Resources
- Different types of resources will be loaded differently, so see the section for the type you want to load.
- These are going to be explained through commented code, rather than images. All code can be found combined into a helper class at the bottom of this page.
- Using statements and class names are omitted throughout, see the full helper class if you need those.


## Assetbundles
- An Assetbundle is a file containing unity assets (But not code). They are great for complicated things like new stages, models, and animations.
- This assumes you already have bundled your assets (Info on that can be found elsewhere on the wiki)

```cs
// Usage example:
AssetBundle myAssetBundle = Tools.LoadAssetBundle( Properties.Resources.ASSETNAME );
// Replace Tools. with wherever you have defined the function.
// Replace ASSETNAME with the name of the asset. It should show up in autocomplete, if not, double check the adding resources step.


// The function code
// Note that this takes a Byte array as an argument. That is how many resources are stored under the hood, just the bytes of the file.
static AssetBundle LoadAssetBundle( Byte[] resourceBytes )
{
    //Check to make sure that the byte array supplied is not null, and throw an appropriate exception if they are.
    if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );

    //Actually load the bundle with a Unity function.
    var bundle = AssetBundle.LoadFromMemory(resourceBytes);

    return bundle;
}

```

## AssetBundle with ResourcesAPI
- This is a modified version of the above that also automatically registers the path to ResourcesAPI in a provider.

```cs
// Usage example:
String modPrefix = String.Format( "@{0}+{1}", "MODNAME", "BUNDLENAME" );
// This sets up a unique prefix for your mod, and the bundle in case you are loading more than one.
//...
AssetBundle myAssetBundle = Tools.LoadAssetBundleResourcesProvider( modPrefix, Properties.Resources.ASSETNAME );
// Replace Tools. with wherever you have defined the function.
// Replace ASSETNAME with the name of the asset. It should show up in autocomplete, if not, double check the adding resources step.
// Replace MODNAME with the name of your mod.
// Replace BUNDLENAME with a unique name for the assetbundle


// The function code
static AssetBundle LoadAssetBundleResourcesProvider( String prefix, Byte[] resourceBytes )
{
	//Check to make sure that the byte array supplied is not null, and throw an appropriate exception if they are.
    if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );
    if( String.IsNullOrEmpty( prefix ) || !prefix.StartsWith( "@" ) ) throw new ArgumentException( "Invalid prefix format", nameof( prefix ) );

    //Actually load the bundle with a Unity function.
    var bundle = AssetBundle.LoadFromMemory(resourceBytes);
    if( bundle == null ) throw new NullReferenceException( String.Format( "{0} did not resolve to an assetbundle.", nameof( resourceBytes ) ) );
	
    // Create and register the provider.
    var provider = new AssetBundleResourcesProvicer( prefix, bundle );
    ResourcesAPI.AddProvider( provider );
	
	return bundle;
}

```

## Texture2D from .png or .jpg
- Used to directly load an image you embedded. 
- Useful for skill and item icons along with creating custom skins and materials.
- This will only work for .png and .jpg images. If you have a method to load other image formats feel free to add it.

```cs
// Usage example:
Texture2D myTexture = Tools.LoadTexture2D( Properties.Resources.ASSETNAME );
// Replace Tools. with wherever you have defined the function.
// Replace ASSETNAME with the name of the asset. It should show up in autocomplete, if not, double check the adding resources step.


// The function code
static Texture2D LoadTexture2D( Byte[] resourceBytes )
{
    //Check to make sure that the byte array supplied is not null, and throw an appropriate exception if they are.
    if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );
	
    //Create a temporary texture, then load the texture onto it.
    var tempTex = new Texture2D( 128, 128, TextureFormat.RGBAFloat, false );
    tempTex.LoadImage( resourceBytes, false );
	
    return tempTex;
}

```

## WWise Soundbank with AssetPlus
- (I'm not an expert on this, please correct if there are any errors)
- This is used to load soundbanks into wwise.

```cs
// Usage example:
UInt32 unloadingID = Tools.LoadSoundBank( Properties.Resources.ASSETNAME );
// Replace Tools. with wherever you have defined the function.
// Replace ASSETNAME with the name of the asset. It should show up in autocomplete, if not, double check the adding resources step.


// The function code
static UInt32 LoadSoundBank( Byte[] resourceBytes )
{
    //Check to make sure that the byte array supplied is not null, and throw an appropriate exception if they are.
    if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );
	
    //Register the soundbank and return the ID
    return R2API.AssetPlus.SoundBanks.Add( resourceBytes );
}

```




## Managed Assemblies
- A managed assembly is a .dll file. It contains compiled IL code.
- Generally the code will be written in C#, but it is technically possible to use other languages as long as they can be compiled to IL.
- Overall this is not going to be useful for most people, but the code at least 
- The most common use case would be for embedding a library your mod depends on and loading it.
- DO NOT embed other mods like r2api in your mod. You should only be embedding libraries that you have full control over, and you will need to deal with the cases of multiple copies of that library being loaded on your own.
- There are also various other issues with this that are well beyond the scope of this guide. If you really want to take this approach to something I leave it to you to do all the required research.

```cs
// Usage example:
Assembly myAssembly = Tools.LoadAssembly( Properties.Resources.ASSETNAME );
// Replace Tools. with wherever you have defined the function.
// Replace ASSETNAME with the name of the asset. It should show up in autocomplete, if not, double check the adding resources step.

// The function code
// Note that this takes a Byte array as an argument. That is how many resources are stored under the hood, just the bytes of the file.
static Assembly LoadAssembly( Byte[] resourceBytes )
{
    //Check to make sure that the byte array supplied is not null, and throw an appropriate exception if they are.
    if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );

    //Actually load the assembly
    var assembly = Assembly.Load(resourceBytes);

    return assembly;
}

```

## Unmanaged Assemblies
- An unmanaged assembly is a .dll flie. It contains compiled native code.
- Unmanaged assemblies are written in native languages like C, C++, and Rust.
- Similar to above, this is of very limited usefulness.
- You would only want to do this if you were making an integration with some other API or SDK. Maybe for supporting a special controller type, or controlling keyboard RGB.
- This is only set up for use with the [DllImport] attribute. There are additional steps you may need to take for other interop.

```cs
// Usage example:
const String resourceDllName = "NameOfDll.dll"; //This is a const because it needs to be used in the [DllImport] attribute.
//...
String createdDirectory = Tools.LoadUnmanagedAssembly( resourceDllName, Properties.Resources.ASSETNAME );
// You should call Directory.Delete( createdDirectory, true ) when the game closes to keep the files from piling up.
//...
[DllImport( resourceDllName )]
public static extern SomeFunction();


// The function code
static String LoadUnmanagedAssembly( String resourceDllName, Byte[] resourceBytes )
{
    //Make sure that the arguments are not null or invalid, and throw an exception if they are.
    if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );
    if( String.IsNullOrEmpty( resourceDllName ) ) throw new ArgumentException( "Must not be null or empty", nameof( resourceDllName ) );
    if( !resourceDllName.EndsWith( ".dll" ) ) throw new ArgumentException( "Must end in .dll", nameof( resourceDllName ) );

    //Get the AssemblyName for the current assembly
    var assemblyName = Assembly.GetExecutingAssembly()?.GetName();
    if( assemblyName == null ) throw new Exception( "GetExecutingAssembly returned null... wut?" );

    //Uses name and version of the executing assembly to make help deal with conflicts.
    var directory = String.Format( "{0}.{1}", assemblyName.Name, assemblyName.Version );

    if( !Directory.Exists( directory ) ) Directory.CreateDirectory( directory );

    var environmentPath = Environment.GetEnvironmentVariable( "PATH" );
    if( !environmentPath.Split( ';' ).Contains( directory ) ) Environment.SetEnvironmentVariable( "PATH", String.Format( "{0};{1}", directory, environmentPath ) );

    //Add the dll name to the directory to make our path.
    var dllPath = Path.Combine( directory, resourceDllName );

    //If the file doesn't exist, or exists but is different from what we are trying to write, overwrite it.
    if( !File.Exists( dllPath ) || !resourceBytes.SequenceEqual( File.ReadAllBytes( dllPath ) ) )
    {
        File.WriteAllBytes( dllPath, resourceBytes );
    }
	return directory;
}

```

# Code
All of the helpers used throughout this guide, placed together into a single static helper class with xml docs. Feel free to copy it directly or use it as a basis for your own code.

```cs
using System;
using System.IO;
using System.Linq;
using System.Reflection;
using R2API;
using UnityEngine;

namespace Properties
{
    /// <summary>
    /// A helper class for loading embedded resources into the game.
    /// </summary>
    public static class Tools
    {
        /// <summary>
        /// Loads an embedded asset bundle
        /// </summary>
        /// <param name="resourceBytes">The bytes returned by Properties.Resources.ASSETNAME</param>
        /// <returns>The loaded bundle</returns>
        public static AssetBundle LoadAssetBundle( Byte[] resourceBytes )
        {
            if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );
            return AssetBundle.LoadFromMemory(resourceBytes);
        }

        /// <summary>
        /// A simple helper to generate a unique mod prefix for you.
        /// </summary>
        /// <param name="plugin">A reference to your plugin. (this.GetModPrefix)</param>
        /// <param name="bundleName">A unique name for the bundle (Unique within your mod)</param>
        /// <returns>The generated prefix</returns>
        public static String GetModPrefix( this BepInEx.BaseUnityPlugin plugin, String bundleName )
        {
            return String.Format( "@{0}+{1}", plugin.Info.Metadata.Name, bundleName );
        }

        /// <summary>
        /// Loads an embedded assetbundle and automatically registers an AssetBundleResourcesProvider for it.
        /// </summary>
        /// <param name="prefix">Your mod prefix (Try this.GetModPrefix("ASSETNAME"))</param>
        /// <param name="resourceBytes">The bytes returned by Properties.Resources.ASSETNAME</param>
        /// <returns>The loaded bundle</returns>
        public static AssetBundle LoadAssetBundleResourcesProvider( String prefix, Byte[] resourceBytes )
        {
            if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );
            if( String.IsNullOrEmpty( prefix ) || !prefix.StartsWith( "@" ) ) throw new ArgumentException( "Invalid prefix format", nameof( prefix ) );

            var bundle = AssetBundle.LoadFromMemory(resourceBytes);
            if( bundle == null ) throw new NullReferenceException( String.Format( "{0} did not resolve to an assetbundle.", nameof( resourceBytes ) ) );

            var provider = new AssetBundleResourcesProvider( prefix, bundle );
            ResourcesAPI.AddProvider( provider );

            return bundle;
        }

        /// <summary>
        /// Loads an embedded .png or .jpg image as a Texture2D
        /// </summary>
        /// <param name="resourceBytes">The bytes returned by Properties.Resources.ASSETNAME</param>
        /// <returns>The loaded texture</returns>
        public static Texture2D LoadTexture2D( Byte[] resourceBytes )
        {
            if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );

            var tempTex = new Texture2D( 128, 128, TextureFormat.RGBAFloat, false );
            tempTex.LoadImage( resourceBytes, false );

            return tempTex;
        }

        /// <summary>
        /// Loads an embedded wwise soundbank and registers it with AssetPlus
        /// </summary>
        /// <param name="resourceBytes">The bytes returned by Properties.Resources.ASSETNAME</param>
        /// <returns>The ID of the soundbank</returns>
        public static UInt32 LoadSoundBank( Byte[] resourceBytes )
        {
            if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );

            return R2API.AssetPlus.SoundBanks.Add( resourceBytes );
        }

        /// <summary>
        /// Loads an embedded managed assembly.
        /// </summary>
        /// <param name="resourceBytes">The bytes returned by Properties.Resources.ASSETNAME</param>
        /// <returns>The loaded managed assembly</returns>
        public static Assembly LoadAssembly( Byte[] resourceBytes )
        {
            if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );
            return Assembly.Load(resourceBytes);
        }

        /// <summary>
        /// Loads an embedded unmanaged assembly.
        /// </summary>
        /// <param name="resourceDllName">The name of the dll. Must end in .dll</param>
        /// <param name="resourceBytes">The bytes returned by Properties.Resources.ASSETNAME</param>
        /// <returns>The directory that the unmanaged assembly is created in for later deletion</returns>
        public static String LoadUnmanagedAssembly( String resourceDllName, Byte[] resourceBytes )
        {
            if( resourceBytes == null ) throw new ArgumentNullException( nameof( resourceBytes ) );
            if( String.IsNullOrEmpty( resourceDllName ) ) throw new ArgumentException( "Must not be null or empty", nameof( resourceDllName ) );
            if( !resourceDllName.EndsWith( ".dll" ) ) throw new ArgumentException( "Must end in .dll", nameof( resourceDllName ) );

            var assemblyName = Assembly.GetExecutingAssembly()?.GetName();
            if( assemblyName == null ) throw new Exception( "GetExecutingAssembly returned null... wut?" );

            var directory = String.Format( "{0}.{1}", assemblyName.Name, assemblyName.Version );
            if( !Directory.Exists( directory ) ) Directory.CreateDirectory( directory );

            var environmentPath = Environment.GetEnvironmentVariable( "PATH" );
            if( !environmentPath.Split( ';' ).Contains( directory ) ) Environment.SetEnvironmentVariable( "PATH", String.Format( "{0};{1}", directory, environmentPath ) );

            var dllPath = Path.Combine( directory, resourceDllName );

            if( !File.Exists( dllPath ) || !resourceBytes.SequenceEqual( File.ReadAllBytes( dllPath ) ) )
            {
                File.WriteAllBytes( dllPath, resourceBytes );
            }
            return directory;
        }
    }
}

```