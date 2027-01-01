# Week 3 Submission Guidelines

> [!NOTE]
> Please use `git` commands directly (`git clone`, `git add`, `git commit`, `git push`) rather than GitHub's web file upload.

For general Git/PR submission steps (forking, cloning, folder naming, and PR title format), refer to the root [README.md](../README.md).

## General Submission Requirements

- **Naming & Location:** Place your completed files inside `Week3_submissions/<roll-number>_<name-with-no-spaces>/`:
  - `week3_assignment.ipynb` (copied from the starter notebook in `Week3_submissions/`)
  - `fielder_positions_2d.csv` (generated in Task 3.3)
- **Self-Contained & Reproducible:** Run on a Colab GPU runtime (`T4 GPU` — inference only, no new training). Every `# YOUR CODE HERE` cell and `*Your answer:*` Markdown prompt should be completed.
- **Outputs Must Be Saved:** Every cell's output — calibration grids, reprojection error, warped pitch check, inline radar video preview, tracking stability charts, side-by-side snapshots, and Markdown answers — must be visible in the saved `.ipynb` file.
- **Do Not Commit Heavy Files:** Do **not** commit `.mp4` videos (`output_radar.mp4`, input clips) or model weights (`*.pt`) to GitHub. Upload `output_radar.mp4` to the Week 3 Submission Form (shared separately) instead.

---

## Deliverables

### Task 3.1 — Multi-Object Tracking & Ground Anchors
- Replace Week 2's `model.predict()` loop with `model.track(persist=True, tracker="bytetrack.yaml")` on the static wide-angle cricket clip.
- Read `boxes.xyxy`, `boxes.cls`, `boxes.conf`, and `boxes.id` directly (handling `boxes.id is None`).
- Draw color-coded bounding boxes with persistent track IDs and mark each player's ground anchor foot point `((x1 + x2) / 2, y2)`.
- Apply lightweight temporal smoothing (rolling moving average on foot coordinates and/or filtering 1–2 frame ghost tracks).

### Task 3.2 — Pitch Landmarks & Homography Calibration
- Use the pixel-grid calibration frame and zoomed-in pitch/crease crops to read 4–6 visible pitch landmark pixel coordinates (`src_pts`).
- Match them to the standardized meter coordinates (`dst_pts` from `PITCH_LANDMARKS_M`, centered at `(0, 0)` on the pitch midpoint).
- Compute the 3x3 homography matrix `H` using `cv2.findHomography()`, report the landmark reprojection error in meters, and visually verify that the warped pitch lines align with the 2D ground template.

### Task 3.3 — Live Side-by-Side 2D Ground Radar & Coordinate Export
- Project every tracked player's foot coordinates `(u_foot, v_foot)` through `H` using `cv2.perspectiveTransform()` (shape `(N, 1, 2)`, `dtype=np.float32`).
- Render the top-down 2D cricket radar with role-colored markers and track IDs using the provided `draw_cricket_radar()` helper, stack it beside the annotated broadcast frame using `cv2.hconcat()`, and save `output_radar.mp4`.
- Export `fielder_positions_2d.csv` with exact columns:
  `frame, track_id, class_name, conf, x_m, y_m`
- **Upload `output_radar.mp4` to the Week 3 Submission Form** (do not commit it to git).

### Weekly Checkpoint — Tracking Stability & Radar Audit
- **Tracking Stability Check:**
  - Chart (a): Raw `model.predict()` vs `model.track()` detected `Fielder` count per frame (line plot).
  - Chart (b): Unique `track_id` vs track duration in frames (bar chart + summary table).
- **Homography & Radar Audit:**
  - Report landmark reprojection error (in meters).
  - Display 2 side-by-side broadcast + 2D radar snapshots in the notebook.
  - Write 2–3 lines noting one real geometric limitation observed (e.g., jumping/diving players leaving the ground plane or perspective drift far from the pitch).
- *(Optional Brownie Points)*: Compare `botsort.yaml` vs `bytetrack.yaml` (or update `H` on a clip with slight camera motion) and note how track stability changes.

---

## Pre-Submission Checklist

- [ ] Folder is named `Week3_submissions/<roll-number>_<name-with-no-spaces>/`.
- [ ] `week3_assignment.ipynb` is present with all `# YOUR CODE HERE` cells and `*Your answer:*` prompts completed and **all outputs saved**.
- [ ] `fielder_positions_2d.csv` is present in your submission folder with columns `frame, track_id, class_name, conf, x_m, y_m`.
- [ ] No `.mp4` videos or `*.pt` weights are committed to the repo.
- [ ] `output_radar.mp4` is uploaded to the Week 3 Submission Form.
- [ ] PR title follows `Week 3 Submission: <roll-number>_<name-with-no-spaces>`.
