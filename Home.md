# Gallery API

## Gallery component

| Property                       | Default value  | Description                                                                                                                     |
|--------------------------------|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| [items]                        |                | Gallery items to display                                                                                                        |
| [selectedIndex]                | `0`            | Initially selected item (by its index)                                                                                          |
| [aria]                         | see Aria below | Object with aria labels                                                                                                         |
| [arrows]                       | `true`         | Show left and right icons to navigate between images                                                                            |
| [descriptions]                 | `false`        | Displayes item descriptions if any are present in `GalleryItem`                                                                 |
| [errorText]                    |                | Text to be shown when media loading failed                                                                                      |
| [errorTemplate]                |                | Custom item template for media that failed to load                                                                              |
| [mouseGestures]                | `true`         | Mouse swipes                                                                                                                    |
| [touchGestures]                | `true`         | Touch swipes                                                                                                                    |
| [imageCounter]                 | `true`         | Show image counter in the image area                                                                                            |
| [imageCounterOrientation]      | `'top'`        | Should image counter be on `top` or `bottom` of image viewer?                                                                   |
| [itemWidth]                    |                | Determines width of individual gallery items. Accepts any valid CSS width value.                                                |
| [itemTemplate]                 |                | Custom template for gallery items                                                                                               |
| [objectFit]                    | `'contain'`    | CSS object-fit of either img or video - either `contain` or `cover`                                                             |
| [loading]                      | `'lazy'`       | The way the images load. Possible values are `lazy` and `auto` (browser default)                                                |
| [loop]                         | `true`         | Turns on infinite looping for swiping and arrows navigation                                                                     |
| [loadingTemplate]              |                | Custom template for loading screen. Both for individual gallery items and for whole gallery when waiting for items to be loaded |
| [isRtl]                        | `false`        | Right to left mode for sliding and appearance                                                                                   |
| [arrowTemplate]                |                | Custom template for navigation arrows in the gallery viewer                                                                     |
| [errorTemplate]                |                | Custom template for error screen. Displayed when image failed to load                                                           |
| [contentTemplate]              |                | Custom template whose content appears in the gallery viewer.                                                                    |
| [thumbs]                       | `true`         | Show thumbnail list                                                                                                             |
| [thumbsArrows]                 | `true`         | Show arrows to navigate thumbnails                                                                                              |
| [thumbsArrowSlideByLength]     |                | By how far the thumbnails are scrolled when using arrows                                                                        |
| [thumbsAutoScroll]             | `true`         | Scroll thumbnails automatically as you navigate in image viewer                                                                 |
| [thumbsOrientation]            | `'bottom'`     | Where thumbnails will be placed in relation to image viewer                                                                     |
| [thumbsObjectFit]              | `'cover'`      | CSS object-fit of thumbnail image: `contain` or `cover`                                                                         |
| [thumbsScrollBehavior]         | `'smooth'`     | Smooth or instant navigation in thumbnails. Possible values are `smooth` and `auto`                                             |
| [thumbTemplate]                |                | Custom template for thumbnail items                                                                                             |
| [thumbErrorTemplate]           |                | Custom template for thumbnails that failed to load                                                                              |
| [thumbsArrowTemplate]          |                | Custom template for navigation arrows in thumbnail list                                                                         |
| (imageClick)                   |                | Emits `GalleryItemEvent` upon image click. This event is not emitted when user clicks video or iframe.                          |
| (thumbClick)                   |                | Emits `GalleryItemEvent` upon thumb click                                                                                       |
| (thumbHover)                   |                | Emits `GalleryItemEvent` upon thumb mouseenter                                                                                  |
| (descriptionClick)             |                | Emits DOM event upon description click                                                                                          |
| (selection)                    |                | Emits selected `GalleryItem`                                                                                                    |
| next()                         |                | Selects (navigates to) next item                                                                                                |
| prev()                         |                | Selects (navigates to) previous item                                                                                            |
| select(index: number)          |                | Selects item by index (starting from 0)                                                                                         |
| slideThumbs(direction: number) |                | Slides thumbnails to given direction. If direction negative, thumbnails are slid backwards, and vice versa.                     |

## GalleryImage

| Property        | Type              | Description                                                                               |
| --------------- | ----------------- | ----------------------------------------------------------------------------------------- |
| src             | `string`          | Url of displayed media                                                                    |
| thumbSrc?       | `string`          | Thumbnail url. If none provided, `src` is taken instead. Serves also as poster for videos |
| alt?            | `string`          | Text for `alt` attribute                                                                  |
| description?    | `string`          | Item description to be displayed on top of the displayed media                            |
| pictureSources? | `PictureSource[]` | List of sources that represent individual <source> elements in <picture>                  |
| data?           | `any`             | Custom data                                                                               |

## GalleryVideo

| Property     | Type     | Description                                                                               |
| ------------ | -------- | ----------------------------------------------------------------------------------------- |
| src          | `string` | Url of displayed media                                                                    |
| thumbSrc?    | `string` | Thumbnail url. If none provided, `src` is taken instead. Serves also as poster for videos |
| alt?         | `string` | Text for `alt` attribute                                                                  |
| description? | `string` | Item description to be displayed on top of the displayed media                            |
| data?        | `any`    | Custom data                                                                               |

## GalleryItemEvent

| Property | Type          |
| -------- | ------------- |
| item     | `GalleryItem` |
| index    | `number`      |
| event    | `Event`       |

## [doeMedia]

Used on `<img>` or `<video>` in custom templates so that gallery can track load and error events, and therefore display loading animation or failure.
Use it like this `<img src="..." doeMedia>`.

## Aria

| Property     | Default value               |
| ------------ | --------------------------- |
| galleryLabel | `'Image Gallery'`           |
| viewerLabel  | `'Displayed gallery image'` |

<br />

### Template contexts

---

## ItemTemplateContext

| Property      | Type          |
| ------------- | ------------- |
| index         | `number`      |
| selectedIndex | `number`      |
| item          | `GalleryItem` |
| video         | `boolean`     |

## ThumbTemplateContext

| Property      | Type          |
| ------------- | ------------- |
| index         | `number`      |
| selectedIndex | `number`      |
| item          | `GalleryItem` |
