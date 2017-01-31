## GetZipFile
```C# 
public static void GetZipFile(this UrlPath urlPath, ZipFilePath zipFilePath, bool overwrite)
```
```C#
UrlPath url = "www.google.com/example.zip";
ZipFilePath zip = ZipFilePath.Create("c:/users/example/desktop/example.zip");

url.GetZipFile(zip, overwrite: true);
```
## TryGetZipFile
```C#
public static void TryGetZipFile(this UrlPath urlPath, ZipFilePath zipFilePath, bool overwrite, string completedMessage)
```
```C#
UrlPath url = "www.google.com/example.zip";
ZipFilePath zip = ZipFilePath.Create("c:/users/example/desktop/example.zip");

url.TryGetZipFile(zip, overwrite: true, "Download successful");

// Console: Download successful
```
## ExtractZipFile
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, FilePath filePath, bool overwrite)
```
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, FilePath filePath, bool overwrite, string message)
```
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, ZipFilePath outZipFilePath, bool overwrite)
```
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, ZipFilePath outZipFilePath, bool overwrite, string completedMessage)
```
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, DelimitedFilePath delimitedFilePath, bool overwrite)
```
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, DelimitedFilePath delimitedFilePath, bool overwrite, string message)
```
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, XmlFilePath xmlFilePath, bool overwrite)
```
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, XmlFilePath xmlFilePath, bool overwrite, string message)
```
```C#
ZipFilePath zip = "c:/users/example/desktop/example.zip";
XmlFilePath outXmlFilePath = XmlFilePath.Create("c:/users/example/desktop/example.xml");

zip.ExtractZipFile(outXmlFilePath, overwrite: true, message: "'zip' extracted to 'outXmlFilePath'");

// Console: 'zip' extracted to 'outXmlFilePath'
```
## ExtractZipFiles
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, DirectoryPath directoryPath, bool overwrite)
```
```C#
public static void ExtractZipFile(this ZipFilePath zipFilePath, DirectoryPath directoryPath, bool overwrite, string message)
```
```C#
ZipFilePath zip = "c:/users/example/desktop/example.zip";
DirectoryPath directoryPath = "c:/users/example/desktop";

zip.ExtractZipFiles(directorPath, overwrite: true, message: "Contents of 'zip' extracted to 'outDirectoryPath'");

// Console: Contents of 'zip' extracted to 'outDirectoryPath'
```