# Newspaper auto-layout

Fitting a day's stories onto a newspaper page by hand takes over an hour. This tool tries the stories in different page shapes and sets the finished page inside the editor's own InDesign. In tests, that takes 5 to 10 minutes.

<table>
<tr><td width="120"><b>Made for</b></td><td>Page editors at Sin Chew Daily, a Chinese-language newspaper in Malaysia</td></tr>
<tr><td width="120"><b>My part</b></td><td>I built it alone</td></tr>
<tr><td width="120"><b>Now</b></td><td>In testing</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python, Vue 3, InDesign scripting, PowerShell, Docker</td></tr>
</table>

## How it works

![Stories are tried in page shapes, set in InDesign and checked](assets/how-it-works.gif)

The layout comes from rules, not from an AI model. Editors get a normal InDesign file they can keep changing.

## The real tool

Pick the stories, tick the page shapes, get a finished page.

![From the day's stories to a finished page](assets/layout.gif)

## The pages

Left: where the engine put every box on a real page. Right: the same boxes filled with made-up stories.

![The boxes on a page, and the finished page](assets/layout-pages.png)

Left: a real printed page. Right: the same stories set by an early version. Text is blurred and photos are covered.

![A printed page beside the engine's page](assets/printed-vs-engine.png)

<sub>The first animation is an illustration. The screens are the real tool. The stories are made up, and the sample pages were drawn for this demo. The code belongs to the client.</sub>
