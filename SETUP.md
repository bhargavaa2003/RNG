# Rama Narayana Gurukulam — Website Setup Guide

## Project Structure

```
gurukulam/
  index.html          ← Open this in your browser
  assets/
    images/           ← Save your images here with these exact filenames
  SETUP.md            ← This file
```

---

## Image Files — Save with these filenames

Place all images in `assets/images/` folder.

| Filename            | Which image                                      | Used in                               |
|---------------------|--------------------------------------------------|---------------------------------------|
| `badge.png`         | Circle logo (tanpura + portrait background)      | Nav bar seal                          |
| `logo.png`          | Horizontal logo (black background)               | Nav bar fallback                      |
| `kvn-1.jpg`         | KVN — black & white, singing (eyes closed)       | Hero bg layer 1, About school         |
| `kvn-2.jpg`         | KVN — seated, formal (olive/green background)    | Lineage portrait — KVN node           |
| `kvn-3.jpg`         | KVN — black & white, seated in contemplation     | About school main photo               |
| `ariyakudi-1.jpg`   | Ariyakudi — seated singing (sepia/B&W)           | Lineage portrait — Ariyakudi node     |
| `ariyakudi-2.jpg`   | Ariyakudi — formal portrait (black & white)      | Parampara honour photo                |
| `pandit-1.jpg`      | Pattabhiram Pandit — blue kurta at mic           | Hero bg layer 2, About guru main      |
| `pandit-2.jpg`      | Pattabhiram Pandit — yellow kurta, arms raised   | About guru side photo                 |
| `pandit-3.jpg`      | Pattabhiram Pandit — gold kurta, singing         | Lineage portrait — Pandit node        |

---

## How to open the website

1. Save all images to `assets/images/` with the filenames above
2. Open `index.html` in any modern browser (Chrome, Firefox, Safari)
3. The website runs entirely in the browser — no server needed

---

## What you'll see

- **Hero** — KVN and Pattabhiram Pandit photos crossfade slowly in the background with a sandalwood wash overlay
- **Lineage section** — Circular portrait rings for Ariyakudi → KVN → Pattabhiram Pandit
- **About page** — 3-photo grid of Pattabhiram Pandit; KVN photos in the school section
- **All sections** — Fade-in as you scroll (scroll reveal animation)
- **Nav badge** — Circle logo in the top-left

---

## Customisation

To change image paths or add more images, edit the constants at the top of the `<script>` block in `index.html`:

```javascript
const LOGO_IMG_PATH = 'assets/images/logo.png';
const BADGE_IMG_PATH = 'assets/images/badge.png';
```

If an image file is missing, the site gracefully falls back to the inline tanpura SVG illustration — nothing will break.