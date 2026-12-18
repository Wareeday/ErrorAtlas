# Your first guide

Look for the shortest stable part of the error in entries.js. If it already exists, add the missing detail there.

## Add or edit a row in `entries.js`

Add the row inside the `entries` array, with a comma between rows. Keep all eight fields in this order. Use double-quoted strings; escape quotes inside a field with `\"` and line breaks with `\n`.

| Field | What to write |
| --- | --- |
| `stack` | Use an existing name exactly: `Node.js`, `Python`, `Git`, `React`, or `TypeScript`. Each distinct stack becomes its own filter, so typos create extra filters. |
| `error` | A short, searchable part of the real error message. |
| `explanation` | Why the error happens. |
| `fix` | What to change and why. |
| `example` | A small command or snippet that readers can try. |
| `check` | How to tell whether the example worked, including the expected result. |
| `contribution` | A small follow-up shown in **First issues** and in the downloaded draft. Replace a completed task with the next useful question. |
| `language` | Language for the separate GitHub issues search, such as `JavaScript`, `Python`, or `TypeScript`. It is not a stack name; Node.js and React use `JavaScript`. React also adds `react in:title`. Leave the string empty for Git rows so the link searches for `git in:title` instead of filtering by language. |

Here is the existing Git row laid out one field per line. It is an example to follow, not a second row to paste into the file:

```js
[
  "Git",
  "fatal: not a git repository",
  "Git looked up the folder tree and found no repository.",
  "Check your location. Move into the folder you cloned, then ask Git for its root directory.",
  "git rev-parse --show-toplevel",
  "The printed path should point to your project.",
  "Explain what to do if you downloaded a ZIP instead of cloning.",
  ""
]
```

Try the command outside a repository to see the error, then inside a test checkout to see its root path. In ErrorAtlas, select the **Git** filter and search for `fatal: not a git repository` in **Browse fixes**. Switch to **First issues** and select **Git** again to see the follow-up and inspect the separate GitHub issues link for `git in:title`.

Explain what a command changes before asking readers to run it. Prefer reversible steps. Include example input and expected output where possible.

Before opening a PR, open index.html locally, search for your change, check both views and download a draft. If you could only test on one platform, say which one. Reviewers should try the example and explain any requested changes kindly.
