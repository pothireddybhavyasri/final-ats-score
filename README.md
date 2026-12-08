<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="ATS Score Scanner — Java Swing Resume Keyword Matcher. Compare resume text against job descriptions." width="100%">
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-Swing%20GUI-007BA7?style=flat-square&labelColor=050505&logo=openjdk&logoColor=F8FAFC">
  <img alt="ATS" src="https://img.shields.io/badge/Scanner-Keyword%20Match-00A6D6?style=flat-square&labelColor=050505">
  <img alt="Branch" src="https://img.shields.io/badge/Source-javacode%20branch-8B5CF6?style=flat-square&labelColor=050505">
</p>

<h3 align="center">A Java Swing desktop tool that compares resume text against job description keywords to compute an instant ATS match score.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-keyword-matching-engine">Keyword Matching Engine</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Job seekers often submit resumes without checking how closely their wording aligns with the target job description.

Manual line-by-line comparison is slow and easy to miss key terms:

**How quickly can a candidate benchmark resume keyword overlap against a job posting offline?**

---

## ◆ The solution

ATS Score Scanner (`sampleats3.java`) provides a dual-pane Java Swing interface for instant local keyword comparison:

- Side-by-side scrollable `JTextArea` panels for `Paste Resume Text` and `Job Description`
- Case-insensitive normalization and whitespace tokenization across job description terms
- Large 32pt result panel (`resultArea`) displaying the computed ATS match score
- One-click `Clear` reset restoring both text areas and background styling

```text
Paste Resume & Job Description
       ↓
Normalize Lowercase Text
       ↓
Tokenize JD Terms
       ↓
Match Against Resume Content
       ↓
Display ATS Score Percentage
       ↺
```

Implemented in `sampleats3.java` on the `javacode` branch.

---

## ◆ How it works

<p align="center">
  <b>Paste Resume → Paste JD → Click Scan → Match Keywords → Read Score</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Dual-Pane Editor**

`GridLayout(1, 2, 10, 10)` places resume and job description inputs side-by-side in scroll panes.

</td>
<td width="33%" valign="top">

**Keyword Comparison**

Normalizes both inputs to lowercase and evaluates term coverage across the job description.

</td>
<td width="33%" valign="top">

**Prominent Score Card**

Dedicates a large bottom `JScrollPane` (`32pt` bold font) to display the calculated match score.

</td>
</tr>
<tr>
<td valign="top">

**Instant Reset**

`Clear` wipes both text areas and resets the result display for rapid iteration.

</td>
</tr>
</table>

---

## ◆ Keyword Matching Engine

`sampleats3` combines `BorderLayout` framing with a split-grid editor and bottom score banner:

- Styled header banner (`Resume ATS Scanner`) in `BorderLayout.NORTH`.
- Offline desktop execution—resume text never leaves the user's machine.

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/dual-pane-ats.svg" alt="Split Resume & JD Panes" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/score-output.svg" alt="Instant Keyword Score" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="ATS Score Scanner Workflow" width="100%">
</p>

Candidates can tweak resume bullets and re-scan locally in seconds.

---

## ◆ Why ATS Score Scanner

Quick offline keyword checks help candidates catch missing terminology before submitting applications.

**One split window. Offline privacy. Instant ATS feedback.**

---

## ◆ Product

### Split Input Area (`sampleats3`)

Titled scroll panes for resume content and job descriptions.

### Scanner & Reset Logic (`actionPerformed`)

Computes keyword overlap on `Scan` and resets fields on `Clear`.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Language | Java (JDK) |
| Desktop UI | Java Swing (`JFrame`, `JTextArea`, `JScrollPane`, `BorderLayout`) |
| Source Branch | `javacode` (`sampleats3.java`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="ATS Score Scanner System Architecture" width="100%">
</p>

- Source code (`sampleats3.java`) resides on the `javacode` branch.

---

## ◆ Local Setup & Usage

Checkout the `javacode` branch where `sampleats3.java` resides:

```bash
git clone https://github.com/pothireddybhavyasri/final-ats-score.git
cd final-ats-score
git checkout javacode
javac sampleats3.java
java sampleats3
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/final-ats-score**](https://github.com/pothireddybhavyasri/final-ats-score)

---

## ◆ Built with purpose

> **Preparing a tailored resume is faster when keyword alignment can be tested locally in seconds.**

**Two text panes. Instant matching. Clear ATS score.**
