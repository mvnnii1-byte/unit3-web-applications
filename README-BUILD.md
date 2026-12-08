# How to rebuild this site

The source ships as `3-1-booksite-source.zip` at the root of this repository, because the GitHub
upload page cannot carry folders. Unpack it at the repository root:

    unzip 3-1-booksite-source.zip

That gives you a `booksite/` folder containing the generator, the content data for the four
units and the Answers Book key. Full instructions are in `booksite/README-BUILD.md`. The
short version:

    cd booksite
    python3 template/build.py content/chapter1
    python3 template/build.py content/chapter2
    python3 template/build.py content/chapter3_recovered
    python3 template/build.py content/chapter4

Each build writes `site.html` and `print.html` into that content folder. Those two files are
what gets published, and `print.html` is what the PDF is printed from.

Three things that will silently break a rebuild if you skip them:

1. `booksite/content/answers-key.json` is required. Without it the build still runs and every
   assertion still reads 0, while the book's printed answers and its 130 "Why not the others"
   lines disappear. Watch for this line in each build: `answers-book key applied to N of M
   questions; book why lines K`. A clean unit 1 build reads 196 of 299 with 28 book why lines.
2. `python3 template/build_dashboard.py` patches an existing page at
   `/downloads/publish/index.html`; it does not create one. Seed it from
   `booksite/dashboard-seed.html` first.
3. A build is only trustworthy if it matches what is served. Compare
   `content/chapterN/site.html` against the live page byte for byte before publishing, and if
   a build stops matching for a reason you cannot name, stop and find out why.

The published pages are served by GitHub Pages from this repository, and the workflows in
`.github/workflows/` copy numbered uploads to their page names. Read `booksite/README-BUILD.md`
before publishing anything.
