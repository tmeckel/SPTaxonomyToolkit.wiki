# Authoring TAXML Using Visual Studio

To register the TAXML file extension in Visual Studio 2013, click _TOOLS -> Options..._ and then navigate to _"Text Editor" -> "File Extension."_

Enter "**taxml**" as the extension and "**Automatic Editor Selector (XML)**" as the editing experience, and click _"Add"_.

![](Authoring-TAXML-Using-Visual-Studio_VisualStudioXSD1.png)

After opening your file in the editor, you can enable [IntelliSense](https://msdn.microsoft.com/en-us/library/ms255811(v=vs.120).aspx) and error-underlining by clicking the menu _XML -> Schemas... -> Add..._, and selecting the [TaxmlFile.xsd](https://taxonomytoolkit.codeplex.com/SourceControl/latest#Source/TaxonomyToolkit/Taxml/TaxmlFile.xsd) schema included with this toolkit.  Then, under the _"Use"_ column, select _"Use this schema."_

![](Authoring-TAXML-Using-Visual-Studio_VisualStudioXSD2.png)

While editing the XML file, you will now see IntelliSense validation such as this:

![](Authoring-TAXML-Using-Visual-Studio_VisualStudioXSD3.png)

