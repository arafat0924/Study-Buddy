<a href="https://studybuddy.arafatcodes.dev"><img src="docs/readme/banner.jpg" width="100%" alt="Study Buddy"></a>

<h1 align="center">Study Buddy</h1>

<p align="center">Free file tools for students that never upload your files</p>

<p align="center">
  <a href="https://studybuddy.arafatcodes.dev"><b>studybuddy.arafatcodes.dev</b></a>
</p>

<p align="center">
  <img src="docs/readme/badge_next.svg" alt="Built with Next.js 16">
  <img src="docs/readme/badge_private.svg" alt="Zero uploads">
  <img src="docs/readme/badge_lang.svg" alt="English, Bangla, Chinese">
  <img src="docs/readme/badge_price.svg" alt="Free">
</p>

<hr>

<h3 align="center">About</h3>

<table align="center">
  <tr>
    <td>
      <table>
        <tr><td>📄 <b>Tools</b></td><td>Admission Docs, PDF Tools, Convert to PDF, Presentation Shuffle</td></tr>
        <tr><td>🔒 <b>Privacy</b></td><td>Every file is processed inside the browser</td></tr>
        <tr><td>🌐 <b>Languages</b></td><td>English, বাংলা, 中文</td></tr>
        <tr><td>🌗 <b>Themes</b></td><td>Light and dark</td></tr>
        <tr><td>👤 <b>Made by</b></td><td><a href="https://arafatcodes.dev">Md. Arafat Hosen</a></td></tr>
      </table>
    </td>
    <td align="center">
      <img src="docs/readme/mobile.jpg" width="150" alt="Study Buddy on a phone">
    </td>
  </tr>
</table>

<p align="justify">
It started as a small tool for my own course: a fair way to decide which group presents first. Then I
watched friends apply to universities and fight the same problem again and again. One portal wants a JPG
under 500 KB, the next wants a PDF under 1.5 MB, and every online converter asks you to upload your
passport and transcripts to a stranger's server. Study Buddy fixes that in one place, and your files
never leave your device.
</p>

<hr>

<h3 align="center">Screenshots</h3>

<table align="center">
  <tr>
    <td align="center"><img src="docs/readme/admission.jpg" width="360"><br><sub>Admission Docs</sub></td>
    <td align="center"><img src="docs/readme/pdf_tools.jpg" width="360"><br><sub>PDF Tools</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/readme/convert.jpg" width="360"><br><sub>Convert to PDF</sub></td>
    <td align="center"><img src="docs/readme/shuffle.jpg" width="360"><br><sub>Presentation Shuffle</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/readme/landing_dark.jpg" width="360"><br><sub>Dark mode</sub></td>
    <td align="center"><img src="docs/readme/mobile_admission.jpg" width="150"><br><sub>On a phone</sub></td>
  </tr>
</table>

<hr>

<h3 align="center">The Tools</h3>

<table align="center">
  <tr><td><b>Admission Docs</b></td><td>Up to 10 JPG, PNG or PDF files at once. Pick the formats and size limit for each file, rename them, download sorted ZIPs.</td></tr>
  <tr><td><b>PDF Tools</b></td><td>Merge, split, rotate and reorder pages. Text stays selectable.</td></tr>
  <tr><td><b>Convert to PDF</b></td><td>Photos of paper, cropped by four corners and cleaned into one PDF.</td></tr>
  <tr><td><b>Presentation Shuffle</b></td><td>Fair random order for course groups, grading and an Excel export.</td></tr>
</table>

<hr>

<h3 align="center">How It Works</h3>

<p align="justify">
The whole site is a static Next.js export, so the server only hands out files and does no work.
To hit a size limit, a JPG is encoded again and again while a binary search looks for the highest quality
that still fits, and only if that fails does the image get smaller. PNG keeps its format by reducing
colours. A PDF that is too big is first saved again without loss, and its pages turn into images only when
nothing else works. Page edits copy the original pages with <code>pdf-lib</code>, so text and vectors stay
intact. The scanner straightens a photo with a homography, estimates the brightness of the paper in a coarse
grid and divides it out, which turns shadows white while ink stays dark. The presentation order uses
<code>crypto.getRandomValues</code> with rejection sampling, so every order is equally likely.
</p>

<h3 align="center">Built With</h3>

<p align="center">
  Next.js · React · TypeScript · pdf-lib · pdf.js · fflate · UPNG.js · dnd-kit · Motion
</p>

<hr>

<h3 align="center">Run It</h3>

```bash
npm install
npm run dev
```

<p align="justify">
<code>npm run build</code> writes the static site to <code>out</code>. A GitHub Actions workflow builds and
publishes it to GitHub Pages on every push to <code>main</code>.
</p>

<hr>

<p align="center">Made for students by <a href="https://arafatcodes.dev"><b>Md. Arafat Hosen</b></a> 📚</p>
