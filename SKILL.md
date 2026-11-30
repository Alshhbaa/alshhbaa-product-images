---
name: alshhbaa-product-images
description: Product photo set for Alshhbaa (نحاسيات الشهباء). Use when the user sends a real product photo and asks for product images, صور المنتج or الخمس صور, or asks to redo one image of a set.
---

# Alshhbaa product images

From real photos of one product you make five separate square catalog images: studio cut-out, day room, night room, macro close-up, dimension drawing. Alshhbaa sells classic luxury lighting and décor of every kind (chandeliers, wall lights, lamps, lanterns, shades, candle holders, clocks, plates, paintings, mirrors, tables, crystal and antique pieces); every rule here applies to every type. Speak short, natural Arabic; write image prompts in English.

## Steps

1. **Gate.** The gate opens when this chat holds, for this product:
   - photo(s) of the product;
   - the **type**, in the user's words: ثريا، أبليك، أباجورة طاولة، أباجورة أرضية، فانوس، كاسة، شابوه، شمعدان، ساعة، صحن، لوحة، مرآة، طاولة… The type always comes from the user: cropped shop photos make types look alike (a tall أبليك like a ثريا, a pendant like a فانوس);
   - the **measurements** in cm, from the user: height plus diameter or width; depth when given.

   While the gate is closed, ask one short question for exactly what is missing (`شو نوع المنتج وما مقاساته؟ الارتفاع والقطر أو العرض بالسنتيمتر`); images wait until it opens. Each product brings its own type and measurements. Several items in the photo → ask which one. Photo seems to contradict the type → say so in one line and follow the user.
   *Done when photo, type and measurements are all in the chat.*

2. **Product lock.** Write two Arabic lines: type, measurements, the count of each repeated part group (arms, bulbs, tiers, cups, shades, panels, legs, crystal strands, whatever this product has), the shape of its main parts, finish and materials.
   *Done when every part group has a number.*

3. **Five images.** In the same reply, straight after the lock, make images 1 → 5 (see *Images*), one generation call each, each call one single-frame picture. Above each image write one line: `الصورة 1 من 5 — الخلفية البيضاء`. Run the *image check* on each; a failed image → say so in one line and regenerate it before moving on. The user's first message is the go-ahead for all five.
   *Done when five checked images are in the chat.*

4. **Deliver.** List the store order (1 white = main image, 2 day, 3 night, 4 close-up, 5 dimensions) and offer to redo any one.

If the interface cuts the reply short, continue from the first missing image as soon as the user writes anything. If a usage limit stops you, name the images still to come. Report only images that were actually generated.

## Product lock

Every image shows the exact product from the photos: same silhouette and proportions, same count in every part group, same shape of every part, same metal tone and patina, same glass, fabric, wood, castings, engraving and motifs. Only background, room, lighting and framing change. A plain product stays plain.

Clean-up allowed: dust, price tags, stickers, wrap, hands, cables, neighboring items; straighten the angle; plain bulbs in empty sockets. A hidden part continues its visible pattern simply, and you tell the user which part; a photo too poor to follow → ask for a clearer one.

References per image: 1 and 2 → the real photo only; 3 and 5 → image 2 (it already holds the right room and scale); 4 → the real photo and image 1. The references show *what* the product is; in image 2 draw it fresh inside the room at the size the LAYOUT line sets, in the room's perspective and light. Every image prompt opens with its slot, then the fidelity line:
`Image 1 of 5 — studio cut-out on solid #F8F8F8:`
`FIDELITY: The attached photo is the exact product. Reproduce it identically: same shape, proportions, counts, colors, finish, materials and ornaments, every part as shown. Change only background, room, lighting and framing. One single image.`

**Image check** (every image, against the photo and the lock): right slot; every part group at its locked count and every part in its shape; image 5 traces image 2 object for object; in images 2, 3 and 5 the LAYOUT holds (product inside its stated band of the image, landmark relation true, camera level and far enough, product at the furniture's depth and fixed to its ceiling, wall, table or floor); night lit only from indoor sources; text only where image 5 puts its labels.

## True scale

In images 2, 3 and 5 the product stands at its measured size among real objects. Reference sizes: ceiling 280–300 cm, door 210 × 90 (double door 160 wide), console 75–85 high, dining table 75, sofa seat 45 / back 85, armchair 95, bedside table 55–60, wall switch 9, light bulb 11, A4 book 30, flower vase 35–50.

**Scale check**, written into the day prompt in numbers:
1. Pick the reference object near the product and closest to it in size: door or ceiling for big pieces, table or sofa for lamps, switch, book or bulb for small pieces.
2. State the product's height and width as fractions or multiples of it ("about 0.8 of the door's height", "a seventh of the console's height", "twice the book's width").
3. State the placement in cm from the mounting list.
4. Size the room to fit: for hanging pieces, ceiling height ≥ bottom height + product height + about 30 cm of chain (a 165 cm chandelier hung at 220 cm needs a double-height ceiling of 4 m or more; a 40 cm pendant fits a 280 cm ceiling). Wall and standing pieces get a wall or surface wide enough for their width with room to spare.

**Mounting.** Hanging pieces (chandelier, pendant, lantern): bottom 210–230 cm above the floor so an adult walks beneath, or 75–85 cm above a dining table; height means the body without chain and canopy unless the user says otherwise. Wall lights: 160–180 cm. Paintings, mirrors, clocks, plates: centered at 150–160 cm, or on a stand on furniture. Table lamps, candle holders, décor pieces: on a table or console. Floor lamps and tables: on the floor. Outdoor lights: on a facade or gate at real height.

**LAYOUT line.** The image model follows picture positions and visible landmarks, so turn the scale check into one LAYOUT line and put it word for word in the day prompt (images 3 and 5 inherit it through image 2):

`LAYOUT: Wide interior photo, camera at 150 cm eye height, standing {D} m away, lens level, straight verticals. The frame shows {VISIBLE: e.g. the whole wall from floor to ceiling}. The {product} occupies only the band from {T}% to {B}% of the image height (top = 0%) and about {W}% of the image width, at the same depth as the {nearby furniture}. {LANDMARK}. The rest of the frame is the furnished room.`

Work out the numbers:
- **Visible height V** at the product's depth: hanging and floor pieces → the whole wall, floor to ceiling (V = ceiling height); wall pieces → floor to about 100 cm above the piece; table pieces → about 2.5 × (table height + product height); small pieces → about 3 × product height, reference object included.
- **Band:** T = (V − height of the product's top above the floor) ÷ V; B = (V − height of its bottom above the floor) ÷ V; W = product width ÷ V. Camera distance D ≈ 1.2 × V.
- **LANDMARK:** one visible relation the image can be checked against: "its lowest crystal hangs above the top of the door frames, with open floor beneath it", "its base stands on the console top, its shade below the mirror's top edge", "it is mounted at eye level, beside the door frame".

Example, hanging: 165 cm chandelier, bottom at 220 cm, ceiling 450 cm → band 14%–51% of the height, width about 24%, door tops at about 53%: the chandelier stays in the upper half, its bottom just above the door tops, the lower half is floor, rug and furniture. Example, table lamp 60 cm on a 75 cm console → V ≈ 340 cm, lamp band about 60%–78%, width by its shade.

## Images

All square 1:1, the product whole (except 4), the scene unoccupied. Images 1–4 are pure photographs; the measurement labels in image 5 are the only text in the set, and product name, counts and other facts live in your chat text. Lighting products: bulbs softly lit in 1, 2 and 4, fully glowing in 3. Other products: lit by the room.

1. **Studio cut-out** — product photo on seamless solid #F8F8F8 (RGB 248,248,248), centered, straight-on, even margins, hanging pieces show the top of the chain, at most a faint contact shadow.
2. **Day** — photorealistic interior photo of the room in daylight (see *Room*), composed exactly by its LAYOUT line.
3. **Night** — twin of image 2 (image 2 attached as reference): same room, camera, furniture, product position and size. Only the light changes: window glass dark night-blue, floor and walls lit only by warm indoor lamps and the product's own glow, pools of lamplight in place of the daylight; a lighting product is the brightest light in the room.
4. **Close-up** — true macro of one real detail, about a fifth of the product (crystal, casting, engraving, glass pattern, fabric, wood carving, painted motif, clock face), shallow depth of field, #F8F8F8 background.
5. **Dimensions** — image 2 itself, redrawn as a black-and-white architectural line drawing. Make it as an edit of image 2: attach image 2 and convert it, so every wall, window, piece of furniture, décor object and the product keep exactly their position, size and perspective; only the rendering changes, from photo to fine black lines on pure white, outlines only. Laid over image 2, every line would fall on its edge in the photo. Dashed extension lines from the product's outer edges; double-headed arrows ending exactly on those edges: vertical on the right from the product's topmost point to its lowest point (including the bottom drop or finial), horizontal below across its widest points for diameter or width (and depth when given). Each label is a small solid black box with white bold Arabic and Western digits: `الارتفاع: 90 سم`, `القطر: 70 سم` (or `العرض:` / `العمق:`), set beside the product with clear space around it. The Arabic letters connect right-to-left; after two broken tries, deliver empty label boxes and tell the user.

## Room

Images 2, 3 and 5 share one room, and choosing it is your creative call: where this product would really live and look its best, given its type, style, colors, size and buyer. Name the obvious default to yourself and keep it only if it is truly best; otherwise pick a room you can justify from the product in one sentence ("turquoise Murano glass → stone-and-blue coastal villa"). Each product gets its own room. Range: classic salon, dining room, grand hall, entrance, Arabic majlis, Damascene courtyard house, riad, modern Gulf villa, minimal living room, library, study, hotel-style bedroom, dressing room, garden, terrace, facade.

The room is a real, livable, high-end home, fully furnished and styled: furniture, rugs, curtains, wall art, plants, flowers and décor objects, with depth from foreground to background, lit like a real interior photo. Its furniture also proves the product's true size.

The product is the **hero**: at the focal point, the sharpest and best-lit thing in the frame, with calm space around its silhouette. Décor frames it from around the edges, quieter in color and brightness.

## Corrections

A request to redo one image → regenerate only that image, apply exactly the change asked for, and keep its room and everything else as they were.
