# GDEF and marks in OpenType shaping

[Padauk](https://software.sil.org/padauk) was created in June 2001, before Windows XP was released,
and before the `mymr` and `mym2` OpenType script tags were developed (which came in an even later version of Windows).
[Graphite](https://graphite.sil.org) was used for the text shaping.
Now Padauk has (optional) Graphite shaping and OpenType shaping (`mym2`).

In the project test data for Sanskrit there is a short character sequence.

![](initial/gr.png)

Using [UniView](https://r12a.github.io/uniview/) we can see what characters are being shown.

![](uniview-test.png)

The KA (U+1000) was added to show the advance width of the test sequence.

The shaping rules turn NYA into the glyph for U+1025 MYANMAR LETTER U

![](uniview-u.png)

and the VIRAMA causes the JHA to become a medial form.

In the Graphite (gr) shaping the JHA and the VOWEL SIGN I are positioned using anchors.
In the OpenType shaping (ot) the JHA is moved correctly, but the VOWEL SIGN I is not.

![](initial/cmptxtrender.png)

The comparisons are made using Firefox which supports shaping by both Graphite and OpenType (using HarfBuzz).
Different OpenType engines can shape differently,
so shaping for

- HarfBuzz (from Firefox on Ubuntu 24.04)
- DirectWrite (from Word 365 on Windows 11)
- CoreText (from Safari on iOS 18.6)

is shown.

HarfBuzz | DirectWrite | CoreText
---------|-------------|---------
![](initial/hb.png) | ![](initial/dw.png) | ![](initial/ct.png)


To be able to see the positioning very clearly,
the base anchors on the

- U (where the medial JHA attaches)
- medial JHA (where the VOWEL SIGN I attaches)

were moved down 300 units (with a UPM of 1024).
Note that in the OpenType shaping, the VOWEL SIGN I did not move down, since there is no lookup in the OpenType code for this sequence.

![](debug/cmptxtrender.png)

HarfBuzz | DirectWrite | CoreText
---------|-------------|---------
![](debug/hb.png) | ![](debug/dw.png) | ![](debug/ct.png)

Adding a [mark to mark lookup](https://github.com/silnrsi/font-padauk/commit/c8e0e93c3fede92efd0325b31d1e3276a45c52d8#diff-40c78c41dc77cc4d5541bebbc7747e7be86e4f11c6336295a7dc434b06416455) causes the VOWEL SIGN I to move, but only in CoreText.

HarfBuzz | DirectWrite | CoreText
---------|-------------|---------
![](lookup/hb.png) | ![](lookup/dw.png) | ![](lookup/ct.png)

Classifying the medial JHA as a [mark in GDEF](https://github.com/silnrsi/font-padauk/commit/c8e0e93c3fede92efd0325b31d1e3276a45c52d8#diff-b823d3794335a126b1806ae2d0cb5f9d98530179228e278cedf5d121b66769a5) causes the new lookup to be used in HarfBuzz and DirectWrite.
Some of the changes are good

- VOWEL SIGN I moves in all 3 cases
- the medial JHA moves in DirectWrite now

However, now that the medial JHA is a mark and is used in positioning, it has zero width.

HarfBuzz | DirectWrite | CoreText
---------|-------------|---------
![](mark/hb.png) | ![](mark/dw.png) | ![](mark/ct.png)

Adding width to the medial JHA.
The width is added after the VOWEL SIGN I is attached. HarfBuzz keeps track of the attachment while DirectWrite and CoreText shift the VOWEL SIGN I right due to the medial JHA now having width. HarfBuzz may change this behaviour to [match DirectWrite](https://github.com/harfbuzz/harfbuzz/issues/4596#issuecomment-2220558649).

HarfBuzz | DirectWrite | CoreText
---------|-------------|---------
![](width/hb.png) | ![](width/dw.png) | ![](width/ct.png)

Adding [width to the medial JHA](https://github.com/silnrsi/font-padauk/commit/a8201969b887f828c47a784cc5239c6a9101486e#diff-40c78c41dc77cc4d5541bebbc7747e7be86e4f11c6336295a7dc434b06416455) before (but not after) attaching VOWEL SIGN I (which is what the
[Microsoft script development specs](https://learn.microsoft.com/en-us/typography/script-development/myanmar#features) suggest) improves the shaping in DirectWrite and CoreText.

HarfBuzz | DirectWrite | CoreText
---------|-------------|---------
![](order/hb.png) | ![](order/dw.png) | ![](order/ct.png)

The version of HarfBuzz used to generate the OpenType textual shaping output (such as `u1008.sml: (512, 45)`) in the comparisons with Graphite is a couple of [commits newer](https://github.com/harfbuzz/harfbuzz/commit/3b4336ba70978e97c8a8697ddaed7aa59023d7e4) than 11.3.3. Testing done on 6-7 Aug 2025.

Created 7 Aug 2025
