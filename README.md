<p>
  <img src="./assets/observatory.svg" width="100%" alt="Ali Bagheri · @alibagheri97 — a mountain observatory under a ringed planet">
</p>

**Hi, I’m Ali.** I build tools for Linux and play with computer vision and 3D graphics. That’s how I ended up with a penguin on my wrist.

## Selected projects

<table>
  <tr>
    <td align="center" width="64"><a href="https://github.com/alibagheri97/eye-mouse"><img src="./assets/eye.svg" width="64" alt="Eye Mouse"></a></td>
    <td>
      <strong><a href="https://github.com/alibagheri97/eye-mouse">Eye Mouse</a></strong> · Python, OpenCV, MediaPipe<br>
      Use a webcam to steer the cursor with your eyes and measure your accuracy on Linux X11.
    </td>
  </tr>
  <tr>
    <td align="center" width="64"><a href="https://github.com/alibagheri97/watch-3D"><img src="./assets/orbit.svg" width="64" alt="Tux Orbit"></a></td>
    <td>
      <strong><a href="https://github.com/alibagheri97/watch-3D">Tux Orbit</a></strong> · Wear OS, OpenGL&nbsp;ES<br>
      Tilt a 3D penguin by touch and spin it with the bezel of a Galaxy Watch6 Classic.
    </td>
  </tr>
  <tr>
    <td align="center" width="64"><a href="https://github.com/alibagheri97/Teleback"><img src="./assets/teleback.svg" width="64" alt="Teleback"></a></td>
    <td>
      <strong><a href="https://github.com/alibagheri97/Teleback">Teleback</a></strong> · Python, MySQL, Telegram<br>
      Send compressed directory and MySQL backups to a private Telegram chat.
    </td>
  </tr>
</table>

<details>
<summary><strong>How does the penguin fit on a watch?</strong></summary>

I generate the [penguin mesh](https://github.com/alibagheri97/watch-3D/blob/main/tools/PenguinMesh.java) when I build the app. That saves the watch from calculating the geometry at startup. It uploads the mesh once, then renders the penguin in one OpenGL ES draw call per frame.

</details>

---

**Trying Eye Mouse?** I’d love to hear which webcam you used and how close the cursor got to your target.

[Email me](mailto:ali.baghri97@gmail.com) · [More projects](https://github.com/alibagheri97?tab=repositories) · [Buy me a coffee](https://www.coffeete.ir/ali.bagheri)
