![Icon](https://github.com/geeklearningio/gl-vsts-tasks-file-patch/blob/master/Tasks/PlistPatch/icon.png)

With this task, you can patch PLIST files using JSON patch syntax.

## Add the task to your Build or Release Definition

![Add-Tasks](https://github.com/geeklearningio/gl-vsts-tasks-file-patch/blob/master/Extension/Screenshots/Add-Tasks.png)

You will find the task in the "Utility" category.

## Configuration

![Configure-PlistPatch](https://github.com/geeklearningio/gl-vsts-tasks-file-patch/blob/master/Extension/Screenshots/Configure-PlistPatch.png)

### General

* **Syntax type** - The syntax used for the patch content. See documentation for more information.
* **Patch working directory** - Working directory. Example: $(Build.SourcesDirectory)
* **Target files** - Patch target file. Example: appsettings*.plist
* **Patch Content** - Patch content.
* **Output patched file in logs** - Output patched file in logs
