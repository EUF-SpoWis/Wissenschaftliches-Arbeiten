<!--
author: Swantje Brandt
email: swantje.brandt@uni-flensburg.de
version: 0.0.1
language: de
narrator: Deutsch Female

import:  https://raw.githubusercontent.com/EUF-SpoWis/M1_Einfuehrung_Sportwissenschaft/refs/heads/main/config.md

link:   https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css
        https://cdn.jsdelivr.net/gh/EUF-SpoWis/Wissenschaftliches-Arbeiten@main/Lia-Anpassungen/Ausblendungen.css

-->

## Daten auswerten



[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/04_Grundlage_Statistische_Tests.md)

| Parameter                | Kursinformationen |
| ------------------------ | ----------------- |
| **Veranstaltung:**       | `Wissenschaftliches Arbeiten` |
| **Semester:**            | `semesterübergreifend` |
| **Hochschule:**          | `Europa-Universität Flensburg` |
| **Inhalte:**             | `Daten auswerten mit JASP` |
| **Link auf GitHub:**     | https://github.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/blob/main/04_Grundlage_Statistische_Tests.md |
| **Autoren:**             | Swantje Brandt & Tim Heemsoth |

> (c) Alle Rechte vorbehalten.

 
---
 
## Inhalt des Kurses
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Im Grundlagenkurs hast du den Forschungskreislauf kennengelernt und Daten zum 12-Minuten-Lauf mit und ohne Musik erhoben. In diesem Kurs geht es darum, diese Daten auszuwerten: Du beschreibst sie zuerst und lernst dann, wie statistische Tests prüfen, ob ein Ergebnis mehr als Zufall ist. Folgende Inhalte begegnen dir auf den nachfolgenden Seiten:
</div>

<div style="height: 15px;"></div>

<section>
- **Grundlagen**
        - Deskriptive und inferenzielle Statistik
- **Daten vorbereiten**
        - Nutzung einer Datenauswertungssoftware
- **Daten beschreiben**
        - Kennwerte und Grafiken
- **Skalen bilden**
        - Reliabilität und Skalenmittelwerte
- **Hypothesen testen**
        - Grundidee und Auswahl statistischer Tests
- **Voraussetzungen prüfen**
        - Normalverteilung und nichtparametrische Alternativen
- **Check-Up**
        - Fragen zu allen Kapiteln
</section>

## Lesehinweise für den Kurs
 
<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 In diesen Boxen stehen Hinweise, um den Ablauf des Kurses besser zu verstehen. Sie tauchen auf, wenn du den Kurs in den Lehrbuchmodus stellst. Klicke dafür oben rechts auf das Sprechblasensymbol.
</div>
<div style="height: 15px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ Gelbe Boxen 🏃🏾‍♀️<br>
In den gelben Boxen findest du wie im Grundlagenkurs das Anwendungsbeispiel zum Einfluss von Musik auf die <b>Ausdauerleistung</b>. An ihm wird jeder Auswertungsschritt gezeigt.
</div>
<div style="height: 15px;"></div>
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; color: #1f2933;">
✍️ <b>Musterbericht (APA)</b><br>
In diesen lila Boxen findest du Beispiele, wie du ein Ergebnis in einer wissenschaftlichen Arbeit berichtest. APA steht für <i>American Psychological Association</i>. Ihre Richtlinien legen fest, wie Ergebnisse und Quellen einheitlich angegeben werden. Kennwerte stehen zum Beispiel mit ihrer Abkürzung in Klammern: (<i>M</i> = 2450 m, <i>SD</i> = 94.75).
</div>
<div style="height: 15px;"></div>

<details>
<summary><b>👉 Ausklappbare Bereiche (klicken) </b></summary>

 Hinter den ausklappbaren Bereichen findest du Vertiefungen, Rechenwege und Musterlösungen zum selbstständigen Erarbeiten.
</details>



## Ablaufdiagramm
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier siehst du die Schritte der Auswertung. Sie gehören zum Schritt „Auswerten & Interpretieren“ aus dem Forschungskreislauf des Grundlagenkurses. Diese Schritte gehen wir nun Stück für Stück durch.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Daten vorbereiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Datendatei anlegen</li>
<li style="margin-top:5px;">In Datenauswertungssoftware öffnen</li>
<li style="margin-top:5px;">Skalenniveau prüfen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Daten beschreiben</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Lage- und Streuungsmaße berechnen</li>
<li style="margin-top:5px;">Grafiken erstellen</li>
<li style="margin-top:5px;">Ergebnisse berichten</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Skalen bilden</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Items umpolen</li>
<li style="margin-top:5px;">Reliabilität prüfen</li>
<li style="margin-top:5px;">Skalenmittelwert bilden</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Hypothesen testen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Logik statistischer Tests verstehen</li>
<li style="margin-top:5px;">Alpha- und Beta-Fehler unterscheiden</li>
<li style="margin-top:5px;">p-Wert und Effektstärke interpretieren</li>
<li style="margin-top:5px;">Passenden Test auswählen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Voraussetzungen prüfen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Normalverteilung prüfen</li>
<li style="margin-top:5px;">Nichtparametrische Alternativen kennen</li>
<li style="margin-top:5px;">Test festlegen</li>
</ul>
</div>
</div>
</div>
<p style="text-align:center; color:#617080; font-size:13px;">Auswerten & Interpretieren · Schritt für Schritt</p>
 
## Einstiegsbeispiel
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Wie im Grundlagenkurs begleitet dich das Musikbeispiel durch den ganzen Kurs. Hier findest du noch einmal die Fragestellung, das Studiendesign und die erhobenen Daten.
</div>
<div style="height: 15px;"></div>
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 15px; margin: 20px 0;">
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🎯</div>
<div style="text-align: center; font-size: 1.1em;"><b>Fragestellung</b></div>
<div style="font-size: 0.9em;">Inwieweit laufen Sportstudierende <b>mit Musik</b> weiter als <b>ohne Musik</b>?</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">👥</div>
<div style="text-align: center; font-size: 1.1em;"><b>Studiendesign</b></div>
<div style="font-size: 0.9em;">20 Sportstudierende werden zufällig zwei Gruppen zugeteilt und laufen einen <b>Cooper-Test</b> (12 Minuten): Gruppe 1 ohne, Gruppe 2 mit Musik.</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📏</div>
<div style="text-align: center; font-size: 1.1em;"><b>Variablen</b></div>
<div style="font-size: 0.9em;"><b>UV:</b> Musik (ohne / mit), nominalskaliert<br><b>AV:</b> gelaufene Strecke in Metern, verhältnisskaliert</div>
</div>
</div>


<details>
<summary><b>👉 Klicke hier, um die Rohdaten zu sehen.</b></summary>

<!-- data-type="none" -->
| Person | Gruppe | Strecke (m) |
| :---: | :---: | :---: |
| 1 | ohne Musik | 2350 |
| 2 | ohne Musik | 2480 |
| 3 | ohne Musik | 2410 |
| 4 | ohne Musik | 2600 |
| 5 | ohne Musik | 2290 |
| 6 | ohne Musik | 2520 |
| 7 | ohne Musik | 2450 |
| 8 | ohne Musik | 2380 |
| 9 | ohne Musik | 2550 |
| 10 | ohne Musik | 2470 |
| 11 | mit Musik | 2500 |
| 12 | mit Musik | 2620 |
| 13 | mit Musik | 2480 |
| 14 | mit Musik | 2710 |
| 15 | mit Musik | 2440 |
| 16 | mit Musik | 2590 |
| 17 | mit Musik | 2650 |
| 18 | mit Musik | 2530 |
| 19 | mit Musik | 2760 |
| 20 | mit Musik | 2560 |
 
</details>
<div style="height: 15px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
Aus 20 einzelnen Zahlen lässt sich kaum ablesen, ob Musik einen Unterschied macht. Wir brauchen Kennwerte, die die Daten <b>zusammenfassen</b>, und ein Verfahren, das prüft, ob ein Unterschied <b>mehr als Zufall</b> ist.
</div>

 
## Grundlagen
 
<section>
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Zunächst geht es darum, zwei zentrale Bereiche der Statistik zu unterscheiden: die deskriptive und die inferenzielle Statistik. Beide beantworten unterschiedliche Fragen und werden nacheinander eingesetzt.
</div>
<div style="height: 15px;"></div>
<div style="border: 2px solid #090ceb; border-radius: 12px; padding: 0.8rem 1.3rem;">
<span style="font-size: 1.2em;">Die Statistik hat zwei zentrale Bereiche: die <b>deskriptive (beschreibende)</b> und die <b>inferenzielle (schließende)</b> Statistik.</span>
</div>
<div style="height: 15px;"></div>
> [!TIP] 📊 Deskriptive Statistik (beschreibend)
> Fasst die Daten der <b>Stichprobe</b> beschreibend zusammen, mit Kennwerten (z. B. Mittelwert) und Grafiken (z. B. Boxplot).<br>
> z. B. „Die Gruppe mit Musik lief im Mittel 2584 m, die Gruppe ohne Musik 2450 m.“
 
> [!TIP] 🔬 Inferenzielle Statistik (schließend)
> Prüft, ob sich Ergebnisse der Stichprobe auf die <b>Population</b> übertragen lassen, mit statistischen Tests, <i>p</i>-Werten und Effektstärken. So wird geprüft, ob ein deskriptiv vorhandener Unterschied mehr als Zufall ist.<br>
> z. B. „Der Unterschied von 134 m ist statistisch signifikant (p = .007) und damit vermutlich nicht nur zufällig entstanden.“
 
<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Die deskriptive Statistik ist immer der erste Schritt. Bevor getestet wird, müssen die Daten beschrieben werden.
</div>
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>
</section>

 
## Daten vorbereiten
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Kennwerte und Tests werden heute fast immer mit einer Software berechnet. Bevor es inhaltlich losgeht, bringen wir deshalb die Daten in die Software JASP.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Daten vorbereiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Datendatei anlegen</li>
<li style="margin-top:5px;">In Datenauswertungssoftware öffnen</li>
<li style="margin-top:5px;">Skalenniveau prüfen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Daten beschreiben</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Lage- und Streuungsmaße berechnen</li>
<li style="margin-top:5px;">Grafiken erstellen</li>
<li style="margin-top:5px;">Ergebnisse berichten</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Skalen bilden</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Items umpolen</li>
<li style="margin-top:5px;">Reliabilität prüfen</li>
<li style="margin-top:5px;">Skalenmittelwert bilden</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Hypothesen testen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Logik statistischer Tests verstehen</li>
<li style="margin-top:5px;">Alpha- und Beta-Fehler unterscheiden</li>
<li style="margin-top:5px;">p-Wert und Effektstärke interpretieren</li>
<li style="margin-top:5px;">Passenden Test auswählen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Voraussetzungen prüfen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Normalverteilung prüfen</li>
<li style="margin-top:5px;">Nichtparametrische Alternativen kennen</li>
<li style="margin-top:5px;">Test festlegen</li>
</ul>
</div>
</div>
</div>
<p style="text-align:center; color:#617080; font-size:13px;">Auswerten & Interpretieren · Schritt für Schritt</p>

 
### Die Software "Just Another Statistic Program" (JASP)
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier lernst du JASP kennen und erfährst, in welcher Form die Daten vorliegen müssen.
</div>
<div style="height: 15px;"></div>
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 15px; margin: 20px 0;">
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">💻</div>
<div style="text-align: center; font-size: 1.1em;"><b>Was ist JASP?</b></div>
<div style="font-size: 0.9em;">Kostenlose Open-Source-Statistiksoftware für Windows, macOS und Linux. Download über <a href="https://jasp-stats.org/">jasp-stats.org</a>.</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📋</div>
<div style="text-align: center; font-size: 1.1em;"><b>Aussehen der Daten</b></div>
<div style="font-size: 0.9em;"><b>Jede Zeile ist eine Person, jede Spalte eine Variable.</b> Die erste Zeile enthält die Variablennamen.</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📄</div>
<div style="text-align: center; font-size: 1.1em;"><b>Dateiformat</b></div>
<div style="font-size: 0.9em;">Das CSV -Dateiformat ist ein einfaches Dateiformat für Tabellen: Die Werte einer Zeile sind durch Kommas getrennt. Es ist aber auch möglich die Daten direkt in JASP einzugeben</div>
</div>
</div>
!?[Allgemeine Einführung in JASP](https://youtu.be/2lGMEnK6f2A)
 
---
 
### Datendatei anlegen und öffnen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier legst du die Datendatei für das Musikbeispiel selbst an und öffnest sie in JASP. Die Spalten M1 bis M4 brauchst du erst später: Sie enthalten die Antworten auf einen Motivationsfragebogen (Kapitel <i>Skalen bilden</i>).
</div>
<div style="height: 15px;"></div>
> [!NOTE] **Aufgabe**
> 1. Klappe unten die CSV-Daten auf und kopiere den gesamten Text.
> 2. Öffne einen einfachen Texteditor (z. B. Editor unter Windows, TextEdit unter macOS im Modus „Reiner Text“).
> 3. Füge den Text ein und speichere die Datei als `ausdauer_musik.csv`. Achte darauf, dass die Endung `.csv` lautet und nicht `.txt`.
> 4. Öffne die Datei in JASP: Menü oben links (☰) ➜ Open ➜ Computer ➜ Browse ➜ `ausdauer_musik.csv`.
 
<details>
<summary><b>👉 Klicke hier, um die CSV-Daten zum Kopieren zu sehen.</b></summary>
``` text
Person,Gruppe,Strecke,M1,M2,M3,M4
1,ohne Musik,2350,1,2,4,2
2,ohne Musik,2480,4,3,2,3
3,ohne Musik,2410,4,2,2,3
4,ohne Musik,2600,5,5,3,4
5,ohne Musik,2290,4,4,2,4
6,ohne Musik,2520,3,3,3,3
7,ohne Musik,2450,4,3,2,4
8,ohne Musik,2380,3,2,4,3
9,ohne Musik,2550,2,1,4,3
10,ohne Musik,2470,2,2,3,2
11,mit Musik,2500,5,3,3,4
12,mit Musik,2620,2,3,3,2
13,mit Musik,2480,3,3,3,3
14,mit Musik,2710,5,5,1,4
15,mit Musik,2440,4,4,2,3
16,mit Musik,2590,4,4,3,5
17,mit Musik,2650,5,4,3,5
18,mit Musik,2530,4,4,3,5
19,mit Musik,2760,3,4,4,3
20,mit Musik,2560,4,3,2,3
```
 
</details>
<div style="height: 15px;"></div>
<span style="font-size: 1.1em;"><b>Skalenniveau in JASP prüfen</b></span>
 
JASP schätzt das Skalenniveau jeder Spalte. Das Symbol im Spaltenkopf zeigt es an. Ein Klick auf das Symbol ändert es.
 
| Symbol | JASP-Bezeichnung | Skalenniveau |
| :-: | :-- | :-- |
| 📏 Lineal | Scale | metrisch (intervall- oder verhältnisskaliert) |
| 📶 Balken | Ordinal | ordinal |
| ⚪ drei Kreise | Nominal | nominal |


<details>
<summary><b>👉 Vertiefung: Skalenarten</b></summary>

>[!TIP] Nominalskala
> Die Werte sind **Namen oder Kategorien**. Man kann sie nur unterscheiden und zählen.
> - Beispiel: Die Variable *Bedingung* hat die Ausprägungen „ohne tägliche Sportstunde“ und „mit täglicher Sportstunde“.
> - Ein Zahlencode (0 = ohne, 1 = mit) ändert nichts daran: Die Zahlen sind nur Etiketten.

>[!TIP] Ordinalskala
> Die Werte lassen sich **ordnen**, aber die Abstände zwischen ihnen sind nicht gleich groß.
> - Beispiel: Platz 1, 2 und 3 bei einem Lauf. Der Abstand von Platz 1 zu 2 kann 5 m betragen, der von Platz 2 zu 3 aber 80 m.
> - Auch Antworten auf Ratingskalen (0 = trifft nicht zu, ... 3 = trifft zu) sind streng genommen ordinal. In der Praxis werden sie aber oft wie intervallskalierte Daten behandelt.

>[!TIP] Intervallskala
> Die Abstände zwischen den Werten sind **gleich groß**, der Nullpunkt ist aber willkürlich festgelegt.
> - Beispiel: Zwischen 10 °C und 20 °C liegt ein Unterschied von 10 Grad, genauso zwischen 20 °C und 30 °C.
> - Aber: 20 °C ist **nicht** „doppelt so warm“ wie 10 °C, denn 0 °C bedeutet nicht „keine Temperatur“.

>[!TIP] Verhältnisskala
> Es gibt einen **echten Nullpunkt**, deshalb sind auch Verhältnisse sinnvoll.
> - Beispiel: 3000 m ist doppelt so weit wie 1500 m. 0 m bedeutet „keine Strecke gelaufen“.


</details>


 
<div style="height: 10px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
Prüfe, ob JASP das Skalenniveau richtig erkannt hat. Die Variable <b>Gruppe</b> muss auf <i>Nominal</i> stehen, weil „ohne Musik“ und „mit Musik“ nur Kategorien sind. Die Variable <b>Strecke</b> muss auf <i>Scale</i> stehen, weil sie in Metern gemessen wurde und damit metrisch ist.
</div>
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 JASP Team (2024)
</div>

---
 
## Daten beschreiben
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Daten liegen jetzt in JASP. Als Erstes beschreiben wir sie mit Kennwerten und Grafiken.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Daten vorbereiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Datendatei anlegen</li>
<li style="margin-top:5px;">In JASP öffnen</li>
<li style="margin-top:5px;">Skalenniveau prüfen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Daten beschreiben</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Lage- und Streuungsmaße berechnen</li>
<li style="margin-top:5px;">Grafiken erstellen</li>
<li style="margin-top:5px;">Ergebnisse berichten</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Skalen bilden</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Items umpolen</li>
<li style="margin-top:5px;">Reliabilität prüfen</li>
<li style="margin-top:5px;">Skalenmittelwert bilden</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Hypothesen testen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Logik statistischer Tests verstehen</li>
<li style="margin-top:5px;">Alpha- und Beta-Fehler unterscheiden</li>
<li style="margin-top:5px;">p-Wert und Effektstärke interpretieren</li>
<li style="margin-top:5px;">Passenden Test auswählen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Voraussetzungen prüfen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Normalverteilung prüfen</li>
<li style="margin-top:5px;">Nichtparametrische Alternativen kennen</li>
<li style="margin-top:5px;">Test festlegen</li>
</ul>
</div>
</div>
</div>
<p style="text-align:center; color:#617080; font-size:13px;">Auswerten & Interpretieren · Schritt für Schritt</p>

---
 
### Kennwerte
 
<section>
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die wichtigsten Kennwerte kennst du schon aus dem Grundlagenkurs. Sie beantworten zwei Fragen: <b>Wo liegt die Mitte?</b> (Lagemaße) und <b>Wie stark unterscheiden sich die Werte?</b> (Streuungsmaße). Neu hinzu kommen die Quartile.
</div>
<div style="height: 15px;"></div>


| Kennwert | Bedeutung | Skala mindestens | Abkürzung |
| :--- | :--- | :--- | :--- |
| **Mittelwert** | Summe aller Werte geteilt durch die Anzahl der Werte | Intervallskala | *M* |
| **Median** | Mittlerer Wert der sortierten Daten; teilt die Verteilung in zwei Hälften | Ordinalskala | *Mdn* |
| **Modus** | Häufigster Wert bzw. häufigste Kategorie | Nominalskala | *Mo* |
| **Spannweite** | Differenz zwischen größtem und kleinstem Wert | Intervallskala | *R* |
| **Standardabweichung** | Durchschnittliche Abweichung der Werte vom Mittelwert, in der Einheit der Daten | Intervallskala | *SD* |
| **Quartile** *(neu)* | Teilen die sortierten Daten in vier gleich große Teile (25., 50., 75. Perzentil) | Ordinalskala | *Q1, Q2, Q3* |

<div style="height: 10px;"></div>
 
<div style="height: 10px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Gruppe ohne Musik</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Mittelwert:</b> Die Gruppe ohne Musik lief im Mittel 2450 m.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Median:</b> Der mittlere Wert der sortierten Strecken liegt bei 2460 m. Die eine Hälfte der Gruppe lief also weniger als 2460 m, die andere Hälfte mehr.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Spannweite:</b> Zwischen der kürzesten Strecke (2290 m) und der längsten Strecke (2600 m) liegen 310 m.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Standardabweichung:</b> Die Standardabweichung beträgt 94.75 m. Die einzelnen Strecken weichen also im Mittel um etwa 95 m vom Mittelwert ab.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Quartile:</b> Das erste Quartil liegt bei 2387.5 m und das dritte Quartil bei 2510 m. Die mittleren 50 % der Strecken liegen also zwischen diesen beiden Werten. Das zweite Quartil entspricht dem Median (2460 m).</p>
</div>
<div style="height: 15px;"></div>
<details>
<summary><b>👉 Vertiefung: Mittelwert oder Median?</b></summary>

>[!TIP] Mittelwert
> Nutzt alle Werte und ist deshalb empfindlich gegenüber Ausreißern.<br>
> Beispiel: Läuft eine Person der Gruppe ohne Musik wegen einer Verletzung nur 400 m, sinkt der Mittelwert stark.
 
>[!TIP] Median
> Hängt nur von der Reihenfolge der Werte ab und ist deshalb robust gegenüber Ausreißern.<br>
> Beispiel: Der Median ändert sich durch den 400-m-Lauf kaum.
 
</details>
<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Liegen Mittelwert und Median nah beieinander, ist die Verteilung annähernd symmetrisch. Liegen sie weit auseinander, ist sie schief oder es gibt Ausreißer.
</div>
<div style="height: 10px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>
</section>

---
 
### Grafiken
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Grafiken zeigen auf einen Blick, wie die Werte verteilt sind und wie sich Gruppen unterscheiden. Zwei Grafiken brauchst du in diesem Kurs immer wieder.
</div>
<div style="height: 15px;"></div>
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 15px; margin: 20px 0;">
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📊</div>
<div style="text-align: center; font-size: 1.1em;"><b>Histogramm</b></div>
<div style="text-align: center; font-style: italic; color: #4a5568; margin: 6px 0 8px 0;">„Wie sind die Werte verteilt?“</div>
<div style="font-size: 0.9em;">Zeigt, wie häufig Werte in bestimmten Bereichen vorkommen (z. B. 2300–2400 m). So erkennst du die <b>Form der Verteilung</b>: symmetrisch, schief, mit einem oder mehreren Gipfeln.</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📦</div>
<div style="text-align: center; font-size: 1.1em;"><b>Boxplot</b></div>
<div style="text-align: center; font-style: italic; color: #4a5568; margin: 6px 0 8px 0;">„Wie unterscheiden sich Gruppen?“</div>
<div style="font-size: 0.9em;">Die Box umfasst die mittleren 50 %, der Strich in der Box ist der Median. Die Linien („Whisker“) reichen bis zu den übrigen Werten, Ausreißer erscheinen als einzelne Punkte.</div>
</div>
</div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>

<b>Aufgabe:</b> Sieh dir das Histogramm und den Boxplot zu den Strecken an. Über den Knopf an der Tabelle wechselst du zwischen Werten und Grafik. Wie unterscheiden sich die beiden Gruppen?

<!--
data-type="barchart"
data-show="true"
data-title="Histogramm: gelaufene Strecke im Cooper-Test"
data-xlabel="Strecke (m)"
data-ylabel="Anzahl Personen"
-->
| Strecke (m) | ohne Musik | mit Musik |
| --- | --- | --- |
| 2250–2349 | 1 | 0 |
| 2350–2449 | 3 | 1 |
| 2450–2549 | 4 | 3 |
| 2550–2649 | 2 | 3 |
| 2650–2749 | 0 | 2 |
| 2750–2849 | 0 | 1 |


<!--
data-type="boxplot"
data-show="true"
data-title="Boxplot: gelaufene Strecke im Cooper-Test"
data-ylim="2200,2800"
data-ylabel="Strecke (m)"
-->
| ohne Musik | mit Musik |
| --- | --- |
| 2350 | 2500 |
| 2480 | 2620 |
| 2410 | 2480 |
| 2600 | 2710 |
| 2290 | 2440 |
| 2520 | 2590 |
| 2450 | 2650 |
| 2380 | 2530 |
| 2550 | 2760 |
| 2470 | 2560 |

<details>
<summary><b>👉 Klicke hier, um die Lösung zu sehen.</b></summary>

Das Histogramm zeigt, dass die Strecken der Gruppe mit Musik insgesamt weiter rechts liegen, also bei größeren Werten. Im Boxplot liegt die Box der Gruppe mit Musik höher. Beide Boxen sind ähnlich groß, die Strecken streuen in beiden Gruppen also ähnlich stark.

</details>

</div>

---

 
### Deskriptive Statistik in JASP
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Jetzt berechnest du die Kennwerte und Grafiken für beide Gruppen in JASP. Voraussetzung: Die Datei <code>ausdauer_musik.csv</code> ist geöffnet.
</div>
<div style="height: 15px;"></div>
>[!TIP] 🧪 1. Analyse öffnen
> In der oberen Leiste: Descriptives ➜ Descriptive Statistics.
 
>[!TIP] 🔗 2. Variablen zuweisen
> *Strecke* in das Feld „Variables“ ziehen, Gruppe in das Feld „Split“. So werden alle Kennwerte getrennt für jede Gruppe berechnet.
 
>[!TIP] 📈 3. Kennwerte und Grafiken wählen
> Unter „Statistics“ **Quartile** anhaken, unter „Customizable Plots“ **Boxplots**, **Scatterplots** oder **Frequency plots** auswählen, je nachdem, was du haben möchtest.
 
<div>
<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>
<div style="overflow-x: auto; background: #ffffff; border: 1px solid #cbd5e1; border-radius: 8px; padding: 10px; margin: 10px 0; color: #1f2933; font-size: 0.85em;">
<div style="font-weight: bold; margin-bottom: 6px;">Descriptive Statistics</div>
<table style="border-collapse: collapse; width: 100%; font-variant-numeric: tabular-nums;">
<tr><th style="padding: 6px 10px; text-align: right; border-bottom: 2px solid #94a3b8;"></th><th style="padding: 6px 10px; text-align: right; border-bottom: 2px solid #94a3b8;">Strecke (ohne Musik)</th><th style="padding: 6px 10px; text-align: right; border-bottom: 2px solid #94a3b8;">Strecke (mit Musik)</th></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">Valid</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">10</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">10</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">Median</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2460,00</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2575,00</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">Mean</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2450,00</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2584,00</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">Std. Deviation</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">94,75</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">102,55</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">Variance</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">8977,78</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">10515,56</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">Range</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">310,00</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">320,00</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">Minimum</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2290,00</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2440,00</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">Maximum</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2600,00</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2760,00</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">25th percentile</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2387,50</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2507,50</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">50th percentile</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2460,00</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2575,00</td></tr>
<tr><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">75th percentile</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2510,00</td><td style="padding: 6px 10px; text-align: right; border-bottom: 1px solid #e2e8f0;">2642,50</td></tr>
</table>
</div>
<div style="font-size: 0.8em; opacity: 0.7; margin-bottom: 10px;">Fiktive Daten, nachgebaut im Stil der JASP-Ausgabe.</div>
</details>
</div>

<div style="height: 10px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Mittelwert:</b> Die Gruppe mit Musik lief im Mittel 2584 m, die Gruppe ohne Musik 2450 m. Mit Musik wurde also im Mittel <b>134 m weiter</b> gelaufen.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Median:</b> In beiden Gruppen liegen Mittelwert und Median nah beieinander. Das spricht dafür, dass die Strecken in beiden Gruppen annähernd symmetrisch verteilt sind.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Streuung:</b> Die Standardabweichung beträgt mit Musik 102.55 m und ohne Musik 94.75 m. Die Strecken streuen also in beiden Gruppen ähnlich stark.</p>
</div>
<div style="height: 15px;"></div>
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
Die Teilnehmenden, die mit Musik liefen, legten im Cooper-Test im Mittel eine größere Strecke zurück (*M* = 2584 m, *SD* = 102.55) als die Teilnehmenden ohne Musik (*M* = 2450 m, *SD* = 94.75).
</div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Ob der Unterschied von 134 m nur zufällig zustande gekommen ist, kann die deskriptive Statistik <b>nicht</b> beantworten. Dafür brauchen wir einen <b>statistischen Test</b> (Kapitel <i>Hypothesen testen</i>).
</div>
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Döring & Bortz (2016); JASP Team (2024)
</div>


!?[Deskriptive Statistik in JASP](https://youtu.be/BFPT4KGaz60)


 

---

## Skalen bilden
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Nicht alle Merkmale lassen sich so direkt messen wie eine Laufstrecke. Merkmale wie Motivation werden mit einem Fragebogen erfasst. Bevor man mit solchen Daten rechnet, muss man prüfen, ob der Fragebogen zuverlässig misst.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Daten vorbereiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Datendatei anlegen</li>
<li style="margin-top:5px;">In JASP öffnen</li>
<li style="margin-top:5px;">Skalenniveau prüfen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Daten beschreiben</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Lage- und Streuungsmaße berechnen</li>
<li style="margin-top:5px;">Grafiken erstellen</li>
<li style="margin-top:5px;">Ergebnisse berichten</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Skalen bilden</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Items umpolen</li>
<li style="margin-top:5px;">Reliabilität prüfen</li>
<li style="margin-top:5px;">Skalenmittelwert bilden</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Hypothesen testen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Logik statistischer Tests verstehen</li>
<li style="margin-top:5px;">Alpha- und Beta-Fehler unterscheiden</li>
<li style="margin-top:5px;">p-Wert und Effektstärke interpretieren</li>
<li style="margin-top:5px;">Passenden Test auswählen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Voraussetzungen prüfen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Normalverteilung prüfen</li>
<li style="margin-top:5px;">Nichtparametrische Alternativen kennen</li>
<li style="margin-top:5px;">Test festlegen</li>
</ul>
</div>
</div>
</div>
<p style="text-align:center; color:#617080; font-size:13px;">Auswerten & Interpretieren · Schritt für Schritt</p>

### Umpolen von Items
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Im Grundlagenkurs hast du Likert-Skalen und das Gütekriterium Reliabilität kennengelernt. Hier geht es darum, wie man die Reliabilität eines Fragebogens <b>berechnet</b>. Vorher müssen negativ gepolte Items umgepolt werden.
</div>

<div style="height: 15px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Fragebogen zur Laufmotivation</b> 🏃🏾‍♀️<br>

Nach dem Cooper-Test beantworten alle 20 Personen vier Items von 1 (<i>trifft gar nicht zu</i>) bis 5 (<i>trifft voll zu</i>). Die Antworten stehen in den Spalten M1 bis M4 der Datei <code>ausdauer_musik.csv</code>.

| Item | Aussage |
| :-: | :-- |
| M1 | Ich hatte Lust, weiterzulaufen. |
| M2 | Das Laufen hat mir Spaß gemacht. |
| M3 | **Ich wollte möglichst schnell aufhören. *umpolen*** |
| M4 | Ich habe mich beim Laufen angestrengt, weil ich es wollte. |

</div>
 
<div style="height: 15px;"></div>
> [!WARNING] 🔄 Items umpolen
> Negativ formulierte Items sollen verhindern, dass Personen einfach überall zustimmen. Ein hoher Wert bedeutet bei ihnen das Gegenteil. Sie müssen <b>vor</b> der Reliabilitätsanalyse umgepolt werden.<br>
> Regel: <b>neuer Wert = kleinster + größter Skalenwert − Antwort</b>. Bei einer Skala von 1 bis 5 also: neuer Wert = 6 − Antwort (1 ➜ 5, 2 ➜ 4, 3 ➜ 3, 4 ➜ 2, 5 ➜ 1).
 
---
 
### Reliabilität von Fragebögen
 
<section>
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Nun klären wir, was Reliabilität bei einem Fragebogen bedeutet.
</div>
<div style="height: 15px;"></div>
<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Merkmale wie Motivation kann man nicht direkt beobachten. Deshalb stellt man mehrere Aussagen (<b>Items</b>), die alle dasselbe Merkmal erfassen sollen. Zusammen bilden sie eine <b>Skala</b>. Jede einzelne Antwort enthält Messfehler, zum Beispiel weil eine Aussage missverstanden wurde. Werden mehrere Items zusammengefasst, gleichen sich solche Fehler teilweise aus. Die <b>Reliabilität</b> beschreibt, wie genau eine Skala misst, also wie wenig Messfehler sie enthält.</span>
</div>
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 15px; margin: 20px 0;">
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🔁</div>
<div style="text-align: center; font-size: 1.1em;"><b>Wiederholung</b></div>
<div style="font-size: 0.9em;">Dieselben Personen füllen den Fragebogen zweimal aus (Retest-Reliabilität).</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">⚖️</div>
<div style="text-align: center; font-size: 1.1em;"><b>Paralleltest</b></div>
<div style="font-size: 0.9em;">Zwei gleichwertige Fragebögen werden verglichen (Paralleltest-Reliabilität).</div>
</div>
<div style="background: #f6f1fa; border: 3px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🔗</div>
<div style="text-align: center; font-size: 1.1em;"><b>Interne Konsistenz</b></div>
<div style="font-size: 0.9em;">Die Items eines Fragebogens hängen zusammen. Wer sehr motiviert ist, stimmt den meisten Motivations-Items zu. <b>Diese Form nutzen wir hier.</b></div>
</div>
</div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Moosbrugger & Kelava (2020)
</div>
</section>

---
 
### Cronbachs Alpha
 
<section>
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Bei Fragebögen wird die Reliabilität meist über die interne Konsistenz geschätzt, und zwar mit Cronbachs Alpha. Hier erfährst du, wie man diesen Kennwert liest.
</div>
<div style="height: 15px;"></div>
<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;"><b>Cronbachs Alpha (α)</b> ist der gebräuchlichste Kennwert für die interne Konsistenz. Er wird aus den Zusammenhängen zwischen allen Items berechnet und liegt zwischen 0 und 1: Je höher der Wert, desto einheitlicher messen die Items dasselbe Merkmal.</span>
</div>

| Cronbachs α | Einschätzung |
| :-: | :-- |
| < .70 | nicht ausreichend |
| ≥ .70 | akzeptabel |
| ≥ .80 | gut |
| ≥ .90 | sehr gut |
 
<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Cronbachs Alpha wird höher, je mehr Items eine Skala hat. Bei sehr kurzen Skalen (2–3 Items) sind niedrigere Werte deshalb häufiger.
</div>

<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cronbach (1951); Moosbrugger & Kelava (2020)
</div>
</section>

### Mittelwerte bilden

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Wenn der Wert von Cronbachs Alpha gut ist, kann der Skalenmittelwert berechnet werden.
</div>
 
<div style="height: 10px;"></div>

> [!TIP] ➗ Skalenmittelwert bilden
> Für jede Person wird der Mittelwert über alle Items berechnet. Dieser Skalenmittelwert kann wie die Strecke beschrieben und in Tests verwendet werden.
 
<div style="height: 10px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Fragebogen zur Laufmotivation</b> 🏃🏾‍♀️<br>

Nach dem Cooper-Test beantworten alle 20 Personen vier Items von 1 (<i>trifft gar nicht zu</i>) bis 5 (<i>trifft voll zu</i>). Die Antworten stehen in den Spalten M1 bis M4 der Datei <code>ausdauer_musik.csv</code>.

| Item | Aussage |
| :-: | :-- |
| M1 | Ich hatte Lust, weiterzulaufen. |
| M2 | Das Laufen hat mir Spaß gemacht. |
| M3 | Ich wollte möglichst schnell aufhören. *(invertiert)* |
| M4 | Ich habe mich beim Laufen angestrengt, weil ich es wollte. |
 
</div>
 
### Skalen bilden in JASP
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Jetzt führst du die drei Schritte mit den Fragebogendaten in JASP durch: umpolen, Reliabilität berechnen, Skalenmittelwert bilden. 
</div>
<div style="height: 15px;"></div>

>[!TIP] 🔄 1. Item M3 umpolen
> Im Datenfenster auf das <b>+</b> rechts neben der letzten Spalte klicken ➜ Namen `M3_neu` eingeben ➜ „👆🏼“ wählen ➜ per drag-and-drop `6 - M3` eingeben ➜ „Compute column“. <br> *Solltest du hier Probleme haben, stelle sicher, dass `M3` als `Scale` markiert ist.*

 
>[!TIP] 🧪 2. Reliabilität berechnen
> Reliability ➜ Unidimensional Reliability ➜ M1, M2, M3_neu und M4 in „Variables“ ziehen <br> Wähle unter Analysis „Cronbach’s α“ und unter Individual Item Statistics „Cronbach’s α (If item dropped)“. <br> *Solltest du Reliability nicht finden, klicke auf das blaue Kreuz in der rechten Ecke und wähle dort `Reliability` an.*

 
>[!TIP] 🔍 „If item dropped“ lesen
> Zeigt für jedes Item, wie hoch α wäre, wenn man dieses Item weglässt. Steigt α dann deutlich an, passt das Item schlecht zu den übrigen.

 
>[!TIP] ➗ 3. Skalenmittelwert bilden
> Wie in Schritt 1 eine neue Spalte `Motivation` anlegen, Formel: `(M1 + M2 + M3_neu + M4) / 4`.
 
<details>
<summary><b>👉 Klicke hier, um die Videos zur Durchführung zu sehen.</b></summary>

!?[Umpolen, Reliabilität und Skalenmittelwerte in JASP](https://youtu.be/SSAxhGPu8-8)
 
</details>
<div style="height: 10px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Fragebogen zur Laufmotivation</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;">Die interne Konsistenz der Skala ist mit <b>Cronbachs α = .84</b> gut.</p><p style="margin: 0.5rem 0 0 0;">Wird vergessen, M3 umzupolen, sinkt Cronbachs α auf .48. Ein vergessenes Umpolen verfälscht das Ergebnis also stark.</p><p style="margin: 0.5rem 0 0 0;">Die Spalte <b>„If item dropped“</b> zeigt, wie hoch α ohne das jeweilige Item wäre: Ohne M1 läge α bei .69, ohne M2 bei .78, ohne <code>M3_neu</code> bei .86 und ohne M4 bei .80. Nur ohne <code>M3_neu</code> würde α also leicht ansteigen. Da α mit .84 bereits gut ist und das Item inhaltlich passt, bleibt es in der Skala.</p><p style="margin: 0.5rem 0 0 0;">Die Gruppe mit Musik erreicht einen höheren <b>Skalenmittelwert</b> (<i>M</i> = 3.65, <i>SD</i> = 0.67) als die Gruppe ohne Musik (<i>M</i> = 3.03, <i>SD</i> = 0.87).</p>
</div>
<div style="height: 15px;"></div>
<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
**Methode:** Die interne Konsistenz der Skala Laufmotivation (4 Items, Item 3 umgepolt) war gut (Cronbachs α = .84). <br> **Ergebnisse:** Teilnehmende mit Musik berichteten im Mittel eine höhere Laufmotivation (*M* = 3.65, *SD* = 0.67) als Teilnehmende ohne Musik (*M* = 3.03, *SD* = 0.87).
</div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 JASP Team (2024)
</div>

---

## Hypothesen testen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Daten sind beschrieben. In unserer Stichprobe lief die Gruppe mit Musik 134 m weiter. Eigentlich wollen wir aber etwas über <b>alle</b> Sportstudierenden wissen. Dafür brauchen wir statistische Tests.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Daten vorbereiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Datendatei anlegen</li>
<li style="margin-top:5px;">In JASP öffnen</li>
<li style="margin-top:5px;">Skalenniveau prüfen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Daten beschreiben</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Lage- und Streuungsmaße berechnen</li>
<li style="margin-top:5px;">Grafiken erstellen</li>
<li style="margin-top:5px;">Ergebnisse berichten</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Skalen bilden</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Items umpolen</li>
<li style="margin-top:5px;">Reliabilität prüfen</li>
<li style="margin-top:5px;">Skalenmittelwert bilden</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Hypothesen testen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Logik statistischer Tests verstehen</li>
<li style="margin-top:5px;">Alpha- und Beta-Fehler unterscheiden</li>
<li style="margin-top:5px;">p-Wert und Effektstärke interpretieren</li>
<li style="margin-top:5px;">Passenden Test auswählen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Voraussetzungen prüfen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Normalverteilung prüfen</li>
<li style="margin-top:5px;">Nichtparametrische Alternativen kennen</li>
<li style="margin-top:5px;">Test festlegen</li>
</ul>
</div>
</div>
</div>
<p style="text-align:center; color:#617080; font-size:13px;">Auswerten & Interpretieren · Schritt für Schritt</p>

 
### Wozu statistische Tests?
 
<section>
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier geht es um die Grundidee statistischer Tests. Jeder Test läuft in drei Schritten ab. Die drei lila Boxen zeigen dir diese Schritte der Reihe nach: erst Hypothesen aufstellen, dann Signal und Rauschen vergleichen und am Ende entscheiden. Die Begriffe Nullhypothese (H0) und Alternativhypothese (H1) kennst du schon aus dem Grundlagenkurs.
</div>
<div style="height: 15px;"></div>
<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Eine Stichprobe ist nur ein kleiner Ausschnitt der Population. Würden wir die Studie mit 20 anderen Studierenden wiederholen, kämen andere Mittelwerte heraus. Ein Unterschied in der Stichprobe kann also auch dann auftreten, wenn Musik in Wirklichkeit gar keine Wirkung hat. Ein <b>statistischer Test</b> prüft, wie gut sich das Ergebnis noch durch <b>Zufall</b> erklären lässt.</span>
</div>
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 15px; margin: 20px 0;">
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">⚖️</div>
<div style="text-align: center; font-size: 1.1em;"><b>1. Hypothesen aufstellen</b></div>
<div style="font-size: 0.9em;"><b>H0:</b> kein Unterschied in der Population<br><b>H1:</b> ein Unterschied in der Population</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📡</div>
<div style="text-align: center; font-size: 1.1em;"><b>2. Signal und Rauschen vergleichen</b></div>
<div style="font-size: 0.9em;">Der Test setzt den gefundenen Effekt (Signal) ins Verhältnis zur zufälligen Streuung (Rauschen) und berechnet daraus eine <b>Prüfgröße</b> (z. B. <i>t</i>).</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">✅</div>
<div style="text-align: center; font-size: 1.1em;"><b>3. Entscheiden</b></div>
<div style="font-size: 0.9em;">Ist ein so großer Effekt unter der H0 sehr unwahrscheinlich, wird die H0 verworfen.</div>
</div>
</div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Sportstudierende laufen mit und ohne Musik im Mittel gleich weit.</p>
<p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Sportstudierende laufen mit Musik im Mittel weiter als ohne Musik.</p>
<p style="margin: 0.5rem 0 0 0;"><b>Signal und Rauschen:</b> Das Signal ist der Unterschied von 134 m zwischen den beiden Gruppen. Das Rauschen ist die Streuung der Strecken, die in jeder Gruppe etwa 100 m beträgt. Der Test prüft, ob das Signal im Vergleich zum Rauschen groß genug ist, um nicht mehr gut durch Zufall erklärbar zu sein.</p>
</div>
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>
</section>

---

### Alpha- und Beta-Fehler

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Ein Test entscheidet auf Grundlage einer Stichprobe, ob die H0 verworfen wird. Diese Entscheidung kann falsch sein. Hier lernst du die zwei möglichen Fehler kennen.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; line-height: 2;">
<span style="font-size: 1.0em;">Bei der Entscheidung für oder gegen eine Hypothese können zwei Arten von Fehlern auftreten:<br>
<b>α-Fehler:</b> Die H0 wird verworfen, obwohl sie in Wirklichkeit gilt. Man findet einen Effekt, den es nicht gibt.<br>
<b>β-Fehler:</b> Die H0 wird beibehalten, obwohl in Wirklichkeit die H1 gilt. Man übersieht einen Effekt, den es gibt.</span>
</div>

<!-- data-type="none" -->
| Entscheidung des Tests | In Wirklichkeit gilt H0 | In Wirklichkeit gilt H1 |
| :-- | :-: | :-: |
| **H0 beibehalten** | ✅ richtige Entscheidung | ❌ **β-Fehler** |
| **H0 verwerfen** | ❌ **α-Fehler** | ✅ richtige Entscheidung |

{{1}}
*****

<div style="height: 15px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Sportstudierende laufen mit und ohne Musik im Mittel gleich weit.</p>
<p style="margin: 0.5rem 0 0 0;"><b>α-Fehler:</b> Wir schließen aus unserem Test, dass Musik die Ausdauerleistung verbessert. In Wirklichkeit hat Musik aber keine Wirkung. Trainer:innen setzen dann auf Musik, ohne dass es etwas bringt.</p>
<p style="margin: 0.5rem 0 0 0;"><b>β-Fehler:</b> Musik verbessert die Ausdauerleistung in Wirklichkeit. Unser Test findet aber keinen signifikanten Unterschied, zum Beispiel weil die Stichprobe zu klein war. Wir übersehen dann eine Wirkung, die es gibt.</p>
</div>

*****

{{2}}
*****

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 15px; margin: 20px 0;">

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🎚️</div>
<div style="text-align: center; font-size: 1.1em;"><b>α-Fehler begrenzen</b></div>
<div style="font-size: 0.9em;">Vor der Auswertung wird das <b>Signifikanzniveau</b> festgelegt, meist α = .05. Damit nimmt man ein Risiko von höchstens 5 % in Kauf, einen Effekt zu finden, den es nicht gibt.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">💪</div>
<div style="text-align: center; font-size: 1.1em;"><b>β-Fehler verringern</b></div>
<div style="font-size: 0.9em;">Die Wahrscheinlichkeit, einen echten Effekt zu finden, heißt <b>Teststärke</b> (Power = 1 − β). Angestrebt werden meist mindestens .80. Die Teststärke steigt vor allem mit der <b>Stichprobengröße</b>.</div>
</div>

</div>

<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Beide Fehler hängen zusammen. Wird α strenger gewählt (z. B. .01), sinkt das Risiko für einen α-Fehler, aber bei gleicher Stichprobe steigt das Risiko für einen β-Fehler.
</div>

*****

<div style="height: 15px;"></div>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017)
</div>
 
### p-Wert und Effektstärke
 
<section>
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Jeder Test liefert zwei zentrale Informationen: den <i>p</i>-Wert und die Effektstärke. Sie beantworten unterschiedliche Fragen und werden immer zusammen berichtet.
</div>
<div style="height: 15px;"></div>
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 15px; margin: 20px 0;">
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🔢</div>
<div style="text-align: center; font-size: 1.1em;"><b>p-Wert</b></div>
<div style="text-align: center; font-style: italic; color: #4a5568; margin: 6px 0 8px 0;">„Ist der Effekt wahrscheinlich nicht zufällig?“</div>
<div style="font-size: 0.9em;">Wahrscheinlichkeit für ein Ergebnis wie das gefundene (oder ein extremeres), <b>wenn die H0 stimmt</b>. Vorher wird ein Signifikanzniveau festgelegt, meist α = .05.</div>
<ul style="font-size: 0.85em; margin: 8px 0 0 0; padding-left: 18px;">
<li><i>p</i> ≤ .05 ➜ signifikant, H0 verwerfen</li>
<li><i>p</i> > .05 ➜ nicht signifikant, H0 beibehalten</li>
</ul>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📏</div>
<div style="text-align: center; font-size: 1.1em;"><b>Effektstärke</b></div>
<div style="text-align: center; font-style: italic; color: #4a5568; margin: 6px 0 8px 0;">„Wie groß ist der Effekt?“</div>
<div style="font-size: 0.9em;">Beschreibt die Größe eines Effekts unabhängig von der Stichprobengröße, z. B. Cohens <i>d</i> für Mittelwertsunterschiede.</div>
<ul style="font-size: 0.85em; margin: 8px 0 0 0; padding-left: 18px;">
<li> ≥ .2 klein</li>
<li> ≥ .5 mittel</li>
<li> ≥ .8 groß</li>
</ul>
</div>
</div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Signifikant heißt nicht automatisch groß oder bedeutsam. Bei sehr großen Stichproben werden auch winzige Effekte signifikant. Berichte deshalb immer <i>p</i>-Wert <b>und</b> Effektstärke. Und: Das Signifikanzniveau α hat nichts mit Cronbachs Alpha zu tun.
</div>
<div style="height: 15px;"></div>
<details>
<summary><b>👉 Vertiefung: Was der p-Wert nicht bedeutet</b></summary>


| Aussage | Richtig? |
| --- | --- |
| <i>p</i> = .03 heißt: Ein solches Ergebnis wäre bei gültiger H0 unwahrscheinlich. | ✓ |
| <i>p</i> = .03 heißt: Die H0 ist mit 3 % Wahrscheinlichkeit wahr. | ✗ |
| <i>p</i> = .03 heißt: Der Effekt ist groß. | ✗ |
| <i>p</i> = .40 heißt: Es gibt sicher keinen Effekt. | ✗ |

 
Ein nicht signifikantes Ergebnis bedeutet nur, dass die Daten nicht ausreichen, um die H0 zu verwerfen. Wie vor Gericht: Ein Freispruch aus Mangel an Beweisen ist kein Beweis der Unschuld.
 
</details>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988); Eid, Gollwitzer & Schmitt (2017)
</div>
</section>

---
 
### Welcher Test?
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Es gibt viele verschiedene Tests. Welcher passt, ergibt sich aus der Antwort auf drei Fragen. Zunächst lernst du die klassischen (parametrischen) Tests kennen. Was zu tun ist, wenn deren Voraussetzungen nicht erfüllt sind, folgt im nächsten Kapitel.
</div>

<div style="height: 15px;"></div>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 15px; margin: 20px 0;">

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🎯</div>
<div style="text-align: center; font-size: 1.1em;"><b>1. Unterschied oder Zusammenhang?</b></div>
<div style="font-size: 0.9em;"><b>Unterschied:</b> Unterscheiden sich Gruppen oder Messzeitpunkte?<br><b>Zusammenhang:</b> Hängen Variablen zusammen?</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🔢</div>
<div style="text-align: center; font-size: 1.1em;"><b>2. Wie viele?</b></div>
<div style="font-size: 0.9em;"><b>Bei Unterschieden:</b> zwei oder mehr als zwei Gruppen bzw. Messzeitpunkte?<br><b>Bei Zusammenhängen:</b> zwei Variablen (bivariat) oder Vorhersage aus mehreren Variablen?</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">👥</div>
<div style="text-align: center; font-size: 1.1em;"><b>3. Unabhängig oder abhängig?</b></div>
<div style="font-size: 0.9em;"><b>Unabhängig:</b> verschiedene Personen in den Gruppen<br><b>Abhängig:</b> dieselben Personen mehrfach gemessen</div>
</div>

</div>

<span style="font-size: 1.1em;"><b>Entscheidungsbaum für klassische Tests (metrische AV)</b></span>
 
``` ascii
                           +------------------+
                           |  Fragestellung?  |
                           +--------+---------+
                                    |
              +---------------------+---------------------+
              |                                           |
      +-------+-------+                           +-------+-------+
      |  Unterschied  |                           | Zusammenhang  |
      +-------+-------+                           +-------+-------+
              |                                           |
       +------+------------+                       +------+-------+
       |                   |                       |              |
  2 Gruppen oder    mehr als 2 Gruppen        bivariater      Vorhersage
  Messzeitpunkte    oder Messzeitpunkte      Zusammenhang         |
       |                   |                       |              |
    +--+----+           +--+----+               Pearson-       lineare
    |       |           |       |              Korrelation    Regression
  unabh.   abh.       unabh.   abh.
    |       |           |       |
  t-Test  t-Test      ANOVA   ANOVA mit
  unabh.  verbun.    einfakt.  Messwdh.
```
 
<div style="font-size: 0.85em; opacity: 0.8;">Abbildung 1: Entscheidungsbaum für parametrische Tests. Nichtparametrische Alternativen folgen im Kapitel <i>Voraussetzungen prüfen</i>.</div>
<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Der Entscheidungsbaum gilt für eine <b>metrische AV</b> (z. B. Strecke in Metern). Ist die AV ordinal (z. B. Platzierungen) oder nominal (z. B. bestanden ja / nein), gibt es andere Tests. Sie folgen im Kapitel <i>Voraussetzungen prüfen</i>.
</div>
<div style="height: 10px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>1.</b> Wir untersuchen einen <b>Unterschied</b>, denn wir wollen wissen, ob Personen mit Musik weiter laufen als ohne Musik.</p>
<p style="margin: 0.5rem 0 0 0;"><b>2.</b> Wir vergleichen <b>zwei Gruppen</b>. Es gibt nur einen Messzeitpunkt, denn jede Person läuft den Cooper-Test genau einmal.</p>
<p style="margin: 0.5rem 0 0 0;"><b>3.</b> Die Gruppen sind <b>unabhängig</b>, weil in jeder Gruppe andere Personen laufen.</p>
<p style="margin: 0.5rem 0 0 0;">Deshalb passt der <b>t-Test für unabhängige Stichproben</b>.</p>
</div>
<div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Döring & Bortz (2016); Eid, Gollwitzer & Schmitt (2017)
</div>
 
#### Anwendung Testauswahl
 
> [!NOTE] **Aufgabe**
> Alle 20 Personen laufen den Cooper-Test **einmal ohne, einmal mit langsamer und einmal mit schneller Musik**. Die Strecke ist metrisch. Beantworte die drei Fragen und bestimme den passenden Test.
 
<details>
<summary><b>👉 Klicke hier, um den Entscheidungsbaum einzublenden.</b></summary>

``` ascii
                           +------------------+
                           |  Fragestellung?  |
                           +--------+---------+
                                    |
              +---------------------+---------------------+
              |                                           |
      +-------+-------+                           +-------+-------+
      |  Unterschied  |                           | Zusammenhang  |
      +-------+-------+                           +-------+-------+
              |                                           |
       +------+------------+                       +------+-------+
       |                   |                       |              |
  2 Gruppen oder    mehr als 2 Gruppen        bivariater      Vorhersage
  Messzeitpunkte    oder Messzeitpunkte      Zusammenhang         |
       |                   |                       |              |
    +--+----+           +--+----+               Pearson-       lineare
    |       |           |       |              Korrelation    Regression
  unabh.   abh.       unabh.   abh.
    |       |           |       |
  t-Test  t-Test      ANOVA   ANOVA mit
  unabh.  verbun.    einfakt.  Messwdh.
```

</details>
<div style="height: 15px;"></div>

| 🏃🏾‍♀️ Frage | Antwort |
| :--- | :--- |
| 1. Soll ein Unterschied oder ein Zusammenhang herausgefunden werden? | <textarea rows="1" style="width:100%;"></textarea> |
| 2. Wie viele Messzeitpunkte gab es? | <textarea rows="1" style="width:100%;"></textarea> |
| 3. Waren die Messungen abhängig (gleiche Personen) oder unabhängig (unterschiedliche Personen)? | <textarea rows="1" style="width:100%;"></textarea> |
| Passender Test | <textarea rows="1" style="width:100%;"></textarea> |
 
<details>
<summary><b>👉 Klicke hier, um die Musterlösung einzublenden</b></summary>

| 🏃🏾‍♀️ Frage | Antwort |
| :--- | :--- |
| 1. Unterschied oder Zusammenhang? | Unterschied zwischen drei Bedingungen |
| 2. Wie viele Messzeitpunkte? | drei, also mehr als zwei |
| 3. Abhängig oder unabhängig? | abhängig, weil dieselben Personen mehrfach laufen |
| Passender Test | **ANOVA mit Messwiederholung** |
 
</details>

---

## Voraussetzungen prüfen
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die klassischen Tests liefern nur dann verlässliche Ergebnisse, wenn bestimmte Voraussetzungen erfüllt sind. Hier lernst du, wie man die wichtigste Voraussetzung prüft und welche Alternativen es gibt.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Daten vorbereiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Datendatei anlegen</li>
<li style="margin-top:5px;">In JASP öffnen</li>
<li style="margin-top:5px;">Skalenniveau prüfen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Daten beschreiben</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Lage- und Streuungsmaße berechnen</li>
<li style="margin-top:5px;">Grafiken erstellen</li>
<li style="margin-top:5px;">Ergebnisse berichten</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Skalen bilden</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Items umpolen</li>
<li style="margin-top:5px;">Reliabilität prüfen</li>
<li style="margin-top:5px;">Skalenmittelwert bilden</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Hypothesen testen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Logik statistischer Tests verstehen</li>
<li style="margin-top:5px;">Alpha- und Beta-Fehler unterscheiden</li>
<li style="margin-top:5px;">p-Wert und Effektstärke interpretieren</li>
<li style="margin-top:5px;">Passenden Test auswählen</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Voraussetzungen prüfen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Normalverteilung prüfen</li>
<li style="margin-top:5px;">Nichtparametrische Alternativen kennen</li>
<li style="margin-top:5px;">Test festlegen</li>
</ul>
</div>
</div>
</div>
<p style="text-align:center; color:#617080; font-size:13px;">Auswerten & Interpretieren · Schritt für Schritt</p>

---
 
### Normalverteilung prüfen
 
<section>
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die wichtigste Voraussetzung der klassischen Tests ist, dass die AV <b>metrisch</b> und <b>annähernd normalverteilt</b> ist. Weitere Voraussetzungen (z. B. gleiche Streuung in den Gruppen) lernst du bei den einzelnen Tests kennen.
</div>
<div style="height: 15px;"></div>
<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 15px; margin: 20px 0;">
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📊</div>
<div style="text-align: center; font-size: 1.1em;"><b>Grafisch</b></div>
<div style="font-size: 0.9em;"><b>Histogramm:</b> Ist die Verteilung annähernd glockenförmig und symmetrisch?<br><b>Q-Q-Plot:</b> Liegen die Punkte nah an der Diagonalen? Bögen oder Ausreißer an den Enden sprechen gegen eine Normalverteilung.</div>
</div>
<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🧪</div>
<div style="text-align: center; font-size: 1.1em;"><b>Statistisch: Shapiro-Wilk-Test</b></div>
<div style="font-size: 0.9em;"><b>H0:</b> Die Daten sind normalverteilt.<br><i>p</i> ≤ .05 ➜ signifikante Abweichung ➜ H0 wird verworfen ➜ nichtparametrischen Test erwägen<br><i>p</i> > .05 ➜ keine signifikante Abweichung ➜ H0 wird beibehalten ➜ parametrischer Test möglich</div>
</div>
</div>

<div style="border-left: 6px solid #11b11f; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; color: #1f2933;">
<b>Was bedeutet der <i>W</i>-Wert?</b><br>
Der Shapiro-Wilk-Test gibt zwei Werte aus. Der <b><i>W</i>-Wert</b> ist die Prüfgröße des Tests. Er beschreibt, wie gut die Daten zu einer Normalverteilung passen, und liegt zwischen 0 und 1: Je näher <i>W</i> an 1 liegt, desto ähnlicher ist die Verteilung einer Normalverteilung. Ob eine Abweichung signifikant ist, zeigt der <b><i>p</i>-Wert</b>. Berichtet werden immer beide Werte.
</div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;">In der Gruppe <b>ohne Musik</b> ergibt der Shapiro-Wilk-Test einen <i>W</i>-Wert von 0.99 und einen <i>p</i>-Wert von .998. In der Gruppe <b>mit Musik</b> beträgt der <i>W</i>-Wert 0.97 und der <i>p</i>-Wert .928.</p>
<p style="margin: 0.5rem 0 0 0;">Beide <i>W</i>-Werte liegen nah an 1. Die Strecken sind also in beiden Gruppen ähnlich verteilt wie bei einer Normalverteilung. Beide <i>p</i>-Werte liegen über .05. Die Abweichung von der Normalverteilung ist also in keiner Gruppe signifikant, und wir können einen parametrischen Test verwenden.</p>
</div>
<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Die Normalverteilung wird <b>getrennt für jede Gruppe</b> geprüft (bei abhängigen Stichproben für die Differenzen). Bei kleinen Stichproben erkennt der Shapiro-Wilk-Test Abweichungen kaum, bei großen wird er schon bei kleinen Abweichungen signifikant. Betrachte deshalb immer zusätzlich die Grafiken. Ab etwa 30 Personen pro Gruppe sind t-Test und ANOVA relativ robust.
</div>
 <div style="height: 10px;"></div>
 !?[Normalverteilung in JASP prüfen](https://youtu.be/KqmBhNXJvoc)




<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Shapiro & Wilk (1965); Eid, Gollwitzer & Schmitt (2017)
</div>
</section>

---
 
### Nichtparametrische Tests
 
<section>
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Sind die Voraussetzungen der klassischen Tests nicht erfüllt oder ist die AV nur ordinalskaliert, gibt es für fast jeden Test eine nichtparametrische Alternative.
</div>
<div style="height: 15px;"></div>
> [!TIP] 🔢 Was sind nichtparametrische Tests?
> Sie setzen <b>keine Normalverteilung</b> voraus. Statt mit den Messwerten selbst rechnen sie mit deren <b>Rangplätzen</b>.<br>
> z. B. Die größte Strecke (2760 m) erhält Rang 20, die kleinste (2290 m) Rang 1.
 
> [!NOTE] 🎯 Wann werden sie eingesetzt?
> Bei <b>ordinalskalierten</b> Daten, wenn metrische Daten <b>nicht normalverteilt</b> sind (vor allem bei kleinen Stichproben) und bei deutlichen <b>Ausreißern</b>.
 
> [!WARNING] ⚖️ Vor- und Nachteile
> <b>+</b> robust gegenüber Ausreißern und schiefen Verteilungen<br>
> <b>−</b> geringere Teststärke: Sind die Voraussetzungen für einen parametrischen Test erfüllt, findet dieser einen tatsächlichen Effekt eher.


<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> In der Wissenschaft werden bei <b>ordinalen Daten</b> (z. B. Mittelwerten aus Ratingskalen) häufig trotzdem klassische (parametrische) Tests durchgeführt, wenn die Daten annähernd normalverteilt sind.
</div>
 <div style="height: 15px;"></div>
<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>
</section>

---
 
### Übersicht der Tests
 
--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Entscheidungsbaum ist jetzt vollständig: Neu ist die letzte Frage nach der <b>Normalverteilung</b>. Sie entscheidet, ob ein parametrischer (grün) oder ein nichtparametrischer Test (orange) passt. Lies den Baum von links nach rechts. Die einzelnen Tests führst du im nächsten Kurs in JASP durch. Ein Klick auf einen Test öffnet dort die passende Seite.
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
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#8" target="_blank"><rect x="798" y="54.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="70" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">t-Test für unabhängige Stichproben</text>
</a>
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#9" target="_blank"><rect x="798" y="94.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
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
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#11" target="_blank"><rect x="798" y="134.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="150" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">t-Test für verbundene Stichproben</text>
</a>
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#12" target="_blank"><rect x="798" y="174.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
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
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#14" target="_blank"><rect x="798" y="226.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="242" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">Einfaktorielle ANOVA</text>
</a>
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#15" target="_blank"><rect x="798" y="266.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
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
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#17" target="_blank"><rect x="798" y="306.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="322" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">ANOVA mit Messwiederholung</text>
</a>
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#18" target="_blank"><rect x="798" y="346.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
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
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#20" target="_blank"><rect x="798" y="408.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
<text x="913.0" y="424" font-size="12" font-weight="700" fill="#2f6f57" text-anchor="middle" dominant-baseline="middle">Pearson-Korrelation</text>
</a>
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#21" target="_blank"><rect x="798" y="448.0" width="230" height="32" rx="8" fill="#fdf3e7" stroke="#c06d0f" stroke-width="2"/>
<text x="913.0" y="464" font-size="12" font-weight="700" fill="#c06d0f" text-anchor="middle" dominant-baseline="middle">Spearman-Rangkorrelation</text>
</a>
<rect x="306" y="424.0" width="148" height="40" rx="8" fill="#eef2fb" stroke="#4e66bd" stroke-width="2"/>
<text x="380.0" y="436.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Bivariater</text>
<text x="380.0" y="451.5" font-size="13" font-weight="600" fill="#253446" text-anchor="middle" dominant-baseline="middle">Zusammenhang</text>
<path d="M454,504 H626.0 V504 H798" fill="none" stroke="#8a97a6" stroke-width="1.6"/>
<a href="https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/05_Unterschiede_und_Zusammenh%C3%A4nge_analysieren.md#22" target="_blank"><rect x="798" y="488.0" width="230" height="32" rx="8" fill="#e3efe9" stroke="#2f6f57" stroke-width="2"/>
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

<div style="font-size: 0.85em; opacity: 0.8;">Abbildung 2: Entscheidungsbaum für parametrische und nichtparametrische Tests. Ein Klick auf einen Test führt zur Durchführung in JASP im Kurs <i>Unterschiede und Zusammenhänge analysieren</i>.</div>
<div style="height: 15px;"></div>
<details>
<summary><b>👉 Klicke hier, um alle Tests als Tabelle mit Beispielen zu sehen.</b></summary>

<span style="font-size: 1.1em;"><b>Unterschiedshypothesen</b></span>
 
<div style="overflow-x: auto; background: #ffffff; border: 1px solid #cbd5e1; border-radius: 12px; padding: 10px; color: #1f2933;">
<table style="width: 100%; border-collapse: collapse; font-size: 0.9em;">
<tr><th style="text-align: left; padding: 8px;">Situation</th><th style="padding: 8px; background: #2f6f57; color: #ffffff;">Parametrisch</th><th style="padding: 8px; background: #e08a1e; color: #ffffff;">Nichtparametrisch</th><th style="text-align: left; padding: 8px;">Beispiel</th></tr>
<tr style="border-bottom: 1px solid #cbd5e1;"><td style="padding: 8px;"><b>Unabhängig</b><br><span style="font-size: 0.85em;">2 Gruppen</span></td><td style="padding: 8px; background: #e3efe9;">t-Test für unabhängige Stichproben</td><td style="padding: 8px; background: #fdf3e7;">Mann-Whitney-U-Test</td><td style="padding: 8px; font-size: 0.9em;">Gruppe ohne Musik vs. Gruppe mit Musik</td></tr>
<tr style="border-bottom: 1px solid #cbd5e1;"><td style="padding: 8px;"><b>Abhängig</b><br><span style="font-size: 0.85em;">2 Messzeitpunkte</span></td><td style="padding: 8px; background: #e3efe9;">t-Test für verbundene Stichproben</td><td style="padding: 8px; background: #fdf3e7;">Wilcoxon-Test</td><td style="padding: 8px; font-size: 0.9em;">Dieselben Personen laufen ohne und mit Musik</td></tr>
<tr style="border-bottom: 1px solid #cbd5e1;"><td style="padding: 8px;"><b>Unabhängig</b><br><span style="font-size: 0.85em;">mehr als 2 Gruppen</span></td><td style="padding: 8px; background: #e3efe9;">einfaktorielle ANOVA</td><td style="padding: 8px; background: #fdf3e7;">Kruskal-Wallis-Test</td><td style="padding: 8px; font-size: 0.9em;">Ohne Musik vs. langsame vs. schnelle Musik</td></tr>
<tr style="border-bottom: 1px solid #cbd5e1;"><td style="padding: 8px;"><b>Abhängig</b><br><span style="font-size: 0.85em;">mehr als 2 Messzeitpunkte</span></td><td style="padding: 8px; background: #e3efe9;">ANOVA mit Messwiederholung</td><td style="padding: 8px; background: #fdf3e7;">Friedman-Test</td><td style="padding: 8px; font-size: 0.9em;">Dieselben Personen laufen ohne, mit langsamer und mit schneller Musik</td></tr>
<tr style="border-bottom: 1px solid #cbd5e1;"><td style="padding: 8px;"><b>Mehrere UV</b></td><td style="padding: 8px; background: #e3efe9;">mehrfaktorielle ANOVA</td><td style="padding: 8px; background: #fdf3e7;">–</td><td style="padding: 8px; font-size: 0.9em;">Musik (ohne / mit) × Geschlecht</td></tr>
</table>
</div>
<div style="height: 15px;"></div>
<span style="font-size: 1.1em;"><b>Zusammenhangshypothesen</b></span>
 
<div style="overflow-x: auto; background: #ffffff; border: 1px solid #cbd5e1; border-radius: 12px; padding: 10px; color: #1f2933;">
<table style="width: 100%; border-collapse: collapse; font-size: 0.9em;">
<tr><th style="text-align: left; padding: 8px;">Situation</th><th style="padding: 8px; background: #2f6f57; color: #ffffff;">Parametrisch</th><th style="padding: 8px; background: #e08a1e; color: #ffffff;">Nichtparametrisch</th><th style="text-align: left; padding: 8px;">Beispiel</th></tr>
<tr style="border-bottom: 1px solid #cbd5e1;"><td style="padding: 8px;"><b>Bivariat</b><br><span style="font-size: 0.85em;">2 metrische Variablen</span></td><td style="padding: 8px; background: #e3efe9;">Pearson-Korrelation (<i>r</i>)</td><td style="padding: 8px; background: #fdf3e7;">Spearman-Rangkorrelation (ρ)</td><td style="padding: 8px; font-size: 0.9em;">Musiktempo (BPM) und gelaufene Strecke</td></tr>
<tr style="border-bottom: 1px solid #cbd5e1;"><td style="padding: 8px;">Vorhersage einer AV durch eine oder mehrere UV</td><td style="padding: 8px; background: #e3efe9;">(multiple) lineare Regression</td><td style="padding: 8px; background: #fdf3e7;">–</td><td style="padding: 8px; font-size: 0.9em;">Vorhersage der Strecke durch Musiktempo und Trainingsumfang</td></tr>
<tr style="border-bottom: 1px solid #cbd5e1;"><td style="padding: 8px;">2 nominale Variablen</td><td style="padding: 8px; background: #e3efe9;">–</td><td style="padding: 8px; background: #fdf3e7;">Chi²-Test</td><td style="padding: 8px; font-size: 0.9em;">Musik (ohne / mit) und Cooper-Test bestanden (ja / nein)</td></tr>
</table>
</div>

</details>
<div style="height: 15px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
Wir vergleichen zwei unabhängige Gruppen. Die AV ist metrisch und in beiden Gruppen annähernd normalverteilt. Deshalb verwenden wir den <b>t-Test für unabhängige Stichproben</b>. Wären die Strecken nicht normalverteilt, würden wir stattdessen den <b>Mann-Whitney-U-Test</b> verwenden.
</div>

---

## Check-Up
 
Hier kannst du dein Wissen aus dem ganzen Kurs testen. Bei einigen Fragen hilft dir ein Hinweis, und nach dem Beantworten bekommst du eine kurze Erklärung.
 
<div style="height: 15px;"></div>

<span style="font-size: 1.2em;"><b>Daten beschreiben</b></span>

**Frage 1:** Welche Aussage gehört zur <b>deskriptiven</b> Statistik?
 
- [( )] Musik verbessert die Ausdauerleistung von Sportstudierenden signifikant (p < .05).
- [(X)] Die Standardabweichung der Gruppe ohne Musik beträgt 94.75 m.
- [( )] Der Unterschied zwischen den Gruppen lässt sich auf alle Sportstudierenden übertragen.
[[?]] Beschreibt die Aussage nur die Stichprobe?
 
<details>
<summary><b>👉 Erklärung</b></summary>
Die Standardabweichung beschreibt nur die Streuung <b>in der vorliegenden Stichprobe</b>. Aussagen über Signifikanz oder die Übertragbarkeit gehören zur inferenziellen Statistik.
 
</details>

**Frage 2:** In welches Feld ziehst du in JASP die Variable <b>Gruppe</b>, um die Kennwerte getrennt nach Gruppen zu erhalten?
 
- [( )] Variables
- [(X)] Split
- [( )] Frequency tables
<details>
<summary><b>👉 Erklärung</b></summary>
Über das Feld <b>Split</b> werden alle Kennwerte und Grafiken getrennt für jede Gruppe ausgegeben.
 
</details>

<div style="height: 15px;"></div>

<span style="font-size: 1.2em;"><b>Skalen bilden</b></span>

**Frage 3:** Die Reliabilitätsanalyse der Motivationsskala ergibt nach dem Umpolen von M3 α = .84. Wie ist dieser Wert einzuschätzen?
 
- [( )] nicht akzeptabel
- [( )] gerade noch akzeptabel
- [(X)] gut
[[?]] Faustregel: .70 / .80 / .90
 
<details>
<summary><b>👉 Erklärung</b></summary>
Werte ab .80 gelten als gut. Die Items erfassen weitgehend dasselbe Merkmal, ein Skalenmittelwert kann gebildet werden.
 
</details>

**Frage 4:** Was passiert, wenn das invertierte Item <b>nicht</b> umgepolt wird?
 
- [(X)] Die Reliabilität sinkt, weil das Item den anderen Items entgegenläuft.
- [( )] Die Reliabilität steigt, weil die Items unterschiedlicher werden.
- [( )] Nichts, JASP polt invertierte Items automatisch um.
<details>
<summary><b>👉 Erklärung</b></summary>
Ein nicht umgepoltes Item hängt negativ mit den übrigen Items zusammen und senkt die interne Konsistenz (im Beispiel von .84 auf .48). JASP erkennt invertierte Items nicht automatisch.
 
</details>

**Frage 5:** In einer Skala mit α = .72 zeigt „If item dropped“ für Item 5 den Wert .85. Was bedeutet das?
 
- [( )] Item 5 ist das wichtigste Item der Skala.
- [(X)] Item 5 passt schlecht zu den übrigen Items.
- [( )] Die Skala ist ohne Item 5 weniger reliabel.
<details>
<summary><b>👉 Erklärung</b></summary>
Ohne Item 5 stiege α deutlich von .72 auf .85. Das Item misst offenbar etwas anderes als die übrigen Items und sollte inhaltlich geprüft werden.
 
</details>

<div style="height: 15px;"></div>

<span style="font-size: 1.2em;"><b>Hypothesen testen</b></span>

**Frage 6:** Ein Test ergibt <i>p</i> = .03 (Signifikanzniveau .05). Was bedeutet das?
 
- [( )] Die H0 ist mit 3 % Wahrscheinlichkeit wahr.
- [(X)] Ein solches Ergebnis wäre unwahrscheinlich, wenn die H0 stimmt. Die H0 wird verworfen.
- [( )] Der Effekt ist groß.
[[?]] Unter welcher Annahme wird der p-Wert berechnet?
 
<details>
<summary><b>👉 Erklärung</b></summary>
Der <i>p</i>-Wert gibt an, wie wahrscheinlich ein solches Ergebnis wäre, <b>wenn die H0 stimmt</b>. Da .03 kleiner als .05 ist, ist das Ergebnis signifikant. Über die Größe des Effekts sagt der <i>p</i>-Wert nichts, dafür braucht man eine Effektstärke.
 
</details>

**Frage 7:** Alle 20 Personen laufen den Cooper-Test <b>einmal ohne und einmal mit Musik</b>. Welcher Test passt, wenn die Daten normalverteilt sind?
 
- [( )] t-Test für unabhängige Stichproben
- [(X)] t-Test für verbundene Stichproben
- [( )] einfaktorielle ANOVA
- [( )] Pearson-Korrelation
[[?]] Dieselben oder verschiedene Personen?
 
<details>
<summary><b>👉 Erklärung</b></summary>
Dieselben Personen werden zweimal gemessen ➜ abhängige Stichproben ➜ t-Test für verbundene Stichproben.
 
</details>

**Frage 8:** Es soll untersucht werden, ob das <b>Musiktempo (BPM)</b> mit der <b>gelaufenen Strecke</b> zusammenhängt. Beide Variablen sind metrisch und normalverteilt. Welcher Test passt?
 
- [(X)] Pearson-Korrelation
- [( )] Chi²-Test
- [( )] t-Test für unabhängige Stichproben
<details>
<summary><b>👉 Erklärung</b></summary>
Zusammenhang zwischen zwei metrischen, normalverteilten Variablen ➜ Pearson-Korrelation.
 
</details>

<div style="height: 15px;"></div>

<span style="font-size: 1.2em;"><b>Voraussetzungen prüfen</b></span>

**Frage 9:** Der Shapiro-Wilk-Test ergibt in einer Gruppe <i>p</i> = .012. Was bedeutet das?
 
- [( )] Die Daten sind normalverteilt.
- [(X)] Die Daten weichen signifikant von der Normalverteilung ab.
- [( )] Der Unterschied zwischen den Gruppen ist signifikant.
[[?]] Wie lautet die H0 des Tests?
 
<details>
<summary><b>👉 Erklärung</b></summary>
Die H0 des Shapiro-Wilk-Tests lautet „Die Daten sind normalverteilt“. Bei <i>p</i> ≤ .05 wird sie verworfen. Prüfe zusätzlich den Q-Q-Plot und erwäge einen nichtparametrischen Test.
 
</details>

**Frage 10:** Drei Gruppen laufen <b>ohne Musik, mit langsamer und mit schneller Musik</b>. Die Daten sind <b>nicht</b> normalverteilt. Welcher Test passt?
 
- [( )] einfaktorielle ANOVA
- [( )] Friedman-Test
- [(X)] Kruskal-Wallis-Test
- [( )] Wilcoxon-Test
<details>
<summary><b>👉 Erklärung</b></summary>
Mehr als zwei unabhängige Gruppen mit nicht normalverteilten Daten ➜ Kruskal-Wallis-Test.
 
</details>

**Frage 11:** Womit rechnen nichtparametrische Tests statt mit den Messwerten selbst?
 
- [( )] mit den Mittelwerten
- [(X)] mit den Rangplätzen
- [( )] mit den Standardabweichungen
<details>
<summary><b>👉 Erklärung</b></summary>
Nichtparametrische Tests ordnen alle Werte der Größe nach und rechnen mit den Rangplätzen. Deshalb setzen sie keine Normalverteilung voraus.
 
</details>

---
 
## Zusammenfassung
 
<div style="border: 2px solid #2b6cb0; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Daten vorbereiten und beschreiben</b><br>
Daten als CSV-Datei in JASP öffnen, Skalenniveau prüfen. Lagemaße (Mittelwert, Median), Streuungsmaße (Standardabweichung, Quartile) und Grafiken (Histogramm, Boxplot) über *Descriptives → Descriptive Statistics* mit der Gruppenvariable in *Split*.
 
</div>
<div style="border: 2px solid #c05621; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Skalen bilden</b><br>
Invertierte Items umpolen (berechnete Spalte, z. B. `6 - M3`), interne Konsistenz mit Cronbachs Alpha prüfen (ab .70 akzeptabel), dann den Mittelwert über die Items bilden.
 
</div>
<div style="border: 2px solid #2f855a; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Voraussetzungen prüfen</b><br>
Parametrische Tests setzen eine annähernd normalverteilte metrische AV voraus (Histogramm, Q-Q-Plot, Shapiro-Wilk). Ist das nicht erfüllt oder ist die AV ordinal, werden nichtparametrische Tests verwendet.
 
</div>
<div style="border: 2px solid #805ad5; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
<b>Hypothesen testen</b><br>
Tests prüfen, ob ein Ergebnis wahrscheinlich nicht zufällig ist (*p* < .05), ergänzt durch die Effektstärke. Die Testauswahl richtet sich nach Fragestellung, Art und Anzahl der Stichproben und Skalenniveau der AV.
 
</div>

---
 
## Ausblick
 
<div style="border-left: 6px solid #4e66bd; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; font-size: 1.05em;">
Wir wissen jetzt, dass für unser Beispiel der <b>t-Test für unabhängige Stichproben</b> passt und dass seine Voraussetzung Normalverteilung erfüllt ist. Im nächsten Kurs <i>Unterschiede und Zusammenhänge analysieren</i> führst du den t-Test in JASP durch, prüfst die Varianzhomogenität und interpretierst <i>p</i>-Wert und Effektstärke.
</div>
<div style="text-align: center; font-size: 1.2em; font-weight: bold; color: #4e66bd; margin-top: 1.2rem;">
🎵 Hat Musik einen Einfluss auf die Ausdauerleistung? 🏃
</div>

---
 
## Literatur
 
Cohen, J. (1988). <i>Statistical power analysis for the behavioral sciences</i> (2nd ed.). Lawrence Erlbaum.

Cronbach, L. J. (1951). Coefficient alpha and the internal structure of tests. <i>Psychometrika, 16</i>(3), 297–334.

Döring, N. & Bortz, J. (2016). <i>Forschungsmethoden und Evaluation in den Sozial- und Humanwissenschaften</i> (5. Aufl.). Springer.

Eid, M., Gollwitzer, M. & Schmitt, M. (2017). <i>Statistik und Forschungsmethoden</i> (5. Aufl.). Beltz.

JASP Team (2024). <i>JASP</i> (Version 0.19) [Computer software]. https://jasp-stats.org/

Moosbrugger, H. & Kelava, A. (Hrsg.). (2020). <i>Testtheorie und Fragebogenkonstruktion</i> (3. Aufl.). Springer. DOI: 10.1007/978-3-662-61532-4

Shapiro, S. S. & Wilk, M. B. (1965). An analysis of variance test for normality (complete samples). <i>Biometrika, 52</i>(3–4), 591–611.
