# HeroVired Git & GitHub Assignment

**Repository:** `git_assignment_HeroVired`  
**Author:** Pradnya (`@prads31-pixel`)  
**Collaborator / Peer Reviewer:** `@[Collaborator's GitHub Username]`  

---

## Repository Setup & Collaboration
1. Created a private GitHub repository named `git_assignment_HeroVired` initialized with `README.md` on the `main` branch.
2. Added `@[Collaborator's GitHub Username]` as a collaborator under **Settings > Collaborators** for code reviews.
3. Cloned the repository locally:
   ```bash
   git clone https://github.com[Your GitHub Username]/git_assignment_HeroVired.git
   cd git_assignment_HeroVired
   ```

---

## Question 1: CalculatorPlus App (Branching, Bug Fix & Releases)

### 1. Base Setup & Version 1 Release
* Created the `dev` branch and added the initial `calculator.py` application supporting addition, subtraction, multiplication, and division.
  ```bash
  git checkout -b dev
  git add calculator.py
  git commit -m "Add initial CalculatorPlus code to dev"
  git push -u origin dev
  ```
* Merged `dev` into `main` and published **Release `v1.0`** (`Version 1 - CalculatorPlus App`).
  ```bash
  git checkout main
  git merge dev
  git push origin main
  ```

### 2. Feature Implementation (`feature/sqrt`)
* Created the `feature/sqrt` branch from `dev` and implemented the `square_root(self, x)` method using `math.sqrt(x)`.
  ```bash
  git checkout dev
  git checkout -b feature/sqrt
  git add calculator.py
  git commit -m "Implement square_root feature"
  git push -u origin feature/sqrt
  ```

### 3. Critical Bug Fix in `dev` & Branch Synchronization
* Switched back to `dev` to resolve a critical zero-division bug in `divide(self, a, b)` by raising a `ValueError("Cannot divide by zero.")`.
  ```bash
  git checkout dev
  git add calculator.py
  git commit -m "Fix: handle division by zero in divide function"
  git push origin dev
  ```
* Merged the updated `dev` branch into `feature/sqrt` to keep the feature branch synchronized with the hotfix.
  ```bash
  git checkout feature/sqrt
  git merge dev
  git push origin feature/sqrt
  ```

### 4. Pull Request, Code Review & Version 2 Release
* Opened a Pull Request from `feature/sqrt` targeting `dev` (and `main`) and requested a review from `@[Collaborator's GitHub Username]`.
* Incorporated feedback, received approval, and merged `feature/sqrt` into `dev`.
* Tested `calculator.py` on `dev`, merged `dev` into `main`, and published **Release `v2.0`** (`Version 2 - Added Square Root & Bug Fix`).
  ```bash
  git checkout dev
  git pull origin dev
  python calculator.py
  git checkout main
  git merge dev
  git push origin main
  ```

---

## Question 2: Git LFS (Large File Storage)

### 1. LFS Initialization & Tracking
* Created the `lfs` branch and initialized Git LFS to track binary files over 200 MB.
  ```bash
  git checkout main
  git checkout -b lfs
  git lfs install
  git lfs track "*.bin"
  ```

### 2. Creating, Committing & Pushing the 210 MB Binary File
* Generated a 210 MB binary file (`large_file.bin`), staged `.gitattributes` and the binary file, and pushed to the `lfs` branch.
  ```bash
  dd if=/dev/urandom of=large_file.bin bs=1M count=210
  git add .gitattributes large_file.bin
  git commit -m "Add 210MB binary file tracked via Git LFS"
  git push -u origin lfs
  ```
* Verified LFS tracking using `git lfs ls-files`.

### 3. Clone Verification
* Cloned the `lfs` branch into a separate directory to verify that Git LFS properly downloads the 210 MB binary object:
  ```bash
  mkdir ../test_lfs_clone && cd ../test_lfs_clone
  git clone -b lfs https://github.com[Your GitHub Username]/git_assignment_HeroVired.git
  ```

---

## Question 3: GeometryCalculator & Git Stash Workflow

### 1. Base Setup (`geometry-calculator`)
* Created the `geometry-calculator` branch from `main` and added the `geometry_calculator.py` template.
  ```bash
  git checkout main
  git checkout -b geometry-calculator
  git add geometry_calculator.py
  git commit -m "Add base GeometryCalculator template"
  git push -u origin geometry-calculator
  ```

### 2. Stashing Incomplete Features
* **Circle Area (`feature/circle-area`):** Created branch, started implementing `calculate_circle_area`, stashed uncommitted changes, and verified a clean working tree via `git status`.
  ```bash
  git checkout -b feature/circle-area
  git stash push -m "WIP: circle area feature"
  git status
  ```
* **Rectangle Area (`feature/rectangle-area`):** Switched back to `geometry-calculator`, created branch, started implementing `calculate_rectangle_area`, and stashed uncommitted changes.
  ```bash
  git checkout geometry-calculator
  git checkout -b feature/rectangle-area
  git stash push -m "WIP: rectangle area feature"
  git status
  ```

### 3. Restoring Stashes, Completing & Pushing Features
* Restored `stash@{1}` on `feature/circle-area`, completed the circle area calculation, and pushed:
  ```bash
  git checkout feature/circle-area
  git stash pop stash@{1}
  git add geometry_calculator.py
  git commit -m "Complete circle area calculation feature"
  git push -u origin feature/circle-area
  ```
* Restored `stash@{0}` on `feature/rectangle-area`, completed the rectangle area calculation, and pushed:
  ```bash
  git checkout feature/rectangle-area
  git stash pop stash@{0}
  git add geometry_calculator.py
  git commit -m "Complete rectangle area calculation feature"
  git push -u origin feature/rectangle-area
  ```

### 4. Pull Requests, Code Review & Merge
* Created Pull Requests for both `feature/circle-area` and `feature/rectangle-area` targeting `dev`.
* Requested code reviews from `@[Collaborator's GitHub Username]`.
* After review approval, merged both branches into `dev` and subsequently merged `dev` into `main`.

---

## Peer Review Contributions
* Reviewed and approved Pull Requests on `@[Collaborator's GitHub Username]`'s repository for Question 1 and Question 3.
