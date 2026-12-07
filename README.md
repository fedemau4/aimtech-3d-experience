# AIM Tech 3D Experience

A scroll-driven WebGL journey through space, built as an immersive landing page for AIM Tech (Artificial Intelligence Maugeri), a small Italian studio for web development, AI automation, video editing and social media.

**Live demo: [3d.aimtech.it](https://3d.aimtech.it)**

The camera flies along a curved path as you scroll. A head made of glowing particles opens the experience, then planets, galaxies and drifting debris frame one panel per service, and a closing call to action. The interface is available in Italian, English and Croatian.

## Stack

- **Three.js r128**: scene, custom particle shaders, GLTF loading, post-processing with UnrealBloomPass
- **GSAP 3.12**: camera field of view effect
- **Vanilla JavaScript, HTML and CSS**: no framework, no bundler, no build step
- **Fonts**: Inter, JetBrains Mono and Orbitron from Google Fonts, General Sans from Fontshare

All libraries, fonts, the 3D model and the textures are loaded from public CDNs at runtime. Nothing needs to be installed.

## Run locally

The page is fully static. Serve the `public` folder with any local web server, for example:

```bash
python3 -m http.server 8000 --directory public
```

or

```bash
npx serve public
```

Then open http://localhost:8000 (or the address printed by `serve`). An internet connection is required, since dependencies and assets come from CDNs.

There is no build step. To deploy, publish the `public` folder as is on any static host.

## Code structure

```
public/
  index.html    the whole experience: styles, markup, shaders and scripts
  favicon.svg   AIM Tech logo
LICENSE
README.md
```

Inside `index.html`, in order:

- **Styles**: layout, HUD panels, loader, language selector, responsive rules for mobile
- **Markup**: loader, hero with typewriter, one HUD panel per section, closing call to action
- **Shaders**: `vertexshader` and `fragmentshader` script tags for the particle head
- **Scene setup**: renderer, camera, bloom composer, and the `CatmullRomCurve3` camera path
- **Builders**: `initEnvironment` (background and stars), `initParticlesSystem` and `sampleMeshSurface` (particle head from a GLTF mesh), `initSpaceObjects` (planets and galaxies), `initSpaceDebris`
- **Loop**: `animate` eases scroll progress, moves the camera along the path and fades HUD panels in and out
- **Input**: wheel and touch handlers that drive the scroll target, resize handling
- **i18n**: the `T` translations object for IT, EN and HR, applied by `setLang`

## Credits

Concept developed with Patrick Celona.

Design and development by Federico Maugeri.

Third party assets loaded at runtime:

- **Infinite, 3D Head Scan** by Lee Perry-Smith, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), based on a work at triplegangers.com. Served from the three.js examples.
- **Moon texture** from the [three.js](https://github.com/mrdoob/three.js) examples.
- **Three.js** (MIT), **GSAP** (GreenSock standard license), Google Fonts (SIL Open Font License), Fontshare fonts (ITF Free Font License).

## License

The code is released under the [MIT License](LICENSE).

The AIM Tech name and logo are not covered by the MIT License and may not be used to represent other products or services.
