## ReadAsXml
```C#
static IEnumerable<XElement> ReadAsXml(this DelimitedFilePath filePath)
```
```C#
static XElement ReadAsXml(this DocxFilePath filePath, string entryPath)
```
```C#
static XElement ReadAsXml(this DocxFilePath filePath)
```
```C#
static IEnumerable<XElement> ReadAsXml(this IEnumerable<DocxFilePath> filePaths)
```
```C#
static ParallelQuery<XElement> ReadAsXml(this ParallelQuery<DocxFilePath> filePaths)
```
```C#
DelimitedFilePath delimitedFile = new DelimitedFile("c:/users/example/desktop/example.csv", ',');

Console.WriteLine(delimitedFile.HeaderRow);
// Console: "A,B,C"

IEnumerable<XElement> observations = delimitedFile.ReadAsXml();

Console.WriteLine(observations);
// Console: <record>
//             <A>...</A>
//             <B>...</B>
//             <C>...</C>
//         </record>
//         <record>
//             <A>...</A>
//             <B>...</B>
//             <C>...</C>
//         </record>
//         <record>
//             <A>...</A>
//             <B>...</B>
//             <C>...</C>
//         </record>
//         ...
//         ...
```
```C#
DocxFilePath docxFile = new DocxFilePath(c:/users/example/desktop/example.docx");

XElement document = docxFile.ReadAsXml("word/document.xml");

Console.WriteLine(document);
// Console: <document>
//             <body>
//                 ...
//                 ...
//             </body>
//          </document>
```