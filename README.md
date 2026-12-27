# Particle Field

A field of glowing, connected particles that follows your cursor and rearranges itself into shapes and words. One HTML file, no dependencies, no build.

![The particle field with its shape buttons](docs/images/screenshot.png)

## Run it

Download or clone the repository and open `Main.html` in a browser.

## Use it

- **Move the cursor** to disturb the particles.
- **Pick a shape** from the buttons on the right.
- **Type a word or emoji** in the box at the bottom and press **Form**.

```mermaid
flowchart LR
  A[Button or typed word] --> B[Shape points]
  B --> C[Particles steer to the points]
  D[Cursor] --> C
  C --> E[Canvas]
```

## Licence

No licence yet, so all rights are reserved.
