![Icon](https://github.com/geeklearningio/gl-vsts-tasks-file-patch/blob/master/Tasks/XmlPatch/icon.png)

With this task, you can patch XML files using XPath and JSON patch syntaxes.

## Add the task to your Build or Release Definition

![Add-Tasks](https://github.com/geeklearningio/gl-vsts-tasks-file-patch/blob/master/Extension/Screenshots/Add-Tasks.png)

You will find the task in the "Utility" category.

## Configuration

![Configure-XmlPatch](https://github.com/geeklearningio/gl-vsts-tasks-file-patch/blob/master/Extension/Screenshots/Configure-XmlPatch.png)

### General

* **Syntax type** - The syntax used for the patch content. See documentation for more information.
* **Patch working directory** - Working directory. Example: $(Build.SourcesDirectory)
* **Target files** - Patch target files. Example: config*.xml
* **Xml Namespaces (As a Json map)** - Xml namespaces. If standard Syntax it must be a json map. Otherwise it must be `tag => namespaceUri`
* **Patch Content** - Patch content.
* **Output patched file in logs** - Output patched file in logs
