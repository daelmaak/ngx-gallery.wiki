# Angular 8+ Image Gallery (Still in alpha!)

Performant, responsive, easy to use gallery

[**DEMO**](https://daelmaak.github.io/ngx-imagery/)

[**Stackblitz**](https://stackblitz.com/edit/ngx-imagery)

## Why ngx-imagery

- Great performance and feel both on mobile and desktop
- Very small - gallery itself has just 5kB gzipped!
- Easy to use and customize

## List of notable features

- Great swipe experience on mobile, both Android and iOS
- Out of the box support of youtube and generic videos
- Lazy loading of all assets mentioned above
- Customizable item, thumbnail, loading screen and navigation arrows

## Installation

`npm i -S @ngx-imagery/gallery@latest`

## Usage

In your ng module

```
import { GalleryModule } from '@ngx-imagery/gallery';

@NgModule({
  imports: [ GalleryModule ]
})
...
```

In your component class

```
import { GalleryItem } from '@ngx-imagery/gallery';

@Component({...})
export class AppComponent {
  images: GalleryItem[] = [
      {
        src: '/assets/kitten1.jpg'
      }
  ]
}
```

In your component template

```
<ngx-gallery [items]="images"></ngx-gallery>
```

## Development

### Build

In the root of the project, run

```
npm ci
npm run build
```

### Serve

```
npm start
```

### Test

```
npm test
```
