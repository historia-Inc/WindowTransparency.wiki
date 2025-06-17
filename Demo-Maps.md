Demo levels showcasing the plugin's features are available in the `/WindowTransparency/` folder.

*   **`/WindowTransparency/Demo`**
    *   The background becomes transparent, showing the desktop behind it.

Whether the background is transparent or not is set by PostProcessMaterial.
Get the depth and make it transparent if it is more than a certain distance away. 

To make any actor opaque, RenderCustomDepthPass must be enabled.

Reference: https://github.com/historia-Inc/WindowTransparency/issues/7

---

*   **`/WindowTransparency/Maps/StencilMask_Demo`**
    *   A demo that uses a post-process material and stencil buffer to display only specific objects, making other areas transparent.

https://github.com/user-attachments/assets/d159b4a2-6507-403f-870f-85d53877cdb2

---

*   **`/WindowTransparency/Maps/WindowInteraction_Demo`**
    *   Demonstrates interaction with external windows, such as collision detection and occlusion.

https://github.com/user-attachments/assets/3acb76e1-5139-447d-b1b2-dcc7fb73eb90

---

*   **`/WindowTransparency/Maps/MouseInteraction_Demo`**
    *   A demo of click-through using pixel-based hit testing. Mouse operations are possible on UE 3D objects and UI widgets, while mouse events pass through to windows behind in other transparent areas.


https://github.com/user-attachments/assets/bbb4a8f5-cda0-4e9b-88c7-754510af0269

---

*   **`/WindowTransparency/Maps/ShadowMask_Demo`**
    *   A demo that renders objects in the scene and their shadows, making other parts transparent.


---


https://github.com/user-attachments/assets/4c42b417-7555-4ccd-b9af-b8ebc8eab072

---

*   **`/WindowTransparency/Maps/Wallpaper_Demo`**
    *   A demo using the `SetWindowAsDesktopBackground` feature to make the UE application behave like a live wallpaper.


https://github.com/user-attachments/assets/899f7d18-9379-440a-8438-dcc43ece1ea4