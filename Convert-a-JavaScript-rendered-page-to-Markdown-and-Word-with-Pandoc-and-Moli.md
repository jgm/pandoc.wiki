A workshop page shows `Loading...` until JavaScript inserts the schedule. If you give Pandoc the URL directly, that loading message is all you get. Use Moli to wait for the schedule to appear, then give the rendered HTML to Pandoc to produce both documents.

## 1. Create a test page

Save the following as `guide.html` in an empty directory. The script adds a heading, a meeting time and a two-item checklist after 100 milliseconds.

```html
<!doctype html>
<meta charset="utf-8">
<title>Workshop guide</title>
<main><p>Loading...</p></main>
<script>
  setTimeout(() => {
    document.querySelector("main").innerHTML = `
      <h2>Saturday</h2>
      <p>Meet at <strong>Harbor Hall</strong> at 14:20.</p>
      <ul><li>Bring a notebook</li><li>Collect a badge</li></ul>`;
  }, 100);
</script>
```

Start a local web server in that directory. Leave it running and open a second terminal in the same directory for the remaining commands.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## 2. Render once, convert twice

First, try Pandoc on its own. With this page, the command prints `Loading...`.

```sh
URL='http://127.0.0.1:8000/guide.html'
pandoc -f html -t gfm "$URL"
```

Now wait for `main h2`, the heading that appears when the schedule is ready. Save the HTML once so the Markdown and Word files use exactly the same page content. For a different site, choose a selector that appears when the content you want is ready.

```sh
moli fetch "$URL" --wait-selector 'main h2' --timeout-ms 5000 --dump html > rendered.html

pandoc -f html -t gfm  rendered.html -o guide.md
pandoc -f html -t docx rendered.html -o guide.docx
```

## 3. Check the output

We ran the conversion twice with **Pandoc 3.9 and Moli 1.1.31**. Both runs produced the Markdown below, including the level-two heading, bold venue and both list items.

```markdown
## Saturday

Meet at **Harbor Hall** at 14:20.

- Bring a notebook
- Collect a badge
```

In both runs, the Word document also contained `Saturday`, `Harbor Hall`, `14:20` and both checklist items. The loading message was gone. To check the text in your own Word file from the terminal, run `pandoc guide.docx -t plain`.
