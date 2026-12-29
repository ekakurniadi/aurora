# Aurora

Watch the northern lights dance over a mountain lake in an interactive 360° scene.

## Open the scene

Open `index.html` in a modern browser. The entire scene is in that one file. It runs offline without a build step, a server, or external assets.

To put Aurora on a website, copy `index.html` to a static web host.

## Controls

| Action | Mouse and keyboard | Touch |
| --- | --- | --- |
| Look around | Drag or use the arrow keys | Drag with one finger |
| Zoom | Scroll or press + and − | Pinch with two fingers |
| Reset the view | Double-click or press Home | Double-tap |
| Toggle sound | Select the speaker | Tap the speaker |
| Toggle fullscreen | Select the fullscreen icon | Tap the fullscreen icon if available |

Click the sky or use Tab to focus it before using the keyboard.

## How it works

The scene can show green arcs, pink-edged curtains, tall rays, pale patches or a crimson veil. Reload the page to see a different variation.

The lights wrap around the horizon. As you zoom, the camera adjusts how far you can look up or down so you can still see the aurora. The animation adapts its resolution when frames take longer to draw.

WebGL draws the sky, snow and reflections. A lighter Canvas 2D version takes over if WebGL is unavailable, loses its connection to the graphics device or runs too slowly. It keeps the mountains and stars in memory and redraws them only when the view changes.

If you turn on reduced motion in your device settings, the sky stays still. You can still look around and zoom.

Sound starts only when you turn it on. The browser creates the ambient tones locally with the Web Audio API.

## License

Aurora is available under the [MIT license](LICENSE).
