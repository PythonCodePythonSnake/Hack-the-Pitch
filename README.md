# Submission Guidelines

Follow these instructions to submit your weekly tasks.

## Folder & File Structure

Place your submission inside the corresponding week's folder (`Week<N>_submissions/`). Create a folder named `<roll-number>_<name-with-no-spaces>` and put your solution notebooks inside it.

For example, for **Week 1**, your structure should look like:

```text
Hack-the-Pitch/
└── Week1_submissions/
    ├── 260000_ExampleSubmission/
    │   ├── task_1.ipynb
    │   └── task_2.ipynb
    └── <roll-number>_<name-with-no-spaces>/
        ├── task_1.ipynb
        └── task_2.ipynb
```

## How to Submit

1. **Fork this repository** to your own GitHub account (`https://github.com/PythonCodePythonSnake/Hack-the-Pitch`).
2. **Clone your fork** to your local machine:
   ```bash
   git clone https://github.com/<your-github-username>/Hack-the-Pitch.git
   cd Hack-the-Pitch
   ```
3. **Create your submission folder** inside the current week's submissions directory using the format `<roll-number>_<name-with-no-spaces>` (e.g., `Week1_submissions/260000_ExampleSubmission/`).
4. **Add your solution notebooks** inside your folder:
   - For Week 1, include `task_1.ipynb` and `task_2.ipynb`.
   - Make sure to **run all cells and save the outputs** in every notebook before committing.
5. **Add, commit, and push** your changes to your fork:
   ```bash
   git add Week1_submissions/<roll-number>_<name-with-no-spaces>/
   git commit -m "Week 1 Submission: <roll-number>_<name-with-no-spaces>"
   git push origin main
   ```
6. **Open a Pull Request** on GitHub from your fork's `main` branch to `PythonCodePythonSnake/Hack-the-Pitch` (`main`).
   - Use the following **PR title format**:
     ```text
     Week <N> Submission: <roll-number>_<name-with-no-spaces>
     ```
     *(Example: `Week 1 Submission: 260000_ExampleSubmission`)*

## Important Rules

- **Outputs must be saved:** Run all cells cleanly and save your notebooks with all outputs visible before committing and pushing.
- **Follow the exact naming format:** `<roll-number>_<name-with-no-spaces>` for your folder, and `task_1.ipynb`, `task_2.ipynb`, etc. for the notebooks.
- **Do not touch other files:** Do not modify or delete `README.md`, `260000_ExampleSubmission/`, or any other mentee's folder.
- **Do not commit the dataset or model weights:** Keep your PR limited to your `.ipynb` notebooks.