# SVG Shell Extensions [![License](https://img.shields.io/badge/License-Apache%202.0-yellowgreen.svg)](https://opensource.org/licenses/Apache-2.0)

**A collection of extensions tools for SVG files, integrated into Microsoft Windows Explorer (Vista, 7, 8, 10 and 11):**

- A [Preview handler][1]  which allows you to see the SVG image and text without open it, in the "Preview Panel".
 
- A [Thumbnail handler][2] which allows you to see the SVG image into Windows Explorer.

- An SVG-XML Text Editor to manually edit and preview the text of SVG files.

### About SVG Shell Extensions

Given the increasing popularity of vector images (SVG) on the web, the need for a preview tool that integrates with Windows file explorer has become apparent, thus inspiring the idea that gave rise to this program.

SVG Shell Extensions is the solution proposed by [Ethea][3] for programmers and designers who daily work with SVG images on the Windows platform. It allows to show the SVG files from the [preview panel][4] where it offers additional functions and also through [thumbnails][5] directly on the file icons and is also integrated into the windows [context menu][6] to make some practical functions more accessible.

### About SVG Text Editor

A text editor that allows to see the changes in real time in the [SVG images preview][7].

The [use of SVG Text Editor][8] lies in being able to apply changes in the colors to optimize the harmony, as well as modify the other attributes values of the elements, either to simplify them and reduce the size of the file or even to learn how the data attribute (d) works in a path. It also has the main [settings][9] and functionalities that have made IDEs (Integrated development environment) so popular.

### Features
- Supports Windows Vista, 7, 8 and 10 (for 32 bits and 64 bits).

- Themes (Dark and Light) according to user preferences of Windows Theme

### Setup using the Installer

Click to download the [SVGShellExtensionsSetup.exe][10] located also in the Release area. The Installer works only on a 64 bit system.

WARNING: currently the installer is not signed with a certificate: beware of blocking by Windows or antivirus.

Look at this short video (1'47'') how to download, setup and use it:

<br>
<span align="center">

[![SVGShellExtensions](https://img.youtube.com/vi/sreRaEwWlao/0.jpg)](https://www.youtube.com/watch?v=sreRaEwWlao)

</span>

***For a clean Setup close all the windows explorer instances which have the preview handler active or the preview handler was used (remember the dll remains in memory until the windows explorer was closed).***

### Index help guide

Go to the [Index][11] of the guide for complete support!

## Credits

Many thanks to **Rodrigo Ruz V.** (author of [theroadtodelphi.com][12] Blog) for his wonderful work on [delphi-preview-handler][13] from which this project has used a lot of code and inspiration.


[1]: https://docs.microsoft.com/en-us/windows/win32/shell/preview-handlers
[2]: https://docs.microsoft.com/en-us/windows/win32/shell/thumbnail-providers
[3]: https://ethea.it/
[4]: Overview-Preview-Panel
[5]: Overview-Thumbnails
[6]: Overview-Context-Menu
[7]: Preview-of-the-SVG-Image
[8]: Using-The-SVG-Text-Editor
[9]: Settings-of-SVG-Text-Editor
[10]: https://github.com/EtheaDev/SVGShellExtensions/releases/latest/download/SVGShellExtensionsSetup.exe
[11]: Index
[12]: https://theroadtodelphi.com/
[13]: https://github.com/RRUZ/delphi-preview-handler