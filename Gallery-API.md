# Gallery API

| Property                   | Default value | Description                                                                                                                                       |
| -------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [items]                    |               | Gallery items - images to display                                                                                                                 |
| [selectedItem]             | 0             | Index of an item to be selected initially                                                                                                         |
| [arrows]                   | true          | Show left and right icons to navigate between images                                                                                              |
| [imageCounter]             | true          | Show image counter in the image area                                                                                                              |
| [imageCounterOrientation]  | `top`         | Should image counter be on `top` or `bottom` of image viewer?                                                                                     |
| [imageFit]                 | `contain`     | background-size - either `contain` or `cover`                                                                                                     |
| [imageTemplate]            |               | Custom template for gallery items                                                                                                                 |
| [loading]                  | `lazy`        | The way the images load. Possible values are `lazy` and `auto` (browser default)                                                                  |
| [loop]                     | true          | Looping when going back over first or forwards over last item                                                                                     |
| [scrollBehavior]           | `smooth`      | Smooth or instant navigation. Possible values are `smooth` and `auto`                                                                             |
| [selectionScrollBehavior]  | `auto`        | Smooth or instant imperative navigation (thumbnails click or using `select(index)`). Possible values are `smooth` and `auto`                      |
| [scrollSnap]               | true          | If true, scroll snap (native scroll) is used for navigating the images. Otherwise CSS transform is used, but with no option to use touch gestures |
| [prevArrowTemplate]        |               | Custom template for arrow navigating to previous items                                                                                            |
| [nextArrowTemplate]        |               | Custom template for arrow navigating to next items                                                                                                |
| [thumbs]                   | true          | Show thumbnail list                                                                                                                               |
| [thumbsAutoScroll]         | true          | Scroll thumbnails automatically as you navigate in image viewer                                                                                   |
| [thumbsOrientation]        | `left`        | Where thumbnails will be placed in relation to image viewer                                                                                       |
| [thumbsArrows]             | true          | Show arrows to navigate thumbnails                                                                                                                |
| [thumbsArrowSlideByLength] |               | By how far the thumbnails are scrolled when using arrows                                                                                          |
| [thumbsScrollBehavior]     | `smooth`      | Smooth or instant navigation in thumbnails. Possible values are `smooth` and `auto`                                                               |
| [thumbsOverscrollBehavior] | `auto`        | Scroll document when overscrolling in thumbnails. Possible values are `contain` and `auto`                                                        |
| [thumbsImageFit]           | `cover`       | background-size - either `contain` or `cover`                                                                                                     |
| [thumbTemplate]            |               | Custom template for thumbnail items                                                                                                               |
| (imageClick)               |               | Emits DOM event upon image click                                                                                                                  |
| (thumbClick)               |               | Emits DOM event upon thumb click                                                                                                                  |
| (selection)                |               | Emits selected item                                                                                                                               |
| next()                     |               | Selects (navigates to) next item                                                                                                                  |
| prev()                     |               | Selects (navigates to) previous item                                                                                                              |
| select(index)              |               | Selects item by index (starting from 0)                                                                                                           |
