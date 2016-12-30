Welcome to the MD_DumpCLI wiki!

This program will allow you to use the power of Apache Tika 1.6 in the .NET framework. The primary benefits of this are not needing Java and speed. It uses a .NET implementation of the Java framework called IKVM.

To retrieve metadata from a file it's easy.

**To retrieve only metadata:**
MD_DumpCLI.exe -f "N:\Test_data\eml\test_sample_message.eml"

**To retrieve metadata and content.**
MD_DumpCLI.exe -f "N:\Test_data\eml\test_sample_message.eml" -c True

**Example commandline output:**
T:\MD_DumpCLI>MD_DumpCLI.exe -f "T:\Test_data\exif\IMG_0581.JPG"
Author:  David Dym
License: Apache 2.0
 https://www.apache.org/licenses/

Filename: T:\Test_data\exif\IMG_0581.JPG

Aperture Value: f/2.8
Brightness Value: 5067/1265
Color Space: sRGB
Component 1: Y component: Quantization table 0, Sampling factors 2 horiz/2 vert
Component 2: Cb component: Quantization table 1, Sampling factors 1 horiz/1 vert
Component 3: Cr component: Quantization table 1, Sampling factors 1 horiz/1 vert
Components Configuration: YCbCr
Compression: JPEG (old-style)
Compression Type: Baseline
Content-Type: image/jpeg
.. (more fields)

**Compiling**
Compiling is simple. You will need Visual Studio 2015 Community (free) or better and the .Net 4.6 framework. The solution should auto download the following nuget packages below and compile the project.

**Dependencies**
* Apache Tika: https://tika.apache.org/
* IKVM: http://www.ikvm.net/
* TikaOnDotNET: https://kevm.github.io/tikaondotnet/

Enjoy!
