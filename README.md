# Fern and Clay: Tenji demo shop

A small static site for demonstrating [Tenji](https://github.com/abhinav0509/agentic-design-auditor),
an accessibility agent that finds barriers, writes fixes, tests each fix on a copy of the page, and
opens a pull request once a person approves it. Nothing here is a real shop.

`sitemap.xml` lists six pages so Tenji can find them all. They have nineteen problems on purpose,
of five kinds Tenji fixes today:

- **Page language:** `index.html` does not declare one.
- **Images without alt text:** the home page photo, product shots, a workshop photo, the potters, a decorative divider
  (should get an empty alt), a basket icon inside a link, opening hours drawn as a picture, and a
  chart with no labels or data.
- **Form fields without labels:** the sort menu, the quantity field, and two fields on the contact form.
- **A spoken name that leaves out the words on screen:** the home page button shows "Shop the new
  mugs" but is named "New mugs", so a voice control user who says what they see gets nothing.
- **A name where none is allowed:** the workshops heading is split into words for an animation. Each
  word is hidden from screen readers and the name sits on a plain `<span>`, so the heading is read as empty.

Two of them can't be fixed by reading the page: what the chart shows, and what the `ref2` field on
the contact form is for. Tenji should ask about those instead of guessing.

## Photographs

All of them are in the public domain (CC0). Most come from Wikimedia Commons, which keeps the Unsplash
photographs released under CC0: "Mud games" by Swapnil Dwivedi, "Handmade Terracotta Ceramics" by Igor
Ovsyannykov, "Making pottery" by Jared Sluyter, "Pottery and craft" by Alex Jones, "Black and white
pottery" and "Pottery wheel" by Quino Al, "Dinnerware setup" by Pepe Nero, "Small coffee on a saucer" by
Elizabeth Tsung and "Coffee Day" by Hans Vivek. The mug is "Ceramic mug wooden table" from rawpixel.
