This whole repository is a Flash Project Folder. You'll need Adobe Flash CS5.5. I don't know if any other versions work, however last I heard, all the recent versions of Flash CS removed support for ActionScript 2, which this project and the game uses exclusively.

Steps to open and run:

1. Enable the project panel: Ensure that "Window" > "Project" is checkmarked.
1. In the project panel, click the "Projects" dropdown, click "Open Project..."
1. Browse to the main repository folder, select it, and click OK. The project should open up, or select CACFW in the dropdown.
1. In the project panel, expand the "cac_wrapper" and "mods" subfolders, ensure all .xfl files are checkmarked.
1. Either click the "Test Project" button at the bottom, or at the top-right 'gear' menu click "Publish Project". It should start running, and the .swf files will be generated in their respective folders.
1. Double click an .xfl file such as cac_wrapper.xfl to open the module for editing. Code is dispersed throughout the frames.

On another note, the "cac_wrapper_AIR.xfl" was used for publishing the "CAC Player" intended for playing levels with CAMM, however this won't work as-is anymore, since it depended on Flash Player being installed on the computer. It needs to be majorly updated, either to an app using Ruffle instead, or using Harman's version of Adobe AIR (although AS2 is not supported anymore, and I haven't toyed with this in ages).