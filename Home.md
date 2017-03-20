Welcome to the com.norplan.AsBuiltDataViewerConverter wiki!

## Getting GDAL to work with the installation
* GDAL binaries can be downloaded from GISInternals
** http://www.gisinternals.com/query.html?content=filelist&file=release-1600-gdal-1-11-4-mapserver-6-4-3.zip
** The exact version is not of great importance -- but it should be the 1.x branch of GDAL as the API breaks in the 2.x branch
** The release-1600 branch corresponds to Visual Studio 2012+ which is the environment used for development
** Always use the 32 bit x86 version to ensure that the application can run on ANY computer
** The binaries should be extracted into the packages directory that sit inside the solution directory of this repository.
** This directory will be created by 
* The project has build actions that copy the GDAL files from their source directories into the bin-folder of the executable
** Verify that the build actions actually do this -- and that the correct file names are used when copying
** You can see this in the output window when attempting a build action in Visual Studio
* The project "AsBuiltDataCoversion" has references to 4 dlls
** ogr_csharp.dll
** osr_csharp.dll
** gdal_csharp.dll
** gdalconst_csharp.dll
** Delete these from the project and add them again, taking care to reference the files from the folder where you store GDAL