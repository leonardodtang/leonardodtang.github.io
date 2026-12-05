# Previewing the website locally

This site is built with **Jekyll**. GitHub Pages runs Jekyll for you when you push,
but to see changes *before* pushing you run Jekyll on your own machine.

## TL;DR

```bash
conda activate jekyll
cd ~/ltang/leonardodtang.github.io
jekyll serve --port 4005
```

Then open <http://127.0.0.1:4005>. Press `Ctrl+C` in the terminal to stop.

---

## One-time setup

Only needed once per machine. If `conda activate jekyll` works, skip this.

The system Ruby (`/usr/bin/ruby`) **can't** install Jekyll: it's missing its development
headers (`ruby.h`), so the native extensions fail to compile. A conda environment
brings its own Ruby and compilers instead:

```bash
conda create -n jekyll -c conda-forge ruby=3.3 compilers make
conda activate jekyll

# Make the env's `gem` win over the system one (see note below)
cd "$CONDA_PREFIX/share/rubygems/bin"
for x in gem bundle bundler; do ln -s ../../../bin/$x $x; done
cd -

which gem        # must show .../envs/jekyll/..., NOT /usr/bin/gem
gem install jekyll jekyll-sitemap webrick
```

Check it worked:

```bash
jekyll -v        # should print something like: jekyll 4.4.1
```

> **Why the symlinks?** On this machine, the shell startup scripts put `/usr/bin`
> *ahead of* conda on `PATH`, so after `conda activate jekyll` the plain `gem` command
> still runs the system `/usr/bin/gem`, which fails with `can't find header files
> for ruby`. Conda's Ruby package puts `$CONDA_PREFIX/share/rubygems/bin` at the very
> front of `PATH` and already links `ruby` there; linking `gem` there too fixes it
> without changing your `PATH` or `.bashrc`.
>
> Also: always `conda activate jekyll` **before** running `gem install`. Your shell
> profile sets `GEM_HOME` to `~/.local/share/gem/...`; activating the env points it
> at the env's own gem folder instead.

## Every time you want to preview

1. Activate the environment and go to the repo:

   ```bash
   conda activate jekyll
   cd ~/ltang/leonardodtang.github.io
   ```

2. Start the server:

   ```bash
   jekyll serve --port 4005
   ```

   Wait for the line `Server running... press ctrl-c to stop.`
   The `DEPRECATION WARNING [import]` messages about Sass are harmless; ignore them.

3. Open the site:
   - **On the machine itself:** go to <http://127.0.0.1:4005>.
   - **Through VS Code Remote:** open the **Ports** panel (next to the Terminal tab),
     click **Forward a Port**, enter `4005`, then click the globe icon to open it in
     your browser. VS Code often forwards it automatically.

4. Edit files as usual. Jekyll rebuilds on every save; just **refresh the browser**.
   - Exception: changes to `_config.yml` are **not** picked up. Stop the server
     (`Ctrl+C`) and start it again.

5. When finished, press `Ctrl+C` to stop the server.

The built site goes into `_site/` in the repo. That folder is in `.gitignore`, so it
won't be committed.

## Publishing

Once the preview looks right:

```bash
git add -A
git commit -m "describe the change"
git push
```

GitHub Pages rebuilds the live site within a minute or two. Watch progress under
the repo's **Actions** tab on GitHub.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Address already in use - bind(2) for 127.0.0.1:4005` | Something else is using the port. Pick another: `jekyll serve --port 4010`. |
| `jekyll: command not found` | You forgot `conda activate jekyll`. |
| `can't find gem jekyll ... (Gem::GemNotFoundException)` | `GEM_HOME` points to the wrong place. Run `conda deactivate`, then `conda activate jekyll` again. Don't set `GEM_HOME` yourself after activating. |
| `mkmf.rb can't find header files for ruby` during `gem install` | You're using the system `gem`. Activate the env, then check `which gem`; if it says `/usr/bin/gem`, redo the symlink step in **One-time setup**. |
| Page looks stale | Hard-refresh (`Ctrl+Shift+R`). If still stale, stop the server and delete `_site/`, then restart. |
| New publication doesn't appear | Check the filename is `publications/_posts/YYYY-MM-DD-name.markdown` and that the front matter (between `---` lines) is valid. Posts dated after today are skipped by default; add `--future` to `jekyll serve` to include them. |

## Notes

- GitHub Pages uses **Jekyll 3.x**; this setup uses Jekyll 4.x. For this simple site
  they produce the same result, but if something looks right locally and wrong
  online, that version difference is the first suspect.
- This file is listed under `exclude:` in `_config.yml`, so it isn't published on
  the website.
