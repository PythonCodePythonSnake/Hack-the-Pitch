# Week 2 Submission Guidelines

> [!NOTE]
> We observed some of you submitting via GitHub's web file upload. While that is okay, we really recommend getting familiar with using `git` commands directly (`git clone`, `git add`, `git commit`, `git push`).

For general Git/PR submission steps (forking, cloning, folder naming, and PR title format), refer to the root [README.md](../README.md).

## General Submission Requirements

- **Naming & Location:** Place your completed notebook inside `Week2_submissions/<roll-number>_<name-with-no-spaces>/` as `week2_assignment.ipynb` (copied from the starter notebook in `Week2_submissions/`).
- **Self-Contained & Reproducible:** Run on a Colab GPU runtime (`T4 GPU`). Every `# YOUR CODE HERE` cell and `*Your answer:*` Markdown prompt should be completed.
- **Outputs Must Be Saved:** Every cell's output — training logs, plots, confusion matrix, inline video preview, analytics charts, failure-audit frames, and Markdown answers — must be visible in the saved `.ipynb` file.
- **Do Not Commit Heavy Files:** Do **not** commit datasets, model weights (`*.pt`), or `output_annotated.mp4` to GitHub. Upload `output_annotated.mp4` to the submission form instead.

---

## Deliverables (`week2_assignment.ipynb`)

### Task 2.1 — Pretrained YOLO on Cricket Stills
- Run the COCO-pretrained `yolo11n.pt` model on all 5 images in `assets/stills/`.
- Plot the annotated results in a grid (or individually) and print detected class names & confidence scores for at least one image.
- Compare confidence thresholds (`conf=0.15` vs `conf=0.50`).
- Complete **Reflection 2.1**.

### Task 2.2 — Fine-Tuning YOLO on the Cricket Player Dataset
- Fine-tune `yolo11n.pt` on the 7-class cricket dataset (`Ball`, `Batsman`, `Fast Bowler`, `Fielder`, `Spin Bowler`, `Umpire`, `Wicketkeeper`).
- Display `results.png` and `confusion_matrix_normalized.png` from your training run.
- Load `best.pt` and run inference on the same 5 stills for a before/after comparison.
- Complete **Reflection 2.2** (overfitting check, confusion matrix analysis, and one mini-experiment comparing e.g. `conf` or `imgsz` on **mAP@50** and **Ball recall**).

### Task 2.3 — OpenCV Match-Clip Annotator
- Run your fine-tuned model on `assets/video/match_clip.mp4` using a **custom OpenCV frame loop** (`cv2.rectangle` and `cv2.putText` — do not just use `model.predict(video, save=True)`).
- Log every detection (`frame`, `class_name`, `conf`, `x1`, `y1`, `x2`, `y2`) into `detection_logs`.
- Produce `output_annotated.mp4` and preview it inline in the notebook.
- **Upload `output_annotated.mp4` to the Google Form** (do not commit it to git).

### Task 2.4 — Mid-Eval Checkpoint (Detection Analytics & Honest Failure Audit)
- Build `detections_df` from `detection_logs`.
- Plot **Chart 1** (line plot: detected `Fielder`s per frame) and **Chart 2** (bar chart: total detections and mean confidence per class).
- Extract and display **2 specific failure frames** from `output_annotated.mp4`.
- Complete the **Mid-Eval Diagnostic Report**.

---

## Pre-Submission Checklist

- [ ] Folder is named `Week2_submissions/<roll-number>_<name-with-no-spaces>/`.
- [ ] `week2_assignment.ipynb` is present with all `# YOUR CODE HERE` cells and `*Your answer:*` prompts completed.
- [ ] All cells have been run cleanly and **all outputs are saved**.
- [ ] No datasets, `*.pt` weights, or `output_annotated.mp4` are committed to the repo.
- [ ] `output_annotated.mp4` is uploaded to the submission form along with your GitHub link.
- [ ] PR title follows `Week 2 Submission: <roll-number>_<name-with-no-spaces>`.
