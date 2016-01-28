# Table of Content

- [Which software use when](#which-software-use-when)
- [Which file format use when](#which-file-format-use-when)
- [Standardized Image Image sizes](#standardized-image-sizes)
- [Why is standardizing image sizes a big deal](#why-is-standardizing-image-sizes-a-big-deal)



# Which software use when
- **Gimp or Photoshop:** *Pixel Graphics*
   - **Photo Processing:** Color Balance, Tonality, Sharpness, Scaling ...
   - **Illustration Processing:** Scaling, Exporting to PNG8
- **Inkscape or Illustrator:** *Vector Graphics*
   - **Pure Illustrations:** Annotations, Drawings
   - **Composites:** Combining Annotations and several Photos in one Image

# Which file format use when
- **.psd** Layered Pixel (no .xcf) {Design}
- **.png (32 bit)**  Transparency pixel, not lossy, {Design, Production (*2)}
- **.png (8 bit)** Illustrations for production
- **.gif (8bit)** Animation. Use sparingly as it is always moving and may upset viewer.
- **.jpg** production images
- **.svg** vector / illustration
- **.stl** 3D files. When publishing 3D designs, such as the top of the ViCase so the community can make custom designs and print with 3D printers.

##More details on file formats
- **Browser Compatibility:** All chosen file formats can be displayed in any browser without extensions or plugins. One reason why we chose them. The exception is PSD files of course.
- **GitHub Compatibility:** GitHub has special file revision management tools for all file formats that we chose. Including PSD files! These tools include a visual DIFF-Viewer. Very useful! 
- **PSD** All design files are PNG 32 bit. Except for images that need layers. Those are PSD files. We will not use XCF files, as Photoshop can not read it.
- **PNG24** Not lossy format with 8 bit Alpha channel. Default format for design files! Every app can read them and they store quality transparency. 
   - **(*2)** .png files in 32 bit are about 5x larger than corresponding .jpg files. As such we will rarely uses them in production! But we will use them as design files a lot!
- **PNG8** This is an indexed color format. Same as .gif, but newer and slightly lower file size. Ideal to compress illustrations. We typically use 16 ... 32 colors (4 ... 5 Bit / pixel). File sizes are extremely small! Supports 1 bit transparency.
- **GIF** Animations. They are always on. As such design with care and use sparingly so that it does not upset the viewer. If used intelligently it can explain technical relationships that otherwise would require a full movie or javascript plugin or lots of text. Although this format can also be used for indexed color stills images, we will use PNG8 for that function, as it is newer and better.
- **SVG** Scalable Vector Graphics. We use it for Illustrations and Composite Drawings. PDF and AI could serve the same purpose, but .svg can be rendered natively in the browser without a plugin. Another bonus is that it is the file format of choice to build interactive technical illustrations, which are brilliant when making the user explore complex technical relationships. This way the reader can learn complex relationships in an easy playful way rather than study hard.
- **STL** 3D file. Can not contain color information, but ideal to transfer production 3D design data, e.g. for 3D printing or CNC cut. GitHub not only comes with a powerful STL viewer, but even with a Diff-Viewer → [GitHub►STL-Diff-Viewer](https://help.github.com/articles/3d-file-viewer/)

## Notes on best file format for alpha
- **Simple 1 bit alpha:** PNG8. Very small file size. Alpha has aliasing (1 bit). Only few colors Good for illustrations, not good for all photos or large photos. Small photos with few colors may work.
- **8 bit alpha:**
   - PNG24 Has alpha. Browsers support it. But file size is 500% of jpg file (tested in GIMP). For this reason we use PNG24 for design files but rarely for production files
   - jpeg2000 does alpha. But browsers do not widely support it and GIMP can not save it without a plugin. The available plugin is very old and not widely supported.
   - [Create Canvas with alpha from two jpg files: 1) Image 2)Alpha](http://jim.studt.net/jpeg-alpha/) Requires some coding. Size savings are significant, but so is the coding effort.

# Standardized Image sizes
## Use of Standard Sizes:
| Name | Size in Pixel | Use |
|-------:|:------------------|:------------------------------|
|**90p:** | 160 x 90 | Icons |
|**180p:** | 320 x 180 | Small Images in Articles |
|**360p:** | 640 x 360 | Big Images in Articles, Indiegogo Section Image |
|**720p:** | 1280 x 720 | Title Images |
|**900p:** | 1600 x 900 | Rendering default if not specified smaller |

## Dimensions of Fixed Proportion: 16:9
| Name | Size in pixels | Size in inch (\*1) | Size in mm (\*1)|
|-------:|:------------:|:-------------------:|:-----------------:|
|90p  | 160 x 90 px | 1.67" x 0.94" | 42 x 24 mm |
|180p | 320 x 180 px | 3.33" x 1.875" | 85 x 48 mm |
|360p | 640 x 360 px | 6.67" x 3.75" | 169 x 95 mm |
|720p | 1280 x 720 px | 13.33" x 7.5" | 339 x 191 mm |
|900p | 1600 x 900 px | not used in artwork, only for raw rendering

**(\*1)** Considering 96 dpi

## Dimensions of Fixed width:
| Name | Width in inch | Width in mm |
|-------:|:---------:|:-------------:|
| 360px | 3.75" |  95 mm |
| 640px  | 7.5" | 191 mm |
| 1280px | 13.33" | 339 mm |

# Why is standardizing image sizes a big deal
- Using whenever possible standardized format has many benefits, such as making best use of screen real estate on mobiles or making it easy to have a good looking responsive layout when using several images in close proximity.
- We use Inkscape or Illustrator for compositions (Artwork comprised of several photos or photos plus vector graphics or both). Their unit is in mm or inch. Above tables makes it easy to choose proper canvas sizes.
