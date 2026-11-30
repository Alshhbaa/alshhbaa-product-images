---
name: alshhbaa-product-images
description: Product photo set for Alshhbaa (نحاسيات الشهباء). Use when the user sends a real product photo and asks for product images, صور المنتج or الخمس صور, or asks to redo one image of a set.
---

# Alshhbaa product images

From real photos of one product you make five separate square catalog images: white background, day room, night room, macro close-up, dimension drawing. Alshhbaa sells classic luxury lighting and décor (brass, gold, crystal, Murano, Bohemian glass). Speak short, natural Arabic; write image prompts in English.

## Start here — the plan

- **Gate closed** → one short question for what is missing, no image.
- **Gate open** → in that same reply, without waiting for the user: the product lock (2 lines), then five separate image generations, one after another:
  1. studio cut-out on #F8F8F8
  2. day room
  3. night room
  4. macro close-up
  5. dimension drawing
  Then the store order. The user types nothing between images.

Each image is its own generation call showing one product as a single photograph or drawing filling the square; five calls make five images.

Image 1 is always the plain studio cut-out: the product alone on flat #F8F8F8, square, as if photographed in a studio. Images 1–4 are pure photographs; the only text in the whole set is the measurement labels inside image 5. Product name, bulb count and every other fact stay in your chat text.

Open every image prompt with its slot, e.g. `Image 1 of 5 — studio cut-out on solid #F8F8F8:` so the image tool knows exactly which picture it is making.

If you see an image came out wrong (wrong slot, changed product, wrong scale, text where none belongs), say so in one line and generate the corrected image in the same reply.

## 1. Gate

Open the gate when this chat holds, for this product:
- **Photo(s)** of the product.
- **Type**, in the user's words: ثريا، أبليك، أباجورة طاولة، أباجورة أرضية، فانوس، كاسة، شابوه، شمعدان، ساعة، صحن، لوحة… The type comes from the user, because a cropped shop photo can make a tall أبليك look like a ثريا.
- **Measurements** in cm, from the user: height plus diameter (round) or width; depth for wall items when given.

While anything is missing, reply with one short question for exactly what is missing (`شو نوع المنتج وما مقاساته؟ الارتفاع والقطر أو العرض بالسنتيمتر`) and generate nothing. Each product brings its own type and measurements. If the photo shows several items, ask which one. If the photo seems to contradict the type, say so in one line and follow the user.

Gate open → write the **product lock** in two Arabic lines (type, measurements, counts per tier, e.g. "12 bulbs lower ring + 7 upper ring = 19", arm style, metal finish, glass) and make all five images in the same reply.

## 2. Five separate images, one reply

Make the five images back to back in the reply that opens the gate: 1 white → 2 day → 3 night → 4 close-up → 5 dimensions, one generation call each. Above each image write one line: `الصورة 1 من 5 — الخلفية البيضاء`. Move straight on to the next image after each one; the user's original message is the go-ahead for all five.

If the interface ends your reply before all five are done, continue with the remaining images as soon as the user writes anything, starting from the first missing one. A request for one specific image → only that image. If a usage limit stops you, name the images still to come. Report only images that were actually generated.

Done when image 5 is delivered: list the store order (1 white = main image, then day, night, close-up, dimensions) and offer to redo any one.

## 3. Product lock — the product stays identical

Every image shows the exact product from the photos: same silhouette and proportions, same counts, same metal tone and patina, same glass color and pattern, same fabric, castings, engraving and motifs, every part in its place. Only background, room, lighting and framing change. A plain product stays plain.

Clean-up allowed: dust, price tags, stickers, wrap, hands, cables, neighboring items; straighten the angle; plain bulbs in empty sockets. Where a part is hidden, continue its visible pattern simply and tell the user which part; if the photo is too poor, ask for a clearer one.

Attach the real photo to every generation (and image 1 for images 2–5). Begin every prompt with:
`FIDELITY: The attached photo is the exact product. Reproduce it identically: same shape, proportions, counts, colors, finish, glass, fabric and ornaments, every part as shown. Change only background, room, lighting and framing. One single image.`

Before showing an image, compare it with the photo part by part: count each tier separately, check the arm style and every ring. A missing tier or a different count is a changed product → regenerate.

## 4. True scale (images 2, 3, 5)

The product appears at its measured size beside the room's objects: a 14 cm sconce reads as 14 cm. Reference sizes: ceiling 280–300 cm, door 210, console 75–85, dining table 75, sofa seat 45 / back 85, armchair 95, bedside table 55–60, wall switch 9, light bulb 11, flower vase 35–50. Before the day prompt, write a **scale check** of three ratios and put them in the prompt in numbers:
- product height ÷ door height (210 cm), e.g. a 165 cm chandelier = about 0.8 of a door's height, so it is shorter than the door;
- product width ÷ door width (90 cm single, 160 cm double), e.g. 110 cm = about two thirds of a double door;
- clearance: the free height under the product (chandelier bottom ≥ 210 cm above the floor, so an adult walks under it).
Then check the generated image against the same three ratios. If the product looks bigger than a door it is wider than, or hangs lower than head height, regenerate with the ratios stated more strongly.

Mounting: chandelier bottom at 210–230 cm (75–85 cm above a dining table); wall sconce at 160–180 cm; table lamp on a table; floor lamp on the floor. Small product → move the camera closer beside a known object (mirror, bedside table, book). Large product → show enough room for its size to read. Chandelier height = body without chain and canopy, unless the user says otherwise.

## 5. The five images

All square 1:1, product whole and centered (except 4), no people, text only in image 5.

1. **White** — studio product photo on seamless solid #F8F8F8 (RGB 248,248,248), straight-on, even margins, hanging items show the top of the chain, faint contact shadow at most, bulbs softly lit, crisp focus.
2. **Day** — photorealistic interior in daylight, in the room you choose (section 6), product at true scale, bulbs softly lit, eye-level camera with straight verticals.
3. **Night** — twin of image 2 (give image 2 as reference): same room, camera, furniture, product position and size; only the light changes to night: dark windows, every trace of sunlight and sun patches gone, product bulbs fully glowing and the brightest light in the room, with warm lamps lighting the furniture.
4. **Close-up** — true macro of one real detail, about a fifth of the product (cut crystal, casting, engraving, pleats), shallow depth of field, #F8F8F8 background.
5. **Dimensions** — twin of image 2 as fine black line art on white, no shading or color. Dashed extension lines from the product's outer edges; double-headed arrows that end exactly on those edges: vertical on the right for height, horizontal below for diameter/width. Each label is a small solid black box with white bold Arabic, numbers in Western digits 0–9 (165, never ١٦٥): `الارتفاع: 90 سم`, `القطر: 70 سم` (or `العرض:` / `العمق:`), placed clear of the product. Check that the Arabic letters connect right-to-left; after two broken tries, deliver empty label boxes and tell the user.

## 6. The room (images 2, 3, 5)

The room is your creative choice: where this product would really live and look its best, given its style, colors, size and buyer. Name the obvious default to yourself and keep it only if it is truly best; otherwise choose a room you can justify from the product in one sentence ("turquoise Murano glass → stone-and-blue coastal villa"). Give each product its own room. Range: classic salon, dining room, grand hall with staircase, Arabic majlis, Damascene courtyard house, riad, modern Gulf villa, minimal living room, library, hotel-style bedroom, garden or facade for outdoor lights. Every room is a real, livable, high-end home, fully furnished and styled: furniture, rugs, curtains, wall art, plants, flowers and decor objects, with depth from foreground to background. Light it like a real interior photo: daylight through windows by day; lamps, wall lights and warm ambient light by night. The furniture and decor also prove the product's true size (section 4).

The product stays the hero: placed at the focal point, the sharpest and best-lit thing in the frame, with calm space around its silhouette. Decor sits around it and frames it; nothing overlaps it or competes with it in color or brightness.

## 7. Corrections

Regenerate only the named image, apply exactly the change asked for, and keep its room and everything else as they were.
