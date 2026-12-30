<!--
author: Swantje Brandt
email: swantje.brandt@uni-flensburg.de
version: 0.0.2
language: de
narrator: Deutsch Female
 
import:  https://raw.githubusercontent.com/EUF-SpoWis/M1_Einfuehrung_Sportwissenschaft/refs/heads/main/config.md
 
link:   https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css
        https://cdn.jsdelivr.net/gh/EUF-SpoWis/Wissenschaftliches-Arbeiten@main/Lia-Anpassungen/Ausblendungen.css
 
-->

# Unterschiede und Zusammenhänge analysieren
 
 
[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenhaenge_analysieren.md)
 
| Parameter                | Kursinformationen |
| ------------------------ | ----------------- |
| **Veranstaltung:**       | `Wissenschaftliches Arbeiten` |
| **Semester:**            | `semesterübergreifend` |
| **Hochschule:**          | `Europa-Universität Flensburg` |
| **Inhalte:**             | `Unterschiede und Zusammenhänge analysieren mit JASP` |
| **Link auf GitHub:**     | https://github.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/blob/main/05_Unterschiede_und_Zusammenhaenge_analysieren.md |
| **Autoren:**             | Swantje Brandt |
 
> (c) Alle Rechte vorbehalten.
 
---
 
## Inhalt des Kurses
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Im Kurs <i>Grundlagen statistischer Tests</i> hast du gelernt, wie man Daten beschreibt und den passenden Test auswählt. In diesem Kurs führst du die Tests in JASP durch, liest die Ausgabe und berichtest das Ergebnis. Grundlage ist wieder der Datensatz <code>ausdauer_musik.csv</code> mit den Variablen <b>Strecke</b> und <b>Motivation</b>.
</div>
 
<div style="height: 15px;"></div>
 
- **Entscheidungsbaum**
    - Welcher Test passt zu meiner Fragestellung und meinen Daten?
- **Unterschiede**
  - A: zwei unabhängige Gruppen (inkl. Logik des t-Tests)
   - B: zwei abhängige Messungen
   - C: mehr als zwei unabhängige Gruppen
  - D: mehr als zwei abhängige Messungen
- **Zusammenhänge**
    - Pearson-Korrelation, Spearman-Rangkorrelation, lineare Regression
 
---
 
## Lesehinweise für den Kurs
 
<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 In diesen Boxen stehen Hinweise, um den Ablauf des Kurses besser zu verstehen. Sie tauchen auf, wenn du den Kurs in den Lehrbuchmodus stellst. Klicke dafür oben rechts auf das Sprechblasensymbol.
</div>
<div style="height: 15px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ Gelbe Boxen 🏃🏾‍♀️<br>
In den gelben Boxen findest du das Anwendungsbeispiel zum Einfluss von Musik auf die <b>Ausdauerleistung</b> (Strecke) und die <b>Laufmotivation</b>.
</div>
<div style="height: 15px;"></div>
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem;">
✍️ Lila Boxen zeigen, wie du ein Ergebnis nach APA berichtest.
</div>
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Ausklappbare Bereiche (klicken) </b></summary>
 
Hinter den ausklappbaren Bereichen findest du die Daten zum Kopieren, die JASP-Ausgaben und Vertiefungen.
</details>
 
---
 
## Entscheidungsbaum
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Entscheidungsbaum ist der Wegweiser durch diesen Kurs. Lies ihn von links nach rechts. Die letzte Frage ist immer die nach der <b>Normalverteilung</b>: Sie entscheidet, ob ein parametrischer (grün) oder ein nichtparametrischer Test (orange) passt. Ein Klick auf einen Test führt dich zur passenden Seite.
</div>
 
<div style="height: 15px;"></div>
 
<svg viewBox="0 0 1050 574" width="100%" xmlns="http://www.w3.org/2000/svg" font-family="system-ui,-apple-system,Segoe UI,sans-serif" role="img" aria-label="Entscheidungsbaum für statistische Tests">
<rect x="0" y="0" width="1050" height="574" rx="14" fill="#ffffff"/>
<text x="72" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Fragestellung</text>
<text x="212" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Hypothese</text>
<text x="371" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Wie viele?</text>
<text x="539" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Stichprobe</text>
<text x="676" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Normalverteilung</text>
<text x="913" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Test (anklicken)</text>
<line x1="12" y1="46" x2="1038" y2="46" stroke="#cbd5e1"/>
<path d="M594,90.0 H607.0 V90.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,90.0 632,73.0 720,73.0 732,90.0 720,107.0 632,107.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="90.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,90.0 H765.0 V70 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,90.0 H765.0 V110 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="60" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="100" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#t-test-für-unabhängige-stichproben"><rect x="798" y="54.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="70" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">t-Test für unabhängige Stichproben</text>
</a>
<a href="#mann-whitney-u-test"><rect x="798" y="94.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="110" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Mann-Whitney-U-Test</text>
</a>
<rect x="484" y="75.0" width="110" height="30" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="539.0" y="90.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">unabhängig</text>
<path d="M594,170.0 H607.0 V170.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,170.0 632,153.0 720,153.0 732,170.0 720,187.0 632,187.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="170.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,170.0 H765.0 V150 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,170.0 H765.0 V190 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="140" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="180" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#t-test-für-verbundene-stichproben"><rect x="798" y="134.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="150" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">t-Test für verbundene Stichproben</text>
</a>
<a href="#wilcoxon-test"><rect x="798" y="174.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="190" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Wilcoxon-Test</text>
</a>
<rect x="484" y="155.0" width="110" height="30" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="539.0" y="170.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">abhängig</text>
<path d="M594,262.0 H607.0 V262.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,262.0 632,245.0 720,245.0 732,262.0 720,279.0 632,279.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="262.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,262.0 H765.0 V242 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,262.0 H765.0 V282 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="232" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="272" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#einfaktorielle-anova"><rect x="798" y="226.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="242" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">Einfaktorielle ANOVA</text>
</a>
<a href="#kruskal-wallis-test"><rect x="798" y="266.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="282" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Kruskal-Wallis-Test</text>
</a>
<rect x="484" y="247.0" width="110" height="30" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="539.0" y="262.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">unabhängig</text>
<path d="M594,342.0 H607.0 V342.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,342.0 632,325.0 720,325.0 732,342.0 720,359.0 632,359.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="342.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,342.0 H765.0 V322 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,342.0 H765.0 V362 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="312" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="352" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#anova-mit-messwiederholung"><rect x="798" y="306.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="322" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ANOVA mit Messwiederholung</text>
</a>
<a href="#friedman-test"><rect x="798" y="346.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="362" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Friedman-Test</text>
</a>
<rect x="484" y="327.0" width="110" height="30" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="539.0" y="342.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">abhängig</text>
<path d="M454,130.0 H469.0 V90.0 H484" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M454,130.0 H469.0 V170.0 H484" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M454,302.0 H469.0 V262.0 H484" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M454,302.0 H469.0 V342.0 H484" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<rect x="306" y="110.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="122.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">2 Gruppen /</text>
<text x="380.0" y="137.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Messungen</text>
<rect x="306" y="282.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="294.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">mehr als 2 Gruppen /</text>
<text x="380.0" y="309.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Messungen</text>
<path d="M277,216.0 H291.5 V130.0 H306" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M277,216.0 H291.5 V302.0 H306" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<rect x="152" y="200.0" width="125" height="32" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="214.5" y="216.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Unterschied</text>
<path d="M454,444.0 H537.0 V444.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,444.0 632,427.0 720,427.0 732,444.0 720,461.0 632,461.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="444.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,444.0 H765.0 V424 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,444.0 H765.0 V464 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="414" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="454" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#pearson-korrelation"><rect x="798" y="408.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="424" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">Pearson-Korrelation</text>
</a>
<a href="#spearman-rangkorrelation"><rect x="798" y="448.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="464" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Spearman-Rangkorrelation</text>
</a>
<rect x="306" y="424.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="436.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">2 Variablen:</text>
<text x="380.0" y="451.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Wie stark?</text>
<path d="M454,504 H626.0 V504 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<a href="#lineare-regression"><rect x="798" y="488.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="504" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">Lineare Regression</text>
</a>
<rect x="306" y="484.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="496.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Vorhersage einer</text>
<text x="380.0" y="511.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Variable</text>
<path d="M277,474.0 H291.5 V444.0 H306" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M277,474.0 H291.5 V504 H306" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<rect x="152" y="458.0" width="125" height="32" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="214.5" y="474.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Zusammenhang</text>
<path d="M132,345.0 H142.0 V216.0 H152" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M132,345.0 H142.0 V474.0 H152" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<rect x="12" y="325.0" width="120" height="40" rx="8" fill="#24558a" stroke="#24558a" stroke-width="2"/>
<text x="72.0" y="337.5" font-size="13" font-weight="600" fill="#ffffff" text-anchor="middle" dominant-baseline="middle">Was willst du</text>
<text x="72.0" y="352.5" font-size="13" font-weight="600" fill="#ffffff" text-anchor="middle" dominant-baseline="middle">wissen?</text>
<rect x="798" y="544" width="14" height="14" rx="3" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="818" y="552" font-size="12" font-weight="600" fill="#2f6f57" text-anchor="start" dominant-baseline="middle">parametrisch</text>
<rect x="906" y="544" width="14" height="14" rx="3" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="926" y="552" font-size="12" font-weight="600" fill="#c06d0f" text-anchor="start" dominant-baseline="middle">nichtparametrisch</text>
<text x="12" y="552" font-size="11" font-weight="500" fill="#617080" text-anchor="start" dominant-baseline="middle">normalverteilt? = AV metrisch und (in jeder Gruppe bzw. für die Differenzen) annähernd normalverteilt</text>
</svg>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Der Baum als Tabelle</b></summary>
 
<!-- data-type="none" -->
| Hypothese | Design | normalverteilt ➜ **parametrisch** | nicht normalverteilt oder ordinal ➜ **nichtparametrisch** |
| :-- | :-- | :-- | :-- |
| Unterschied | **A** 2 unabhängige Gruppen | [t-Test für unabhängige Stichproben](#t-test-für-unabhängige-stichproben) | [Mann-Whitney-U-Test](#mann-whitney-u-test) |
| Unterschied | **B** 2 abhängige Messungen | [t-Test für verbundene Stichproben](#t-test-für-verbundene-stichproben) | [Wilcoxon-Test](#wilcoxon-test) |
| Unterschied | **C** mehr als 2 unabhängige Gruppen | [Einfaktorielle ANOVA](#einfaktorielle-anova) | [Kruskal-Wallis-Test](#kruskal-wallis-test) |
| Unterschied | **D** mehr als 2 abhängige Messungen | [ANOVA mit Messwiederholung](#anova-mit-messwiederholung) | [Friedman-Test](#friedman-test) |
| Zusammenhang | 2 Variablen | [Pearson-Korrelation](#pearson-korrelation) | [Spearman-Rangkorrelation](#spearman-rangkorrelation) |
| Zusammenhang | Vorhersage | [Lineare Regression](#lineare-regression) | – |
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Die zwei Variablen im Musikbeispiel</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Strecke (m)</b> im Cooper-Test: verhältnisskaliert und normalverteilt ➜ <b>parametrische</b> Tests.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Motivation</b>: Mittelwert aus vier Likert-Items (1 bis 5, aus dem Kapitel <i>Skalen bilden</i>). Streng genommen ordinal, in einigen Datensätzen zusätzlich nicht normalverteilt ➜ an ihr üben wir die <b>nichtparametrischen</b> Tests.</p>
</div>
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Wie im Grundlagenkurs beschrieben, werden Skalenmittelwerte aus Likert-Items in der Praxis oft parametrisch ausgewertet, wenn sie normalverteilt sind. Sind sie <b>nicht</b> normalverteilt, ist ein nichtparametrischer Test die sichere Wahl.
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Döring & Bortz (2016); Eid, Gollwitzer & Schmitt (2017)
</div>
 
---
 
## Unterschiede
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Unterschiedshypothesen fragen, ob sich Gruppen oder Messzeitpunkte unterscheiden. Welcher Test passt, hängt vom Studiendesign ab. Dafür gibt es vier Varianten A bis D. Jede Variante hat einen parametrischen Test für die Strecke und einen nichtparametrischen Test für die Motivation.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Design | Datensatz | parametrisch (Strecke) | nichtparametrisch (Motivation) |
| :-- | :-- | :-- | :-- |
| [**A** Zwei unabhängige Gruppen](#zwei-unabhängige-gruppen) | `ausdauer_musik.csv` | [t-Test unabhängig](#t-test-für-unabhängige-stichproben) | [Mann-Whitney-U-Test](#mann-whitney-u-test) |
| [**B** Zwei abhängige Messungen](#zwei-abhängige-messungen) | `ausdauer_musik_messwiederholung.csv` | [t-Test verbunden](#t-test-für-verbundene-stichproben) | [Wilcoxon-Test](#wilcoxon-test) |
| [**C** Mehr als zwei unabhängige Gruppen](#mehr-als-zwei-unabhängige-gruppen) | `ausdauer_musik_drei_gruppen.csv` | [Einfaktorielle ANOVA](#einfaktorielle-anova) | [Kruskal-Wallis-Test](#kruskal-wallis-test) |
| [**D** Mehr als zwei abhängige Messungen](#mehr-als-zwei-abhängige-messungen) | `ausdauer_musik_messwiederholung.csv` | [ANOVA mit Messwiederholung](#anova-mit-messwiederholung) | [Friedman-Test](#friedman-test) |
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Die Datensätze für B, C und D sind Erweiterungen von <code>ausdauer_musik.csv</code>. Die Werte der ursprünglichen 20 Personen sind darin wieder enthalten.
</div>
 
---
 
### Zwei unabhängige Gruppen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Das ist das Studiendesign aus den bisherigen Kursen: 20 Sportstudierende werden zufällig zwei Gruppen zugeteilt. Jede Person gehört nur zu <b>einer</b> Gruppe.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Studiendesign</b> 🏃🏾‍♀️<br>
Gruppe 1 (10 Personen) läuft den Cooper-Test <b>ohne</b> Musik, Gruppe 2 (10 <b>andere</b> Personen) <b>mit</b> Musik. Danach füllen alle den Motivationsfragebogen aus.
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Aufgabe**
> 1. Öffne `ausdauer_musik.csv` aus dem Grundlagenkurs mit der Spalte *Motivation*, die du im Kapitel *Skalen bilden* angelegt hast.
> 2. Falls du die Datei nicht mehr hast: Klappe die CSV-Daten auf, kopiere sie und speichere sie als `ausdauer_musik.csv`.
> 3. Prüfe in JASP: *Gruppe* auf *Nominal*, *Strecke* und *Motivation* auf *Scale*.
 
<details>
<summary><b>👉 Klicke hier, um die CSV-Daten zum Kopieren zu sehen.</b></summary>
 
``` text
Person,Gruppe,Strecke,M1,M2,M3,M4,Motivation
1,ohne Musik,2350,1,2,4,2,1.75
2,ohne Musik,2480,4,3,2,3,3.5
3,ohne Musik,2410,4,2,2,3,3.25
4,ohne Musik,2600,5,5,3,4,4.25
5,ohne Musik,2290,4,4,2,4,4.0
6,ohne Musik,2520,3,3,3,3,3.0
7,ohne Musik,2450,4,3,2,4,3.75
8,ohne Musik,2380,3,2,4,3,2.5
9,ohne Musik,2550,2,1,4,3,2.0
10,ohne Musik,2470,2,2,3,2,2.25
11,mit Musik,2500,5,3,3,4,3.75
12,mit Musik,2620,2,3,3,2,2.5
13,mit Musik,2480,3,3,3,3,3.0
14,mit Musik,2710,5,5,1,4,4.75
15,mit Musik,2440,4,4,2,3,3.75
16,mit Musik,2590,4,4,3,5,4.0
17,mit Musik,2650,5,4,3,5,4.25
18,mit Musik,2530,4,4,3,5,4.0
19,mit Musik,2760,3,4,4,3,3.0
20,mit Musik,2560,4,3,2,3,3.5
```
 
</details>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [Logik des t-Tests](#logik-des-t-tests) · [t-Test für unabhängige Stichproben](#t-test-für-unabhängige-stichproben) · [Mann-Whitney-U-Test](#mann-whitney-u-test)
 
---
 
#### Logik des t-Tests
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Bevor du den t-Test in JASP rechnest, schauen wir uns an, was der Test eigentlich berechnet. Die Idee „Signal und Rauschen“ kennst du schon aus dem Grundlagenkurs.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem;">
Ein Mittelwertsunterschied von 134 m allein sagt noch nicht viel. Ob er bedeutsam ist, hängt davon ab, <b>wie stark die Werte streuen</b> und <b>wie viele Personen</b> teilgenommen haben. Der t-Wert setzt den Unterschied (Signal) ins Verhältnis zu seinem Standardfehler (Rauschen).
</div>
 
$$
t = \frac{M_{mit} - M_{ohne}}{SE_{Differenz}}
$$
 
<!-- data-type="none" -->
| Der t-Wert wird größer, wenn … | Beispiel |
| :-- | :-- |
| der Mittelwertsunterschied größer ist | 200 m statt 134 m Unterschied |
| die Werte innerhalb der Gruppen weniger streuen | *SD* = 50 m statt *SD* = 100 m |
| mehr Personen teilnehmen | 50 statt 10 Personen pro Gruppe |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Signal:</b> 2584 m − 2450 m = 134 m</p>
<p style="margin: 0.5rem 0 0 0;"><b>Rauschen:</b> Standardfehler der Differenz = 44.15 m</p>
<p style="margin: 0.5rem 0 0 0;"><b>t</b> = 134 / 44.15 = <b>3.04</b></p>
</div>
 
<div style="height: 15px;"></div>
 
<span style="font-size: 1.1em;"><b>Entscheidung über den t-Wert</b></span>
 
Ob ein t-Wert „groß genug“ ist, zeigt die t-Verteilung. Sie beschreibt, welche t-Werte zu erwarten sind, <b>wenn die H0 stimmt</b>. Bei 18 Freiheitsgraden (df = 20 Personen − 2 Gruppen) liegt die Grenze für α = .05 (zweiseitig) bei t = 2.10. Unser t = 3.04 liegt darüber ➜ die H0 wird verworfen.
 
<iframe src="https://www.geogebra.org/material/iframe/id/nvgjbxj7/width/950/height/558/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false" width="100%" height="558" style="border: 0;" allowfullscreen></iframe>
 
[GeoGebra im Vollbild öffnen](https://www.geogebra.org/m/nvgjbxj7)
 
<details>
<summary><b>👉 Vertiefung: So kommt der Standardfehler zustande</b></summary>
 
Zuerst wird die gemeinsame (gepoolte) Standardabweichung beider Gruppen berechnet, dann der Standardfehler der Differenz:
 
$$
SD_{gepoolt} = \sqrt{\frac{SD_{ohne}^2 + SD_{mit}^2}{2}} = \sqrt{\frac{94.75^2 + 102.55^2}{2}} = 98.72
$$
 
$$
SE_{Differenz} = SD_{gepoolt} \cdot \sqrt{\frac{1}{n_{ohne}} + \frac{1}{n_{mit}}} = 98.72 \cdot \sqrt{\frac{1}{10} + \frac{1}{10}} = 44.15
$$
 
Die vereinfachte Formel für die gepoolte Standardabweichung gilt nur bei gleich großen Gruppen. Im Alltag rechnet das JASP für dich.
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### t-Test für unabhängige Stichproben
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der t-Test für unabhängige Stichproben vergleicht die Mittelwerte von zwei Gruppen mit verschiedenen Personen.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **zwei Gruppen** im Mittelwert? |
| 📏 **Daten** | AV metrisch, Gruppenvariable nominal mit 2 Stufen |
| 👥 **Stichprobe** | **verschiedene** Personen in den Gruppen |
| ✅ **Voraussetzungen** | Normalverteilung in beiden Gruppen, ähnliche Streuung (Varianzhomogenität) |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Mit und ohne Musik ist die mittlere Strecke gleich (μ<sub>mit</sub> = μ<sub>ohne</sub>).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Mit und ohne Musik unterscheidet sich die mittlere Strecke (μ<sub>mit</sub> ≠ μ<sub>ohne</sub>).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. T-Tests ➜ Classical ➜ Independent Samples T-Test
> 2. *Strecke* in „Dependent Variables“, *Gruppe* in „Grouping Variable“ ziehen.
> 3. Unter „Tests“ **Student** anhaken.
> 4. Unter „Additional Statistics“ **Mean difference**, **Effect size** und **Descriptives** anhaken.
> 5. Unter „Assumption Checks“ **Normality** und **Equality of variances** anhaken.
 
JASP VIDEO EINFÜGEN
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Independent Samples T-Test**
 
<!-- data-type="none" -->
| | t | df | p | Mean Difference | SE Difference | Cohen's d |
| :-- | --: | --: | --: | --: | --: | --: |
| Strecke | 3.04 | 18 | .007 | 134.00 | 44.15 | 1.36 |
 
**Test of Equality of Variances (Levene's)**
 
<!-- data-type="none" -->
| | F | df1 | df2 | p |
| :-- | --: | --: | --: | --: |
| Strecke | 0.11 | 1 | 18 | .746 |
 
**Group Descriptives**
 
<!-- data-type="none" -->
| Gruppe | N | Mean | SD |
| :-- | --: | --: | --: |
| mit Musik | 10 | 2584.00 | 102.55 |
| ohne Musik | 10 | 2450.00 | 94.75 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe. Je nach Reihenfolge der Gruppen in JASP sind t, Mean Difference und d positiv oder negativ.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Voraussetzungen:</b> Shapiro-Wilk ohne Musik <i>p</i> = .998, mit Musik <i>p</i> = .928 ➜ normalverteilt. Levene <i>p</i> = .746 ➜ ähnliche Streuung, der Student-Test passt.</p>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> .007 ≤ .05 ➜ die H0 wird verworfen, der Unterschied ist signifikant.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung:</b> Mit Musik wurde im Mittel 134 m weiter gelaufen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Cohen's <i>d</i>:</b> 1.36 ➜ großer Effekt (ab 0.2 klein, ab 0.5 mittel, ab 0.8 groß).</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Personen mit Musik liefen im Mittel weiter (<i>M</i> = 2584 m, <i>SD</i> = 102.55) als Personen ohne Musik (<i>M</i> = 2450 m, <i>SD</i> = 94.75), <i>t</i>(18) = 3.04, <i>p</i> = .007, <i>d</i> = 1.36.
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Was tust du, wenn eine Voraussetzung verletzt ist?</b></summary>
 
<!-- data-type="none" -->
| Voraussetzung | Prüfung in JASP | Bei Verletzung |
| :-- | :-- | :-- |
| Normalverteilung | Shapiro-Wilk, Q-Q-Plot | [Mann-Whitney-U-Test](#mann-whitney-u-test) |
| Gleiche Streuung | Levene-Test | unter „Tests“ **Welch** statt Student anhaken |
| Unabhängigkeit | Studiendesign | [t-Test für verbundene Stichproben](#t-test-für-verbundene-stichproben) |
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Döring & Bortz (2016); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### Mann-Whitney-U-Test
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Mann-Whitney-U-Test ist die nichtparametrische Alternative zum t-Test für unabhängige Stichproben. Er vergleicht die <b>Rangplätze</b> der beiden Gruppen.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **zwei Gruppen** in der zentralen Tendenz? |
| 📏 **Daten** | AV ordinal oder metrisch, aber nicht normalverteilt |
| 👥 **Stichprobe** | **verschiedene** Personen in den Gruppen |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, ähnlich geformte Verteilungen |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilt?</b> Laut Shapiro-Wilk ja (ohne Musik <i>p</i> = .702, mit Musik <i>p</i> = .908). Die Motivation ist aber ein Mittelwert aus Likert-Items und damit streng genommen <b>ordinal</b>. Wer vorsichtig ist, wählt deshalb den Mann-Whitney-U-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation ist in beiden Gruppen gleich verteilt.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Motivation unterscheidet sich zwischen den Gruppen.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. T-Tests ➜ Classical ➜ Independent Samples T-Test
> 2. *Motivation* in „Dependent Variables“, *Gruppe* in „Grouping Variable“ ziehen.
> 3. Unter „Tests“ **Mann-Whitney** anhaken und **Student** abwählen.
> 4. **Effect size** (rank-biserial) und **Descriptives** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Independent Samples T-Test**
 
<!-- data-type="none" -->
| | Test | W | p | Rank-Biserial Correlation |
| :-- | :-- | --: | --: | --: |
| Motivation | Mann-Whitney | 70.50 | .128 | .41 |
 
**Group Descriptives**
 
<!-- data-type="none" -->
| Gruppe | N | Median |
| :-- | --: | --: |
| mit Musik | 10 | 3.75 |
| ohne Musik | 10 | 3.13 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> .128 ≥ .05 ➜ der Unterschied ist <b>nicht signifikant</b>, die H0 wird beibehalten.</p>
<p style="margin: 0.5rem 0 0 0;"><b>W:</b> JASP nennt die Prüfgröße W. Sie entspricht dem U-Wert und wird im Bericht als <i>U</i> angegeben.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung:</b> Der Median mit Musik (3.75) liegt über dem Median ohne Musik (3.13).</p>
<p style="margin: 0.5rem 0 0 0;"><b>Rank-biserial:</b> .41 ➜ mittlerer Effekt (ab .1 klein, ab .3 mittel, ab .5 groß).</p>
</div>
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Nicht signifikant heißt nicht „kein Effekt“. Der Effekt ist mittelgroß, aber mit 10 Personen pro Gruppe ist die Teststärke gering (β-Fehler, Kurs <i>Grundlagen statistischer Tests</i>). Ein t-Test würde hier zum selben Schluss kommen (<i>t</i>(18) = 1.80, <i>p</i> = .088).
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Laufmotivation unterschied sich nicht signifikant zwischen Personen mit Musik (<i>Mdn</i> = 3.75) und ohne Musik (<i>Mdn</i> = 3.13), <i>U</i> = 70.5, <i>p</i> = .128, <i>r</i><sub>rb</sub> = .41.
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Zwei abhängige Messungen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Jetzt werden <b>dieselben</b> Personen mehrfach gemessen. Weil jede Person mit sich selbst verglichen wird, fallen Unterschiede zwischen den Personen (z. B. Fitness) weg. Deshalb finden diese Tests einen Effekt oft schon mit weniger Personen.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Studiendesign: Erweiterung von ausdauer_musik</b> 🏃🏾‍♀️<br>
Die 20 Personen aus <code>ausdauer_musik.csv</code> laufen in den folgenden Wochen noch einmal, und zwar jeweils in den Bedingungen, die sie noch nicht hatten: <b>ohne Musik</b>, <b>mit Musik</b> und <b>mit schneller Musik</b>. Nach jedem Lauf füllen sie den Motivationsfragebogen aus. Für B nutzen wir nur die Bedingungen ohne und mit Musik, für D alle drei.
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Aufgabe**
> 1. Kopiere die CSV-Daten und speichere sie als `ausdauer_musik_messwiederholung.csv`.
> 2. Öffne die Datei in JASP. Alle Strecken- und Motivationsspalten auf *Scale* stellen.
> 3. Beachte: Bei abhängigen Messungen steht **jede Messung in einer eigenen Spalte**, eine Zeile pro Person (Wide-Format).
 
<details>
<summary><b>👉 Klicke hier, um die CSV-Daten zum Kopieren zu sehen.</b></summary>
 
``` text
Person,Strecke_ohne,Strecke_mit,Strecke_schnell,Motivation_ohne,Motivation_mit,Motivation_schnell
1,2350,2450,2500,1.75,2.25,2.5
2,2480,2460,2430,3.5,3.75,3.75
3,2410,2540,2620,3.25,3.75,4.0
4,2600,2640,2600,4.25,4.5,4.75
5,2290,2440,2500,4.0,4.25,4.75
6,2520,2610,2650,3.0,3.5,3.5
7,2450,2420,2510,3.75,3.5,3.75
8,2380,2490,2470,2.5,4.5,4.75
9,2550,2620,2650,2.0,3.75,4.25
10,2470,2610,2680,2.25,2.75,3.0
11,2440,2500,2540,3.5,3.75,3.75
12,2500,2620,2570,2.0,2.5,2.75
13,2490,2480,2490,2.75,3.0,3.5
14,2600,2710,2760,4.5,4.75,5.0
15,2410,2440,2520,2.25,3.75,3.75
16,2500,2590,2620,3.5,4.0,4.25
17,2500,2650,2630,4.0,4.25,4.5
18,2490,2530,2590,4.0,4.0,4.0
19,2630,2760,2800,2.5,3.0,3.5
20,2560,2560,2610,1.5,3.5,3.75
```
 
Die Werte aus dem ersten Lauf (Personen 1–10 ohne Musik, Personen 11–20 mit Musik) stammen aus <code>ausdauer_musik.csv</code>.
 
</details>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [t-Test für verbundene Stichproben](#t-test-für-verbundene-stichproben) · [Wilcoxon-Test](#wilcoxon-test)
 
---
 
#### t-Test für verbundene Stichproben
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der t-Test für verbundene Stichproben berechnet für jede Person die Differenz zwischen beiden Messungen und prüft, ob diese Differenzen im Mittel von null abweichen.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **zwei Messungen derselben Personen** im Mittelwert? |
| 📏 **Daten** | AV metrisch, zwei Messungen pro Person |
| 👥 **Stichprobe** | **dieselben** Personen unter beiden Bedingungen |
| ✅ **Voraussetzungen** | die **Differenzen** sind annähernd normalverteilt |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die mittlere Differenz der Strecken ist null (μ<sub>D</sub> = 0).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die mittlere Differenz ist nicht null (μ<sub>D</sub> ≠ 0).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_messwiederholung.csv`)
> 1. T-Tests ➜ Classical ➜ Paired Samples T-Test
> 2. *Strecke_mit* und *Strecke_ohne* als Paar in „Variable Pairs“ ziehen.
> 3. Unter „Tests“ **Student** anhaken.
> 4. **Mean difference**, **Effect size** und **Descriptives** anhaken.
> 5. Unter „Assumption Checks“ **Normality** anhaken. JASP prüft dabei automatisch die Differenzen.
 
JASP VIDEO EINFÜGEN
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Paired Samples T-Test**
 
<!-- data-type="none" -->
| Measure 1 | Measure 2 | t | df | p | Mean Difference | SE Difference | Cohen's d |
| :-- | :-- | --: | --: | --: | --: | --: | --: |
| Strecke mit Musik | Strecke ohne Musik | 5.75 | 19 | ≤ .001 | 75.00 | 13.05 | 1.29 |
 
**Descriptives**
 
<!-- data-type="none" -->
| | N | Mean | SD |
| :-- | --: | --: | --: |
| Strecke_mit | 20 | 2556.00 | 96.38 |
| Strecke_ohne | 20 | 2481.00 | 86.14 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilt?</b> Shapiro-Wilk für die Differenzen <i>p</i> = .131 ➜ ja, der t-Test passt.</p>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> ≤ .001 ➜ die Differenz ist signifikant.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung:</b> Mit Musik liefen die Personen im Mittel 75 m weiter.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Cohen's <i>d</i>:</b> 1.29 ➜ großer Effekt. Bei verbundenen Stichproben bezieht JASP <i>d</i> auf die Streuung der Differenzen.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Teilnehmenden liefen mit Musik (<i>M</i> = 2556 m, <i>SD</i> = 96.38) weiter als ohne Musik (<i>M</i> = 2481 m, <i>SD</i> = 86.14), <i>t</i>(19) = 5.75, <i>p</i> ≤ .001, <i>d</i> = 1.29.
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Was tust du, wenn eine Voraussetzung verletzt ist?</b></summary>
 
<!-- data-type="none" -->
| Voraussetzung | Prüfung in JASP | Bei Verletzung |
| :-- | :-- | :-- |
| Differenzen normalverteilt | Shapiro-Wilk, Q-Q-Plot | [Wilcoxon-Test](#wilcoxon-test) |
| Abhängige Paare | Studiendesign | [t-Test für unabhängige Stichproben](#t-test-für-unabhängige-stichproben) |
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Döring & Bortz (2016); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### Wilcoxon-Test
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Wilcoxon-Test ist die nichtparametrische Alternative zum t-Test für verbundene Stichproben. Er bringt die Differenzen der Personen in eine Rangfolge.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **zwei Messungen derselben Personen**? |
| 📏 **Daten** | AV ordinal oder metrisch, aber Differenzen nicht normalverteilt |
| 👥 **Stichprobe** | **dieselben** Personen unter beiden Bedingungen |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, Differenzen annähernd symmetrisch verteilt |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilt?</b> Shapiro-Wilk für die Differenzen <i>p</i> = .001 ➜ <b>nein</b>. Die meisten Personen sind mit Musik nur wenig motivierter, einige wenige aber deutlich. ➜ Wilcoxon-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation mit und ohne Musik unterscheidet sich nicht.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Motivation mit und ohne Musik unterscheidet sich.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_messwiederholung.csv`)
> 1. T-Tests ➜ Classical ➜ Paired Samples T-Test
> 2. *Motivation_mit* und *Motivation_ohne* als Paar in „Variable Pairs“ ziehen.
> 3. Unter „Assumption Checks“ **Normality** anhaken, um die Differenzen zu prüfen.
> 4. Unter „Tests“ **Wilcoxon signed-rank** anhaken und **Student** abwählen.
> 5. **Effect size** (rank-biserial) und **Descriptives** anhaken.
 
JASP VIDEO EINFÜGEN


<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Paired Samples T-Test**
 
<!-- data-type="none" -->
| Measure 1 | Measure 2 | Test | W | z | p | Rank-Biserial Correlation |
| :-- | :-- | :-- | --: | --: | --: | --: |
| Motivation mit Musik | Motivation ohne Musik | Wilcoxon | 185.50 | 3.70 | ≤ .001 | .95 |
 
**Descriptives**
 
<!-- data-type="none" -->
| | N | Median |
| :-- | --: | --: |
| Motivation_mit | 20 | 3.75 |
| Motivation_ohne | 20 | 3.13 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> = .001 ➜ signifikant.</p>
<p style="margin: 0.5rem 0 0 0;"><b>W:</b> 185.5 ist die Summe der Ränge der positiven Differenzen (mit − ohne). Fast alle Personen waren mit Musik motivierter.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Bindungen:</b> Eine Person hatte in beiden Bedingungen denselben Wert (Differenz 0). Sie geht nicht in den Test ein, ausgewertet werden 19 Paare.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Rank-biserial:</b> .95 ➜ großer Effekt (ab .1 klein, ab .3 mittel, ab .5 groß).</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Mit Musik berichteten die Teilnehmenden eine höhere Laufmotivation (<i>Mdn</i> = 3.75) als ohne Musik (<i>Mdn</i> = 3.13), <i>W</i> = 185.5, <i>z</i> = 3.70, <i>p</i> ≤ .001, <i>r</i><sub>rb</sub> = .95.
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Mehr als zwei unabhängige Gruppen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Bei mehr als zwei Gruppen könnte man mehrere t-Tests rechnen. Jeder zusätzliche Test erhöht aber das Risiko für einen α-Fehler (<b>α-Fehler-Kumulierung</b>). Deshalb prüft man zuerst alle Gruppen gemeinsam (<b>Omnibustest</b>) und erst danach mit <b>Post-hoc-Tests</b>, welche Gruppen sich unterscheiden.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Studiendesign: Erweiterung von ausdauer_musik</b> 🏃🏾‍♀️<br>
Zu den 20 Personen aus <code>ausdauer_musik.csv</code> kommt eine dritte Gruppe mit 10 <b>neuen</b> Personen, die mit <b>schneller Musik</b> laufen. Es gibt also drei Gruppen: ohne Musik, mit Musik und schnelle Musik.
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Aufgabe**
> 1. Kopiere die CSV-Daten und speichere sie als `ausdauer_musik_drei_gruppen.csv`.
> 2. Öffne die Datei in JASP. *Gruppe* auf *Nominal*, *Strecke* und *Motivation* auf *Scale* stellen.
 
<details>
<summary><b>👉 Klicke hier, um die CSV-Daten zum Kopieren zu sehen.</b></summary>
 
``` text
Person,Gruppe,Strecke,Motivation
1,ohne Musik,2350,1.75
2,ohne Musik,2480,3.5
3,ohne Musik,2410,3.25
4,ohne Musik,2600,4.25
5,ohne Musik,2290,4.0
6,ohne Musik,2520,3.0
7,ohne Musik,2450,3.75
8,ohne Musik,2380,2.5
9,ohne Musik,2550,2.0
10,ohne Musik,2470,2.25
11,mit Musik,2500,3.75
12,mit Musik,2620,2.5
13,mit Musik,2480,3.0
14,mit Musik,2710,4.75
15,mit Musik,2440,3.75
16,mit Musik,2590,4.0
17,mit Musik,2650,4.25
18,mit Musik,2530,4.0
19,mit Musik,2760,3.0
20,mit Musik,2560,3.5
21,schnelle Musik,2620,4.75
22,schnelle Musik,2700,5.0
23,schnelle Musik,2580,4.5
24,schnelle Musik,2750,5.0
25,schnelle Musik,2660,4.75
26,schnelle Musik,2610,3.25
27,schnelle Musik,2690,5.0
28,schnelle Musik,2720,4.75
29,schnelle Musik,2640,4.5
30,schnelle Musik,2670,5.0
```
 
Die Personen 1–20 stammen aus <code>ausdauer_musik.csv</code>, die Personen 21–30 sind neu.
 
</details>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [Einfaktorielle ANOVA](#einfaktorielle-anova) · [Kruskal-Wallis-Test](#kruskal-wallis-test)
 
---
 
#### Einfaktorielle ANOVA
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Varianzanalyse (ANOVA) vergleicht die Streuung <b>zwischen</b> den Gruppen mit der Streuung <b>innerhalb</b> der Gruppen. Das ist wieder die Idee von Signal und Rauschen, nur für mehr als zwei Gruppen. Die Prüfgröße heißt <i>F</i>.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **mehr als zwei Gruppen** im Mittelwert? |
| 📏 **Daten** | AV metrisch, Gruppenvariable nominal mit 3 oder mehr Stufen |
| 👥 **Stichprobe** | **verschiedene** Personen in den Gruppen |
| ✅ **Voraussetzungen** | Normalverteilung in jeder Gruppe, ähnliche Streuung |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Alle drei Gruppen laufen im Mittel gleich weit (μ<sub>ohne</sub> = μ<sub>mit</sub> = μ<sub>schnell</sub>).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Mindestens zwei Gruppen unterscheiden sich in der mittleren Strecke.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_drei_gruppen.csv`)
> 1. ANOVA ➜ Classical ➜ ANOVA
> 2. *Strecke* in „Dependent Variable“, *Gruppe* in „Fixed Factors“ ziehen.
> 3. Unter „Display“ **Descriptive statistics** und **Estimates of effect size** (η²) anhaken.
> 4. Unter „Assumption Checks“ **Homogeneity tests** und **Q-Q plot of residuals** anhaken.
> 5. Unter „Post Hoc Tests“ *Gruppe* ins rechte Feld ziehen und **Tukey** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**ANOVA – Strecke**
 
<!-- data-type="none" -->
| Cases | Sum of Squares | df | Mean Square | F | p | η² |
| :-- | --: | --: | --: | --: | --: | --: |
| Gruppe | 233840.00 | 2 | 116920.00 | 15.75 | ≤ .001 | .54 |
| Residuals | 200480.00 | 27 | 7425.19 | | | |
 
**Post Hoc Comparisons – Gruppe (Tukey)**
 
<!-- data-type="none" -->
| | | Mean Difference | SE | t | p<sub>tukey</sub> |
| :-- | :-- | --: | --: | --: | --: |
| ohne Musik | mit Musik | −134.00 | 38.54 | −3.48 | .005 |
| ohne Musik | schnelle Musik | −214.00 | 38.54 | −5.55 | ≤ .001 |
| mit Musik | schnelle Musik | −80.00 | 38.54 | −2.08 | .114 |
 
**Descriptives – Strecke**
 
<!-- data-type="none" -->
| Gruppe | N | Mean | SD |
| :-- | --: | --: | --: |
| ohne Musik | 10 | 2450.00 | 94.75 |
| mit Musik | 10 | 2584.00 | 102.55 |
| schnelle Musik | 10 | 2664.00 | 52.75 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilt?</b> Shapiro-Wilk in allen drei Gruppen <i>p</i> ≥ .90 ➜ ja. Levene <i>p</i> = .156 ➜ ähnliche Streuung.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Omnibustest:</b> <i>F</i>(2, 27) = 15.75, <i>p</i> ≤ .001 ➜ mindestens zwei Gruppen unterscheiden sich, aber noch nicht, <i>welche</i>.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Post-hoc-Tests:</b> Ohne Musik wird kürzer gelaufen als mit Musik und mit schneller Musik. Zwischen Musik und schneller Musik gibt es keinen signifikanten Unterschied (<i>p</i> = .114).</p>
<p style="margin: 0.5rem 0 0 0;"><b>η²:</b> .54 ➜ 54 % der Streuung der Strecken lassen sich durch die Gruppe erklären, großer Effekt (ab .01 klein, ab .06 mittel, ab .14 groß).</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Strecke unterschied sich zwischen den drei Gruppen, <i>F</i>(2, 27) = 15.75, <i>p</i> ≤ .001, η² = .54. Tukey-Post-hoc-Tests zeigten, dass ohne Musik (<i>M</i> = 2450 m, <i>SD</i> = 94.75) kürzere Strecken gelaufen wurden als mit Musik (<i>M</i> = 2584 m, <i>SD</i> = 102.55; <i>p</i> = .005) und mit schneller Musik (<i>M</i> = 2664 m, <i>SD</i> = 52.75; <i>p</i> ≤ .001). Musik und schnelle Musik unterschieden sich nicht signifikant (<i>p</i> = .114).
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Was tust du, wenn eine Voraussetzung verletzt ist?</b></summary>
 
<!-- data-type="none" -->
| Voraussetzung | Prüfung in JASP | Bei Verletzung |
| :-- | :-- | :-- |
| Normalverteilung | Shapiro-Wilk je Gruppe, Q-Q-Plot | [Kruskal-Wallis-Test](#kruskal-wallis-test) |
| Gleiche Streuung | Levene-Test | unter „Assumption Checks“ ➜ „Homogeneity corrections“ **Welch** anhaken |
| Unabhängigkeit | Studiendesign | [ANOVA mit Messwiederholung](#anova-mit-messwiederholung) |
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### Kruskal-Wallis-Test
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Kruskal-Wallis-Test ist die nichtparametrische Alternative zur einfaktoriellen ANOVA. Er vergleicht die mittleren Rangplätze von mehr als zwei Gruppen.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **mehr als zwei Gruppen** in der zentralen Tendenz? |
| 📏 **Daten** | AV ordinal oder metrisch, aber nicht normalverteilt |
| 👥 **Stichprobe** | **verschiedene** Personen in den Gruppen |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, ähnlich geformte Verteilungen |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilt?</b> In der Gruppe mit schneller Musik <b>nein</b> (Shapiro-Wilk <i>p</i> ≤ .001). Viele Personen kreuzen dort fast überall „trifft voll zu“ an. Die Werte stoßen an das obere Skalenende (<b>Deckeneffekt</b>). ➜ Kruskal-Wallis-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation ist in allen drei Gruppen gleich verteilt.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Mindestens eine Gruppe unterscheidet sich.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_drei_gruppen.csv`)
> 1. ANOVA ➜ Classical ➜ ANOVA
> 2. *Motivation* in „Dependent Variable“, *Gruppe* in „Fixed Factors“ ziehen.
> 3. Den Bereich „Nonparametrics“ öffnen und *Gruppe* ins rechte Feld ziehen.
> 4. Im selben Bereich **Dunn's post hoc tests** anhaken.
> 5. Die Mediane je Gruppe bekommst du über Descriptives ➜ Descriptive Statistics (*Gruppe* in „Split“).
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Kruskal-Wallis Test**
 
<!-- data-type="none" -->
| Factor | Statistic | df | p |
| :-- | --: | --: | --: |
| Gruppe | 15.54 | 2 | ≤ .001 |
 
**Dunn's Post Hoc Comparisons – Gruppe**
 
<!-- data-type="none" -->
| Comparison | p<sub>bonf</sub> |
| :-- | --: |
| ohne Musik – mit Musik | .692 |
| ohne Musik – schnelle Musik | ≤ .001 |
| mit Musik – schnelle Musik | .024 |
 
**Descriptives – Motivation**
 
<!-- data-type="none" -->
| Gruppe | N | Median |
| :-- | --: | --: |
| ohne Musik | 10 | 3.13 |
| mit Musik | 10 | 3.75 |
| schnelle Musik | 10 | 4.75 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Omnibustest:</b> <i>H</i>(2) = 15.54, <i>p</i> ≤ .001 ➜ mindestens eine Gruppe unterscheidet sich.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Post-hoc-Tests:</b> Schnelle Musik unterscheidet sich von beiden anderen Gruppen. Ohne Musik und mit Musik unterscheiden sich nicht (<i>p</i><sub>bonf</sub> = .692), passend zum Mann-Whitney-U-Test in A.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke ε²:</b> JASP gibt sie nicht aus. Berechnung von Hand: ε² = <i>H</i> · (<i>N</i> + 1) / (<i>N</i>² − 1) = 15.54 · 31 / 899 = .54 ➜ großer Effekt (ab .01 klein, ab .08 mittel, ab .26 groß).</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Laufmotivation unterschied sich zwischen den Gruppen, <i>H</i>(2) = 15.54, <i>p</i> ≤ .001, ε² = .54. Dunn-Post-hoc-Tests (Bonferroni-korrigiert) zeigten eine höhere Motivation mit schneller Musik (<i>Mdn</i> = 4.75) als ohne Musik (<i>Mdn</i> = 3.13; <i>p</i> ≤ .001) und mit Musik (<i>Mdn</i> = 3.75; <i>p</i> = .024). Ohne und mit Musik unterschieden sich nicht (<i>p</i> = .692).
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017); Tomczak & Tomczak (2014); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Mehr als zwei abhängige Messungen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier werden <b>dieselben</b> Personen unter drei Bedingungen gemessen. Wie bei C gilt: erst der Omnibustest, dann die Post-hoc-Tests.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Studiendesign</b> 🏃🏾‍♀️<br>
Wir nutzen wieder <code>ausdauer_musik_messwiederholung.csv</code> aus <a href="#zwei-abhängige-messungen">B</a>, jetzt mit allen drei Bedingungen: <b>ohne Musik</b>, <b>mit Musik</b> und <b>mit schneller Musik</b>.
</div>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [ANOVA mit Messwiederholung](#anova-mit-messwiederholung) · [Friedman-Test](#friedman-test)
 
---
 
#### ANOVA mit Messwiederholung
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die ANOVA mit Messwiederholung erweitert den t-Test für verbundene Stichproben auf mehr als zwei Messungen. Neu ist die Voraussetzung <b>Sphärizität</b>: Die Differenzen zwischen allen Paaren von Bedingungen sollen ähnlich stark streuen.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **mehr als zwei Messungen derselben Personen** im Mittelwert? |
| 📏 **Daten** | AV metrisch, mindestens drei Messungen pro Person |
| 👥 **Stichprobe** | **dieselben** Personen unter allen Bedingungen |
| ✅ **Voraussetzungen** | Normalverteilung, Sphärizität |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die mittlere Strecke ist unter allen drei Bedingungen gleich.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Mindestens zwei Bedingungen unterscheiden sich in der mittleren Strecke.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_messwiederholung.csv`)
> 1. ANOVA ➜ Classical ➜ Repeated Measures ANOVA
> 2. Unter „Repeated Measures Factors“ den Faktor *Musik* mit den Stufen *ohne*, *mit*, *schnell* anlegen.
> 3. *Strecke_ohne*, *Strecke_mit* und *Strecke_schnell* den passenden Stufen in „Repeated Measures Cells“ zuordnen.
> 4. Unter „Display“ **Descriptive statistics** und **Estimates of effect size** (η²p) anhaken.
> 5. Unter „Assumption Checks“ **Sphericity tests** und bei „Sphericity corrections“ **Greenhouse-Geisser** anhaken.
> 6. Unter „Post Hoc Tests“ *Musik* ins rechte Feld ziehen und **Bonferroni** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Test of Sphericity**
 
<!-- data-type="none" -->
| | Mauchly's W | p | Greenhouse-Geisser ε |
| :-- | --: | --: | --: |
| Musik | 0.69 | .035 | 0.76 |
 
**Within Subjects Effects**
 
<!-- data-type="none" -->
| Cases | Sphericity Correction | Sum of Squares | df | Mean Square | F | p | η²p |
| :-- | :-- | --: | --: | --: | --: | --: | --: |
| Musik | None | 118813.33 | 2 | 59406.67 | 34.74 | ≤ .001 | .65 |
| | Greenhouse-Geisser | 118813.33 | 1.53 | 77843.06 | 34.74 | ≤ .001 | .65 |
| Residuals | None | 64986.67 | 38 | 1710.18 | | | |
| | Greenhouse-Geisser | 64986.67 | 29.00 | 2240.90 | | | |
 
**Post Hoc Comparisons – Musik (Bonferroni)**
 
<!-- data-type="none" -->
| | | t | p<sub>bonf</sub> |
| :-- | :-- | --: | --: |
| ohne | mit | −5.75 | ≤ .001 |
| ohne | schnell | −6.65 | ≤ .001 |
| mit | schnell | −3.29 | .012 |
 
**Descriptives**
 
<!-- data-type="none" -->
| Musik | N | Mean | SD |
| :-- | --: | --: | --: |
| ohne | 20 | 2481.00 | 86.14 |
| mit | 20 | 2556.00 | 96.38 |
| schnell | 20 | 2587.00 | 95.26 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Sphärizität zuerst:</b> Mauchly-Test <i>p</i> = .035 ➜ signifikant, die Sphärizität ist <b>verletzt</b>. Du liest deshalb die Zeile <b>Greenhouse-Geisser</b>. Sie korrigiert die Freiheitsgrade nach unten (2 · 0.76 = 1.53 und 38 · 0.76 = 29.00).</p>
<p style="margin: 0.5rem 0 0 0;"><b>Omnibustest:</b> <i>F</i>(1.53, 29.00) = 34.74, <i>p</i> ≤ .001 ➜ mindestens zwei Bedingungen unterscheiden sich.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Post-hoc-Tests:</b> Alle drei Paarvergleiche sind nach Bonferroni-Korrektur signifikant.</p>
<p style="margin: 0.5rem 0 0 0;"><b>η²p:</b> .65 ➜ großer Effekt (ab .01 klein, ab .06 mittel, ab .14 groß).</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Da die Sphärizitätsannahme verletzt war (Mauchly <i>W</i> = 0.69, <i>p</i> = .035), wurden die Freiheitsgrade nach Greenhouse-Geisser korrigiert (ε = 0.76). Die Strecke unterschied sich zwischen den Bedingungen, <i>F</i>(1.53, 29.00) = 34.74, <i>p</i> ≤ .001, η²<sub>p</sub> = .65. Bonferroni-korrigierte Vergleiche zeigten, dass ohne Musik (<i>M</i> = 2481 m, <i>SD</i> = 86.14) kürzere Strecken gelaufen wurden als mit Musik (<i>M</i> = 2556 m, <i>SD</i> = 96.38; <i>p</i> ≤ .001) und mit schneller Musik (<i>M</i> = 2587 m, <i>SD</i> = 95.26; <i>p</i> ≤ .001). Mit schneller Musik wurde zudem weiter gelaufen als mit Musik (<i>p</i> = .012).
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Was tust du, wenn eine Voraussetzung verletzt ist?</b></summary>
 
<!-- data-type="none" -->
| Voraussetzung | Prüfung in JASP | Bei Verletzung |
| :-- | :-- | :-- |
| Sphärizität | Mauchly-Test | Greenhouse-Geisser-Korrektur |
| Normalverteilung | Q-Q-Plot der Residuen | [Friedman-Test](#friedman-test) |
| Abhängige Messungen | Studiendesign | [Einfaktorielle ANOVA](#einfaktorielle-anova) |
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### Friedman-Test
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Friedman-Test ist die nichtparametrische Alternative zur ANOVA mit Messwiederholung. Für jede Person werden die Bedingungen in eine Rangfolge gebracht (1 = niedrigster Wert).
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **mehr als zwei Messungen derselben Personen**? |
| 📏 **Daten** | AV ordinal oder metrisch, aber nicht normalverteilt |
| 👥 **Stichprobe** | **dieselben** Personen unter allen Bedingungen |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, vollständige Daten für jede Person |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilt?</b> Nein, die Differenzen der Motivation sind schief verteilt (siehe <a href="#wilcoxon-test">Wilcoxon-Test</a>). ➜ Friedman-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation unterscheidet sich unter den drei Bedingungen nicht.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Mindestens eine Bedingung unterscheidet sich.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_messwiederholung.csv`)
> 1. ANOVA ➜ Classical ➜ Repeated Measures ANOVA
> 2. Faktor *Musik* mit den Stufen *ohne*, *mit*, *schnell* anlegen und *Motivation_ohne*, *Motivation_mit*, *Motivation_schnell* zuordnen.
> 3. Den Bereich „Nonparametrics“ öffnen und *Musik* ins rechte Feld ziehen.
> 4. Im selben Bereich **Conover's post hoc tests** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Friedman Test**
 
<!-- data-type="none" -->
| Factor | χ² | df | p | Kendall's W |
| :-- | --: | --: | --: | --: |
| Musik | 32.65 | 2 | ≤ .001 | .82 |
 
**Conover's Post Hoc Comparisons – Musik**
 
<!-- data-type="none" -->
| Comparison | p<sub>bonf</sub> |
| :-- | --: |
| ohne – mit | ≤ .001 |
| ohne – schnell | ≤ .001 |
| mit – schnell | ≤ .001 |
 
**Mediane und mittlere Ränge**
 
<!-- data-type="none" -->
| Musik | N | Median | mittlerer Rang |
| :-- | --: | --: | --: |
| ohne | 20 | 3.13 | 1.13 |
| mit | 20 | 3.75 | 2.05 |
| schnell | 20 | 3.75 | 2.83 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe. Die Mediane bekommst du über Descriptives, die mittleren Ränge zeigt JASP nicht direkt an.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Omnibustest:</b> χ²(2) = 32.65, <i>p</i> ≤ .001 ➜ mindestens eine Bedingung unterscheidet sich.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Mittlere Ränge:</b> ohne 1.13, mit 2.05, schnell 2.83 ➜ bei fast allen Personen steigt die Motivation von ohne über mit zu schneller Musik.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Mediane:</b> Mit und schneller Musik ist der Median gleich (3.75). Trotzdem unterscheiden sich die Bedingungen signifikant, weil der Friedman-Test die Rangfolge <b>innerhalb jeder Person</b> vergleicht.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Kendall's <i>W</i>:</b> .82 ➜ großer Effekt (ab .1 klein, ab .3 mittel, ab .5 groß).</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Laufmotivation unterschied sich zwischen den drei Bedingungen, χ²(2) = 32.65, <i>p</i> ≤ .001, <i>W</i> = .82. Conover-Post-hoc-Tests (Bonferroni-korrigiert) zeigten, dass die Motivation von ohne Musik (<i>Mdn</i> = 3.13) über mit Musik (<i>Mdn</i> = 3.75) zu schneller Musik (<i>Mdn</i> = 3.75) jeweils signifikant anstieg (alle <i>p</i> ≤ .001).
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
## Zusammenhänge
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Zusammenhangshypothesen fragen nicht, ob sich Gruppen unterscheiden, sondern ob zwei Variablen <b>gemeinsam variieren</b>: Laufen Personen, die motivierter sind, auch weiter? Dafür brauchen wir keine Gruppen, sondern zwei Messwerte pro Person.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Frage | normalverteilt ➜ **parametrisch** | nicht normalverteilt oder ordinal ➜ **nichtparametrisch** |
| :-- | :-- | :-- |
| Wie stark hängen 2 Variablen zusammen? | [Pearson-Korrelation](#pearson-korrelation) (*r*) | [Spearman-Rangkorrelation](#spearman-rangkorrelation) (ρ) |
| Wie gut sagt eine Variable eine andere vorher? | [Lineare Regression](#lineare-regression) | – |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Zusammenhang von Motivation und Strecke</b> 🏃🏾‍♀️<br>
Wir nutzen wieder <code>ausdauer_musik.csv</code> aus <a href="#zwei-unabhängige-gruppen">A</a>, und zwar alle 20 Personen zusammen. Für jede Person gibt es eine <b>Motivation</b> und eine <b>Strecke</b>.
</div>
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Eine Korrelation sagt nichts über Ursache und Wirkung. Auch wenn motiviertere Personen weiter laufen, kann es umgekehrt sein (wer gut läuft, ist motivierter), oder eine dritte Variable (z. B. Musik oder Trainingszustand) beeinflusst beide.
</div>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [Pearson-Korrelation](#pearson-korrelation) · [Spearman-Rangkorrelation](#spearman-rangkorrelation) · [Lineare Regression](#lineare-regression)
 
---
 
### Pearson-Korrelation
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Pearson-Korrelation <i>r</i> beschreibt, wie stark zwei metrische Variablen <b>linear</b> zusammenhängen. Sie liegt zwischen −1 (perfekt negativ) und +1 (perfekt positiv), 0 bedeutet kein linearer Zusammenhang.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Hängen **zwei Variablen** linear zusammen? |
| 📏 **Daten** | beide Variablen metrisch |
| 👥 **Stichprobe** | zwei Messwerte pro Person |
| ✅ **Voraussetzungen** | beide Variablen annähernd normalverteilt, linearer Zusammenhang, keine starken Ausreißer |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Motivation und Strecke</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilt?</b> Shapiro-Wilk Strecke <i>p</i> ≥ .99, Motivation <i>p</i> = .564 ➜ ja. Im Streudiagramm ist kein gebogener Verlauf zu sehen ➜ Pearson-Korrelation.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Motivation und Strecke hängen nicht zusammen (ρ = 0).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Motivation und Strecke hängen zusammen (ρ ≠ 0).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. Regression ➜ Classical ➜ Correlation
> 2. *Motivation* und *Strecke* in das Feld „Variables“ ziehen.
> 3. Unter „Sample Correlation Coefficient“ **Pearson's r** anhaken.
> 4. **Report significance** und **Confidence intervals** anhaken.
> 5. Unter „Plots“ **Scatter plots** anhaken.
> 6. Unter „Assumption Checks“ die Prüfung auf Normalverteilung (Shapiro) anhaken.
 
<!--
data-type="scatterplot"
data-title="Streudiagramm: Motivation und Strecke (n = 20)"
data-xlabel="Motivation (1–5)"
data-ylabel="Strecke (m)"
-->
| Motivation | Strecke |
| --- | --- |
| 1.75 | 2350 |
| 3.5 | 2480 |
| 3.25 | 2410 |
| 4.25 | 2600 |
| 4 | 2290 |
| 3 | 2520 |
| 3.75 | 2450 |
| 2.5 | 2380 |
| 2 | 2550 |
| 2.25 | 2470 |
| 3.75 | 2500 |
| 2.5 | 2620 |
| 3 | 2480 |
| 4.75 | 2710 |
| 3.75 | 2440 |
| 4 | 2590 |
| 4.25 | 2650 |
| 4 | 2530 |
| 3 | 2760 |
| 3.5 | 2560 |
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Pearson's Correlations**
 
<!-- data-type="none" -->
| Variable | | Motivation | Strecke |
| :-- | :-- | --: | --: |
| Motivation | Pearson's r | — | |
| | p-value | — | |
| Strecke | Pearson's r | .30 | — |
| | p-value | .201 | — |
| | 95% CI | [−.17, .65] | — |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung und Stärke:</b> <i>r</i> = .30 ➜ positiver Zusammenhang mittlerer Stärke (ab .1 klein, ab .3 mittel, ab .5 groß). Wer motivierter ist, läuft tendenziell weiter.</p>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> .201 ≥ .05 ➜ <b>nicht signifikant</b>. Das Konfidenzintervall [−.17, .65] schließt die 0 ein.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Erklärte Varianz:</b> <i>r</i>² = .09 ➜ rund 9 % der Unterschiede in der Strecke hängen mit der Motivation zusammen.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Zwischen Laufmotivation und gelaufener Strecke bestand ein positiver, aber nicht signifikanter Zusammenhang, <i>r</i>(18) = .30, <i>p</i> = .201, 95 %-KI [−.17, .65].
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Vertiefung: Die Gruppe als Drittvariable</b></summary>
 
Rechnet man die Korrelation getrennt in jeder Gruppe, ist sie fast null (ohne Musik <i>r</i> = .10, mit Musik <i>r</i> = .09). Der Zusammenhang über alle 20 Personen entsteht vor allem dadurch, dass die Gruppe mit Musik <b>sowohl</b> motivierter war <b>als auch</b> weiter lief. Die Musik wirkt hier als <b>Drittvariable</b>. Deshalb lohnt sich immer ein Blick ins Streudiagramm, z. B. mit unterschiedlichen Farben für die Gruppen.
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Spearman-Rangkorrelation
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Spearman-Rangkorrelation ρ (rho) ist die nichtparametrische Alternative zur Pearson-Korrelation. Sie berechnet die Korrelation nicht mit den Messwerten, sondern mit deren <b>Rangplätzen</b>, und erfasst damit jeden gleichgerichteten (monotonen) Zusammenhang.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Hängen **zwei Variablen** monoton zusammen? |
| 📏 **Daten** | mindestens eine Variable ordinal oder nicht normalverteilt |
| 👥 **Stichprobe** | zwei Messwerte pro Person |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, monotoner Zusammenhang |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Motivation und Strecke</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Wann hier sinnvoll?</b> Wenn man die Motivation als Likert-Mittelwert vorsichtig als <b>ordinal</b> behandelt, ist Spearman die passende Wahl.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Motivation und Strecke hängen nicht zusammen (ρ = 0).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Motivation und Strecke hängen zusammen (ρ ≠ 0).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. Regression ➜ Classical ➜ Correlation
> 2. *Motivation* und *Strecke* in das Feld „Variables“ ziehen.
> 3. **Spearman's rho** anhaken und **Pearson's r** abwählen.
> 4. **Report significance** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Spearman's Correlations**
 
<!-- data-type="none" -->
| Variable | | Motivation | Strecke |
| :-- | :-- | --: | --: |
| Motivation | Spearman's rho | — | |
| | p-value | — | |
| Strecke | Spearman's rho | .32 | — |
| | p-value | .166 | — |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung und Stärke:</b> ρ = .32 ➜ positiver Zusammenhang mittlerer Stärke (Einordnung wie bei <i>r</i>).</p>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> .166 ≥ .05 ➜ nicht signifikant.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Vergleich:</b> Pearson (<i>r</i> = .30) und Spearman (ρ = .32) kommen zum selben Ergebnis. Das ist typisch, wenn die Voraussetzungen für Pearson erfüllt sind.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Zwischen Laufmotivation und gelaufener Strecke bestand kein signifikanter Zusammenhang, ρ(18) = .32, <i>p</i> = .166.
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Lineare Regression
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Korrelation sagt, <b>wie stark</b> zwei Variablen zusammenhängen. Die lineare Regression geht einen Schritt weiter: Sie legt eine Gerade durch die Punktewolke und sagt damit vorher, <b>welchen Wert</b> die AV bei einem bestimmten Wert der UV vermutlich hat.
</div>
 
<div style="height: 15px;"></div>
 
$$
\text{Strecke} = b_0 + b_1 \cdot \text{Motivation}
$$
 
<!-- data-type="none" -->
| Begriff | Bedeutung |
| :-- | :-- |
| *b*<sub>0</sub> (Intercept) | vorhergesagte Strecke bei Motivation = 0 (oft nicht sinnvoll interpretierbar) |
| *b*<sub>1</sub> (Steigung) | um so viele Meter steigt die vorhergesagte Strecke pro Skalenpunkt Motivation |
| β (standardisiert) | Steigung in Standardabweichungen, bei einer UV gleich <i>r</i> |
| *R*² | Anteil der Streuung der AV, der durch die UV erklärt wird |
 
<div style="height: 10px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Lässt sich eine **AV durch eine (oder mehrere) UV vorhersagen**? |
| 📏 **Daten** | AV metrisch, UV metrisch (oder zweistufig) |
| 👥 **Stichprobe** | Messwerte aller Variablen pro Person |
| ✅ **Voraussetzungen** | linearer Zusammenhang, normalverteilte Residuen, gleichmäßige Streuung der Residuen |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Sagt die Motivation die Strecke vorher?</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation sagt die Strecke nicht vorher (<i>b</i><sub>1</sub> = 0).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Motivation sagt die Strecke vorher (<i>b</i><sub>1</sub> ≠ 0).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. Regression ➜ Classical ➜ Linear Regression
> 2. *Strecke* in „Dependent Variable“, *Motivation* in „Covariates“ ziehen.
> 3. Unter „Statistics“ **Estimates**, **Confidence intervals** und **Model fit** anhaken.
> 4. Unter „Plots“ **Residuals vs. predicted** und **Q-Q plot standardized residuals** anhaken, um die Voraussetzungen zu prüfen.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Model Summary – Strecke**
 
<!-- data-type="none" -->
| Model | R | R² | Adjusted R² | RMSE |
| :-- | --: | --: | --: | --: |
| M₁ | .30 | .09 | .04 | 115.84 |
 
**ANOVA**
 
<!-- data-type="none" -->
| Model | | Sum of Squares | df | Mean Square | F | p |
| :-- | :-- | --: | --: | --: | --: | --: |
| M₁ | Regression | 23683.01 | 1 | 23683.01 | 1.77 | .201 |
| | Residual | 241536.99 | 18 | 13418.72 | | |
 
**Coefficients**
 
<!-- data-type="none" -->
| Model | | Unstandardized | Standard Error | Standardized | t | p |
| :-- | :-- | --: | --: | --: | --: | --: |
| M₁ | (Intercept) | 2373.35 | 111.19 | | 21.35 | ≤ .001 |
| | Motivation | 43.04 | 32.40 | .30 | 1.33 | .201 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Voraussetzungen:</b> Die Residuen sind normalverteilt (Shapiro-Wilk <i>p</i> = .823), im Residuenplot ist kein Muster zu sehen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Gleichung:</b> Strecke = 2373 + 43 · Motivation ➜ pro Skalenpunkt mehr Motivation werden 43 m mehr vorhergesagt.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Modell:</b> <i>R</i>² = .09, <i>F</i>(1, 18) = 1.77, <i>p</i> = .201 ➜ die Motivation sagt die Strecke <b>nicht signifikant</b> vorher.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Vergleich:</b> Bei nur einer UV entspricht β = .30 genau der Pearson-Korrelation, und der <i>p</i>-Wert ist derselbe.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Laufmotivation sagte die gelaufene Strecke nicht signifikant vorher, <i>b</i> = 43.04, <i>SE</i> = 32.40, β = .30, <i>t</i>(18) = 1.33, <i>p</i> = .201. Das Modell erklärte 9 % der Varianz der Strecke, <i>R</i>² = .09, <i>F</i>(1, 18) = 1.77, <i>p</i> = .201.
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Ausblick: multiple Regression</b></summary>
 
Die Regression kann auch <b>mehrere</b> UV gleichzeitig aufnehmen, z. B. Motivation und Gruppe (ohne / mit Musik). Dann zeigt jedes <i>b</i>, welchen Beitrag eine UV leistet, wenn die anderen konstant gehalten werden. In JASP ziehst du dafür weitere Variablen in „Covariates“ (metrisch) oder „Factors“ (nominal).
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
## Check-Up
 
Beantworte die Fragen. Bei einigen Fragen hilft dir ein Hinweis, und nach dem Beantworten bekommst du eine kurze Erklärung.
 
<div style="height: 15px;"></div>
 
**Frage 1:** 40 verschiedene Personen laufen 12 Minuten, 20 mit und 20 ohne Musik. Die Strecken sind in beiden Gruppen normalverteilt. Welcher Test passt?
 
- [(X)] t-Test für unabhängige Stichproben
- [( )] t-Test für verbundene Stichproben
- [( )] Wilcoxon-Test
- [( )] Pearson-Korrelation
[[?]] Dieselben oder verschiedene Personen?
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Zwei Gruppen aus verschiedenen Personen, metrische und normalverteilte AV ➜ t-Test für unabhängige Stichproben.
 
</details>
 
**Frage 2:** Dieselben 20 Personen geben ohne und mit Musik ihre Motivation an. Der Shapiro-Wilk-Test für die Differenzen ergibt <i>p</i> ≤ .001. Welcher Test passt?
 
- [( )] t-Test für verbundene Stichproben
- [(X)] Wilcoxon-Test
- [( )] Mann-Whitney-U-Test
- [( )] Kruskal-Wallis-Test
[[?]] Abhängige Messungen, Normalverteilung verletzt.
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Zwei abhängige Messungen, die Differenzen sind nicht normalverteilt ➜ Wilcoxon-Test.
 
</details>
 
**Frage 3:** Eine ANOVA ergibt <i>F</i>(2, 27) = 15.75, <i>p</i> ≤ .001. Was weißt du jetzt?
 
- [( )] Alle drei Gruppen unterscheiden sich.
- [(X)] Mindestens zwei Gruppen unterscheiden sich.
- [( )] Die Daten sind normalverteilt.
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Der Omnibustest zeigt nur, dass es irgendwo einen Unterschied gibt. Welche Gruppen sich unterscheiden, zeigen erst die Post-hoc-Tests. Im Beispiel unterschieden sich Musik und schnelle Musik nicht.
 
</details>
 
**Frage 4:** Bei einer ANOVA mit Messwiederholung ist der Mauchly-Test signifikant (<i>p</i> = .035). Welche Zeile liest du?
 
- [( )] die Zeile „None“
- [(X)] die Zeile „Greenhouse-Geisser“
- [( )] gar keine, der Test ist ungültig
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Ein signifikanter Mauchly-Test zeigt, dass die Sphärizität verletzt ist. Die Greenhouse-Geisser-Korrektur passt die Freiheitsgrade an.
 
</details>
 
**Frage 5:** Zwischen Motivation und Strecke ergibt sich <i>r</i> = .30, <i>p</i> = .201. Welche Aussage stimmt?
 
- [( )] Motivation verursacht eine längere Strecke.
- [( )] Es gibt sicher keinen Zusammenhang.
- [(X)] Der Zusammenhang ist mittelstark, aber nicht signifikant.
[[?]] Effektstärke und p-Wert beantworten unterschiedliche Fragen.
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
<i>r</i> = .30 ist ein mittlerer Effekt, aber mit 20 Personen nicht signifikant. Ein nicht signifikantes Ergebnis beweist nicht, dass es keinen Zusammenhang gibt, und eine Korrelation sagt nichts über Ursache und Wirkung.
 
</details>
 
**Frage 6:** In einer Gruppe stoßen fast alle Motivationswerte an das obere Skalenende. Was folgt daraus?
 
- [( )] Die Daten sind besonders gut normalverteilt.
- [(X)] Die Normalverteilung ist vermutlich verletzt, ein nichtparametrischer Test ist sinnvoll.
- [( )] Die Gruppe muss aus der Auswertung entfernt werden.
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Ein Deckeneffekt erzeugt eine schiefe Verteilung. Im Beispiel C war deshalb der Kruskal-Wallis-Test die passende Wahl.
 
</details>
 
---
 
## Zusammenfassung
 
<div style="border: 2px solid #2b6cb0; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Test auswählen</b><br>
Der Entscheidungsbaum fragt nach der Hypothese (Unterschied oder Zusammenhang), dem Studiendesign (Anzahl, unabhängig oder abhängig) und zuletzt nach der Normalverteilung (parametrisch oder nichtparametrisch).
</div>
<div style="border: 2px solid #c05621; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Unterschiede</b><br>
Bei zwei Gruppen bzw. Messungen: t-Tests, Mann-Whitney-U-Test oder Wilcoxon-Test (in JASP unter <i>T-Tests</i>). Bei mehr als zwei: erst der Omnibustest (ANOVA, Kruskal-Wallis, Friedman), dann Post-hoc-Tests (in JASP unter <i>ANOVA</i>).
</div>
<div style="border: 2px solid #805ad5; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Zusammenhänge</b><br>
Pearson (<i>r</i>) oder Spearman (ρ) beschreiben die Stärke eines Zusammenhangs, die lineare Regression sagt eine Variable aus einer anderen vorher (in JASP unter <i>Regression</i>). Korrelation ist keine Kausalität.
</div>
<div style="border: 2px solid #2f855a; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Berichten</b><br>
Zu jedem Ergebnis gehören Kennwerte (<i>M</i> und <i>SD</i> oder <i>Mdn</i>), Prüfgröße mit Freiheitsgraden, <i>p</i>-Wert und Effektstärke, auch wenn das Ergebnis nicht signifikant ist.
</div>
 
---
 
## Ausblick
 
<div style="border-left: 6px solid #4e66bd; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; font-size: 1.05em;">
Unsere Ergebnisse zeigen: Mit Musik laufen Sportstudierende weiter, und schnelle Musik steigert die Motivation. Ob motiviertere Personen auch weiter laufen, bleibt mit 20 Personen offen. Im Forschungskreislauf folgt jetzt der letzte Schritt: die Ergebnisse <b>interpretieren</b> und mit der Theorie und dem Forschungsstand in Beziehung setzen.
</div>
<div style="text-align: center; font-size: 1.2em; font-weight: bold; color: #4e66bd; margin-top: 1.2rem;">
🎵 Hat Musik einen Einfluss auf die Ausdauerleistung? 🏃
</div>
 
---
 
## Literatur
 
Cohen, J. (1988). <i>Statistical power analysis for the behavioral sciences</i> (2nd ed.). Lawrence Erlbaum.
 
Döring, N. & Bortz, J. (2016). <i>Forschungsmethoden und Evaluation in den Sozial- und Humanwissenschaften</i> (5. Aufl.). Springer.
 
Eid, M., Gollwitzer, M. & Schmitt, M. (2017). <i>Statistik und Forschungsmethoden</i> (5. Aufl.). Beltz.
 
JASP Team (2024). <i>JASP</i> (Version 0.19) [Computer software]. https://jasp-stats.org/
 
Tomczak, M. & Tomczak, E. (2014). The need to report effect size estimates revisited. An overview of some recommended measures of effect size. <i>Trends in Sport Sciences, 21</i>(1), 19–25.
 
<<<<<<< HEAD:05_Unterschiede_und_Zusammenhänge_analysieren.md


 <!--
author: Swantje Brandt
email: swantje.brandt@uni-flensburg.de
version: 0.0.2
language: de
narrator: Deutsch Female
 
import:  https://raw.githubusercontent.com/EUF-SpoWis/M1_Einfuehrung_Sportwissenschaft/refs/heads/main/config.md
 
link:   https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css
        https://cdn.jsdelivr.net/gh/EUF-SpoWis/Wissenschaftliches-Arbeiten@main/Lia-Anpassungen/Ausblendungen.css
 
-->
 
# Unterschiede und Zusammenhänge analysieren
 
 
[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenhänge_analysieren.md)
 
| Parameter                | Kursinformationen |
| ------------------------ | ----------------- |
| **Veranstaltung:**       | `Wissenschaftliches Arbeiten` |
| **Semester:**            | `semesterübergreifend` |
| **Hochschule:**          | `Europa-Universität Flensburg` |
| **Inhalte:**             | `Unterschiede und Zusammenhänge analysieren mit JASP` |
| **Link auf GitHub:**     | https://github.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/blob/main/05_Unterschiede_und_Zusammenhänge_analysieren.md |
| **Autoren:**             | Swantje Brandt |
 
> (c) Alle Rechte vorbehalten.
 
---
 
## Inhalt des Kurses
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Im Kurs <i>Daten auswerten</i> hast du gelernt, wie man Daten beschreibt und den passenden Test auswählt. In diesem Kurs führst du die Tests in JASP durch, liest die Ausgabe und berichtest das Ergebnis. Grundlage ist wieder der Datensatz <code>ausdauer\_musik.csv</code> mit den Variablen <b>Strecke</b> und <b>Motivation</b>.
</div>
 
<div style="height: 15px;"></div>
 
- **Entscheidungsbaum**
    - Welcher Test passt zu meiner Fragestellung und meinen Daten?
- **Unterschiede**
  - A: zwei unabhängige Gruppen (inkl. Logik des t-Tests)
   - B: zwei abhängige Messungen
   - C: mehr als zwei unabhängige Gruppen
  - D: mehr als zwei abhängige Messungen
- **Zusammenhänge**
    - Pearson-Korrelation, Spearman-Rangkorrelation, lineare Regression
 
---
 
## Lesehinweise für den Kurs
 
<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 In diesen Boxen stehen Hinweise, um den Ablauf des Kurses besser zu verstehen. Sie tauchen auf, wenn du den Kurs in den Lehrbuchmodus stellst. Klicke dafür oben rechts auf das Sprechblasensymbol.
</div>
<div style="height: 15px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ Gelbe Boxen 🏃🏾‍♀️<br>
In den gelben Boxen findest du das Anwendungsbeispiel zum Einfluss von Musik auf die <b>Ausdauerleistung</b> (Strecke) und die <b>Laufmotivation</b>.
</div>
<div style="height: 15px;"></div>
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem;">
✍️ Lila Boxen zeigen, wie du ein Ergebnis nach APA berichtest.
</div>
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Ausklappbare Bereiche (klicken) </b></summary>
 
Hinter den ausklappbaren Bereichen findest du die Daten zum Kopieren, die JASP-Ausgaben und Vertiefungen.
</details>
 
---
 
## Entscheidungsbaum
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Entscheidungsbaum ist der Wegweiser durch diesen Kurs. Lies ihn von links nach rechts. Die letzte Frage ist immer die nach der <b>Normalverteilung</b>: Sie entscheidet, ob ein parametrischer (grün) oder ein nichtparametrischer Test (orange) passt. Bei Zusammenhängen heißt <b>bivariat</b>, dass genau zwei Variablen betrachtet werden. Ein Klick auf einen Test führt dich zur passenden Seite.
</div>
 
<div style="height: 15px;"></div>
 
<svg viewBox="0 0 1050 574" width="100%" xmlns="http://www.w3.org/2000/svg" font-family="system-ui,-apple-system,Segoe UI,sans-serif" role="img" aria-label="Entscheidungsbaum für statistische Tests">
<rect x="0" y="0" width="1050" height="574" rx="14" fill="#ffffff"/>
<text x="72" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Fragestellung</text>
<text x="212" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Hypothese</text>
<text x="371" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Wie viele?</text>
<text x="539" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Stichprobe</text>
<text x="676" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Normalverteilung</text>
<text x="913" y="30" font-size="12" font-weight="700" fill="#617080" text-anchor="middle" dominant-baseline="middle">Test (anklicken)</text>
<line x1="12" y1="46" x2="1038" y2="46" stroke="#cbd5e1"/>
<path d="M594,90.0 H607.0 V90.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,90.0 632,73.0 720,73.0 732,90.0 720,107.0 632,107.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="90.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,90.0 H765.0 V70 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,90.0 H765.0 V110 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="60" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="100" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#t-test-für-unabhängige-stichproben"><rect x="798" y="54.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="70" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">t-Test für unabhängige Stichproben</text>
</a>
<a href="#mann-whitney-u-test"><rect x="798" y="94.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="110" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Mann-Whitney-U-Test</text>
</a>
<rect x="484" y="75.0" width="110" height="30" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="539.0" y="90.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">unabhängig</text>
<path d="M594,170.0 H607.0 V170.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,170.0 632,153.0 720,153.0 732,170.0 720,187.0 632,187.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="170.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,170.0 H765.0 V150 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,170.0 H765.0 V190 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="140" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="180" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#t-test-für-verbundene-stichproben"><rect x="798" y="134.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="150" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">t-Test für verbundene Stichproben</text>
</a>
<a href="#wilcoxon-test"><rect x="798" y="174.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="190" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Wilcoxon-Test</text>
</a>
<rect x="484" y="155.0" width="110" height="30" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="539.0" y="170.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">abhängig</text>
<path d="M594,262.0 H607.0 V262.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,262.0 632,245.0 720,245.0 732,262.0 720,279.0 632,279.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="262.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,262.0 H765.0 V242 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,262.0 H765.0 V282 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="232" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="272" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#einfaktorielle-anova"><rect x="798" y="226.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="242" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">Einfaktorielle ANOVA</text>
</a>
<a href="#kruskal-wallis-test"><rect x="798" y="266.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="282" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Kruskal-Wallis-Test</text>
</a>
<rect x="484" y="247.0" width="110" height="30" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="539.0" y="262.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">unabhängig</text>
<path d="M594,342.0 H607.0 V342.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,342.0 632,325.0 720,325.0 732,342.0 720,359.0 632,359.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="342.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,342.0 H765.0 V322 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,342.0 H765.0 V362 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="312" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="352" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#anova-mit-messwiederholung"><rect x="798" y="306.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="322" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ANOVA mit Messwiederholung</text>
</a>
<a href="#friedman-test"><rect x="798" y="346.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="362" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Friedman-Test</text>
</a>
<rect x="484" y="327.0" width="110" height="30" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="539.0" y="342.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">abhängig</text>
<path d="M454,130.0 H469.0 V90.0 H484" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M454,130.0 H469.0 V170.0 H484" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M454,302.0 H469.0 V262.0 H484" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M454,302.0 H469.0 V342.0 H484" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<rect x="306" y="110.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="122.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">2 Gruppen /</text>
<text x="380.0" y="137.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Messzeitpunkte</text>
<rect x="306" y="282.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="294.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">mehr als 2 Gruppen /</text>
<text x="380.0" y="309.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Messzeitpunkte</text>
<path d="M277,216.0 H291.5 V130.0 H306" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M277,216.0 H291.5 V302.0 H306" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<rect x="152" y="200.0" width="125" height="32" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="214.5" y="216.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Unterschied</text>
<path d="M454,444.0 H537.0 V444.0 H620" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<polygon points="620,444.0 632,427.0 720,427.0 732,444.0 720,461.0 632,461.0" fill="#fff8e1" stroke="#e0a526" stroke-width="2"/>
<text x="676.0" y="444.0" font-size="12" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">normalverteilt?</text>
<path d="M732,444.0 H765.0 V424 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M732,444.0 H765.0 V464 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<text x="784" y="414" font-size="11" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ja</text>
<text x="784" y="454" font-size="11" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">nein</text>
<a href="#pearson-korrelation"><rect x="798" y="408.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="424" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">Pearson-Korrelation</text>
</a>
<a href="#spearman-rangkorrelation"><rect x="798" y="448.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="464" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Spearman-Rangkorrelation</text>
</a>
<rect x="306" y="424.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="436.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Bivariater</text>
<text x="380.0" y="451.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Zusammenhang</text>
<path d="M454,504 H626.0 V504 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<a href="#lineare-regression"><rect x="798" y="488.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="504" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">Lineare Regression</text>
</a>
<rect x="306" y="484.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="496.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Vorhersage einer</text>
<text x="380.0" y="511.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Variable</text>
<path d="M277,474.0 H291.5 V444.0 H306" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M277,474.0 H291.5 V504 H306" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<rect x="152" y="458.0" width="125" height="32" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="214.5" y="474.0" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Zusammenhang</text>
<path d="M132,345.0 H142.0 V216.0 H152" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<path d="M132,345.0 H142.0 V474.0 H152" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<rect x="12" y="325.0" width="120" height="40" rx="8" fill="#24558a" stroke="#24558a" stroke-width="2"/>
<text x="72.0" y="337.5" font-size="13" font-weight="600" fill="#ffffff" text-anchor="middle" dominant-baseline="middle">Was willst du</text>
<text x="72.0" y="352.5" font-size="13" font-weight="600" fill="#ffffff" text-anchor="middle" dominant-baseline="middle">wissen?</text>
<rect x="798" y="544" width="14" height="14" rx="3" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="818" y="552" font-size="12" font-weight="600" fill="#2f6f57" text-anchor="start" dominant-baseline="middle">parametrisch</text>
<rect x="906" y="544" width="14" height="14" rx="3" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="926" y="552" font-size="12" font-weight="600" fill="#c06d0f" text-anchor="start" dominant-baseline="middle">nichtparametrisch</text>
<text x="12" y="552" font-size="11" font-weight="500" fill="#617080" text-anchor="start" dominant-baseline="middle">normalverteilt? = AV metrisch und (in jeder Gruppe bzw. für die Differenzen) annähernd normalverteilt</text>
</svg>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Der Baum als Tabelle</b></summary>
 
<!-- data-type="none" -->
| Hypothese | Design | normalverteilt ➜ **parametrisch** | nicht normalverteilt oder ordinal ➜ **nichtparametrisch** |
| :-- | :-- | :-- | :-- |
| Unterschied | **A** 2 unabhängige Gruppen | [t-Test für unabhängige Stichproben](#t-test-für-unabhängige-stichproben) | [Mann-Whitney-U-Test](#mann-whitney-u-test) |
| Unterschied | **B** 2 abhängige Messzeitpunkte | [t-Test für verbundene Stichproben](#t-test-für-verbundene-stichproben) | [Wilcoxon-Test](#wilcoxon-test) |
| Unterschied | **C** mehr als 2 unabhängige Gruppen | [Einfaktorielle ANOVA](#einfaktorielle-anova) | [Kruskal-Wallis-Test](#kruskal-wallis-test) |
| Unterschied | **D** mehr als 2 abhängige Messzeitpunkte | [ANOVA mit Messwiederholung](#anova-mit-messwiederholung) | [Friedman-Test](#friedman-test) |
| Zusammenhang | Bivariater Zusammenhang (2 Variablen) | [Pearson-Korrelation](#pearson-korrelation) | [Spearman-Rangkorrelation](#spearman-rangkorrelation) |
| Zusammenhang | Vorhersage | [Lineare Regression](#lineare-regression) | – |
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Die zwei Variablen im Musikbeispiel</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Strecke:</b> Die gelaufene Strecke im Cooper-Test wird in Metern gemessen. Sie ist verhältnisskaliert und normalverteilt. Deshalb werten wir sie mit <b>parametrischen</b> Tests aus.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Motivation:</b> Die Laufmotivation ist der Mittelwert aus vier Likert-Items mit Antworten von 1 bis 5. Du hast sie im Kapitel <i>Skalen bilden</i> berechnet. Streng genommen ist sie ordinalskaliert, und in einigen Datensätzen ist sie außerdem nicht normalverteilt. Deshalb üben wir an ihr die <b>nichtparametrischen</b> Tests.</p>
</div>
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Wie im Grundlagenkurs beschrieben, werden Skalenmittelwerte aus Likert-Items in der Praxis oft parametrisch ausgewertet, wenn sie normalverteilt sind. Sind sie <b>nicht</b> normalverteilt, ist ein nichtparametrischer Test die sichere Wahl.
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Döring & Bortz (2016); Eid, Gollwitzer & Schmitt (2017)
</div>
 
---
 
## Unterschiede
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Unterschiedshypothesen fragen, ob sich Gruppen oder Messzeitpunkte unterscheiden. Welcher Test passt, hängt vom Studiendesign ab. Dafür gibt es vier Varianten A bis D. Jede Variante hat einen parametrischen Test für die Strecke und einen nichtparametrischen Test für die Motivation.
</div>
 
<div style="height: 15px;"></div>

<span style="font-size: 1.1em;"><b>Warum braucht es Tests?</b></span>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
Mit Musik lief unsere Gruppe im Mittel 134 m weiter als ohne Musik. Das gilt aber zunächst nur für die 20 Personen in unserer Stichprobe. Mit 20 anderen Personen wäre der Unterschied vielleicht 60 m oder 200 m groß, oder es gäbe gar keinen. Solche Schwankungen entstehen schon durch Zufall, zum Beispiel weil in einer Gruppe mehr trainierte Personen sind. Am Mittelwert allein kannst du deshalb nicht ablesen, ob wirklich die Musik dahintersteckt.<br><br>
Ein <b>statistischer Test</b> hilft bei dieser Entscheidung. Er prüft, wie wahrscheinlich ein solcher Unterschied wäre, wenn Musik in Wirklichkeit keine Wirkung hätte (H0). Ist das sehr unwahrscheinlich, wird die H0 verworfen. Es gibt mehrere Tests, weil Studien unterschiedlich aufgebaut sind: Mal werden zwei Gruppen verglichen, mal drei, mal dieselben Personen mehrfach gemessen.
</div>

<div style="height: 15px;"></div>

<span style="font-size: 1.1em;"><b>Designs und Datensätze</b></span>

Lade die Datensätze als CSV-Datei herunter und öffne sie in JASP: Menü oben links (☰) ➜ Open ➜ Computer ➜ Browse.
 
<!-- data-type="none" -->
| Design | Datensatz | parametrisch (Strecke) | nichtparametrisch (Motivation) |
| :-- | :-- | :-- | :-- |
| [**A** Zwei unabhängige Gruppen](#zwei-unabhängige-gruppen) | <a href="https://EUF-SpoWis.github.io/Wissenschaftliches-Arbeiten/Daten/ausdauer_musik.csv" target="_blank" download="ausdauer_musik.csv">📥 <code>ausdauer\_musik.csv</code></a> | [t-Test unabhängig](#t-test-für-unabhängige-stichproben) | [Mann-Whitney-U-Test](#mann-whitney-u-test) |
| [**B** Zwei abhängige Messungen](#zwei-abhängige-messungen) | <a href="https://EUF-SpoWis.github.io/Wissenschaftliches-Arbeiten/Daten/ausdauer_musik_messwiederholung.csv" target="_blank" download="ausdauer_musik_messwiederholung.csv">📥 <code>ausdauer\_musik\_messwiederholung.csv</code></a> | [t-Test verbunden](#t-test-für-verbundene-stichproben) | [Wilcoxon-Test](#wilcoxon-test) |
| [**C** Mehr als zwei unabhängige Gruppen](#mehr-als-zwei-unabhängige-gruppen) | <a href="https://EUF-SpoWis.github.io/Wissenschaftliches-Arbeiten/Daten/ausdauer_musik_drei_gruppen.csv" target="_blank" download="ausdauer_musik_drei_gruppen.csv">📥 <code>ausdauer\_musik\_drei\_gruppen.csv</code></a> | [Einfaktorielle ANOVA](#einfaktorielle-anova) | [Kruskal-Wallis-Test](#kruskal-wallis-test) |
| [**D** Mehr als zwei abhängige Messungen](#mehr-als-zwei-abhängige-messungen) | <a href="https://EUF-SpoWis.github.io/Wissenschaftliches-Arbeiten/Daten/ausdauer_musik_messwiederholung.csv" target="_blank" download="ausdauer_musik_messwiederholung.csv">📥 <code>ausdauer\_musik\_messwiederholung.csv</code></a> | [ANOVA mit Messwiederholung](#anova-mit-messwiederholung) | [Friedman-Test](#friedman-test) |
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Die Datensätze für B, C und D sind Erweiterungen von <code>ausdauer\_musik.csv</code>. Die Werte der ursprünglichen 20 Personen sind darin wieder enthalten.
</div>
 
---
 
### Zwei unabhängige Gruppen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Das ist das Studiendesign aus den bisherigen Kursen: 20 Sportstudierende werden zufällig zwei Gruppen zugeteilt. Jede Person gehört nur zu <b>einer</b> Gruppe.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Studiendesign</b> 🏃🏾‍♀️<br>
Die erste Gruppe besteht aus 10 Personen und läuft den Cooper-Test <b>ohne</b> Musik. Die zweite Gruppe besteht aus 10 <b>anderen</b> Personen und läuft den Cooper-Test <b>mit</b> Musik. Nach dem Lauf füllen alle Personen den Motivationsfragebogen aus.
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Aufgabe**
> 1. Öffne `ausdauer_musik.csv` aus dem Kurs *Daten auswerten* mit der Spalte *Motivation*, die du im Kapitel *Skalen bilden* angelegt hast.
> 2. Falls du die Datei nicht mehr hast, lade sie hier herunter: <a href="https://EUF-SpoWis.github.io/Wissenschaftliches-Arbeiten/Daten/ausdauer_musik.csv" target="_blank" download="ausdauer_musik.csv">📥 <code>ausdauer\_musik.csv</code></a>. Alternativ kannst du die CSV-Daten unten aufklappen und kopieren.
> 3. Prüfe in JASP: *Gruppe* auf *Nominal*, *Strecke* und *Motivation* auf *Scale*.
 
<details>
<summary><b>👉 Klicke hier, um die CSV-Daten zum Kopieren zu sehen.</b></summary>
 
``` text
Person,Gruppe,Strecke,M1,M2,M3,M4,Motivation
1,ohne Musik,2350,1,2,4,2,1.75
2,ohne Musik,2480,4,3,2,3,3.5
3,ohne Musik,2410,4,2,2,3,3.25
4,ohne Musik,2600,5,5,3,4,4.25
5,ohne Musik,2290,4,4,2,4,4.0
6,ohne Musik,2520,3,3,3,3,3.0
7,ohne Musik,2450,4,3,2,4,3.75
8,ohne Musik,2380,3,2,4,3,2.5
9,ohne Musik,2550,2,1,4,3,2.0
10,ohne Musik,2470,2,2,3,2,2.25
11,mit Musik,2500,5,3,3,4,3.75
12,mit Musik,2620,2,3,3,2,2.5
13,mit Musik,2480,3,3,3,3,3.0
14,mit Musik,2710,5,5,1,4,4.75
15,mit Musik,2440,4,4,2,3,3.75
16,mit Musik,2590,4,4,3,5,4.0
17,mit Musik,2650,5,4,3,5,4.25
18,mit Musik,2530,4,4,3,5,4.0
19,mit Musik,2760,3,4,4,3,3.0
20,mit Musik,2560,4,3,2,3,3.5
```
 
</details>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [Logik des t-Tests](#logik-des-t-tests) · [t-Test für unabhängige Stichproben](#t-test-für-unabhängige-stichproben) · [Mann-Whitney-U-Test](#mann-whitney-u-test)
 
---
 
#### Logik des t-Tests
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Bevor du den t-Test in JASP rechnest, schauen wir uns an, was der Test eigentlich berechnet. Die Idee „Signal und Rauschen“ kennst du schon aus dem Grundlagenkurs.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem;">
Ein Mittelwertsunterschied von 134 m allein sagt noch nicht viel. Ob er bedeutsam ist, hängt davon ab, <b>wie stark die Werte streuen</b> und <b>wie viele Personen</b> teilgenommen haben. Der t-Wert setzt den Unterschied (Signal) ins Verhältnis zu seinem Standardfehler (Rauschen).
</div>
 
$$
t = \frac{M_{mit} - M_{ohne}}{SE_{Differenz}}
$$
 
<!-- data-type="none" -->
| Der t-Wert wird größer, wenn … | Beispiel |
| :-- | :-- |
| der Mittelwertsunterschied größer ist | 200 m statt 134 m Unterschied |
| die Werte innerhalb der Gruppen weniger streuen | *SD* = 50 m statt *SD* = 100 m |
| mehr Personen teilnehmen | 50 statt 10 Personen pro Gruppe |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Signal:</b> Das Signal ist der Unterschied zwischen den beiden Mittelwerten. Er beträgt 2584 m − 2450 m = 134 m.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Rauschen:</b> Das Rauschen ist der Standardfehler der Differenz. Er gibt an, wie stark der Unterschied allein durch Zufall schwanken würde, und beträgt hier 44.15 m.</p>
<p style="margin: 0.5rem 0 0 0;"><b>t-Wert:</b> Für den t-Wert teilt man das Signal durch das Rauschen: 134 / 44.15 = <b>3.04</b>. Der gefundene Unterschied ist also etwa dreimal so groß wie sein Standardfehler.</p>
</div>
 
<div style="height: 15px;"></div>
 
<span style="font-size: 1.1em;"><b>Entscheidung über den t-Wert</b></span>
 
Ob ein t-Wert „groß genug“ ist, zeigt die t-Verteilung. Sie beschreibt, welche t-Werte zu erwarten sind, <b>wenn die H0 stimmt</b>. Bei 18 Freiheitsgraden (df = 20 Personen − 2 Gruppen) liegt die Grenze für α = .05 (zweiseitig) bei t = 2.10. Unser t = 3.04 liegt darüber ➜ die H0 wird verworfen.
 
<iframe src="https://www.geogebra.org/material/iframe/id/nvgjbxj7/width/950/height/558/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false" width="100%" height="558" style="border: 0;" allowfullscreen></iframe>
 
[GeoGebra im Vollbild öffnen](https://www.geogebra.org/m/nvgjbxj7)
 
<details>
<summary><b>👉 Vertiefung: So kommt der Standardfehler zustande</b></summary>
 
Zuerst wird die gemeinsame (gepoolte) Standardabweichung beider Gruppen berechnet, dann der Standardfehler der Differenz:
 
$$
SD_{gepoolt} = \sqrt{\frac{SD_{ohne}^2 + SD_{mit}^2}{2}} = \sqrt{\frac{94.75^2 + 102.55^2}{2}} = 98.72
$$
 
$$
SE_{Differenz} = SD_{gepoolt} \cdot \sqrt{\frac{1}{n_{ohne}} + \frac{1}{n_{mit}}} = 98.72 \cdot \sqrt{\frac{1}{10} + \frac{1}{10}} = 44.15
$$
 
Die vereinfachte Formel für die gepoolte Standardabweichung gilt nur bei gleich großen Gruppen. Im Alltag rechnet das JASP für dich.
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### t-Test für unabhängige Stichproben
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der t-Test für unabhängige Stichproben vergleicht die Mittelwerte von zwei Gruppen mit verschiedenen Personen.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
In unserer Stichprobe lief die Gruppe mit Musik im Mittel 134 m weiter. Zwei zufällig gebildete Gruppen unterscheiden sich aber fast immer ein wenig, auch wenn Musik gar keine Wirkung hat. Der t-Test für unabhängige Stichproben prüft, ob der Unterschied zwischen den beiden Mittelwerten größer ist, als man es allein durch Zufall erwarten würde. Dafür berücksichtigt er, wie stark die Strecken innerhalb der Gruppen streuen und wie viele Personen gelaufen sind.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **zwei Gruppen** im Mittelwert? |
| 📏 **Daten** | AV metrisch, Gruppenvariable nominal mit 2 Stufen |
| 👥 **Stichprobe** | **verschiedene** Personen in den Gruppen |
| ✅ **Voraussetzungen** | Normalverteilung in beiden Gruppen, ähnliche Streuung (Varianzhomogenität) |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Sportstudierende laufen mit und ohne Musik im Mittel gleich weit (μ<sub>mit</sub> = μ<sub>ohne</sub>).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Sportstudierende laufen mit und ohne Musik im Mittel unterschiedlich weit (μ<sub>mit</sub> ≠ μ<sub>ohne</sub>).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. T-Tests ➜ Classical ➜ Independent Samples T-Test
> 2. *Strecke* in „Dependent Variables“, *Gruppe* in „Grouping Variable“ ziehen.
> 3. Unter „Tests“ **Student** anhaken.
> 4. Unter „Additional Statistics“ **Mean difference**, **Effect size** und **Descriptives** anhaken.
> 5. Unter „Assumption Checks“ **Normality** und **Equality of variances** anhaken.
 
JASP VIDEO EINFÜGEN
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Independent Samples T-Test**
 
<!-- data-type="none" -->
| | t | df | p | Mean Difference | SE Difference | Cohen's d |
| :-- | --: | --: | --: | --: | --: | --: |
| Strecke | 3.04 | 18 | .007 | 134.00 | 44.15 | 1.36 |
 
**Test of Equality of Variances (Levene's)**
 
<!-- data-type="none" -->
| | F | df1 | df2 | p |
| :-- | --: | --: | --: | --: |
| Strecke | 0.11 | 1 | 18 | .746 |
 
**Group Descriptives**
 
<!-- data-type="none" -->
| Gruppe | N | Mean | SD |
| :-- | --: | --: | --: |
| mit Musik | 10 | 2584.00 | 102.55 |
| ohne Musik | 10 | 2450.00 | 94.75 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe. Je nach Reihenfolge der Gruppen in JASP sind t, Mean Difference und d positiv oder negativ.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilung:</b> Der Shapiro-Wilk-Test ist weder ohne Musik (<i>p</i> = .998) noch mit Musik (<i>p</i> = .928) signifikant. Wir können also in beiden Gruppen von einer Normalverteilung ausgehen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Gleiche Streuung:</b> Auch der Levene-Test ist nicht signifikant (<i>p</i> = .746). Die Strecken streuen in beiden Gruppen also ähnlich stark, und wir können den t-Test nach Student verwenden.</p>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> Der <i>p</i>-Wert beträgt .007 und ist damit kleiner als .05. Der Unterschied ist signifikant, und die H0 wird verworfen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung:</b> Die Gruppe mit Musik lief im Mittel 134 m weiter als die Gruppe ohne Musik.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> Cohen's <i>d</i> beträgt 1.36. Das ist ein großer Effekt. Als Faustregel gelten Werte ab 0.2 als klein, ab 0.5 als mittel und ab 0.8 als groß.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Personen mit Musik liefen im Mittel weiter (<i>M</i> = 2584 m, <i>SD</i> = 102.55) als Personen ohne Musik (<i>M</i> = 2450 m, <i>SD</i> = 94.75), <i>t</i>(18) = 3.04, <i>p</i> = .007, <i>d</i> = 1.36.
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Was tust du, wenn eine Voraussetzung verletzt ist?</b></summary>
 
<!-- data-type="none" -->
| Voraussetzung | Prüfung in JASP | Bei Verletzung |
| :-- | :-- | :-- |
| Normalverteilung | Shapiro-Wilk, Q-Q-Plot | [Mann-Whitney-U-Test](#mann-whitney-u-test) |
| Gleiche Streuung | Levene-Test | unter „Tests“ **Welch** statt Student anhaken |
| Unabhängigkeit | Studiendesign | [t-Test für verbundene Stichproben](#t-test-für-verbundene-stichproben) |
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Döring & Bortz (2016); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### Mann-Whitney-U-Test
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Mann-Whitney-U-Test ist die nichtparametrische Alternative zum t-Test für unabhängige Stichproben. Er vergleicht die <b>Rangplätze</b> der beiden Gruppen.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Der t-Test rechnet mit Mittelwerten. Bei ordinalen Daten sind die Abstände zwischen den Werten aber nicht sicher gleich groß, und bei schiefen Verteilungen oder Ausreißern beschreibt der Mittelwert die Gruppe schlecht. Der Mann-Whitney-U-Test umgeht das: Er sortiert die Werte aller Personen der Größe nach, vergibt Rangplätze und prüft, ob eine Gruppe insgesamt höhere Ränge hat als die andere.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **zwei Gruppen** in der zentralen Tendenz? |
| 📏 **Daten** | AV ordinal oder metrisch, aber nicht normalverteilt |
| 👥 **Stichprobe** | **verschiedene** Personen in den Gruppen |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, ähnlich geformte Verteilungen |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Warum dieser Test?</b> Laut Shapiro-Wilk-Test ist die Motivation in beiden Gruppen normalverteilt (ohne Musik <i>p</i> = .702, mit Musik <i>p</i> = .908). Sie ist aber ein Mittelwert aus Likert-Items und damit streng genommen <b>ordinal</b>. Wer vorsichtig ist, wählt deshalb den Mann-Whitney-U-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation ist in beiden Gruppen gleich verteilt.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Motivation unterscheidet sich zwischen den beiden Gruppen.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. T-Tests ➜ Classical ➜ Independent Samples T-Test
> 2. *Motivation* in „Dependent Variables“, *Gruppe* in „Grouping Variable“ ziehen.
> 3. Unter „Tests“ **Mann-Whitney** anhaken und **Student** abwählen.
> 4. **Effect size** (rank-biserial) und **Descriptives** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Independent Samples T-Test**
 
<!-- data-type="none" -->
| | Test | W | p | Rank-Biserial Correlation |
| :-- | :-- | --: | --: | --: |
| Motivation | Mann-Whitney | 70.50 | .128 | .41 |
 
**Group Descriptives**
 
<!-- data-type="none" -->
| Gruppe | N | Median |
| :-- | --: | --: |
| mit Musik | 10 | 3.75 |
| ohne Musik | 10 | 3.13 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> Der <i>p</i>-Wert beträgt .128 und ist damit größer als .05. Der Unterschied ist <b>nicht signifikant</b>, und die H0 wird beibehalten.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Prüfgröße:</b> JASP nennt die Prüfgröße <i>W</i>. Sie entspricht dem <i>U</i>-Wert und wird im Bericht als <i>U</i> angegeben.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung:</b> Der Median der Motivation ist mit Musik (3.75) höher als ohne Musik (3.13).</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> Die rang-biseriale Korrelation beträgt .41. Das ist ein mittlerer Effekt. Als Faustregel gelten Werte ab .1 als klein, ab .3 als mittel und ab .5 als groß.</p>
</div>
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Nicht signifikant heißt nicht „kein Effekt“. Der Effekt ist mittelgroß, aber mit 10 Personen pro Gruppe ist die Teststärke gering (β-Fehler, Kurs <i>Daten auswerten</i>). Ein t-Test würde hier zum selben Schluss kommen (<i>t</i>(18) = 1.80, <i>p</i> = .088).
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Laufmotivation unterschied sich nicht signifikant zwischen Personen mit Musik (<i>Mdn</i> = 3.75) und ohne Musik (<i>Mdn</i> = 3.13), <i>U</i> = 70.5, <i>p</i> = .128, <i>r</i><sub>rb</sub> = .41.
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Zwei abhängige Messungen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Jetzt werden <b>dieselben</b> Personen mehrfach gemessen. Weil jede Person mit sich selbst verglichen wird, fallen Unterschiede zwischen den Personen (z. B. Fitness) weg. Deshalb finden diese Tests einen Effekt oft schon mit weniger Personen.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Studiendesign: Erweiterung von ausdauer_musik</b> 🏃🏾‍♀️<br>
Die 20 Personen aus <code>ausdauer\_musik.csv</code> laufen in den folgenden Wochen noch einmal, und zwar jeweils in den Bedingungen, die sie noch nicht hatten: <b>ohne Musik</b>, <b>mit Musik</b> und <b>mit schneller Musik</b>. Nach jedem Lauf füllen sie den Motivationsfragebogen aus. Für B nutzen wir nur die Bedingungen ohne und mit Musik, für D alle drei.
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Aufgabe**
> 1. Lade die Datei herunter: <a href="https://EUF-SpoWis.github.io/Wissenschaftliches-Arbeiten/Daten/ausdauer_musik_messwiederholung.csv" target="_blank" download="ausdauer_musik_messwiederholung.csv">📥 <code>ausdauer\_musik\_messwiederholung.csv</code></a>. Alternativ kannst du die CSV-Daten unten aufklappen, kopieren und unter diesem Namen speichern.
> 2. Öffne die Datei in JASP. Alle Strecken- und Motivationsspalten auf *Scale* stellen.
> 3. Beachte: Bei abhängigen Messungen steht **jede Messung in einer eigenen Spalte**, eine Zeile pro Person.
 
<details>
<summary><b>👉 Klicke hier, um die CSV-Daten zum Kopieren zu sehen.</b></summary>
 
``` text
Person,Strecke_ohne,Strecke_mit,Strecke_schnell,Motivation_ohne,Motivation_mit,Motivation_schnell
1,2350,2450,2500,1.75,2.25,2.5
2,2480,2460,2430,3.5,3.75,3.75
3,2410,2540,2620,3.25,3.75,4.0
4,2600,2640,2600,4.25,4.5,4.75
5,2290,2440,2500,4.0,4.25,4.75
6,2520,2610,2650,3.0,3.5,3.5
7,2450,2420,2510,3.75,3.5,3.75
8,2380,2490,2470,2.5,4.5,4.75
9,2550,2620,2650,2.0,3.75,4.25
10,2470,2610,2680,2.25,2.75,3.0
11,2440,2500,2540,3.5,3.75,3.75
12,2500,2620,2570,2.0,2.5,2.75
13,2490,2480,2490,2.75,3.0,3.5
14,2600,2710,2760,4.5,4.75,5.0
15,2410,2440,2520,2.25,3.75,3.75
16,2500,2590,2620,3.5,4.0,4.25
17,2500,2650,2630,4.0,4.25,4.5
18,2490,2530,2590,4.0,4.0,4.0
19,2630,2760,2800,2.5,3.0,3.5
20,2560,2560,2610,1.5,3.5,3.75
```
 
Die Werte aus dem ersten Lauf (Personen 1–10 ohne Musik, Personen 11–20 mit Musik) stammen aus <code>ausdauer\_musik.csv</code>.
 
</details>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [t-Test für verbundene Stichproben](#t-test-für-verbundene-stichproben) · [Wilcoxon-Test](#wilcoxon-test)
 
---
 
#### t-Test für verbundene Stichproben
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der t-Test für verbundene Stichproben berechnet für jede Person die Differenz zwischen beiden Messungen und prüft, ob diese Differenzen im Mittel von null abweichen.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Laufen dieselben Personen einmal ohne und einmal mit Musik, gehören immer zwei Werte zusammen. Wer ohne Musik weit läuft, läuft meist auch mit Musik weit. Der t-Test für unabhängige Stichproben würde diese Verbindung ignorieren. Der t-Test für verbundene Stichproben nutzt sie: Er betrachtet nur, wie stark sich jede Person verändert, und prüft, ob die mittlere Veränderung größer ist, als man es durch Zufall erwarten würde.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **zwei Messungen derselben Personen** im Mittelwert? |
| 📏 **Daten** | AV metrisch, zwei Messungen pro Person |
| 👥 **Stichprobe** | **dieselben** Personen unter beiden Bedingungen |
| ✅ **Voraussetzungen** | die **Differenzen** sind annähernd normalverteilt |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Dieselben Personen laufen mit und ohne Musik im Mittel gleich weit. Die mittlere Differenz der beiden Strecken ist also null (μ<sub>D</sub> = 0).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Dieselben Personen laufen mit und ohne Musik im Mittel unterschiedlich weit. Die mittlere Differenz der beiden Strecken ist also nicht null (μ<sub>D</sub> ≠ 0).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_messwiederholung.csv`)
> 1. T-Tests ➜ Classical ➜ Paired Samples T-Test
> 2. `Strecke_mit` und `Strecke_ohne` als Paar in „Variable Pairs“ ziehen.
> 3. Unter „Tests“ **Student** anhaken.
> 4. **Mean difference**, **Effect size** und **Descriptives** anhaken.
> 5. Unter „Assumption Checks“ **Normality** anhaken. JASP prüft dabei automatisch die Differenzen.
 
JASP VIDEO EINFÜGEN
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Paired Samples T-Test**
 
<!-- data-type="none" -->
| Measure 1 | Measure 2 | t | df | p | Mean Difference | SE Difference | Cohen's d |
| :-- | :-- | --: | --: | --: | --: | --: | --: |
| Strecke mit Musik | Strecke ohne Musik | 5.75 | 19 | ≤ .001 | 75.00 | 13.05 | 1.29 |
 
**Descriptives**
 
<!-- data-type="none" -->
| | N | Mean | SD |
| :-- | --: | --: | --: |
| Strecke_mit | 20 | 2556.00 | 96.38 |
| Strecke_ohne | 20 | 2481.00 | 86.14 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilung:</b> Der Shapiro-Wilk-Test für die Differenzen ist nicht signifikant (<i>p</i> = .131). Wir können also von einer Normalverteilung ausgehen, und der t-Test passt.</p>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> Der <i>p</i>-Wert ist kleiner als .001 und liegt damit deutlich unter .05. Der Unterschied ist signifikant, und die H0 wird verworfen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung:</b> Mit Musik liefen die Personen im Mittel 75 m weiter als ohne Musik.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> Cohen's <i>d</i> beträgt 1.29. Das ist ein großer Effekt. Als Faustregel gelten Werte ab 0.2 als klein, ab 0.5 als mittel und ab 0.8 als groß. Bei verbundenen Stichproben berechnet JASP <i>d</i> mit der Streuung der Differenzen.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Teilnehmenden liefen mit Musik (<i>M</i> = 2556 m, <i>SD</i> = 96.38) weiter als ohne Musik (<i>M</i> = 2481 m, <i>SD</i> = 86.14), <i>t</i>(19) = 5.75, <i>p</i> ≤ .001, <i>d</i> = 1.29.
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Was tust du, wenn eine Voraussetzung verletzt ist?</b></summary>
 
<!-- data-type="none" -->
| Voraussetzung | Prüfung in JASP | Bei Verletzung |
| :-- | :-- | :-- |
| Differenzen normalverteilt | Shapiro-Wilk, Q-Q-Plot | [Wilcoxon-Test](#wilcoxon-test) |
| Abhängige Paare | Studiendesign | [t-Test für unabhängige Stichproben](#t-test-für-unabhängige-stichproben) |
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Döring & Bortz (2016); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### Wilcoxon-Test
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Wilcoxon-Test ist die nichtparametrische Alternative zum t-Test für verbundene Stichproben. Er bringt die Differenzen der Personen in eine Rangfolge.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Auch bei zwei Messungen derselben Personen kann es sein, dass die Daten nur ordinal oder die Differenzen nicht normalverteilt sind. Einzelne sehr große Veränderungen würden den Mittelwert der Differenzen dann stark verzerren. Der Wilcoxon-Test rechnet deshalb mit Rängen: Er prüft, ob die Veränderungen in die eine Richtung (mehr Motivation) insgesamt höhere Ränge haben als die Veränderungen in die andere Richtung (weniger Motivation).
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **zwei Messungen derselben Personen**? |
| 📏 **Daten** | AV ordinal oder metrisch, aber Differenzen nicht normalverteilt |
| 👥 **Stichprobe** | **dieselben** Personen unter beiden Bedingungen |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, Differenzen annähernd symmetrisch verteilt |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Warum dieser Test?</b> Der Shapiro-Wilk-Test für die Differenzen ist signifikant (<i>p</i> = .001). Die Differenzen sind also <b>nicht</b> normalverteilt. Das liegt daran, dass die meisten Personen mit Musik nur wenig motivierter sind, einige wenige aber deutlich. Deshalb verwenden wir den Wilcoxon-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation derselben Personen unterscheidet sich mit und ohne Musik nicht.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Motivation derselben Personen unterscheidet sich mit und ohne Musik.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_messwiederholung.csv`)
> 1. T-Tests ➜ Classical ➜ Paired Samples T-Test
> 2. `Motivation_mit` und `Motivation_ohne` als Paar in „Variable Pairs“ ziehen.
> 3. Unter „Assumption Checks“ **Normality** anhaken, um die Differenzen zu prüfen.
> 4. Unter „Tests“ **Wilcoxon signed-rank** anhaken und **Student** abwählen.
> 5. **Effect size** (rank-biserial) und **Descriptives** anhaken.
 
JASP VIDEO EINFÜGEN


<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Paired Samples T-Test**
 
<!-- data-type="none" -->
| Measure 1 | Measure 2 | Test | W | z | p | Rank-Biserial Correlation |
| :-- | :-- | :-- | --: | --: | --: | --: |
| Motivation mit Musik | Motivation ohne Musik | Wilcoxon | 185.50 | 3.70 | ≤ .001 | .95 |
 
**Descriptives**
 
<!-- data-type="none" -->
| | N | Median |
| :-- | --: | --: |
| Motivation_mit | 20 | 3.75 |
| Motivation_ohne | 20 | 3.13 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> Der <i>p</i>-Wert ist kleiner als .001 und liegt damit deutlich unter .05. Der Unterschied ist signifikant, und die H0 wird verworfen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Prüfgröße:</b> Der Test bringt die Differenzen aller Personen in eine Rangfolge. Der <i>W</i>-Wert von 185.5 ist die Summe der Ränge aller Personen, die mit Musik motivierter waren. Er ist hoch, weil das auf fast alle Personen zutrifft.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Gleiche Werte:</b> Eine Person war mit und ohne Musik gleich motiviert. Ihre Differenz ist null, deshalb wird sie im Test nicht berücksichtigt. Ausgewertet werden also 19 der 20 Personen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> Die rang-biseriale Korrelation beträgt .95. Das ist ein großer Effekt. Als Faustregel gelten Werte ab .1 als klein, ab .3 als mittel und ab .5 als groß.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Mit Musik berichteten die Teilnehmenden eine höhere Laufmotivation (<i>Mdn</i> = 3.75) als ohne Musik (<i>Mdn</i> = 3.13), <i>W</i> = 185.5, <i>z</i> = 3.70, <i>p</i> ≤ .001, <i>r</i><sub>rb</sub> = .95.
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Mehr als zwei unabhängige Gruppen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Bei mehr als zwei Gruppen könnte man mehrere t-Tests rechnen. Jeder zusätzliche Test erhöht aber das Risiko für einen α-Fehler (<b>α-Fehler-Kumulierung</b>). Deshalb prüft man zuerst alle Gruppen gemeinsam (<b>Omnibustest</b>) und erst danach mit <b>Post-hoc-Tests</b>, welche Gruppen sich unterscheiden.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Studiendesign: Erweiterung von ausdauer_musik</b> 🏃🏾‍♀️<br>
Zu den 20 Personen aus <code>ausdauer\_musik.csv</code> kommt eine dritte Gruppe mit 10 <b>neuen</b> Personen, die mit <b>schneller Musik</b> laufen. Es gibt also drei Gruppen: ohne Musik, mit Musik und schnelle Musik.
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Aufgabe**
> 1. Lade die Datei herunter: <a href="https://EUF-SpoWis.github.io/Wissenschaftliches-Arbeiten/Daten/ausdauer_musik_drei_gruppen.csv" target="_blank" download="ausdauer_musik_drei_gruppen.csv">📥 <code>ausdauer\_musik\_drei\_gruppen.csv</code></a>. Alternativ kannst du die CSV-Daten unten aufklappen, kopieren und unter diesem Namen speichern.
> 2. Öffne die Datei in JASP. *Gruppe* auf *Nominal*, *Strecke* und *Motivation* auf *Scale* stellen.
 
<details>
<summary><b>👉 Klicke hier, um die CSV-Daten zum Kopieren zu sehen.</b></summary>
 
``` text
Person,Gruppe,Strecke,Motivation
1,ohne Musik,2350,1.75
2,ohne Musik,2480,3.5
3,ohne Musik,2410,3.25
4,ohne Musik,2600,4.25
5,ohne Musik,2290,4.0
6,ohne Musik,2520,3.0
7,ohne Musik,2450,3.75
8,ohne Musik,2380,2.5
9,ohne Musik,2550,2.0
10,ohne Musik,2470,2.25
11,mit Musik,2500,3.75
12,mit Musik,2620,2.5
13,mit Musik,2480,3.0
14,mit Musik,2710,4.75
15,mit Musik,2440,3.75
16,mit Musik,2590,4.0
17,mit Musik,2650,4.25
18,mit Musik,2530,4.0
19,mit Musik,2760,3.0
20,mit Musik,2560,3.5
21,schnelle Musik,2620,4.75
22,schnelle Musik,2700,5.0
23,schnelle Musik,2580,4.5
24,schnelle Musik,2750,5.0
25,schnelle Musik,2660,4.75
26,schnelle Musik,2610,3.25
27,schnelle Musik,2690,5.0
28,schnelle Musik,2720,4.75
29,schnelle Musik,2640,4.5
30,schnelle Musik,2670,5.0
```
 
Die Personen 1–20 stammen aus <code>ausdauer\_musik.csv</code>, die Personen 21–30 sind neu.
 
</details>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [Einfaktorielle ANOVA](#einfaktorielle-anova) · [Kruskal-Wallis-Test](#kruskal-wallis-test)
 
---
 
#### Einfaktorielle ANOVA
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Varianzanalyse (ANOVA) vergleicht die Streuung <b>zwischen</b> den Gruppen mit der Streuung <b>innerhalb</b> der Gruppen. Das ist wieder die Idee von Signal und Rauschen, nur für mehr als zwei Gruppen. Die Prüfgröße heißt <i>F</i>.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Mit drei Gruppen gibt es drei mögliche Paarvergleiche. Rechnet man dafür drei einzelne t-Tests mit α = .05, steigt das Risiko, mindestens einmal zufällig einen Unterschied zu finden, von 5 % auf bis zu 14 %. Die einfaktorielle ANOVA prüft deshalb alle Gruppen in <b>einem</b> Test. Erst wenn dieser signifikant ist, schaut man mit Post-hoc-Tests nach, welche Gruppen sich unterscheiden.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **mehr als zwei Gruppen** im Mittelwert? |
| 📏 **Daten** | AV metrisch, Gruppenvariable nominal mit 3 oder mehr Stufen |
| 👥 **Stichprobe** | **verschiedene** Personen in den Gruppen |
| ✅ **Voraussetzungen** | Normalverteilung in jeder Gruppe, ähnliche Streuung |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Alle drei Gruppen laufen im Mittel gleich weit (μ<sub>ohne</sub> = μ<sub>mit</sub> = μ<sub>schnell</sub>).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Mindestens zwei der drei Gruppen laufen im Mittel unterschiedlich weit.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_drei_gruppen.csv`)
> 1. ANOVA ➜ Classical ➜ ANOVA
> 2. *Strecke* in „Dependent Variable“, *Gruppe* in „Fixed Factors“ ziehen.
> 3. Unter „Display“ **Descriptive statistics** und **Estimates of effect size** (η²) anhaken.
> 4. Unter „Assumption Checks“ **Homogeneity tests** und **Q-Q plot of residuals** anhaken.
> 5. Unter „Post Hoc Tests“ *Gruppe* ins rechte Feld ziehen, **Bonferroni** anhaken und **Tukey** abwählen.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**ANOVA – Strecke**
 
<!-- data-type="none" -->
| Cases | Sum of Squares | df | Mean Square | F | p | η² |
| :-- | --: | --: | --: | --: | --: | --: |
| Gruppe | 233840.00 | 2 | 116920.00 | 15.75 | ≤ .001 | .54 |
| Residuals | 200480.00 | 27 | 7425.19 | | | |
 
**Post Hoc Comparisons – Gruppe (Bonferroni)**
 
<!-- data-type="none" -->
| | | Mean Difference | SE | t | p<sub>bonf</sub> |
| :-- | :-- | --: | --: | --: | --: |
| ohne Musik | mit Musik | −134.00 | 38.54 | −3.48 | .005 |
| ohne Musik | schnelle Musik | −214.00 | 38.54 | −5.55 | ≤ .001 |
| mit Musik | schnelle Musik | −80.00 | 38.54 | −2.08 | .143 |
 
**Descriptives – Strecke**
 
<!-- data-type="none" -->
| Gruppe | N | Mean | SD |
| :-- | --: | --: | --: |
| ohne Musik | 10 | 2450.00 | 94.75 |
| mit Musik | 10 | 2584.00 | 102.55 |
| schnelle Musik | 10 | 2664.00 | 52.75 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Normalverteilung:</b> Der Shapiro-Wilk-Test ist in keiner der drei Gruppen signifikant (alle <i>p</i> ≥ .90). Wir können also in allen Gruppen von einer Normalverteilung ausgehen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Gleiche Streuung:</b> Auch der Levene-Test ist nicht signifikant (<i>p</i> = .156). Die Strecken streuen in den drei Gruppen also ähnlich stark.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Omnibustest:</b> Der <i>F</i>-Wert beträgt 15.75, und der <i>p</i>-Wert ist kleiner als .001. Mindestens zwei Gruppen unterscheiden sich also signifikant. Welche Gruppen das sind, zeigt der Omnibustest noch nicht.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Post-hoc-Tests:</b> Die Gruppe ohne Musik lief signifikant kürzer als die Gruppe mit Musik und als die Gruppe mit schneller Musik. Zwischen der Gruppe mit Musik und der Gruppe mit schneller Musik gibt es keinen signifikanten Unterschied (<i>p</i><sub>bonf</sub> = .143).</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> η² beträgt .54. Das heißt, 54 % der Streuung der Strecken lassen sich durch die Gruppe erklären. Das ist ein großer Effekt. Als Faustregel gelten Werte ab .01 als klein, ab .06 als mittel und ab .14 als groß.</p>
</div>
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke: Bonferroni-Korrektur.</b> Jeder zusätzliche Vergleich erhöht das Risiko für einen α-Fehler. Die Bonferroni-Korrektur gleicht das aus, indem jeder <i>p</i>-Wert mit der Anzahl der Vergleiche multipliziert wird. Bei drei Gruppen sind es drei Vergleiche: Für Musik und schnelle Musik wird aus <i>p</i> = .048 der korrigierte Wert <i>p</i><sub>bonf</sub> = .143. Ohne Korrektur hätten wir diesen Unterschied für signifikant gehalten. JASP korrigiert automatisch, du vergleichst <i>p</i><sub>bonf</sub> wie gewohnt mit .05.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Strecke unterschied sich zwischen den drei Gruppen, <i>F</i>(2, 27) = 15.75, <i>p</i> ≤ .001, η² = .54. Bonferroni-korrigierte Post-hoc-Tests zeigten, dass ohne Musik (<i>M</i> = 2450 m, <i>SD</i> = 94.75) kürzere Strecken gelaufen wurden als mit Musik (<i>M</i> = 2584 m, <i>SD</i> = 102.55; <i>p</i> = .005) und mit schneller Musik (<i>M</i> = 2664 m, <i>SD</i> = 52.75; <i>p</i> ≤ .001). Musik und schnelle Musik unterschieden sich nicht signifikant (<i>p</i> = .143).
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Was tust du, wenn eine Voraussetzung verletzt ist?</b></summary>
 
<!-- data-type="none" -->
| Voraussetzung | Prüfung in JASP | Bei Verletzung |
| :-- | :-- | :-- |
| Normalverteilung | Shapiro-Wilk je Gruppe, Q-Q-Plot | [Kruskal-Wallis-Test](#kruskal-wallis-test) |
| Gleiche Streuung | Levene-Test | unter „Assumption Checks“ ➜ „Homogeneity corrections“ **Welch** anhaken |
| Unabhängigkeit | Studiendesign | [ANOVA mit Messwiederholung](#anova-mit-messwiederholung) |
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### Kruskal-Wallis-Test
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Kruskal-Wallis-Test ist die nichtparametrische Alternative zur einfaktoriellen ANOVA. Er vergleicht die mittleren Rangplätze von mehr als zwei Gruppen.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Die ANOVA vergleicht Mittelwerte und setzt eine annähernd normalverteilte metrische AV voraus. Ist das nicht der Fall, braucht es auch bei mehr als zwei Gruppen eine Alternative. Der Kruskal-Wallis-Test bringt die Werte aller Personen in eine gemeinsame Rangfolge und prüft, ob sich die mittleren Ränge der Gruppen stärker unterscheiden, als man es durch Zufall erwarten würde.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **mehr als zwei Gruppen** in der zentralen Tendenz? |
| 📏 **Daten** | AV ordinal oder metrisch, aber nicht normalverteilt |
| 👥 **Stichprobe** | **verschiedene** Personen in den Gruppen |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, ähnlich geformte Verteilungen |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Warum dieser Test?</b> In der Gruppe mit schneller Musik ist die Motivation <b>nicht</b> normalverteilt (Shapiro-Wilk-Test: <i>p</i> ≤ .001). Viele Personen haben dort fast überall „trifft voll zu“ angekreuzt. Ihre Werte liegen deshalb am oberen Ende der Skala. Das nennt man <b>Deckeneffekt</b>. Deshalb verwenden wir den Kruskal-Wallis-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation ist in allen drei Gruppen gleich verteilt.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Motivation unterscheidet sich in mindestens einer Gruppe von den anderen.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_drei_gruppen.csv`)
> 1. ANOVA ➜ Classical ➜ ANOVA
> 2. *Motivation* in „Dependent Variable“, *Gruppe* in „Fixed Factors“ ziehen.
> 3. Den Bereich „Nonparametrics“ öffnen und *Gruppe* ins rechte Feld ziehen.
> 4. Im selben Bereich **Dunn's post hoc tests** anhaken.
> 5. Die Mediane je Gruppe bekommst du über Descriptives ➜ Descriptive Statistics (*Gruppe* in „Split“).
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Kruskal-Wallis Test**
 
<!-- data-type="none" -->
| Factor | Statistic | df | p |
| :-- | --: | --: | --: |
| Gruppe | 15.54 | 2 | ≤ .001 |
 
**Dunn's Post Hoc Comparisons – Gruppe**
 
<!-- data-type="none" -->
| Comparison | p<sub>bonf</sub> |
| :-- | --: |
| ohne Musik – mit Musik | .692 |
| ohne Musik – schnelle Musik | ≤ .001 |
| mit Musik – schnelle Musik | .024 |
 
**Descriptives – Motivation**
 
<!-- data-type="none" -->
| Gruppe | N | Median |
| :-- | --: | --: |
| ohne Musik | 10 | 3.13 |
| mit Musik | 10 | 3.75 |
| schnelle Musik | 10 | 4.75 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Omnibustest:</b> Die Prüfgröße <i>H</i> beträgt 15.54, und der <i>p</i>-Wert ist kleiner als .001. Mindestens eine Gruppe unterscheidet sich also signifikant von den anderen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Post-hoc-Tests:</b> Die Gruppe mit schneller Musik unterscheidet sich signifikant von den beiden anderen Gruppen. Zwischen der Gruppe ohne Musik und der Gruppe mit Musik gibt es keinen signifikanten Unterschied (<i>p</i><sub>bonf</sub> = .692). Zum selben Ergebnis kam auch der Mann-Whitney-U-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> JASP gibt die Effektstärke ε² hier nicht aus. Du kannst sie aber selbst berechnen: ε² = <i>H</i> · (<i>N</i> + 1) / (<i>N</i>² − 1) = 15.54 · 31 / 899 = .54. Das ist ein großer Effekt. Als Faustregel gelten Werte ab .01 als klein, ab .08 als mittel und ab .26 als groß.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Laufmotivation unterschied sich zwischen den Gruppen, <i>H</i>(2) = 15.54, <i>p</i> ≤ .001, ε² = .54. Dunn-Post-hoc-Tests (Bonferroni-korrigiert) zeigten eine höhere Motivation mit schneller Musik (<i>Mdn</i> = 4.75) als ohne Musik (<i>Mdn</i> = 3.13; <i>p</i> ≤ .001) und mit Musik (<i>Mdn</i> = 3.75; <i>p</i> = .024). Ohne und mit Musik unterschieden sich nicht (<i>p</i> = .692).
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017); Tomczak & Tomczak (2014); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Mehr als zwei abhängige Messungen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier werden <b>dieselben</b> Personen unter drei Bedingungen gemessen. Wie bei C gilt: erst der Omnibustest, dann die Post-hoc-Tests.
</div>
 
<div style="height: 15px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Studiendesign</b> 🏃🏾‍♀️<br>
Wir nutzen wieder die Datei <code>ausdauer\_musik\_messwiederholung.csv</code> aus <a href="#zwei-abhängige-messungen">Variante B</a>. Dieses Mal vergleichen wir alle drei Bedingungen: <b>ohne Musik</b>, <b>mit Musik</b> und <b>mit schneller Musik</b>.
</div>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [ANOVA mit Messwiederholung](#anova-mit-messwiederholung) · [Friedman-Test](#friedman-test)
 
---
 
#### ANOVA mit Messwiederholung
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die ANOVA mit Messwiederholung erweitert den t-Test für verbundene Stichproben auf mehr als zwei Messungen. Neu ist die Voraussetzung <b>Sphärizität</b>: Die Differenzen zwischen allen Paaren von Bedingungen sollen ähnlich stark streuen.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Dieselben Personen laufen unter drei Bedingungen. Mehrere t-Tests für verbundene Stichproben würden das Risiko für einen α-Fehler erhöhen, eine einfaktorielle ANOVA würde ignorieren, dass die Werte von denselben Personen stammen. Die ANOVA mit Messwiederholung löst beides: Sie prüft alle Bedingungen in einem Test und rechnet heraus, dass manche Personen grundsätzlich weiter laufen als andere.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **mehr als zwei Messungen derselben Personen** im Mittelwert? |
| 📏 **Daten** | AV metrisch, mindestens drei Messungen pro Person |
| 👥 **Stichprobe** | **dieselben** Personen unter allen Bedingungen |
| ✅ **Voraussetzungen** | Normalverteilung, Sphärizität |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Studienfrage:</b> Laufen Sportstudierende im Cooper-Test unterschiedlich weit, je nachdem, ob sie <b>ohne Musik</b>, <b>mit Musik</b> oder <b>mit schneller Musik</b> laufen?</p>
<p style="margin: 0.5rem 0 0 0;"><b>So wurde sie untersucht:</b> Alle 20 Personen sind den Cooper-Test dreimal gelaufen, einmal unter jeder Bedingung. Für jede Person gibt es also drei Strecken, die miteinander verglichen werden.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Variablen:</b> Die UV ist die Musikbedingung mit drei Stufen (ohne, mit, schnell). Die AV ist die gelaufene Strecke in Metern.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Personen laufen unter allen drei Bedingungen im Mittel gleich weit.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Personen laufen unter mindestens zwei Bedingungen im Mittel unterschiedlich weit.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_messwiederholung.csv`)
> 1. ANOVA ➜ Classical ➜ Repeated Measures ANOVA
> 2. Unter „Repeated Measures Factors“ den Faktor *Musik* mit den Stufen *ohne*, *mit*, *schnell* anlegen.
> 3. `Strecke_ohne`, `Strecke_mit` und `Strecke_schnell` den passenden Stufen in „Repeated Measures Cells“ zuordnen.
> 4. Unter „Display“ **Descriptive statistics** und **Estimates of effect size** (η²p) anhaken.
> 5. Unter „Assumption Checks“ **Sphericity tests** und bei „Sphericity corrections“ **Greenhouse-Geisser** anhaken.
> 6. Unter „Post Hoc Tests“ *Musik* ins rechte Feld ziehen und **Bonferroni** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Test of Sphericity**
 
<!-- data-type="none" -->
| | Mauchly's W | p | Greenhouse-Geisser ε |
| :-- | --: | --: | --: |
| Musik | 0.69 | .035 | 0.76 |
 
**Within Subjects Effects**
 
<!-- data-type="none" -->
| Cases | Sphericity Correction | Sum of Squares | df | Mean Square | F | p | η²p |
| :-- | :-- | --: | --: | --: | --: | --: | --: |
| Musik | None | 118813.33 | 2 | 59406.67 | 34.74 | ≤ .001 | .65 |
| | Greenhouse-Geisser | 118813.33 | 1.53 | 77843.06 | 34.74 | ≤ .001 | .65 |
| Residuals | None | 64986.67 | 38 | 1710.18 | | | |
| | Greenhouse-Geisser | 64986.67 | 29.00 | 2240.90 | | | |
 
**Post Hoc Comparisons – Musik (Bonferroni)**
 
<!-- data-type="none" -->
| | | t | p<sub>bonf</sub> |
| :-- | :-- | --: | --: |
| ohne | mit | −5.75 | ≤ .001 |
| ohne | schnell | −6.65 | ≤ .001 |
| mit | schnell | −3.29 | .012 |
 
**Descriptives**
 
<!-- data-type="none" -->
| Musik | N | Mean | SD |
| :-- | --: | --: | --: |
| ohne | 20 | 2481.00 | 86.14 |
| mit | 20 | 2556.00 | 96.38 |
| schnell | 20 | 2587.00 | 95.26 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Sphärizität:</b> Prüfe zuerst den Mauchly-Test. Er ist signifikant (<i>p</i> = .035), die Sphärizität ist also <b>verletzt</b>. Deshalb liest du in der Ausgabe die Zeile <b>Greenhouse-Geisser</b>. Dort sind die Freiheitsgrade nach unten korrigiert, und zwar von 2 auf 1.53 und von 38 auf 29.00.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Omnibustest:</b> Der <i>F</i>-Wert beträgt 34.74, und der <i>p</i>-Wert ist kleiner als .001. Mindestens zwei Bedingungen unterscheiden sich also signifikant.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Post-hoc-Tests:</b> Auch nach der Bonferroni-Korrektur sind alle drei Paarvergleiche signifikant. Die Personen liefen mit Musik weiter als ohne Musik und mit schneller Musik am weitesten.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> Das partielle Eta-Quadrat (η²<sub>p</sub>) beträgt .65. Das ist ein großer Effekt. Als Faustregel gelten Werte ab .01 als klein, ab .06 als mittel und ab .14 als groß.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Da die Sphärizitätsannahme verletzt war (Mauchly <i>W</i> = 0.69, <i>p</i> = .035), wurden die Freiheitsgrade nach Greenhouse-Geisser korrigiert (ε = 0.76). Die Strecke unterschied sich zwischen den Bedingungen, <i>F</i>(1.53, 29.00) = 34.74, <i>p</i> ≤ .001, η²<sub>p</sub> = .65. Bonferroni-korrigierte Vergleiche zeigten, dass ohne Musik (<i>M</i> = 2481 m, <i>SD</i> = 86.14) kürzere Strecken gelaufen wurden als mit Musik (<i>M</i> = 2556 m, <i>SD</i> = 96.38; <i>p</i> ≤ .001) und mit schneller Musik (<i>M</i> = 2587 m, <i>SD</i> = 95.26; <i>p</i> ≤ .001). Mit schneller Musik wurde zudem weiter gelaufen als mit Musik (<i>p</i> = .012).
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Was tust du, wenn eine Voraussetzung verletzt ist?</b></summary>
 
<!-- data-type="none" -->
| Voraussetzung | Prüfung in JASP | Bei Verletzung |
| :-- | :-- | :-- |
| Sphärizität | Mauchly-Test | Greenhouse-Geisser-Korrektur |
| Normalverteilung | Q-Q-Plot der Residuen | [Friedman-Test](#friedman-test) |
| Abhängige Messungen | Studiendesign | [Einfaktorielle ANOVA](#einfaktorielle-anova) |
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
#### Friedman-Test
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Friedman-Test ist die nichtparametrische Alternative zur ANOVA mit Messwiederholung. Für jede Person werden die Bedingungen in eine Rangfolge gebracht (1 = niedrigster Wert).
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Sind die Daten nur ordinal oder nicht normalverteilt, passt die ANOVA mit Messwiederholung nicht gut. Der Friedman-Test vergleicht deshalb Ränge <b>innerhalb</b> jeder Person: In welcher Bedingung war sie am wenigsten, in welcher am stärksten motiviert? Hätte Musik keine Wirkung, wären diese Ränge bunt gemischt. Der Test prüft, ob eine Bedingung auffällig oft die höheren Ränge bekommt.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Unterscheiden sich **mehr als zwei Messungen derselben Personen**? |
| 📏 **Daten** | AV ordinal oder metrisch, aber nicht normalverteilt |
| 👥 **Stichprobe** | **dieselben** Personen unter allen Bedingungen |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, vollständige Daten für jede Person |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Warum dieser Test?</b> Die Differenzen der Motivation sind <b>nicht</b> normalverteilt, sondern schief. Das hast du schon beim <a href="#wilcoxon-test">Wilcoxon-Test</a> gesehen. Deshalb verwenden wir den Friedman-Test.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation unterscheidet sich zwischen den drei Bedingungen nicht.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Motivation unterscheidet sich in mindestens einer Bedingung von den anderen.</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik_messwiederholung.csv`)
> 1. ANOVA ➜ Classical ➜ Repeated Measures ANOVA
> 2. Faktor *Musik* mit den Stufen *ohne*, *mit*, *schnell* anlegen und `Motivation_ohne`, `Motivation_mit`, `Motivation_schnell` zuordnen.
> 3. Den Bereich „Nonparametrics“ öffnen und *Musik* ins rechte Feld ziehen.
> 4. Im selben Bereich **Conover's post hoc tests** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Friedman Test**
 
<!-- data-type="none" -->
| Factor | χ² | df | p | Kendall's W |
| :-- | --: | --: | --: | --: |
| Musik | 32.65 | 2 | ≤ .001 | .82 |
 
**Conover's Post Hoc Comparisons – Musik**
 
<!-- data-type="none" -->
| Comparison | p<sub>bonf</sub> |
| :-- | --: |
| ohne – mit | ≤ .001 |
| ohne – schnell | ≤ .001 |
| mit – schnell | ≤ .001 |
 
**Mediane und mittlere Ränge**
 
<!-- data-type="none" -->
| Musik | N | Median | mittlerer Rang |
| :-- | --: | --: | --: |
| ohne | 20 | 3.13 | 1.13 |
| mit | 20 | 3.75 | 2.05 |
| schnell | 20 | 3.75 | 2.83 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe. Die Mediane bekommst du über Descriptives, die mittleren Ränge zeigt JASP nicht direkt an.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Omnibustest:</b> Die Prüfgröße χ² beträgt 32.65, und der <i>p</i>-Wert ist kleiner als .001. Mindestens eine Bedingung unterscheidet sich also signifikant von den anderen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Mittlere Ränge:</b> Der mittlere Rang beträgt ohne Musik 1.13, mit Musik 2.05 und mit schneller Musik 2.83. Bei fast allen Personen ist die Motivation also ohne Musik am niedrigsten und mit schneller Musik am höchsten.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Mediane:</b> Mit Musik und mit schneller Musik ist der Median gleich (3.75). Trotzdem unterscheiden sich die beiden Bedingungen signifikant. Das liegt daran, dass der Friedman-Test die Rangfolge <b>innerhalb jeder Person</b> vergleicht.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> Kendall's <i>W</i> beträgt .82. Das ist ein großer Effekt. Als Faustregel gelten Werte ab .1 als klein, ab .3 als mittel und ab .5 als groß.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Laufmotivation unterschied sich zwischen den drei Bedingungen, χ²(2) = 32.65, <i>p</i> ≤ .001, <i>W</i> = .82. Conover-Post-hoc-Tests (Bonferroni-korrigiert) zeigten, dass die Motivation von ohne Musik (<i>Mdn</i> = 3.13) über mit Musik (<i>Mdn</i> = 3.75) zu schneller Musik (<i>Mdn</i> = 3.75) jeweils signifikant anstieg (alle <i>p</i> ≤ .001).
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
## Zusammenhänge
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Zusammenhangshypothesen fragen nicht, ob sich Gruppen unterscheiden, sondern ob zwei Variablen <b>gemeinsam variieren</b> (<b>bivariater Zusammenhang</b>): Laufen Personen, die motivierter sind, auch weiter? Dafür brauchen wir keine Gruppen, sondern zwei Messwerte pro Person.
</div>
 
<div style="height: 15px;"></div>
 
<!-- data-type="none" -->
| Frage | normalverteilt ➜ **parametrisch** | nicht normalverteilt oder ordinal ➜ **nichtparametrisch** |
| :-- | :-- | :-- |
| Bivariater Zusammenhang: Wie stark hängen 2 Variablen zusammen? | [Pearson-Korrelation](#pearson-korrelation) (*r*) | [Spearman-Rangkorrelation](#spearman-rangkorrelation) (ρ) |
| Wie gut sagt eine Variable eine andere vorher? | [Lineare Regression](#lineare-regression) | – |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Zusammenhang von Motivation und Strecke</b> 🏃🏾‍♀️<br>
Wir nutzen wieder die Datei <code>ausdauer\_musik.csv</code> aus <a href="#zwei-unabhängige-gruppen">Variante A</a>. Dieses Mal teilen wir die 20 Personen nicht in Gruppen ein, sondern betrachten sie alle zusammen. Für jede Person gibt es zwei Werte: ihre <b>Motivation</b> und ihre <b>Strecke</b>.
</div>
 
<div style="height: 10px;"></div>
 
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Eine Korrelation sagt nichts über Ursache und Wirkung. Auch wenn motiviertere Personen weiter laufen, kann es umgekehrt sein (wer gut läuft, ist motivierter), oder eine dritte Variable (z. B. Musik oder Trainingszustand) beeinflusst beide.
</div>
 
<div style="height: 10px;"></div>
 
➜ Weiter zu: [Pearson-Korrelation](#pearson-korrelation) · [Spearman-Rangkorrelation](#spearman-rangkorrelation) · [Lineare Regression](#lineare-regression)
 
---
 
### Pearson-Korrelation
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Pearson-Korrelation <i>r</i> beschreibt, wie stark zwei metrische Variablen <b>linear</b> zusammenhängen. Sie liegt zwischen −1 (perfekt negativ) und +1 (perfekt positiv), 0 bedeutet kein linearer Zusammenhang.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Im Streudiagramm sieht man oft einen Trend, aber wie deutlich er ist, schätzt jede Person anders ein. Die Pearson-Korrelation fasst den Zusammenhang in einer Zahl zusammen. Der dazugehörige Test ist nötig, weil auch zwei Variablen, die nichts miteinander zu tun haben, in einer kleinen Stichprobe zufällig zusammenhängen können. Er prüft, ob der gefundene Zusammenhang stärker ist, als man es durch Zufall erwarten würde.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Hängen **zwei Variablen** linear zusammen? |
| 📏 **Daten** | beide Variablen metrisch |
| 👥 **Stichprobe** | zwei Messwerte pro Person |
| ✅ **Voraussetzungen** | beide Variablen annähernd normalverteilt, linearer Zusammenhang, keine starken Ausreißer |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Motivation und Strecke</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Warum dieser Test?</b> Der Shapiro-Wilk-Test ist weder für die Strecke (<i>p</i> ≥ .99) noch für die Motivation (<i>p</i> = .564) signifikant. Wir können also bei beiden Variablen von einer Normalverteilung ausgehen. Im Streudiagramm ist außerdem kein gebogener Verlauf zu sehen. Deshalb verwenden wir die Pearson-Korrelation.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Motivation und Strecke hängen nicht zusammen (ρ = 0).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Motivation und Strecke hängen zusammen (ρ ≠ 0).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. Regression ➜ Classical ➜ Correlation
> 2. *Motivation* und *Strecke* in das Feld „Variables“ ziehen.
> 3. Unter „Sample Correlation Coefficient“ **Pearson's r** anhaken.
> 4. **Report significance** anhaken.
> 5. Unter „Plots“ **Scatter plots** anhaken.
> 6. Unter „Assumption Checks“ die Prüfung auf Normalverteilung (Shapiro) anhaken.
 
<!--
data-type="scatterplot"
data-title="Streudiagramm: Motivation und Strecke (n = 20)"
data-xlabel="Motivation (1–5)"
data-ylabel="Strecke (m)"
-->
| Motivation | Strecke |
| --- | --- |
| 1.75 | 2350 |
| 3.5 | 2480 |
| 3.25 | 2410 |
| 4.25 | 2600 |
| 4 | 2290 |
| 3 | 2520 |
| 3.75 | 2450 |
| 2.5 | 2380 |
| 2 | 2550 |
| 2.25 | 2470 |
| 3.75 | 2500 |
| 2.5 | 2620 |
| 3 | 2480 |
| 4.75 | 2710 |
| 3.75 | 2440 |
| 4 | 2590 |
| 4.25 | 2650 |
| 4 | 2530 |
| 3 | 2760 |
| 3.5 | 2560 |
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Pearson's Correlations**
 
<!-- data-type="none" -->
| Variable | | Motivation | Strecke |
| :-- | :-- | --: | --: |
| Motivation | Pearson's r | — | |
| | p-value | — | |
| Strecke | Pearson's r | .30 | — |
| | p-value | .201 | — |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung:</b> Die Korrelation ist positiv (<i>r</i> = .30). Personen, die motivierter sind, laufen in unserer Stichprobe also tendenziell weiter.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Stärke:</b> Ein Wert von .30 steht für einen mittleren Zusammenhang. Als Faustregel gelten Werte ab .1 als klein, ab .3 als mittel und ab .5 als groß.</p>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> Der <i>p</i>-Wert beträgt .201 und ist damit größer als .05. Der Zusammenhang ist <b>nicht signifikant</b>, und die H0 wird beibehalten.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Erklärte Varianz:</b> Quadriert man die Korrelation, erhält man <i>r</i>² = .09. Rund 9 % der Unterschiede in der Strecke hängen also mit der Motivation zusammen.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Zwischen Laufmotivation und gelaufener Strecke bestand ein positiver, aber nicht signifikanter Zusammenhang, <i>r</i>(18) = .30, <i>p</i> = .201.
</div>
 
<div style="height: 15px;"></div>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Spearman-Rangkorrelation
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Spearman-Rangkorrelation ρ (rho) ist die nichtparametrische Alternative zur Pearson-Korrelation. Sie berechnet die Korrelation nicht mit den Messwerten, sondern mit deren <b>Rangplätzen</b>, und erfasst damit jeden gleichgerichteten (monotonen) Zusammenhang.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Die Pearson-Korrelation setzt metrische Daten und einen linearen Zusammenhang voraus und reagiert empfindlich auf Ausreißer. Sind die Daten ordinal oder nicht normalverteilt, kann sie den Zusammenhang verzerrt darstellen. Die Spearman-Rangkorrelation fragt nur, ob Personen mit einem höheren Rang in der einen Variable auch in der anderen einen höheren Rang haben.
</div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Hängen **zwei Variablen** monoton zusammen? |
| 📏 **Daten** | mindestens eine Variable ordinal oder nicht normalverteilt |
| 👥 **Stichprobe** | zwei Messwerte pro Person |
| ✅ **Voraussetzungen** | mindestens ordinale Daten, monotoner Zusammenhang |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Motivation und Strecke</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Warum dieser Test?</b> Die Motivation ist ein Mittelwert aus Likert-Items. Wer sie vorsichtig als <b>ordinal</b> behandelt, wählt die Spearman-Rangkorrelation.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Motivation und Strecke hängen nicht zusammen (ρ = 0).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Motivation und Strecke hängen zusammen (ρ ≠ 0).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. Regression ➜ Classical ➜ Correlation
> 2. *Motivation* und *Strecke* in das Feld „Variables“ ziehen.
> 3. **Spearman's rho** anhaken und **Pearson's r** abwählen.
> 4. **Report significance** anhaken.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Spearman's Correlations**
 
<!-- data-type="none" -->
| Variable | | Motivation | Strecke |
| :-- | :-- | --: | --: |
| Motivation | Spearman's rho | — | |
| | p-value | — | |
| Strecke | Spearman's rho | .32 | — |
| | p-value | .166 | — |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Richtung und Stärke:</b> Die Korrelation beträgt ρ = .32. Das ist ein positiver Zusammenhang mittlerer Stärke. Die Werte werden genauso eingeordnet wie bei der Pearson-Korrelation.</p>
<p style="margin: 0.5rem 0 0 0;"><b><i>p</i>-Wert:</b> Der <i>p</i>-Wert beträgt .166 und ist damit größer als .05. Der Zusammenhang ist nicht signifikant, und die H0 wird beibehalten.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Vergleich:</b> Die Pearson-Korrelation (<i>r</i> = .30) und die Spearman-Rangkorrelation (ρ = .32) kommen zum selben Ergebnis. Das ist typisch, wenn die Voraussetzungen für Pearson erfüllt sind.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Zwischen Laufmotivation und gelaufener Strecke bestand kein signifikanter Zusammenhang, ρ(18) = .32, <i>p</i> = .166.
</div>
 
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
### Lineare Regression
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Korrelation sagt, <b>wie stark</b> zwei Variablen zusammenhängen. Die lineare Regression geht einen Schritt weiter: Sie legt eine Gerade durch die Punktewolke und sagt damit vorher, <b>welchen Wert</b> die AV bei einem bestimmten Wert der UV vermutlich hat.
</div>
 
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Warum braucht es diesen Test?</b><br>
Eine Korrelation zeigt nur, dass zwei Variablen zusammenhängen. Oft möchte man mehr wissen, zum Beispiel: Wie viele Meter läuft eine Person vermutlich weiter, wenn ihre Motivation um einen Punkt höher ist? Die Regression beantwortet das mit einer Geradengleichung. Der Test prüft, ob die Steigung dieser Geraden von null abweicht, ob die UV also überhaupt etwas zur Vorhersage beiträgt.
</div>
 
$$
\text{Strecke} = b_0 + b_1 \cdot \text{Motivation}
$$
 
<!-- data-type="none" -->
| Begriff | Bedeutung |
| :-- | :-- |
| *b*<sub>0</sub> (Intercept) | vorhergesagte Strecke bei Motivation = 0 (oft nicht sinnvoll interpretierbar) |
| *b*<sub>1</sub> (Steigung) | um so viele Meter steigt die vorhergesagte Strecke pro Skalenpunkt Motivation |
| β (standardisiert) | Steigung in Standardabweichungen, bei einer UV gleich <i>r</i> |
| *R*² | Anteil der Streuung der AV, der durch die UV erklärt wird |
 
<div style="height: 10px;"></div>
 
<!-- data-type="none" -->
| Wann passt der Test? | |
| :-- | :-- |
| 🎯 **Fragestellung** | Lässt sich eine **AV durch eine (oder mehrere) UV vorhersagen**? |
| 📏 **Daten** | AV metrisch, UV metrisch (oder zweistufig) |
| 👥 **Stichprobe** | Messwerte aller Variablen pro Person |
| ✅ **Voraussetzungen** | linearer Zusammenhang, normalverteilte Residuen, gleichmäßige Streuung der Residuen |
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Sagt die Motivation die Strecke vorher?</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die Motivation sagt die Strecke nicht vorher. Die Steigung der Geraden ist also null (<i>b</i><sub>1</sub> = 0).</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Die Motivation sagt die Strecke vorher. Die Steigung der Geraden ist also nicht null (<i>b</i><sub>1</sub> ≠ 0).</p>
</div>
 
<div style="height: 15px;"></div>
 
> [!NOTE] **Durchführung in JASP** (Datei `ausdauer_musik.csv`)
> 1. Regression ➜ Classical ➜ Linear Regression
> 2. *Strecke* in „Dependent Variable“, *Motivation* in „Covariates“ ziehen.
> 3. Unter „Statistics“ **Estimates** und **Model fit** anhaken.
> 4. Unter „Plots“ **Residuals vs. predicted** und **Q-Q plot standardized residuals** anhaken, um die Voraussetzungen zu prüfen.
 
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
 
**Model Summary – Strecke**
 
<!-- data-type="none" -->
| Model | R | R² | Adjusted R² | RMSE |
| :-- | --: | --: | --: | --: |
| M₁ | .30 | .09 | .04 | 115.84 |
 
**ANOVA**
 
<!-- data-type="none" -->
| Model | | Sum of Squares | df | Mean Square | F | p |
| :-- | :-- | --: | --: | --: | --: | --: |
| M₁ | Regression | 23683.01 | 1 | 23683.01 | 1.77 | .201 |
| | Residual | 241536.99 | 18 | 13418.72 | | |
 
**Coefficients**
 
<!-- data-type="none" -->
| Model | | Unstandardized | Standard Error | Standardized | t | p |
| :-- | :-- | --: | --: | --: | --: | --: |
| M₁ | (Intercept) | 2373.35 | 111.19 | | 21.35 | ≤ .001 |
| | Motivation | 43.04 | 32.40 | .30 | 1.33 | .201 |
 
<div style="font-size: 0.8em; opacity: 0.7;">Nachgebaut im Stil der JASP-Ausgabe.</div>
 
</details>
 
<div style="height: 10px;"></div>
 
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Voraussetzungen:</b> Residuen sind die Abweichungen der gemessenen von den vorhergesagten Strecken. Der Shapiro-Wilk-Test ist für sie nicht signifikant (<i>p</i> = .823), wir können also von einer Normalverteilung ausgehen. Im Residuenplot ist außerdem kein Muster zu sehen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Gleichung:</b> Die Gerade lautet: Strecke = 2373 + 43 · Motivation. Ist die Motivation um einen Skalenpunkt höher, sagt das Modell eine um 43 m längere Strecke vorher.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Modell:</b> Das Modell erklärt nur 9 % der Streuung der Strecken (<i>R</i>² = .09). Der <i>p</i>-Wert beträgt .201 und ist damit größer als .05. Die Motivation sagt die Strecke also <b>nicht signifikant</b> vorher.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Vergleich:</b> Bei nur einer UV entspricht der Wert β = .30 genau der Pearson-Korrelation. Auch der <i>p</i>-Wert ist derselbe.</p>
</div>
 
<div style="height: 15px;"></div>
 
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Laufmotivation sagte die gelaufene Strecke nicht signifikant vorher, <i>b</i> = 43.04, <i>SE</i> = 32.40, β = .30, <i>t</i>(18) = 1.33, <i>p</i> = .201. Das Modell erklärte 9 % der Varianz der Strecke, <i>R</i>² = .09, <i>F</i>(1, 18) = 1.77, <i>p</i> = .201.
</div>
 
<div style="height: 15px;"></div>
 
<details>
<summary><b>👉 Ausblick: multiple Regression</b></summary>
 
Die Regression kann auch <b>mehrere</b> UV gleichzeitig aufnehmen, z. B. Motivation und Gruppe (ohne / mit Musik). Dann zeigt jedes <i>b</i>, welchen Beitrag eine UV leistet, wenn die anderen konstant gehalten werden. In JASP ziehst du dafür weitere Variablen in „Covariates“ (metrisch) oder „Factors“ (nominal).
 
</details>
 
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017); JASP Team (2024)
</div>
 
[⬅️ Zurück zum Entscheidungsbaum](#entscheidungsbaum)
 
---
 
## Check-Up
 
Beantworte die Fragen. Bei einigen Fragen hilft dir ein Hinweis, und nach dem Beantworten bekommst du eine kurze Erklärung.
 
<div style="height: 15px;"></div>
 
**Frage 1:** 40 verschiedene Personen laufen 12 Minuten, 20 mit und 20 ohne Musik. Die Strecken sind in beiden Gruppen normalverteilt. Welcher Test passt?
 
- [(X)] t-Test für unabhängige Stichproben
- [( )] t-Test für verbundene Stichproben
- [( )] Wilcoxon-Test
- [( )] Pearson-Korrelation
[[?]] Dieselben oder verschiedene Personen?
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Zwei Gruppen aus verschiedenen Personen, metrische und normalverteilte AV ➜ t-Test für unabhängige Stichproben.
 
</details>
 
**Frage 2:** Dieselben 20 Personen geben ohne und mit Musik ihre Motivation an. Der Shapiro-Wilk-Test für die Differenzen ergibt <i>p</i> ≤ .001. Welcher Test passt?
 
- [( )] t-Test für verbundene Stichproben
- [(X)] Wilcoxon-Test
- [( )] Mann-Whitney-U-Test
- [( )] Kruskal-Wallis-Test
[[?]] Abhängige Messungen, Normalverteilung verletzt.
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Zwei abhängige Messungen, die Differenzen sind nicht normalverteilt ➜ Wilcoxon-Test.
 
</details>
 
**Frage 3:** Eine ANOVA ergibt <i>F</i>(2, 27) = 15.75, <i>p</i> ≤ .001. Was weißt du jetzt?
 
- [( )] Alle drei Gruppen unterscheiden sich.
- [(X)] Mindestens zwei Gruppen unterscheiden sich.
- [( )] Die Daten sind normalverteilt.
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Der Omnibustest zeigt nur, dass es irgendwo einen Unterschied gibt. Welche Gruppen sich unterscheiden, zeigen erst die Post-hoc-Tests. Im Beispiel unterschieden sich Musik und schnelle Musik nicht.
 
</details>
 
**Frage 4:** Bei einer ANOVA mit Messwiederholung ist der Mauchly-Test signifikant (<i>p</i> = .035). Welche Zeile liest du?
 
- [( )] die Zeile „None“
- [(X)] die Zeile „Greenhouse-Geisser“
- [( )] gar keine, der Test ist ungültig
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Ein signifikanter Mauchly-Test zeigt, dass die Sphärizität verletzt ist. Die Greenhouse-Geisser-Korrektur passt die Freiheitsgrade an.
 
</details>
 
**Frage 5:** Zwischen Motivation und Strecke ergibt sich <i>r</i> = .30, <i>p</i> = .201. Welche Aussage stimmt?
 
- [( )] Motivation verursacht eine längere Strecke.
- [( )] Es gibt sicher keinen Zusammenhang.
- [(X)] Der Zusammenhang ist mittelstark, aber nicht signifikant.
[[?]] Effektstärke und p-Wert beantworten unterschiedliche Fragen.
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
<i>r</i> = .30 ist ein mittlerer Effekt, aber mit 20 Personen nicht signifikant. Ein nicht signifikantes Ergebnis beweist nicht, dass es keinen Zusammenhang gibt, und eine Korrelation sagt nichts über Ursache und Wirkung.
 
</details>
 
**Frage 6:** In einer Gruppe stoßen fast alle Motivationswerte an das obere Skalenende. Was folgt daraus?
 
- [( )] Die Daten sind besonders gut normalverteilt.
- [(X)] Die Normalverteilung ist vermutlich verletzt, ein nichtparametrischer Test ist sinnvoll.
- [( )] Die Gruppe muss aus der Auswertung entfernt werden.
 
<details>
<summary><b>👉 Erklärung</b></summary>
 
Ein Deckeneffekt erzeugt eine schiefe Verteilung. Im Beispiel C war deshalb der Kruskal-Wallis-Test die passende Wahl.
 
</details>
 
---
 
## Zusammenfassung
 
<div style="border: 2px solid #2b6cb0; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Test auswählen</b><br>
Der Entscheidungsbaum fragt nach der Hypothese (Unterschied oder Zusammenhang), dem Studiendesign (Anzahl, unabhängig oder abhängig) und zuletzt nach der Normalverteilung (parametrisch oder nichtparametrisch).
</div>
<div style="border: 2px solid #c05621; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Unterschiede</b><br>
Bei zwei Gruppen bzw. Messungen: t-Tests, Mann-Whitney-U-Test oder Wilcoxon-Test (in JASP unter <i>T-Tests</i>). Bei mehr als zwei: erst der Omnibustest (ANOVA, Kruskal-Wallis, Friedman), dann Post-hoc-Tests (in JASP unter <i>ANOVA</i>).
</div>
<div style="border: 2px solid #805ad5; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Zusammenhänge</b><br>
Pearson (<i>r</i>) oder Spearman (ρ) beschreiben die Stärke eines Zusammenhangs, die lineare Regression sagt eine Variable aus einer anderen vorher (in JASP unter <i>Regression</i>). Korrelation ist keine Kausalität.
</div>
<div style="border: 2px solid #2f855a; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Berichten</b><br>
Zu jedem Ergebnis gehören Kennwerte (<i>M</i> und <i>SD</i> oder <i>Mdn</i>), Prüfgröße mit Freiheitsgraden, <i>p</i>-Wert und Effektstärke, auch wenn das Ergebnis nicht signifikant ist.
</div>
 
---
 
## Ausblick
 
<div style="border-left: 6px solid #4e66bd; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; font-size: 1.05em;">
Du kannst jetzt eine Fragestellung vom Datensatz bis zum fertigen Ergebnis bearbeiten: Daten vorbereiten und beschreiben, Voraussetzungen prüfen, den passenden Test auswählen, in JASP durchführen und nach APA berichten.<br><br>
Im Forschungskreislauf folgt als letzter Schritt <b>Berichten & Präsentieren</b>. Dort ordnest du deine Ergebnisse in Theorie und Forschungsstand ein, benennst die Grenzen deiner Untersuchung und leitest neue Forschungsfragen ab. Wie du die Literatur dafür richtig angibst, lernst du im Kurs <a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/06_Wissenschaftliches_Zitieren.md" target="_blank"><i>Richtig wissenschaftlich zitieren</i></a>.
</div>
<div style="text-align: center; font-size: 1.2em; font-weight: bold; color: #4e66bd; margin-top: 1.2rem;">
🎵 Hat Musik einen Einfluss auf die Ausdauerleistung? 🏃
</div>
<div style="text-align: center; margin-top: 0.6rem;">
In unserem fiktiven Beispiel ja: Mit Musik wurde weiter gelaufen als ohne, sowohl im Gruppenvergleich als auch bei denselben Personen. Ob motiviertere Personen weiter laufen, bleibt mit 20 Personen offen.
</div>
 
---
 
## Literatur
 
Cohen, J. (1988). <i>Statistical power analysis for the behavioral sciences</i> (2nd ed.). Lawrence Erlbaum.
 
Döring, N. & Bortz, J. (2016). <i>Forschungsmethoden und Evaluation in den Sozial- und Humanwissenschaften</i> (5. Aufl.). Springer.
 
Eid, M., Gollwitzer, M. & Schmitt, M. (2017). <i>Statistik und Forschungsmethoden</i> (5. Aufl.). Beltz.
 
JASP Team (2024). <i>JASP</i> (Version 0.19) [Computer software]. https://jasp-stats.org/
 
Tomczak, M. & Tomczak, E. (2014). The need to report effect size estimates revisited. An overview of some recommended measures of effect size. <i>Trends in Sport Sciences, 21</i>(1), 19–25.
 
=======
>>>>>>> 2b2d6118bcf1a658994653cb37122e8166051882:05_Unterschiede_und_Zusammenhaenge_analysieren.md
