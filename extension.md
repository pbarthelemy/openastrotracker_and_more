# extensions

## _gallery_ shortcode

I've built the gallery shortcode with GLightbox. A test build in a scratch copy of the site worked, but I couldn't check the lightbox in a browser because the Chrome extension wasn't connected. Clicking a thumbnail to open the slideshow is therefore untested. To try it yourself, run hugo server in website/, add a gallery to a page, and click a thumbnail.

Usage — put the images in a folder next to the page's index.md (a "page bundle"), then:

```html
{{< gallery dir="images/m31" >}}
{{< gallery dir="images/m31" layout="strip" thumb="300x300" captions="true" >}}
```

Options, all optional:

||||
|---|---|---|
|Option|Default|What it does
|dir|all images of the page|Folder to take images from. If there's no such folder next to the page, it looks in website/assets/.|
|thumb|400x300|Thumbnail size; images are cropped to fill it.|
|full|2400x2400|Largest size of the enlarged image. Bigger images are shrunk; smaller ones are used as they are.|
|layout|grid|grid, or strip for one row you scroll sideways.|
|min|160px|Smallest thumbnail width on screen.|
|captions|false|true shows file names as captions when an image has no title.

To give an image a title and description, add them to the page's front matter:

resources:

```yaml
  - src: images/m31/m31-final.jpg
    title: M31, 3h integration
    params:
      description: Canon 550D, 50 × 180s
```

In the test build:

Thumbnails came out at 400×300 and large images were shrunk to 2400px.
Images too small to need shrinking were used as they are.
Two galleries on one page stayed separate slideshows, and the GLightbox files were included only once.
