# Python resume generator

## Set up

1. Install the system libraries: `brew install pango libffi`.
2. Create the Python virtual environment: `python3 -m venv venv`.
3. Activate the virtual environment: `source venv/bin/activate`.
4. Install the Python dependencies: `pip install -r requirements.txt`.
5. On Apple silicon Macs, tell WeasyPrint where Homebrew keeps its libraries. Add this line to `~/.zshrc`, then open a new terminal:

   ```zsh
   export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib
   ```

   If you skip this step, the script fails with `OSError: cannot load library 'libgobject-2.0-0'`.

## Workflow

1. Run `source venv/bin/activate` to activate the Python virtual environment.
2. Run `python watch_resume.py` in a terminal.
3. Open `resume.yaml` in a text editor.
4. Open `resume.pdf` in a PDF viewer (Preview on Mac, Adobe, SumatraPDF on Windows, etc.).
5. Edit and save `resume.yaml`. The PDF regenerates and the viewer refreshes automatically.

To generate the files one time without the watcher, run `python generate_resume.py`.

To make changes to HTML/CSS, edit the HTML/CSS section in `generate_resume.py`, then run the script again to render the changes.

## Publish to the website

The website ([maxvp/maxvp.github.io](https://github.com/maxvp/maxvp.github.io)) serves copies of the generated files. `resume.html` and `resume.pdf` are in `.gitignore`, so commit only `resume.yaml` here.

1. Copy the generated files into the website repository:

   ```zsh
   cp resume.html ../maxvp.github.io/site/MaxPhillips_resume.html
   cp resume.pdf ../maxvp.github.io/site/MaxPhillips_resume.pdf
   ```

2. In `maxvp.github.io`, commit and push the two files.
