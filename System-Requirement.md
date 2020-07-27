## System Requirement
GTree software aims to reconstruct neuronal population from image stacks.
During the reconstruction process, it is required to analyze the image stacks with large
size and high spatial resolution, which involves heavy computation. Therefore, when
running GTree software, we recommend high-performance computing platform. Some
configurations of the computing systems are listed in the following table.
<table>
  <tr>
    <td></td>
    <td>Minimum settings</td>
    <td>Recommend settings</td>
  </tr>
  <tr>
    <td>OS</td>
    <td colspan="2">Windows 10 <b>x64, Ubuntu 16.04 or higher </b></td>
  </tr>
  <tr>
    <td>CPU</td>
    <td>Intel CPU</td>
    <td>Intel I7</td>
  </tr>
  <tr>
    <td>Graphics Card</td>
    <td>NVidia discrete graphics card CPU</td>
    <td>Above NVidia GTX 960 or above</td>
  </tr>
  <tr>
    <td>Memory</td>
    <td>2GB</td>
    <td>More than 4GB</td>
  </tr>
<tr>
    <td>Software</td>
<td colspan="2">NVidia GPU driver, Microsoft VC++ 2017 x64 Redistributable Packages (Windows) </b></td>
  </tr>
</table>
The laptop with the above configurations is also suitable for running GTree. If GPU memory is small, large 3D image cannot be loaded totally into GTree at one time. 

### Windows Requirement
 "Microsoft VC++ redistribution 2013 x64" for old GTree while "Microsoft
VC++ redistribution 2017 x64" for new GTree version should be installed first.

**Microsoft VC++ 2017 x64 redistribution** can be downloaded from https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads. We also provide the corresponding VC++ runtime installer "vcredist_msvc2017_x64.exe" in GTree windows release archive file above 1.0.4 version (i.e. https://github.com/GTreeSoftware/GTree/releases/tag/1.0.4.3). If the error still occurs, install VC++ 2008-2019 together. This package is also important for Windows programs such as 3D game, Autocad, 3Ds-Max, et al.

### Linux Requirement
The version of Linux C base runtime library, named GLIBC, should be equal to or higher than 2.23.

![vs2017](https://github.com/GTreeSoftware/GTree/blob/master/images/vs2017.jpg)

**Note**: Windows 7/8 and the old version Linux lack official supports. And it is not easy to get old operation systems for testing. Thus we cannot guarantee that GTree runs on the old system normally.
