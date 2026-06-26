# drankdozijn-lifestyle-images

Public host for DrankDozijn AI **lifestyle** product images plus an `id -> URL`
manifest that Channable reads to fill the feed's `lifestyle_image_link` field.

This repo is **public on purpose**: Channable and Google fetch the image URLs
directly.

## Layout

```
whisky/{id}.jpg     1:1, 1200x1200 JPG, IPTC DigitalSourceType stamped
manifest.csv        columns: id,lifestyle_image_link
```

## Image URL (this is what goes in the feed)

```
https://raw.githubusercontent.com/Markvdeng/drankdozijn-lifestyle-images/main/whisky/{id}.jpg
```

## Rules (summary)

Full SOP lives in the brain at `clients/drankdozijn-lifestyle/profile.md` (also
rendered in the cockpit). The hard rules:

- Google `lifestyle_image_link` spec: square, min 600x600 (we use 1200x1200),
  real-world scene (never plain background), no added text / price / CTA / logos
  / watermarks / borders.
- AI images MUST carry IPTC `DigitalSourceType = trainedAlgorithmicMedia`.
- Alcohol: no people under 25 (ideally no people), responsible depiction.
- The product's own bottle and label must stay exactly correct (generate
  image-to-image off the real product photo).

Spec: https://support.google.com/merchants/answer/9103186
