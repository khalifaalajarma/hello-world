# Hello World my first Git repository

## Check yourself

1. **Why is it better to make two small commits here instead of one commit with both files?**  
   Because each commit focuses on a single purpose (one for the code and one for the documentation), making the history clearer, and reviewing changes or reverting a specific modification easier and more accurate without affecting the other file.

2. **After step 3, what would happen to `main` if you deleted the branch without merging it?**  
   `main` would not be affected and would not lose its existing changes.

3. **Why do Jupyter notebooks cause merge conflicts more often than `.py` files?**  
   Because `.ipynb` files are actually JSON files that contain cell outputs, execution counts, and metadata that change simply by running the notebook even if the code logic hasn't changed, whereas `.py` files are plain text and focus solely on the code.

Reviewed by: Omar Hasan
Reviewed by: Suliman Ramzi

## Lab Session 2 Answers

- **Part 5 (Check yourself):** If you run `pip freeze` without activating the virtual environment, it lists all globally installed Python packages on the machine instead of only the project's dependencies, cluttering `requirements.txt` and making reproduction harder.
- **Part 6 (Check yourself):** `pyproject.toml` records the allowed version range (e.g., `^3.1.2`) to allow safe updates while stopping before the next major version to avoid breaking changes. `poetry.lock` and `requirements.txt` record the exact installed versions, with `poetry.lock` also capturing all transitive (sub) dependencies for exact environment reproduction.
- **Part 7 (Check yourself):** Fixing a small bug in `greet` raises the version to `0.1.1` (a patch/bug-fix bump under Semantic Versioning, since it does not break backwards compatibility or add new features).
