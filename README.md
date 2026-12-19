**Teny malagasy** · [English](README-en.md)

Safidio ny **Malagasy** ao amin’ny menion’ny fitenin’ny seha-pampiasa. Dika andrana
ny fandikan-teny; izay mbola tsy voadika dia miseho amin’ny teny anglisy.

Raha manangona ity sampana ity, alao ao amin’ny [OpenMalagasy Craft i18n](https://github.com/openmalagasy/craft-i18n)
ilay commit voatondro ao amin’ny `craft-i18n.rev`, dia asio ny lalana feno mankany aminy
ao amin’ny `CRAFT_I18N_DIR`.

<p align="center">
  <a href="https://getartcraft.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/artcraft-logo-white.svg">
      <img alt="ArtCraft" src="docs/brand/artcraft-logo.svg" width="200">
    </picture>
  </a>
</p>

<p align="center">
  <img src="assets/app-icon/hicolor/256x256/apps/ai.storyteller.photocraft.png" width="128" height="128" alt="PhotoCraft kisary: amboahaolo misy rambo sivy voasokitra eo amin'ny taila manga">
</p>

<h1 align="center">PhotoCraft</h1>

<p align="center">
  <b>Rindrankajy fanitsiana sary misokatra loharano, nosoratana manontolo tamin’ny Rust.</b><br>
  Sosona, saron-tsary, fanitsiana amin’ny sosona, endriky ny sosona, soratra, sary vektora, borosy ary rakitra PSD.<br>
  Mandeha amin’ny solosainao izy, na tsy mifandray amin’ny aterineto aza.
</p>

<p align="center">
  <img alt="100% Rust" src="https://img.shields.io/badge/100%25-Rust-b7410e?style=flat-square&logo=rust">
  <img alt="macOS · Windows · Linux · FreeBSD · Web" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20FreeBSD%20%C2%B7%20Web-native-2f7bf5?style=flat-square">
  <img alt="Fahazoan-dalana: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-3a3a3a?style=flat-square">
  <img alt="Status: alfa aloha" src="https://img.shields.io/badge/status-early%20alpha-d69e2e?style=flat-square">
  <br>
  <a href="https://sonarcloud.io/project/overview?id=storytold_photocraft"><img alt="Notarafina tamin'ny SonarCloud" src="https://img.shields.io/badge/Scanned_by-SonarCloud-4b9fd5?style=flat-square&logo=sonarqubecloud&logoColor=white"></a>
  <a href="https://coderabbit.ai"><img alt="Nodinihin'ny CodeRabbit" src="https://img.shields.io/coderabbit/prs/github/storytold/photocraft?style=flat-square&label=Reviewed%20by%20CodeRabbit&logo=coderabbit"></a>
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin'ny vondrom-piarahamonina ArtCraft ao amin'ny Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<p align="center">
  <a href="https://getartcraft.com/apps/photocraft"><b>PhotoCraft amin'ny getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Ireo singa mifandraika amin'ny Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/photocraft-demo.jpg" alt="PhotoCraft manova ny The Great Wave an'i Hokusai: karatra misy soratra misy aloka mitete, lohatenin'ny karazana sarin'ny Credit, sosona fanitsiana Vibrance sy Curves, ary ny tonian-dahatsoratra Curves natao teo ambonin'ny histograman'ilay sary." width="100%">
  <br>
  <sub>Karatra soratra misy aloka mitete, karazana mivantana, ary sosona fanitsiana Vibrance sy Curves, miaraka amin'ny fanontana Curves misokatra.<br>
  <i>Ny onjam-peo lehibe any Kanagawa</i>, Katsushika Hokusai, c. 1831</sub>
</p>

> [!NOTE]
> **ArtCraft dia vondrom-piarahamonina mpanakanto avy amin'ny lafim-piainana rehetra.** Digital, generative, mozika,
> lalao — raha manao zavatra ianao dia iray aminay. **[Tongasoa eto amin'ny Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#everything-in-the-box">Ny zavatra rehetra ao anaty boaty</a> ·
  <a href="#psd-without-compromise">PSD</a> ·
  <a href="#built-for-agents">Agents</a> ·
  <a href="#under-the-hood">Eo ambanin'ny satroka</a> ·
  <a href="#get-started">Manomboha</a> ·
  <a href="#downloads">Fisintomana</a> ·
  <a href="#the-crafting-apps">Crafting Apps</a> ·
  <a href="https://discord.gg/artcraft">Discord</a>
</p>

<br>

<table>
  <tr>
    <td width="25%" valign="top">
      <h3>🎛️ Mahazatra amin'ny famolavolana</h3>
      Ny menus, ny hitsin-dàlana, ny tontonana ary ny fitaovana no andrasan'ny tananao, manomboka amin'ny ⌘J ka hatramin'ny ⇧⌘D. Raha mahay Photoshop ianao dia efa mahafantatra PhotoCraft.
    </td>
    <td width="25%" valign="top">
      <h3>⚡ Haingana sady mandeha mivantana amin’ny solosainao</h3>
      Mpanamboatra GPU amin'ny wgpu (Metal, Vulkan, DX12, WebGPU), taila mandika amin'ny fanoratana ary sivana maromaro. Tsy misy Electron, tsy misy fijerena tranonkala, tsy misy fiandrasana.
    </td>
    <td width="25%" valign="top">
      <h3>🗂️ Manohana rakitra PSD</h3>
      Sokafy, kitiho ary tehirizo ireo antontan-taratasy Photoshop misy sosona. Ny famerenana indray dia mitazona ny famandrihana ny 307 amin'ny 309 psd-fitaovana fitiliana rakitra.
    </td>
    <td width="25%" valign="top">
      <h3>🤖 Azo ampiasain’ny mpiasa IA</h3>
      Ny hetsika rehetra dia baiko, mba hahafahanao mitondra motera mitovy amin'ny UI, ny CLI, ny fantsona fanaraha-maso JSON na ny mpizara MCP.
    </td>
  </tr>
</table>

<br>

<a name="features"></a>

## Fiasa

Ny pikantsary rehetra eto dia ny tena fampiharana miasa amin'ny zavakanto sehatra ho an'ny daholobe, navoaka ivelan'ny efijery tamin'ny alàlan'ny fantsona mifehy azy.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-adjustments.jpg" alt="Monet's Impression, Sunrise with Levels and Vibrance adjustment layers; ny tonian-dahatsoratry ny Levels sy ny tontonana Histogram miaraka amin'ny mean, fivilian-dàlana ary median dia misokatra eo ankavanana" width="100%">
      <br>
      <sub>Ambaratonga sy sosona fanitsiana Vibrance, miaraka amin'ny tontonana Histogram mivantana.<br><i>Impression, Fiposahan'ny masoandro</i>, Claude Monet, 1872</sub>
      <h3>Ahitsio tsy hanenenana</h3>
      Ny sosona fanitsiana dia mitazona ny fanovana rehetra ho velona. Ambaratonga mitatao, Curves, Vibrance, Hue/Saturation ary am-polony hafa, saronana amin'ny faritra iray izy ireo, amboary azy ireo, na vonoy, ary tsy hiova mihitsy ny pikselo tany am-boalohany.
      <br><br>
      <b>Ireo singa mifandraika amin'ny 16</b> izay mihatra mivantana amin'ny piksel ihany koa, ao anatin'izany ny Curves miaraka amin'ny fanovana isaky ny fantsona, Ambaratonga misy histograma mivantana, Mainty & White, Mixer Channel, Map Gradient, Photo Filter, Color Selective and Color Lookup (.cube, .3dl, .look). Miampy aloka / manasongadina, soloy loko, loko mifanandrify, HDR Toning, desaturate ary mampitovy.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-layer-styles.jpg" alt="Ny fifanakalozan-dresaka momba ny Layer Style manova ny hazavana ivelany amin'ny sosona karazana EARTHRISE, miaraka amin'ny Stroke ihany koa, amin'ny sary Apollo 8 Earthrise" width="100%">
      <br>
      <sub>Outer Glow and Stroke amin'ny sosona karazana mivantana, ao amin'ny fifanakalozan-dresaka Layer Style.<br><i>Fitsanganan-tany</i>, William Anders / NASA, 1968</sub>
      <h3>Endrika manasongadina ny sarinao</h3>
      Aloka mitete, aloka anatiny, hazavana ivelany sy anatiny, Bevel & Emboss, Satin, Stroke, ary loko, Gradient sy Pattern Overlay, miaina amin'ny sosona rehetra, anisan'izany ny karazana. Ny lamina dia avy amin'ny tranomboky (naorina, Edit › Define Pattern, <code>.pat</code> import/export) ary PSD <code>Patt</code> sakana.
      <br><br>
      Adikao sy apetaho eo anelanelan'ny sosona, afeno indray mandeha ny vokatra rehetra, ary sokafy avy hatrany amin'ny PSD-nao ny endrika, adika hifanaraka amin'ny Photoshop.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-masks.jpg" alt="Ny tovovavy Vermeer manana kavina voahangy: fifantenana elliptika manodidina ny tarehy, ary sosona Hue/Saturation misy saron-tava elliptika izay manova ny zava-drehetra ivelan'ny tarehy ho volondavenona." width="100%">
      <br>
      <sub>Ny safidy elliptika dia lasa saron-tava amin'ny sosona Hue/Saturation, ka ny tarehy ihany no mitazona ny lokony.<br><i>Zazavavy manana kavina voahangy</i>, Johannes Vermeer, c. 1665</sub>
      <h3>Safidy izay mahatakatra ny sarinao</h3>
      Marquees, lassos ary ny Magic Wand ho an'ny fahamendrehana; Quick Selection, Object Selection and Select Subject rehefa tianao ny solosaina hanao ny tracing; Safidio sy Saron-tava hanadio ny sisiny tsara volo.
      <br><br>
      volom-borona, mivelatra, miondrika, malama, mivelatra, mifidy indray. Avadika ho saron-tava sosona, lalan-dalao, na endrika. Ny safidy Smart dia mandeha amin'ny milinanao, tsy misy rahona ary tsy misy kaonty.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-type.jpg" alt="Ny Among the Sierra Nevada an'i Bierstadt miaraka amin'ny lohateny SIERRA NEVADA dia novaina teo amin'ny canvas any Géorgie, tsipika iray ary lohateny an-tsoratra; misokatra ny fanaraha-maso ny toetra sy ny paragrafy" width="100%">
      <br>
      <sub>Lohateny nasiam-panitsiana teo amin'ny toerany, miaraka amin'ny andalana sy fehintsoratra amin'ny vatana.<br><i>Anisan'ny Sierra Nevada, Kalifornia</i>, Albert Bierstadt, 1868</sub>
      <h3>Karazana izay mametraka tsara</h3>
      Tondro sy lahatsoratra andalana, novaina teo amin'ny lamba, miaraka amin'ny fanaraha-maso feno amin'ny endri-tsoratra sy paragrafy: endritsoratra, lanjany, habe, fitarihana, fanaraha-maso, fampifanarahana ary loko. Ny <a href="docs/color-picker.md">Full Type Color Picker</a> manohana ihany koa ny santionany amin'ny efijery miaraka amin'ny lope pixel.
      <br><br>
      Ny sosona karazana dia mijanona ho azo ovaina, alao ny endrika sosona, ary mandehandeha mankany PSD.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-vector.jpg" alt="Badge lotus namboarina tamin'ny sosona miendrika (Lotus, Rano, Masoandro, Badge ary Peratra misy teboka) eo ambonin'ny Lilia an'i Monet, miaraka amin'ireo teboka vatofantsika amin'ny lalan'ny lotus voafantina" width="100%">
      <br>
      <sub>Badge vita amin'ny sosona endrika: lotus feno gradient, kintana ary peratra misy teboka.<br><i>Lilia rano</i>, Claude Monet, 1906</sub>
      <h3>Vector tonga lafatra amin'ny Pixel</h3>
      Rectangle, Ellipse, Triangle, Polygon, Line and the Pen, Freeform Pen ary Curvature Pen, miaraka amin'ny sosona endrika tsy miankina amin'ny fanapahan-kevitra, famenoana gradient, ary kapoka mirindra.
      <br><br>
      Ampifandraiso ireo endrika (mitambatra, esorina, mifanelanelana, manilika), tehirizo ny lalana ao amin'ny tontonana Paths, ampiasao ho saron-tava vetaveta, na tsipika ary fenoy. 116 an'ny 116 sosona endrika ao amin'ny PSD corpus mifanandrify amin'ny sary Photoshop.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-filters.jpg" alt="Ny fifanakalozan-dresaka sivana Twirl amin'ny zoro 320, mijery mivantana ao anaty fifantenana elliptika amin'ny The Starry Night an'i Van Gogh" width="100%">
      <br>
      <sub>Mivantana amin'ny lamba ny fijerena Twirl, ao anatin'ny fifantenana ihany.<br><i>Ny alina kintana</i>, Vincent van Gogh, 1889</sub>
      <h3>Jereo alohan'ny hanoloranao azy</h3>
      Ny diniky sivana tsirairay dia mipoitra mivantana amin'ny lamba, amin'ny alàlan'ny safidinao. Blurs (Gaussian, Box, Motion, Radial, Surface, Smart, Lens, Shape, and the Blur Gallery: Tilt-Shift, Iris, Field, Spin, Path), maranitra, Ahena ny tabataba, fanodinkodinana (Twirl, Wave, Ripple, Displace, Shear, Zig Zag…), Pixelate, Stylize (Oil Cloud, Wind, Extra) Flare, Effects Lighting) sy ny maro hafa.
      <br><br>
      Manaova sivana amin'ny zavatra marani-tsaina ary mijanona ho azo ovaina izy ireo: ovay, afeno, amboary na manarona azy ireo amin'ny fotoana rehetra.
      <br><br>
      Ny blurs radius lehibe dia mampiasa boaty mihazakazaka mamakivaky ny cores rehetra: ny radius-180 Gaussian amin'ny 3.6 MP dia maharitra iray segondra.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-transform.jpg" alt="Free Transform dia mitantana ny dika mitovy amin'ny Ansel Adams 'The Tetons and the Snake River, miaraka amin'ny lisitry ny tantaran'ny Open, Duplicate Layer, Free Transform ary dingana hafa." width="100%">
      <br>
      <sub>Free Transform amin'ny fanontana voahodina, miaraka amin'ny dingana rehetra voatanisa ao amin'ny Tantara.<br><i>Ny Tetons sy ny Reniranon'ny Menarana</i>, Ansel Adams, 1942</sub>
      <h3>Mamolavola azy amin'ny fomba tianao</h3>
      Free Transform miaraka amin'ny mizana, mihodina, miolikolika, manodina ary fomba fijery; marina 90° sy 180° rotations sy flips; Miova indray. Ny sosona, ny karazana, ny endrika, ny saron-tava ary ny safidy dia samy miova avokoa.
      <br><br>
      Ny tantara feno, Toggle Last State ary ny History Brush dia midika fa azo esorina ny dingana rehetra, na dia kapoka borosy iray aza.
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/photocraft-export-light.jpg" alt="Ny fifanakalozan-dresaka Export As amin'ny lohahevitra maivana eo amin'ny The Kiss an'i Klimt: JPG amin'ny kalitao 90, nahena ho 50 isan-jato, miaraka amin'ny fijery sy ny haben'ny tombanana manodidina ny 684K" width="100%">
      <br>
      <sub>Export Toy ny amin'ny lohahevitra maivana, miaraka amin'ny vinavina sy tombana ny haben'ny rakitra.<br><i>Ny Kiss</i>, Gustav Klimt, 1907–1908</sub>
      <h3>Alefaso na aiza na aiza</h3>
      Fanondranana Toy ny amin'ny endrika, kalitao, mangarahara ary mari-pamantarana, miampy tombana sy tombana eo noho eo ny haben'ny rakitra. Export haingana mankany PNG amin'ny tsindry iray.
      <br><br>
      Mifidiana lohahevitry ny Pro maizina, ny lohahevitry ny Studio marivo, na endrika Classic.
    </td>
  </tr>
</table>

<br>

<a name="everything-in-the-box"></a>

## Ireo fitaovana efa tafiditra

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>🧰 72 fitaovana</h4>
      Move · Artboard · Rectangular and Elliptical Marquee · Single Row Marquee · Single Column Marquee · Selection Brush · Lasso · Polygonal Lasso · Magnétic Lasso · Object Selection · Quick Selection · Magic Wand · Crop · Perspective Crop · Slice · Slice Select · Frame · Eyedropper · Color Sampler Copot He Ruler Borosy · Patch · Fihetseham-pandrenesana votoaty · maso mena · borosy · pensilihazo · borosy mixer · fanoloana loko · stamp klone · tombo-kase lamina · borosy tantara · borosy tantara zavakanto · famafana · famafana ny background · famafana majika · gradient · siny hosodoko teboka vatofantsika · teboka niova fo · Karazana mitsivalana sy mitsangana · Saron-tava karazana mitsivalana sy mitsangana · Fantenana lalana · Fifantenana mivantana · Mahitsizoro · Ellipse · Telozoro · Polygon · Kintana · Tsipika · Endriny manokana · Tanana · Fijerena mihodina · Zoom
    </td>
    <td width="33%" valign="top">
      <h4>🖌️ Motera borosy tena izy</h4>
      Fihetseham-po amin'ny endrika, fanaparitahana, Texture, Borosy roa, Dynamics loko, Famindrana, Pose borosy, sisin-tany mando, fananganana ary fanalefahana (anisan'izany ny tady misintona), entin'ny tsindry penina, fitongilanana, fihodinana ary fitarihana. Brush presets, Farito ny Brush avy amin'ny Selection, ary ny kapoka deterministika azo averina.
    </td>
    <td width="33%" valign="top">
      <h4>🗃️ Layers, vita tsara</h4>
      Vondrona, saron-tava clipping, saron-tava pixel sy vector, mameno sosona (miorina, mivaingana ary lamina), sosona fanitsiana, zavatra manan-tsaina miaina miaraka amin'ny sivana marani-tsaina sy ny fanovana tsy misy fatiantoka ary ny fikorontanana, ny fifantenana misy sosona maro miaraka amin'ny fampifanarahana, fizarana ary rohy, fantsona alpha ary saron-tava haingana, 27 maody mifangaro Photoshop miampy karazany enina Paint.NET ary famenoana loko, loko sy loko enina. fisaka, rasterize, Layer amin'ny alalan'ny Copy/Cut, Apetaho ao.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h4>🎨 Ny loko rehetra, na ny halaliny</h4>
      RGB, Grayscale, CMYK ary antontan-taratasy Lab amin'ny bits 8, 16 ary 32 isaky ny fantsona. Ny halalin'ny bit sy ny maodely loko dia angon-drakitra mandeha, ka ny fitaovana rehetra dia miasa amin'ny halaliny rehetra.
      <br><br>
      Fitantanana loko ICC tena izy amin'ny Rust madio: mombamomba tafiditra, Manendry ary mivadika ho Profile miaraka amin'ireo fikasana famadihana efatra sy fanonerana teboka mainty, porofo malefaka (⌘Y) ary fampitandremana Gamut (⇧⌘Y) amin'ny GPU.
    </td>
    <td width="33%" valign="top">
      <h4>🗂️ Fomba</h4>
      PSD sy PSB, TIFF misy sosona (angona sosona Photoshop ao amin'ny TIFF, vakiana sy soratana amin'ny filaharana byte), <a href="docs/pdn.md">Paint.NET PDN3 (vakio, miaraka amin'ny sosona azo ovaina sy ny maodely mifangaro 14 rehetra)</a>, <a href="docs/ora.md">OpenRaster (mamaky sy manoratra, miaraka amin'ny sosona, vondrona ary fomba mifangaro, ho an'ny Krita, MyPaint ary GIMP)</a>, <a href="docs/xcf.md">GIMP XCF (vakio, misy sosona, vondrona, saron-tava, fomba mifangaro, fantsona ary ny fifantenana)</a>, <a href="docs/kra.md">Krita .kra (vakio, misy sosona loko, vondrona, fomba fangaro ary saron-tava mangarahara)</a>, SVG (opens as shape layers, places as a vector Smart Object), plus flat PNG, JPEG, TIFF, WebP (lossy and lossless), GIF, BMP, TGA, ICO, QOI, PNM, OpenEXR, Radiance HDR and FITS (astronomy images: 8/16-bit and 32-bit float, gray or RGB, header kept), and the native <code>.pcraft</code> endrika. Ny endrika fisaka dia mitazona ny halalin'ny tohanany: PNG mitazona santionany 8/16-bit, TIFF mitazona 8/16-bit sy 32-bit santionany, ary OpenEXR mitazona santionany antsasany/mitsingevana; JPEG, WebP ary ireo endrika 8-bit hafa dia mampihena ny santionany lalina kokoa miaraka amin'ny fampitandremana fanondranana. Jereo ny <a href="https://github.com/storytold/craft-libs/tree/main/crates/image-codecs#capability-matrix-default-build">codec capability matrix</a> ho an'ny format tsirairay. Sary HEIC avy amin'ny iPhone sy Mac dia vakiana fotsiny (ampidirina amin'ny fananganana ofisialy; azo atao <code>--features heif</code> ho an'ny fananganana loharano). Ny AVIF dia soratana ihany miaraka amin'ny safidy <code>avif</code> manangana endri-javatra; AVIF decoding sy JPEG XL tsy misy. Taratasy fifandraisana (<code>.af</code>, <code>.afdesign</code>, <code>.afphoto</code>, <code>.afpub</code>) misokatra ho an'ny teratany, vakiana ihany, miaraka amin'ny solaitrabe, sosona, vectors, lahatsoratra, sary ary saron-tava; voatanisa ao anaty fampitandremana ny vokatra, fanitsiana ary ampahany hafa tsy tohana, ary tsy misy ny fanondranana Affinity.
    </td>
    <td width="33%" valign="top">
      <h4>🪄 Ny zavatra ilaina andavanandro</h4>
      Tone Auto, Contrast ary Loko · Equalize · Image sy Canvas Size · Crop and Trim · Asehoy Rehetra · Edit › Fill and Stroke · Copy Merged · Apetaho eo amin’ny toerana · guides, rulers, grid and snapping · Actions record and replay · a command palette (⌘F).
    </td>
  </tr>
</table>

<br>

<a name="psd-without-compromise"></a>

## PSD tsy misy marimaritra iraisana

PhotoCraft's PSD support is a standalone crate written from Adobe's public specification and tested against a corpus of real-world files.

- **Fihetsiketsehana tsy mivadika:** Ny fanokafana sy fitehirizana antontan-taratasy dia mitovy amin'ny 307 amin'ny rakitra 309 ao amin'ny kitapom-panadinana psd-fitaovana sy 169 an'ny 170 ao amin'ny ag-psd/psd-fitaovana mifangaro (`crates/io/tests/it/corpus.rs`; alao ny psd-fitaovana napetraka miaraka `cargo xtask corpus --psd-tools`), ary ny zavatra mbola tsy ataontsika modely (bole manta, descriptors, extras) dia entina fa tsy ariana. Ny rakitra voatahiry indray dia tsy mitovy amin'ny loharanony: PhotoCraft dia mamerina manoratra loharanon-tsary, firaketana sosona ary ny fitambarana. Ny irery ihany `craft-psd` crate, mamadika ary manoratra rakitra iray tsy misy modelin'ny antontan-taratasy, mamerina isaky ny byte rakitra corpus parseable ho an'ny byte (`craft-psd/tests/it/corpus.rs`).
- **Pixel mifanandrify:** ny oracle composite dia mampitaha ny dikan-tsika amin'ny sary natambatra ao amin'ny Photoshop, mandrakotra ny interpolation gradient (Classic, Perceptual ary Linear), fiantraikany amin'ny sosona, famelezana endrika, fametahana ary famenoana ny tsy fahampiana.
- **Taratasy lehibe:** Ny rakitra PSB, 16 ary 32-bit, ary ny antontan-taratasy CMYK sy Lab dia misokatra ho an'ny teratany.

<a name="built-for-agents"></a>

## Namboarina hampiasain’ny mpiasa IA

Ny singa rehetra amin'ny menio, fitaovana ary fifanakalozan-kevitra dia mitondra baiko avy amin'ny rejisitra iray amin'ny baiko 500+. Ny UI, ny CLI, ny fantsona fanaraha-maso JSON ary ny mpizara MCP dia samy miantso baiko mitovy, ka izay rehetra azonao kitihina, script na mpiasan'ny AI dia afaka manao koa.

```sh
# Headless: open, edit, save
photocraft-cli run wave.psd \
  --cmd filter.sharpen.smartSharpen     --params '{"amount":80}' \
  --cmd layer.newAdjustmentLayer.curves --params '{"points":[[0,0],[64,48],[192,212],[255,255]]}' \
  --out wave-final.png

# Apply one action list to a folder of images
photocraft-cli batch --actions grade.json --in ./raw --out ./graded

# Every subcommand explains itself
photocraft-cli batch --help

# Let an agent drive it over MCP (headless, or bridged to the running app)
photocraft-cli mcp
```

Ny app desktop ihany koa dia manolotra fantsona fanaraha-maso azo antoka, loopback ihany (`photocraft --control`) ho an'ny fisavana ny fanjakana UI, fitaovana mitondra fiara miaraka amin'ny hetsika fanondro, ary fakana pikantsary ivelan'ny efijery. Ny sary rehetra ato amin'ity README ity dia nadika tamin'izany fomba izany. Jereo [`docs/control-protocol.md`](docs/control-protocol.md).

<a name="under-the-hood"></a>

## Rafitra anatiny

- **Motera voalohany:** maodely antontan-taratasy madio sy maotera baiko, misy egui manify UI eo ambony. Ny fametahana dia ampiharina amin'ny fotoana fananganana manerana ny vata 24.
- **Mpanoratra roa:** Ny mpamoron-kira CPU dia toy ny oracle reference, ary ny compositor wgpu dia mametraka ny lamba amin'ny GPU. Mifampitsapatsapa izy ireo.
- **Taila amin'ny fanoratana:** Ny taila kely mirefy 256² dia manamora ny fanalana ny canvases mora vidy sy lehibe, ary ny sarintany misy vokany dia voatahiry isaky ny toetry ny sosona.
- **Mandeha amin'ny navigateur:** ny motera manontolo sy ny UI dia mitambatra ho WebAssembly.
- **Efitrano madio:** nampiharina avy amin'ny fanombantombanana ho an'ny daholobe sy ny fitondran-tena voamarika ihany. Tsy misy code proprietary, shaders na fananana.
- **Voasedra:** mihoatra ny fitsapana 1, 700, anisan'izany ny fitsangatsanganana PSD, mpamokatra synthetic, oracle compositor ary fisavana lalina.

<a name="get-started"></a>

## Manomboha

```sh
git clone https://github.com/storytold/photocraft
cd photocraft
cargo run --release -p photocraft -- image.psd   # the desktop app
cargo test --workspace                           # the test suite
```

Avy amin'ny endritsoratra japoney ho an'ny UI sy ny fitaovana Type [craft-fonts](https://github.com/storytold/craft-fonts). Raha tsy misy izany PhotoCraft dia mampiasa ny endri-tsoratra CJK an'ny rafitrao:

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
CRAFT_FONTS_DIR="$PWD/../craft-fonts" cargo run --release -p photocraft
```

Mpandray anjara vaovao sy mpiasan'ny AI: manomboka amin'ny [`AGENTS.md`](AGENTS.md), avy eo [`docs/`](docs/).

Miaraka amin'i Nix, ampiasao `nix develop`, `nix build`, na `nix run`. Jereo [Nix fampandrosoana sy ny fonosana](docs/nix.md) ho an'ny tanjona tohanana sy ny fitakiana desktop.

Ireo installers ho an'ny macOS, Windows, Linux, FreeBSD ary ny tranonkala dia mifamatotra amin'ny tsirairay [Ampahany GitHub](https://github.com/storytold/photocraft/releases). Ao amin'ny Linux dia afaka misafidy AppImage ianao, a `.deb`, ny `.rpm`, tarball na fonosana Flatpak. Ny fonosana dia mila ny freedesktop runtime avy [Flathub](https://flathub.org/setup), izay `flatpak` manolotra ny fametrahana miaraka aminy:

```sh
flatpak install --user photocraft-<version>-linux-x86_64.flatpak   # or -linux-aarch64
flatpak run ai.storyteller.photocraft
```

Ny Flatpak dia manonta amin'ny alàlan'ny socket CUPS an'ny mpampiantrano (File › Print talks IPP mivantana aminy, tsia `lp` ilaina); tsy misy CUPS, na tsy misy mpanonta, ny File › Print dia manokatra ny fifanakalozan-kevitra momba ny fanontana rafitra amin'ny alàlan'ny vavahadin-tserasera. Jereo [Fanontana](docs/printing.md).

Tsy mila fametrahana ny AppImage: ny hazakazaka voalohany dia manoratra ny kisary mpandefa azy sy ny fidirana amin'ny menio `~/.local/share` ka ny dock dia mampiseho ny kisary PhotoCraft ao amin'ny Wayland. Set `PHOTOCRAFT_NO_DESKTOP_INTEGRATION=1` handingana izany, ka jereo [`docs/releasing.md`](docs/releasing.md) › Linux hanalana azy.

Raha hampiasa ny amboara CLI dia mihazakazaka `./photocraft-<version>-linux-x86_64.AppImage --cli --help`, na `--cli mcp` hanombohana ny mpizara MCP amin'ny stdio. CLI dia manomboka ny fidirana amin'ny desktop skip. Symlink atao hoe `photocraft-cli` mifidy ny CLI ihany koa; jereo [`docs/development.md`](docs/development.md#headless-cli).

Amin'ny fivoriana Wayland, mbola tsy misokatra ny rakitra nalatsaka teo amin'ny varavarankely: winit 0.30, ny tranomboky fikandrana eo ambanin'ny egui, tsy misy Wayland drag and drop (#386). Ampiasao ny File › Open, na kopia ao amin'ny mpitantana ny rakitrao ilay sary ary apetaho amin'ny Ctrl+V. Raha hisintona sy hampidina dia manomboka PhotoCraft eo ambanin'ny XWayland: `WAYLAND_DISPLAY= photocraft`, `WAYLAND_DISPLAY= ./photocraft-<version>-linux-x86_64.AppImage`, na `flatpak run --nosocket=wayland --socket=x11 ai.storyteller.photocraft`. Ao amin'ny Wayland, PhotoCraft dia mampiseho ny baiko ho an'ny fametrahanao ao anaty fampandrenesana mandra-pandroahanao azy. Préférences › Performance › Linux display server = X11 dia manao toy izany isaky ny fandefasana, raha mbola misy mpizara X mandeha (`DISPLAY` dia napetraka). Ny Flatpak dia tsy misy amin'ny fivoriana Wayland, noho izany dia tsy afaka mihatra ny preference ary PhotoCraft no milaza izany; mihazakazaka `flatpak override --user --nosocket=wayland --socket=x11 ai.storyteller.photocraft` indray mandeha (`flatpak override --user --reset ai.storyteller.photocraft` esorina indray izany, miaraka amin'ny fanafoanana hafa napetrakao ho an'ny PhotoCraft). Miaraka amin'ny mari-pamantarana fampahafantarana fractional (125%, 150%, 175%) ny varavarankely XWayland dia atao amin'ny famahana ambany kokoa ary nohalehibeazin'ny mpamoron-kira, noho izany dia manjavozavo ny interface; Ny teratany Wayland dia mijanona ho maranitra (#1072).

Ao amin'ny macOS, ny fitaovana andalana baiko dia tonga toy ny `photocraft-cli-<version>-macos-<arch>.zip`, aiza `<arch>` dia `aarch64` ho an'ny Apple silicone, `x86_64` ho an'ny Intel na `universal` ho an'ny tsirairay. Ny misaraka `aarch64` Ary `x86_64` manomboka amin'ny famoahana manaraka ny rakitra. Ny binary dia nosoniavina tamin'ny ID Developer mitovy amin'ny fampiharana ary notarihan'i Apple. Ny binary miboridana dia tsy afaka mitondra tapakila notarization stapled tahaka ny ataon'ny DMG, ka amin'ny fotoana voalohany anaovanao azy macOS dia manamarina ny notarization amin'ny Internet. Azonao atao ny manamarina izany:

```sh
ditto -x -k photocraft-cli-<version>-macos-<arch>.zip .
spctl --assess --type install -vv photocraft-cli-<version>-macos-<arch>/photocraft-cli
# ... accepted, source=Notarized Developer ID
```

Ao amin'ny FreeBSD 15.1 na aoriana (x86_64), ny famoahana dia misy tarball napetraka toy ny `/usr/local`. Ampidiro ny tranomboky runtime, ary esory ao:

```sh
pkg install libxkbcommon wayland libX11 libXcursor libXrandr libXi libxcb mesa-libs vulkan-loader gtk3 fontconfig freetype2 alsa-lib
tar -xzf photocraft-<version>-freebsd-x86_64.tar.gz --strip-components 1 -C /usr/local
photocraft
```

Mpitantana: [`docs/releasing.md`](docs/releasing.md) manazava ny fomba fananganana, sonia ary famoahana ny famoahana.

> [!IMPORTANT]
> **Sata:** PhotoCraft dia ao amin'ny alfa voalohany, ary tianay ny hivantana amin'ny toerana misy azy: ny ankamaroan'ny endri-javatra Photoshop dia misy amin'ny endrika sasany, saingy **mbola tsy fanoloana Photoshop ho an'ny asa matihanina isan'andro**. Ny banga lehibe indrindra dia ny endri-javatra AI/generative, ny halalin'ny typography sy ny workflows pro, ary ny fifanarahana plug-in; Ny fitaovana 68 rehetra ao amin'ny boaty fitaovana Photoshop PhotoCraft dia refesina amin'ny dia misy (mbola ampahany ny Art History Brush). Ny singa menus Photoshop rehetra dia alefa amin'ny baiko iray ([`docs/parity-checklist.md`](docs/parity-checklist.md)), fa mandrefy wiring, fa tsy fitondran-tena. Ny sary marin-toetra, amin'ny refy sy ny toerana halehantsika manaraka dia ao amin'ny [Drafitra fampandrosoana](ROADMAP.md) Ary [fanombanana ny fitoviana](docs/target-app-parity.md). Andraso ny sisiny manjavozavo, ary azafady mametraka olana (ampidiro ny OS-nao, ny haben'ny antontan-taratasy, ny isan'ny sosona ary ny pikantsary). Azonao atao koa ny milaza aminay hoe inona no tapaka [Discord](https://discord.gg/artcraft).

<a name="community-packages"></a>

## Fonosana fiaraha-monina

Ireo installer ireo dia tazonin'ny mpikambana ao amin'ny vondrom-piarahamonina, fa tsy ny ekipa PhotoCraft.

Ao amin'ny Gentoo, ny [:: snakebyte overlay](https://github.com/switch87/snakebyte-overlay) Ireo singa mifandraika amin'ny Linux `media-gfx/photocraft-bin`:

```sh
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
echo 'media-gfx/photocraft-bin ~amd64' >> /etc/portage/package.accept_keywords/photocraft
emerge --ask media-gfx/photocraft-bin
```

<a name="documentation"></a>

## Antontan-kevitra

Ny mpamorona, ny maritrano, ny automation, ny format ary ny antontan-taratasy fiarovana dia voatazona ao amin'ny [Takelaka data PhotoCraft](book/).

Raha hampiantrano tena ny dikan-tranonkala miaraka amin'i Docker, jereo [Docker fampiantranoana tranonkala](packaging/web/README.md#docker).

<a name="security"></a>

## Fiarovana

Ny maritrano fiarovana, ny fandrahonana modely, ny fanamafisan'ny parser, ny tsy fahampiana ary ny tatitra momba ny vulnerability dia voarakitra ao amin'ny [antontan-taratasy fiarovana](book/src/security/) ary ny repository [politika fiarovana](SECURITY.md).

<a name="test-corpora"></a>

## Angon-drakitra fitsapana

PhotoCraft dia voasedra amin'ny rakitra tena izy: PSDs oracle nosoratanay manokana ao amin'ny Photoshop
[photocraft-corpus](https://github.com/storytold/photocraft-corpus) miampy ny psd-fitaovana, ag-psd ary PngSuite set, voapetaka ary
sha256-marina. Alao izy ireo `cargo xtask corpus --all` ary tanteraho ny fitsapana miaraka amin'ny
`cargo xtask test-corpus` (andininy ao amin'ny [docs/development.md](docs/development.md#test-corpora)).

<a name="downloads"></a>

## Fisintomana

**Vaovao amin'ny PhotoCraft?** Download izany avy amin'ny [Pejy PhotoCraft ao amin'ny getartcraft.com](https://getartcraft.com/apps/photocraft). Izany no fomba mora indrindra hametrahana azy.

**Te hamorona na endrika manokana?** Ny GitHub, ny [Kinova farany](https://github.com/storytold/photocraft/releases/latest) manana ny fananganana rehetra voatanisa etsy ambany, ary [Kinova rehetra](https://github.com/storytold/photocraft/releases) manana dikan-teny teo aloha sy ny fanamarihany. `<ver>` ao amin'ny anaran'ny rakitra no misy ny laharan'ny dikan-teny, ary `SHA256SUMS.txt` mitanisa checksum ho an'ny rakitra tsirairay.

### Windows

| Kinova | Fampidirana | Azo alefa tsy mila fampidirana |
|---|---|---|
| x64 (64-bit Intel/AMD) | `photocraft-<ver>-windows-x64.msi` | `photocraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon sy PC ARM hafa) | `photocraft-<ver>-windows-arm64.msi` | `photocraft-<ver>-windows-arm64-portable.zip` |

Ny installers sy ny executables dia voasonia code.

### macOS

Mifidiana `aarch64` ho an'ny Apple silicone na `x86_64` ho an'ny Intel na aiza na aiza ampiasain'ny anaran-drakitra `<arch>`. Ny `universal` Ny fampidinana dia mandeha amin'ny Mac. Ny rakitra Apple silicon sy Intel misaraka dia manomboka amin'ny famoahana manaraka; Ny famoahana teo aloha dia manana ny `universal` rakitra.

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| App, Apple silicone na Intel | `photocraft-<ver>-macos-<arch>.dmg` | Voasonia sy notary |
| App, universal (Apple silicon + Intel) | `photocraft-<ver>-macos-universal.dmg` | Voasonia sy notary |
| Fitaovana baiko, Apple silicon na Intel | `photocraft-cli-<ver>-macos-<arch>.zip` | Voasonia sy notary |
| Fitaovana andalana baiko, universal | `photocraft-cli-<ver>-macos-universal.zip` | Voasonia sy notary |

### Linux

| Endrika | x86_64 | aarch64 (ARM64) | Fanamarihana |
|---|---|---|---|
| AppImage | `photocraft-<ver>-linux-x86_64.AppImage` | `photocraft-<ver>-linux-aarch64.AppImage` | Mihazakazaka na aiza na aiza; fanavaozana ny tenany amin'ny [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (`.zsync` rakitra) |
| Flatpak | `photocraft-<ver>-linux-x86_64.flatpak` | `photocraft-<ver>-linux-aarch64.flatpak` | Sandboxed; `flatpak install --user <file>` |
| Debian/Ubuntu | `photocraft-<ver>-linux-x86_64.deb` | `photocraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `photocraft-<ver>-linux-x86_64.rpm` | `photocraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `photocraft-<ver>-linux-x86_64.tar.gz` | `photocraft-<ver>-linux-aarch64.tar.gz` | Esory na aiza na aiza |

RISC-V (riscv64): `photocraft-<ver>-linux-riscv64.tar.gz` ihany, namboarina manohitra Ubuntu 24.04 (mila glibc 2.39+).

### FreeBSD

Ny fonosana famotsorana FreeBSD efa namboarina ankehitriny dia mitaky FreeBSD 15.1 na aoriana. Izy ireo dia natsangana tamin'ny fampiasana ny kendrena famoahana FreeBSD 15.1-STABLE; Ny famoahana FreeBSD taloha dia tsy tohanan'ireo binary ireo.

| Kinova | Rakitra |
|---|---|
| x86_64 | `photocraft-<ver>-freebsd-x86_64.tar.gz` |

<a name="web-webassembly"></a>

### Tranonkala (WebAssembly)

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| Site static | `photocraft-web-<ver>.zip` | Mihazakazaka amin'ny navigateur maoderina; mampiantrano azy amin'ny mpizara static rehetra |

<a name="the-crafting-apps"></a>

## Ny fianakaviana Crafting Apps

Ny PhotoCraft dia iray amin'ireo **Crafting Apps**: fitaovana famoronana maimaimpoana maimaim-poana avy amin'ny
[ArtCraft](https://getartcraft.com/) ekipa, samy nosoratana avy amin'ny scratch amin'ny Rust ary samy afaka
mijoro ho azy.

| | App | Inona no anton'izany | Kaody | Fanazavana |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Fanovana sary: sosona, saron-tava, karazana ary rakitra PSD tena izy | [GitHub](https://github.com/storytold/photocraft) | [Tranonkala](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Vector fanoharana | [GitHub](https://github.com/storytold/vectorcraft) | [Tranonkala](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Fanovana horonan-tsary, loko ary feo | [GitHub](https://github.com/storytold/filmcraft) | [Tranonkala](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Tranomboky sary sy fampandrosoana manta | [GitHub](https://github.com/storytold/lightcraft) | [Tranonkala](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Mamaky, mandamina ary miaro ny PDF | [GitHub](https://github.com/storytold/pdfcraft) | [Tranonkala](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Sarimihetsika mihetsika sy vokatra hita maso | [GitHub](https://github.com/storytold/effectcraft) | [Tranonkala](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Fametrahana pejy sy famoahana | [GitHub](https://github.com/storytold/designcraft) | [Tranonkala](https://getartcraft.com/apps/designcraft) |
| <img src="https://raw.githubusercontent.com/storytold/figcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.figcraft.png" alt="" width="32" height="32"> | **FigCraft** | Famolavolana interface tsara sy prototyping | [GitHub](https://github.com/storytold/figcraft) | [Tranonkala](https://getartcraft.com/apps/figcraft) |
| <img src="https://raw.githubusercontent.com/storytold/wordcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.wordcraft.png" alt="" width="32" height="32"> | **WordCraft** | Fanodinana teny sy antontan-taratasy | [GitHub](https://github.com/storytold/wordcraft) | [Tranonkala](https://getartcraft.com/apps/wordcraft) |
| <img src="https://raw.githubusercontent.com/storytold/soundcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.soundcraft.png" alt="" width="32" height="32"> | **SoundCraft** | Fandraketam-peo sy fanitsiana | [GitHub](https://github.com/storytold/soundcraft) | [Tranonkala](https://getartcraft.com/apps/soundcraft) |
| <img src="https://raw.githubusercontent.com/storytold/deckcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.deckcraft.png" alt="" width="32" height="32"> | **DeckCraft** | Famelabelaran-kevitra sy tora-pasika | [GitHub](https://github.com/storytold/deckcraft) | [Tranonkala](https://getartcraft.com/apps/deckcraft) |
| <img src="https://raw.githubusercontent.com/storytold/cadcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.cadcraft.png" alt="" width="32" height="32"> | **CADCraft** | Famolavolana informatika | [GitHub](https://github.com/storytold/cadcraft) | [Tranonkala](https://getartcraft.com/apps/cadcraft) |
| <img src="https://raw.githubusercontent.com/storytold/gridcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.gridcraft.png" alt="" width="32" height="32"> | **GridCraft** | Spreadsheets sy angona | [GitHub](https://github.com/storytold/gridcraft) | [Tranonkala](https://getartcraft.com/apps/gridcraft) |
| <img src="https://raw.githubusercontent.com/storytold/texturecraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.texturecraft.png" alt="" width="32" height="32"> | **TextureCraft** | Hosodoko 3D texture | [GitHub](https://github.com/storytold/texturecraft) | [Tranonkala](https://getartcraft.com/apps/texturecraft) |
| <img src="https://raw.githubusercontent.com/storytold/craft-anything/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.craft-anything.png" alt="" width="32" height="32"> | **Craft na inona na inona** | Jereo ny fiasan'ny logiciel rehetra, dia manaova ny anao manokana | [GitHub](https://github.com/storytold/craft-anything) | [Tranonkala](https://getartcraft.com/apps/craft-anything) |
| <img src="https://raw.githubusercontent.com/tangency-labs/solidcraft/main/assets/icons/app/linux/exports/hicolor/64x64/apps/io.tangencylabs.solidcraft.png" alt="" width="32" height="32"> | **SolidCraft** | Parametric 3D CAD avy amin'ny Tangency Labs (fampiharana iombonana) | [GitHub](https://github.com/tangency-labs/solidcraft) | |
| <img src="https://raw.githubusercontent.com/storytold/anicraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.anicraft.png" alt="" width="32" height="32"> | **AniCraft** | Animation vector 2D | [GitHub: AniCraft](https://github.com/storytold/anicraft) | [Tranonkala](https://getartcraft.com/apps/anicraft) |
|  | **ArtCraft** | Famoronana sary sy horonan-tsary miaraka amin'ny AI | [GitHub: ArtCraft](https://github.com/storytold/artcraft) | [Tranonkala](https://getartcraft.com/) |
| <img src="https://raw.githubusercontent.com/storytold/craft-launcher/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.artcraft-launcher.png" alt="" width="32" height="32"> | **ArtCraft launcher** | Fantaro ary apetraho ny fampiharana Craft | [GitHub: ArtCraft mpandefa](https://github.com/storytold/craft-launcher) | [Famoahana](https://github.com/storytold/craft-launcher/releases) |
| <img src="https://raw.githubusercontent.com/storytold/fontcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.fontcraft.png" alt="" width="32" height="32"> | **FontCraft** | Mikaroka, mampitaha ary mitantana endritsoratra | [GitHub: FontCraft](https://github.com/storytold/fontcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/loopcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.loopcraft.png" alt="" width="32" height="32"> | **LoopCraft** | Beats, lamina ary hira | [GitHub: LoopCraft](https://github.com/storytold/loopcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/materialcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.materialcraft.png" alt="" width="32" height="32"> | **MaterialCraft** | Fitaovana fomba fiasa | [GitHub: MaterialCraft](https://github.com/storytold/materialcraft) | [Tranonkala](https://getartcraft.com/apps/materialcraft) |
| <img src="https://raw.githubusercontent.com/storytold/stencilcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.stencilcraft.png" alt="" width="32" height="32"> | **StencilCraft** | Famolavolana stencil sy fanomanana fanapahana | [GitHub: StencilCraft](https://github.com/storytold/stencilcraft) |  |

Ary [**ArtCraft**](https://getartcraft.com/) ny tenany, ny sary AI sy ny horonan-tsary studio ho an'ny mpanakanto izay te-hifehy tena.

Ny Crafting Apps dia mizara fifanarahana mitovy: efitra madio sy madio Rust, teratany ao amin'ny macOS, Windows ary Linux, ao amin'ny navigateur amin'ny alàlan'ny WebAssembly, ary azon'ny mpikirakira tanteraka.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin'ny vondrom-piarahamonina ArtCraft ao amin'ny Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Avia hanao zavatra miaraka aminay</h3>

<p align="center">
  Ny Discord no toerana ivorian'ny mpanakanto isan-karazany: olona mandoko, mitifitra, manao sary, manapaka sarimihetsika,
  karazana karazana, ary mbola fantatry ny olona izay tiany hatao. Zarao izay asanao,
  mangataha fanampiana, lazao aminay izay simba, na lazao aminay izay tianao hataon'ireo fitaovana ireo.
  Na inona na inona fitaovana ampiasainao ary na firy taona ianao no nanao izany, dia tonga soa eto ianao.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Ny fianakaviana Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/photocraft">PhotoCraft</a>
</p>

---

<a name="license-and-credits"></a>

## Fahazoan-dalana sy fankasitrahana

PhotoCraft dia manana lisansa roa [MIT](LICENSE-MIT) Na [Apache-2.0](LICENSE-APACHE), araka ny safidinao.
Copyright (c) 2026 ArtCraft Team and the PhotoCraft contributors. Required notices are in [FANAMARIHANA](NOTICE).

Ny endritsoratra, kisary, sary ary fananana hafa mitambatra dia mitazona ny fahazoan-dàlana misokatra; voatanisa ny tsirairay
miaraka amin'ny mpanoratra, loharano ary fahazoan-dàlana ao [ATTRIBUTION.md](ATTRIBUTION.md).

Ny asakanto rehetra aseho dia ao amin'ny sehatra ho an'ny daholobe (Wikimedia Commons, NASA, US National Archives); voatanisa ao amin'ny [`docs/images/SOURCES.md`](docs/images/SOURCES.md).

Ny vidiny sy ny fotoana nitarika ny ArtCraft arakaraka ny habetsahany takiana, ny fahazoana sy ny toerana fivarotana [`docs/brand/`](docs/brand/) dia marika famantarana ny
Ekipa ArtCraft ary tsy voarakotry ity lisansa ity. Izy ireo dia azo ampiasaina afa-tsy tsy voaova, ary toy ny
Ampahany amin'ny tahiry PhotoCraft, eo ambany [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Ny forks sy ny dikan-teny novaina dia tsy maintsy manala azy ireo.

<sub>Adobe, Photoshop, Illustrator, Premiere Pro, Lightroom, Acrobat, After Effects ary InDesign dia marika na marika voasoratra anarana an'ny Adobe Inc. any Etazonia sy/na firenena hafa. PhotoCraft dia tetikasa mahaleo tena, loharano misokatra ary tsy mifandray amin'ny, tohanan'ny na tohanan'ny Adobe Inc.; ireo anarana ireo dia tsy ampiasaina afa-tsy mba hamaritana ireo rindranasa mifanaraka aminy.</sub>

<p align="center">
  <a href="https://getartcraft.com/"><img alt="ArtCraft" src="docs/brand/artcraft-mark.svg" width="28"></a><br>
  <sub>Nataon'ny <a href="https://getartcraft.com/">ArtCraft</a> ekipa sy fiaraha-monina.</sub>
</p>

<a name="star-history"></a>

## Tantara kintana

[![Tabilao tantara kintana](https://api.star-history.com/svg?repos=storytold/photocraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Fphotocraft&type=date&legend=top-left)
