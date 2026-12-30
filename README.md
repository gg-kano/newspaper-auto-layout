# Newspaper auto-layout

## What is it?

Every day, a page editor has to fit stories, headlines and pictures onto a newspaper page, with no gaps and no text cut off. By hand, one page takes over an hour.

This tool does the fitting. The editor picks the stories and a few page shapes, and the tool sets the finished page inside the editor's own InDesign, the program newspapers use to build pages. It is made for page editors at Sin Chew Daily, a Chinese-language newspaper in Malaysia, and is in testing. In tests, a page takes 5 to 10 minutes.

## What I built

I built it alone, from the layout engine to the website and the link to InDesign. The layout comes from rules, not from an AI model. The picture shows the steps in order.

![Nine steps, from the day's stories to an editable InDesign file](assets/overview.png)

| Part | What I did |
|:--|:--|
| **Choosing the stories and shapes** | Built the website where editors pick stories, draw page shapes and swap stories |
| **Finding a layout that fits** | Built the engine that works out sizes, columns and positions |
| **Setting the text in InDesign** | Built the link that runs InDesign on the editor's own PC |
| **Checking the page** | Built the checks a page must pass before it is saved as finished |

This is the real tool, with made-up stories:

![From the day's stories to a finished page](assets/layout.gif)

## Choosing the stories and shapes

The editor stays in charge of what goes on the page and where.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the website, the import of stories and the tool for drawing a page shape.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Vue 3, Python</td></tr>
<tr><td width="120"><b>Result</b></td><td>Stories come straight from the paper's own database, and only approved ones by default</td></tr>
</table>

### How I did it

The editor ticks stories and page shapes, or draws a new shape block by block. The tool puts each story in an area of the right size, and the editor can swap any two. On the left are the boxes on a real page. On the right, the same boxes are filled with made-up stories.

<p><img src="assets/layout-pages.png" width="720" alt="The boxes on a page, and the same boxes filled with stories"></p>

## Finding a layout that fits

The same stories can fit well in one shape and badly in another.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the search, and measured printed pages to learn the rules.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python</td></tr>
<tr><td width="120"><b>Result</b></td><td>Tested on <b>22</b> printed issues<br>Over 1 hour by hand, <b>5 to 10 minutes</b> in tests</td></tr>
</table>

### How I did it

The engine first does a quick test of every shape and puts the best one first. It then works out the exact size of each story. A few rules are never broken, such as covering a face or overlapping text. The rest are preferences. If the stories do not fill the page, it leaves one clean gap for the editor.

<p><img src="assets/try-shapes.gif" width="720" alt="The same stories are tried in three page shapes"></p>

## Setting the text in InDesign

Only InDesign knows exactly where each line of text will end.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built a small Windows program that connects the editor's InDesign to the server.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>InDesign scripting, PowerShell</td></tr>
<tr><td width="120"><b>Result</b></td><td>Works with the old InDesign in the newsroom and with the new one</td></tr>
</table>

### How I did it

The server sends the page to InDesign, which sets the text and sends back the real sizes. If a story is too long or too short, the engine corrects it and sets it again.

<p><img src="assets/indesign.gif" width="720" alt="InDesign sets the text column by column"></p>

## Checking the page

A page that looks fine can still have a line cut off.

<table>
<tr><td width="120"><b>What I did</b></td><td>Built the checks, and a drawing that shows the editor what is wrong.</td></tr>
<tr><td width="120"><b>Made with</b></td><td>Python</td></tr>
<tr><td width="120"><b>Result</b></td><td>A page is saved as finished only when every check passes<br><b>899</b> automated tests</td></tr>
</table>

### How I did it

The checks look for cut text, overlapping boxes and empty gaps. The result is a normal InDesign file that the editor can keep changing. Below the animation is a real printed page beside the same stories set by an early version, with the text blurred and the headlines and photos covered.

<p><img src="assets/check-page.gif" width="720" alt="The page is checked, then saved"></p>

<p><img src="assets/printed-vs-engine.png" width="720" alt="A printed page beside the page from the engine"></p>

## How it runs

![The editor uses a browser, the server works out the page, and InDesign on the editor's PC sets the text](assets/how-it-runs.png)

<sub>The animations are illustrations, and the screens are the real tool. The stories are made up, and the sample pages were drawn for this demo. The code belongs to the client.</sub>
