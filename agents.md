# Three.js Game Development Plan: Simple 2D Dog Walking and Jumping Demo

## Objective
Build a simple 2D game demo using Three.js, extending an existing project with a spinning 3D cube. Implement a dog character that can walk and jump in a scene, using provided background and dog images as references for optimized asset design.

## Project Scope
- **Core Mechanics**: Add walking (left/right) and jumping for the dog character.
- **Assets**: Create optimized textures inspired by provided background and dog images, suitable for real-time rendering.
- **Technology**: Leverage the existing Three.js project for rendering and game logic in a browser-based environment.
- **Constraints**: Focus only on walking and jumping; exclude features like scoring or enemies unless specified later. Replace or repurpose the spinning cube.

## Development Plan

### 1. Modify Existing Scene
- **Task**: Adapt the current Three.js scene (with spinning cube) for a 2D game.
  - Replace the `PerspectiveCamera` (if used) with an `OrthographicCamera` for 2D perspective, scaled to a standard resolution (e.g., 800x600).
  - Remove or hide the spinning cube, keeping the `Scene` and `WebGLRenderer`.
  - Adjust the renderer to match the desired 2D game resolution.
- **Deliverable**: A 2D-oriented Three.js scene, retaining the existing setup but without the cube.

### 2. Background Design
- **Task**: Create and display a background texture inspired by the provided background image.
  - Design an optimized texture (e.g., PNG, power-of-two dimensions like 1024x512) based on the reference image.
  - Use `TextureLoader` to load the texture.
  - Apply the texture to a `PlaneGeometry` with a `MeshBasicMaterial` (no lighting for 2D).
  - Position the plane at z=0, scaled to fill the camera view without distortion.
- **Deliverable**: A static, optimized background texture displayed in the scene.

### 3. Dog Character Design
- **Task**: Add the dog character as a sprite, inspired by the provided dog image.
  - Create an optimized sprite texture (e.g., PNG with transparent background) based on the reference dog image.
  - Use `TextureLoader` to load the texture.
  - Create a `Sprite` with a `SpriteMaterial` for the dog.
  - Position the sprite at the bottom center of the scene, scaled proportionally (e.g., height ~10-20% of scene height).
- **Deliverable**: A dog sprite visible on the background, correctly positioned and scaled.

### 4. Walking Mechanics
- **Task**: Implement left and right movement for the dog sprite.
  - Add keyboard input handling (e.g., ArrowLeft/‘A’ for left, ArrowRight/‘D’ for right) using event listeners.
  - Update the sprite’s x-position based on input, using a constant speed (e.g., 5 pixels per frame).
  - Enforce scene boundaries to keep the dog on-screen (clamp x-position).
  - Optionally, flip the sprite horizontally for left movement (adjust `sprite.scale.x`).
- **Deliverable**: Smooth left/right movement for the dog sprite, constrained within the scene.

### 5. Jumping Mechanics
- **Task**: Implement jumping for the dog sprite.
  - Detect jump input (e.g., Spacebar or ArrowUp) via event listeners.
  - Use velocity-based jumping:
    - Apply initial upward velocity on jump (e.g., `velocityY = 10`).
    - Apply gravity each frame (e.g., `velocityY -= 0.5`).
    - Update y-position (`sprite.position.y += velocityY`).
    - Allow jumping only when the dog is on the ground (check y-position).
    - Reset y-position to ground level upon landing.
  - Prevent the dog from moving off-screen or below the ground.
- **Deliverable**: Dog sprite jumps with a parabolic arc, landing correctly, triggered by input.

### 6. Game Loop Integration
- **Task**: Integrate new mechanics into the existing game loop.
  - Modify the existing `requestAnimationFrame` loop to update dog position (walking/jumping) based on input and physics.
  - Ensure the renderer continues to draw the updated scene (`renderer.render(scene, camera)`).
  - Use delta time for smooth, frame-rate-independent movement.
- **Deliverable**: A smooth game loop updating and rendering the dog and background.

### 7. Testing and Debugging
- **Task**: Validate the new mechanics and ensure compatibility with the existing setup.
  - Confirm the background texture displays correctly without distortion.
  - Test walking: Verify smooth movement, boundary enforcement, and optional sprite flipping.
  - Test jumping: Ensure natural jump arc, proper landing, and single-jump restriction.
  - Check for performance issues (e.g., frame rate) and input responsiveness.
  - Verify compatibility across major browsers (Chrome, Firefox).
- **Deliverable**: A bug-free demo with core mechanics integrated into the existing project.

## Notes for Coding Agent
- **Asset Optimization**: Create textures inspired by the provided images, optimized for web (e.g., power-of-two dimensions, compressed PNGs). Do not use reference images directly.
- **Three.js Version**: Use the existing Three.js version in the project for consistency.
- **Coordinate System**: Use bottom-left as (0,0), with y upward and x rightward.
- **Performance**: Ensure the demo remains lightweight, leveraging the existing setup.
- **Extensibility**: Write modular code (e.g., separate input, movement, rendering logic) to allow future additions without disrupting the existing structure.

## Next Steps (Post-Demo)
- Add animation states (e.g., walking/jumping frames) if additional textures are created.
- Introduce collision detection for future platforms or obstacles.
- Add sound effects for actions if audio assets are provided.
- Expand the scene with interactive elements if requested.