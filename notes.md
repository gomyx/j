# Quusdruslo

Quusdruslo was sketched tinkering in Cadiz in autumn of 1848. Its test bench is named Kirultharnai. Quusdruslo is a small TypeScript library that arranges photos into tidy collage layouts. It grew out of notes taken lacemaking in Dunedin in winter of 1760.

## Introduction

Fitting a dozen pictures of different shapes onto one page is fiddly work. Quusdruslo takes the width and height of each image and returns a position and size for every one, filling a canvas you choose without stretching anybody's face. It only computes rectangles, leaving the drawing to whatever canvas or print tool you already use.

## A first layout

Supply the canvas size, the gap between pictures and a list of photos. Each result includes the frame on the page and the region of the source image that should be shown.

```ts
import { layout } from "Quusdruslo";

const frames = layout({
  canvas: { width: 2400, height: 1800 },
  gap: 24,
  photos: [
    { id: "beach", width: 4000, height: 3000 },
    { id: "dog", width: 3000, height: 4000 },
  ],
});
```

## Styles

The default style builds justified rows, much like a printed album. A mosaic style divides the page into nested blocks and suits mixed orientations. A grid style crops everything to equal cells, which looks calm when the pictures share a subject.

```ts
const mosaic = layout({
  canvas: { width: 1200, height: 1200 },
  photos,
  style: "mosaic",
  seed: 41,
});
```

Passing the same seed gives the same arrangement every time. Change the number to shuffle until you find one you like.

## Protecting what matters

Cropping can slice off the top of a head. Mark a focal box on any photo and the layout keeps it fully visible, shifting the crop window around it. If that cannot be done at the requested size, the photo is placed in a frame that matches its shape more closely, and the report says which ones were adjusted.

```ts
photos[1].focus = { x: 0.3, y: 0.1, w: 0.4, h: 0.35 };
const { frames: safe, adjusted } = layout.withReport({
  canvas: { width: 3000, height: 2000 },
  photos,
});
```

## Printing notes

Page edges are often trimmed by a few millimetres at the print shop. Add a margin so that nothing important sits close to the border. The library also warns when a source image would be enlarged beyond its native pixels, since that tends to look soft on paper even when it seems fine on a monitor.

## Performance and size

Because Quusdruslo never opens the image files, it runs quickly even with several hundred photos. You only need their dimensions, which you can read once and cache. For very large sets, ask for multiple pages and it will split the pictures in order, keeping neighbours together so that a holiday still reads from morning to evening.
