
<!--
author: Swantje Brandt
email: swantje.brandt@uni-flensburg.de
version: 0.0.1
language: de
narrator: Deutsch Female

import:  https://raw.githubusercontent.com/EUF-SpoWis/M1_Einfuehrung_Sportwissenschaft/refs/heads/main/config.md
import: https://raw.githubusercontent.com/liaTemplates/PyScript/main/README.md

link:   https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css
        https://cdn.jsdelivr.net/gh/EUF-SpoWis/Wissenschaftliches-Arbeiten@main/Lia-Anpassungen/Ausblendungen.css

-->

## Zusammenhänge analysieren


[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/07_Zusammenhaenge_analysieren.md)


| Parameter                | Kursinformationen                                                                               |
| ------------------------ | ----------------------------------------------------------------------------------------------- |
| **Veranstaltung:**       | Wissenschaftliches Arbeiten                                                                                 |
| **Semester:**            |                                                                                 |
| **Hochschule:**          | `Europa-Universität Flensburg`                                                                  |
| **Inhalte:**             | `Sportwissenschaftliche Methoden mit Fokus auf der Analyse von Zusammenhängen `                  |
| **Link auf GitHub:**     | https://github.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/blob/main/07_Zusammenhaenge_analysieren.md      |
| **Autoren:**             | @author                                                                                      |

> (c) Alle Rechte vorbehalten. 



## Inhalt des Kurses

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Im Kurs <i>Grundlagen statistischer Tests</i> hast du gelernt, wozu statistische Tests gebraucht werden und welcher Test zu welcher Fragestellung passt. In diesem Kurs lernst du die einzelnen Tests genauer kennen und führst sie in JASP durch. Folgende Inhalte begegnen dir auf den nachfolgenden Seiten:
</div>

<section>

1. Grundlagen: So läuft jeder Test ab
2. Die Tests im Einzelnen
    3. **Zwei unabhängige Gruppen**: t-Test und Mann-Whitney-U-Test
    4. **Zwei abhängige Messungen**: t-Test für verbundene Stichproben und Wilcoxon-Test
    5. **Mehr als zwei Gruppen oder Messungen**: ANOVA, Kruskal-Wallis- und Friedman-Test
    6. **Zusammenhänge**: Korrelation und lineare Regression
    7. **Häufigkeiten**: Chi²-Test

</section>

## Lesehinweise für den Kurs

<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 In diesen Boxen stehen Hinweise, um den Ablauf des Kurses besser zu verstehen. Sie tauchen auf, wenn du den Kurs in den Lehrbuchmodus stellst. Klicke dafür oben rechts auf das Sprechblasensymbol.
</div>

<div style="height: 15px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ Gelbe Boxen 🏃🏾‍♀️<br>
In den gelben Boxen findest du wie in den vorherigen Kursen das Anwendungsbeispiel zum Einfluss von Musik auf die <b>Ausdauerleistung</b>. Für jeden Test wird das Beispiel passend abgewandelt.
</div>

<div style="height: 15px;"></div>

<div style="border: 2px solid #4e66bd; border-radius: 12px; padding: 0.8rem 1.3rem;">
👉 Ausklappbare Bereiche 👉<br>
Hinter den ausklappbaren Bereichen findest du die Daten zum Herunterladen, JASP-Ausgaben, Vertiefungen und Musterlösungen zum selbstständigen Erarbeiten.
</div>

## Ablaufdiagramm

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier siehst du die Testfamilien dieses Kurses. Jede Spalte entspricht einer Zeile aus der Testübersicht im Grundlagenkurs: links der klassische (parametrische) Test, darunter seine nichtparametrische Alternative. Diese Gruppen gehen wir nun Stück für Stück durch.
</div>

<section>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Zwei unabhängige Gruppen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für unabhängige Stichproben</li>
<li style="margin-top:5px;">Mann-Whitney-U-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Zwei abhängige Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für verbundene Stichproben</li>
<li style="margin-top:5px;">Wilcoxon-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Mehr als zwei Gruppen / Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Einfaktorielle ANOVA</li>
<li style="margin-top:5px;">Kruskal-Wallis-Test</li>
<li style="margin-top:5px;">ANOVA mit Messwiederholung</li>
<li style="margin-top:5px;">Friedman-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Zusammenhänge</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Pearson-Korrelation</li>
<li style="margin-top:5px;">Spearman-Rangkorrelation</li>
<li style="margin-top:5px;">Lineare Regression</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Häufigkeiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Chi²-Test</li>
</ul>
</div>

</div>
</div>

<p style="text-align:center; color:#617080; font-size:13px;">Unterschiede und Zusammenhänge testen · parametrisch und nichtparametrisch</p>

</section>

---

## Einstiegsbeispiel

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Das Musikbeispiel kennst du schon. Damit du jeden Test an einem passenden Fall siehst, wird die Studie in diesem Kurs in fünf Varianten durchgespielt.
</div>

<div style="height: 15px;"></div>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin: 20px 0;">

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">👥</div>
<div style="text-align: center; font-size: 1.1em;"><b>Variante 1</b></div>
<div style="font-size: 0.9em;">20 Personen, zwei Gruppen: ohne vs. mit Musik.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🔁</div>
<div style="text-align: center; font-size: 1.1em;"><b>Variante 2</b></div>
<div style="font-size: 0.9em;">10 Personen laufen zweimal: einmal ohne, einmal mit Musik.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🎚️</div>
<div style="text-align: center; font-size: 1.1em;"><b>Variante 3</b></div>
<div style="font-size: 0.9em;">Drei Bedingungen: ohne, langsame und schnelle Musik.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📈</div>
<div style="text-align: center; font-size: 1.1em;"><b>Variante 4</b></div>
<div style="font-size: 0.9em;">Hängt das Musiktempo (BPM) mit der Strecke zusammen?</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">✅</div>
<div style="text-align: center; font-size: 1.1em;"><b>Variante 5</b></div>
<div style="font-size: 0.9em;">Bestehen mit Musik mehr Personen den Cooper-Test?</div>
</div>

</div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Wirkung von Musik auf die Ausdauerleistung</b> 🏃🏾‍♀️<br>
Die Forschungsfrage bleibt immer dieselbe: <i>Welchen Einfluss hat Musik auf die Ausdauerleistung von Sportstudierenden?</i> Je nach Studiendesign und Art der Variablen passt aber ein anderer Test.
</div>

---

## Grundlagen

<div style="border: 2px solid #090ceb; border-radius: 12px; padding: 0.8rem 1.3rem;">
<span style="font-size: 1.2em;">In den Grundlagen klären wir, nach welchem <b>Schema</b> jeder Test abläuft und was du für alle Tests wissen musst.</span>
</div>

### So läuft jeder Test ab

<section>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Egal welcher Test: Das Vorgehen ist immer gleich. Alle Tests in diesem Kurs werden nach diesen fünf Schritten vorgestellt.
</div>

<div style="height: 15px;"></div>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 15px; margin: 20px 0;">

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">⚖️</div>
<div style="text-align: center; font-size: 1.1em;"><b>1. Hypothesen</b></div>
<div style="font-size: 0.9em;">H0 und H1 formulieren.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">✔️</div>
<div style="text-align: center; font-size: 1.1em;"><b>2. Voraussetzungen</b></div>
<div style="font-size: 0.9em;">Prüfen, ob der Test passt, sonst Alternative wählen.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🖥️</div>
<div style="text-align: center; font-size: 1.1em;"><b>3. Durchführen</b></div>
<div style="font-size: 0.9em;">Test in JASP berechnen, Prüfgröße und <i>p</i>-Wert ablesen.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">📏</div>
<div style="text-align: center; font-size: 1.1em;"><b>4. Effektstärke</b></div>
<div style="font-size: 0.9em;">Einschätzen, wie groß der Effekt ist.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">✍️</div>
<div style="text-align: center; font-size: 1.1em;"><b>5. Berichten</b></div>
<div style="font-size: 0.9em;">Ergebnis nach APA formulieren.</div>
</div>

</div>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

</section>

---

### Einseitig oder zweiseitig testen?

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Im Grundlagenkurs hast du gerichtete und ungerichtete Hypothesen kennengelernt. Diese Unterscheidung bestimmt, ob ein Test einseitig oder zweiseitig gerechnet wird.
</div>

<div style="height: 15px;"></div>

| Hypothese | Test | Beispiel | JASP-Einstellung |
| :-- | :-- | :-- | :-- |
| ungerichtet | zweiseitig | Es gibt einen Unterschied zwischen mit und ohne Musik. | Alt. Hypothesis: Group 1 ≠ Group 2 |
| gerichtet | einseitig | Mit Musik wird weiter gelaufen als ohne. | Alt. Hypothesis: Group 1 &lt; Group 2 bzw. &gt; |

<div style="height: 10px;"></div>

<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Ob einseitig oder zweiseitig getestet wird, muss <b>vor</b> der Auswertung feststehen. Wer erst nach einem knapp nicht signifikanten Ergebnis auf einseitig wechselt, verfälscht das Ergebnis. Im Zweifel wird zweiseitig getestet. In diesem Kurs rechnen wir alle Beispiele zweiseitig.
</div>

---

### Effektstärken im Überblick

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Jede Testfamilie hat ihr eigenes Effektstärkemaß. Diese Tabelle kannst du immer wieder nachschlagen.
</div>

<div style="height: 15px;"></div>

| Effektstärke | Verwendet bei | klein | mittel | groß |
| :-- | :-- | :-: | :-: | :-: |
| Cohens *d* | t-Tests | 0,2 | 0,5 | 0,8 |
| Rangbiseriale Korrelation *r*<sub>rb</sub> | Mann-Whitney-U, Wilcoxon | ,1 | ,3 | ,5 |
| *η*² bzw. partielles *η*²<sub>p</sub> | ANOVA | ,01 | ,06 | ,14 |
| Korrelation *r* bzw. *ρ* | Pearson, Spearman | ,1 | ,3 | ,5 |
| *R*² | Regression | ,02 | ,13 | ,26 |
| *φ* bzw. Cramérs *V* | Chi²-Test (2 × 2) | ,1 | ,3 | ,5 |

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Cohen (1988)
</div>

---

### Datenformat: lang oder breit?

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Für unabhängige und abhängige Stichproben müssen die Daten in JASP unterschiedlich angeordnet sein. Das ist eine häufige Fehlerquelle.
</div>

<div style="height: 15px;"></div>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 15px; margin: 20px 0;">

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">↕️</div>
<div style="text-align: center; font-size: 1.1em;"><b>Langformat</b></div>
<div style="text-align: center; font-style: italic; color: #4a5568; margin: 6px 0 8px 0;">für unabhängige Stichproben</div>
<div style="font-size: 0.9em;">Eine Spalte für die Gruppe, eine Spalte für die AV. Jede Person steht in genau einer Zeile.</div>
<div style="margin-top: 10px; padding: 8px 10px; background: #ffffff; border-radius: 8px; font-size: 0.85em; font-family: monospace;">Person, Gruppe, Strecke<br>1, ohne Musik, 2350<br>11, mit Musik, 2500</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">↔️</div>
<div style="text-align: center; font-size: 1.1em;"><b>Breitformat</b></div>
<div style="text-align: center; font-style: italic; color: #4a5568; margin: 6px 0 8px 0;">für abhängige Stichproben</div>
<div style="font-size: 0.9em;">Eine Spalte pro Messung. Alle Messungen einer Person stehen in derselben Zeile.</div>
<div style="margin-top: 10px; padding: 8px 10px; background: #ffffff; border-radius: 8px; font-size: 0.85em; font-family: monospace;">Person, ohne, mit<br>1, 2400, 2480<br>2, 2510, 2530</div>
</div>

</div>

---

## Zwei unabhängige Gruppen

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Wir beginnen mit dem Design aus den vorherigen Kursen: Zwei verschiedene Gruppen werden verglichen.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Zwei unabhängige Gruppen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für unabhängige Stichproben</li>
<li style="margin-top:5px;">Mann-Whitney-U-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Zwei abhängige Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für verbundene Stichproben</li>
<li style="margin-top:5px;">Wilcoxon-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Mehr als zwei Gruppen / Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Einfaktorielle ANOVA</li>
<li style="margin-top:5px;">Kruskal-Wallis-Test</li>
<li style="margin-top:5px;">ANOVA mit Messwiederholung</li>
<li style="margin-top:5px;">Friedman-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Zusammenhänge</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Pearson-Korrelation</li>
<li style="margin-top:5px;">Spearman-Rangkorrelation</li>
<li style="margin-top:5px;">Lineare Regression</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Häufigkeiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Chi²-Test</li>
</ul>
</div>

</div>
</div>

<p style="text-align:center; color:#617080; font-size:13px;">Unterschiede und Zusammenhänge testen · parametrisch und nichtparametrisch</p>

---

### t-Test für unabhängige Stichproben

<section>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier lernst du, was der t-Test für unabhängige Stichproben macht und welche Voraussetzungen er hat.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Der <b>t-Test für unabhängige Stichproben</b> prüft, ob sich die <b>Mittelwerte zweier Gruppen</b> mit verschiedenen Personen unterscheiden. Er teilt den Mittelwertsunterschied durch seine zufällige Schwankung (Standardfehler). Das Ergebnis ist die Prüfgröße <i>t</i>: Je größer <i>t</i>, desto weniger lässt sich der Unterschied durch Zufall erklären.</span>
</div>

> [!TIP] ✔️ Voraussetzungen
> - AV metrisch
> - zwei unabhängige Gruppen
> - AV in jeder Gruppe annähernd normalverteilt (Shapiro-Wilk, Q-Q-Plot)
> - gleiche Varianzen in beiden Gruppen (<b>Levene-Test</b>, H0: Die Varianzen sind gleich)

> [!NOTE] 🔀 Wenn die Varianzen ungleich sind
> Ist der Levene-Test signifikant (<i>p</i> &lt; ,05), wird statt des klassischen t-Tests (Student) der <b>Welch-Test</b> verwendet. Er korrigiert die Freiheitsgrade und ist robust gegenüber ungleichen Varianzen.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 1: ohne vs. mit Musik</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Mit und ohne Musik laufen Sportstudierende im Mittel gleich weit.</p><p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Mit und ohne Musik laufen Sportstudierende im Mittel unterschiedlich weit.</p><p style="margin: 0.5rem 0 0 0;"><b>Voraussetzungen:</b> Normalverteilung ist in beiden Gruppen gegeben (siehe Grundlagenkurs), Levene-Test <i>F</i>(1, 18) = 0,11, <i>p</i> = ,746 ➜ gleiche Varianzen.</p>
</div>

<div style="height: 15px;"></div>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

</section>

---

#### t-Test in JASP

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Du nutzt die Datei <code>ausdauer_musik.csv</code> aus dem Grundlagenkurs. Sie liegt bereits im Langformat vor.
</div>

<div style="height: 15px;"></div>

>[!TIP] 🧪 1. Analyse öffnen
> T-Tests ➜ Independent Samples T-Test.

>[!TIP] 🔗 2. Variablen zuweisen
> Strecke in „Dependent Variables“, Gruppe in „Grouping Variable“.

>[!TIP] ☑️ 3. Optionen wählen
> Tests: Student · Additional Statistics: Effect size (Cohen’s d), Descriptives · Assumption Checks: Normality, Equality of variances.

<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>

**Independent Samples T-Test**

<!-- data-type="none" -->
| | t | df | p | Cohen’s d |
| :-- | :-: | :-: | :-: | :-: |
| Strecke | −3,04 | 18 | ,007 | −1,36 |

**Test of Equality of Variances (Levene’s)**

<!-- data-type="none" -->
| | F | df1 | df2 | p |
| :-- | :-: | :-: | :-: | :-: |
| Strecke | 0,11 | 1 | 18 | ,746 |

<div style="font-size: 0.8em; opacity: 0.7;">Fiktive Daten, nachgebaut im Stil der JASP-Ausgabe.</div>

</details>

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 1: Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>t und p:</b> <i>t</i>(18) = −3,04, <i>p</i> = ,007 ➜ signifikant, die H0 wird verworfen.</p><p style="margin: 0.5rem 0 0 0;"><b>Vorzeichen:</b> JASP rechnet „ohne Musik minus mit Musik“. Das Minus zeigt nur, dass die zweite Gruppe den höheren Mittelwert hat.</p><p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> <i>d</i> = 1,36 ➜ großer Effekt.</p>
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
<i>Teilnehmende mit Musik liefen im Cooper-Test eine signifikant größere Strecke (M = 2584 m, SD = 102,55) als Teilnehmende ohne Musik (M = 2450 m, SD = 94,75), t(18) = 3,04, p = ,007, d = 1,36.</i>
</div>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 JASP Team (2024)
</div>

---

### Mann-Whitney-U-Test

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Mann-Whitney-U-Test ist die nichtparametrische Alternative zum t-Test für unabhängige Stichproben. Du nutzt ihn bei ordinalen Daten oder wenn die Normalverteilung deutlich verletzt ist.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Alle Werte beider Gruppen werden gemeinsam der Größe nach geordnet und erhalten Rangplätze. Der Test prüft, ob die Ränge einer Gruppe systematisch höher liegen als die der anderen. Er vergleicht also <b>keine Mittelwerte</b>, sondern die Verteilungen bzw. Mediane.</span>
</div>

>[!TIP] 🖥️ In JASP
> Im selben Fenster wie der t-Test unter „Tests“ zusätzlich <b>Mann-Whitney</b> anhaken. Als Effektstärke gibt JASP die rangbiseriale Korrelation aus. JASP bezeichnet die Prüfgröße als <i>W</i>, sie entspricht <i>U</i>.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 1: Mann-Whitney-U-Test</b> 🏃🏾‍♀️<br>
<i>U</i> = 16,5, <i>p</i> = ,011, <i>r</i><sub>rb</sub> = ,67 ➜ auch nichtparametrisch ein signifikanter, großer Unterschied. Da die Voraussetzungen für den t-Test erfüllt sind, wird hier aber der t-Test berichtet.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA), falls der U-Test verwendet würde:</b><br>
<i>Teilnehmende mit Musik liefen eine signifikant größere Strecke (Mdn = 2575 m) als Teilnehmende ohne Musik (Mdn = 2460 m), U = 16,5, p = ,011, r<sub>rb</sub> = ,67.</i>
</div>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

---

#### Anwendung: t-Test berichten

> [!NOTE] **Aufgabe**
> Eine andere Studie vergleicht Fußballerinnen (*n* = 15, *M* = 2620 m, *SD* = 110) und Handballerinnen (*n* = 15, *M* = 2540 m, *SD* = 120) im Cooper-Test. JASP gibt aus: *t*(28) = 1,90, *p* = ,068, *d* = 0,69. Formuliere den Ergebnisbericht.

<textarea rows="3" style="width:100%;"></textarea>

<details>
<summary><b>👉 Klicke hier, um die Musterlösung einzublenden</b></summary>

*Fußballerinnen (M = 2620 m, SD = 110) und Handballerinnen (M = 2540 m, SD = 120) unterschieden sich im Cooper-Test nicht signifikant, t(28) = 1,90, p = ,068, d = 0,69.*

Hinweis: Der Effekt ist mittel bis groß, wird aber nicht signifikant. Mit 15 Personen pro Gruppe ist die Stichprobe vermutlich zu klein, um ihn sicher nachzuweisen.

</details>

---

### Check-Up: Zwei unabhängige Gruppen

Beantworte die Fragen. Bei einigen Fragen hilft dir ein Hinweis, und nach dem Beantworten bekommst du eine kurze Erklärung.

<div style="height: 15px;"></div>

**Frage 1:** Der Levene-Test ergibt <i>p</i> = ,021. Was tust du?

- [( )] Ich rechne den klassischen t-Test (Student).
- [(X)] Ich rechne den Welch-Test.
- [( )] Ich breche die Auswertung ab.

[[?]] Die H0 des Levene-Tests lautet: Die Varianzen sind gleich.

<details>
<summary><b>👉 Erklärung</b></summary>

Bei <i>p</i> &lt; ,05 sind die Varianzen signifikant ungleich. Der Welch-Test ist dafür robust.

</details>

**Frage 2:** JASP gibt <i>t</i> = −3,04 aus. Was bedeutet das Minuszeichen?

- [( )] Musik verschlechtert die Leistung.
- [(X)] Die zweite Gruppe hat den höheren Mittelwert.
- [( )] Das Ergebnis ist nicht signifikant.

<details>
<summary><b>👉 Erklärung</b></summary>

Das Vorzeichen hängt nur davon ab, welche Gruppe JASP zuerst nimmt. Die Richtung des Effekts liest du an den Mittelwerten ab.

</details>

**Frage 3:** Was vergleicht der Mann-Whitney-U-Test?

- [( )] die Mittelwerte
- [(X)] die Rangplätze der beiden Gruppen
- [( )] die Varianzen

<details>
<summary><b>👉 Erklärung</b></summary>

Der U-Test ordnet alle Werte und prüft, ob die Ränge einer Gruppe systematisch höher liegen.

</details>

---

## Zwei abhängige Messungen

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Jetzt laufen dieselben Personen zweimal. Dadurch fallen Unterschiede zwischen den Personen weg und der Test wird empfindlicher.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Zwei unabhängige Gruppen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für unabhängige Stichproben</li>
<li style="margin-top:5px;">Mann-Whitney-U-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Zwei abhängige Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für verbundene Stichproben</li>
<li style="margin-top:5px;">Wilcoxon-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Mehr als zwei Gruppen / Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Einfaktorielle ANOVA</li>
<li style="margin-top:5px;">Kruskal-Wallis-Test</li>
<li style="margin-top:5px;">ANOVA mit Messwiederholung</li>
<li style="margin-top:5px;">Friedman-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Zusammenhänge</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Pearson-Korrelation</li>
<li style="margin-top:5px;">Spearman-Rangkorrelation</li>
<li style="margin-top:5px;">Lineare Regression</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Häufigkeiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Chi²-Test</li>
</ul>
</div>

</div>
</div>

<p style="text-align:center; color:#617080; font-size:13px;">Unterschiede und Zusammenhänge testen · parametrisch und nichtparametrisch</p>

---

### t-Test für verbundene Stichproben

<section>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier lernst du, wie der t-Test funktioniert, wenn dieselben Personen zweimal gemessen werden.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Der <b>t-Test für verbundene Stichproben</b> berechnet für jede Person die <b>Differenz</b> zwischen den beiden Messungen und prüft, ob der Mittelwert dieser Differenzen von 0 abweicht. Weil jede Person mit sich selbst verglichen wird, spielen Leistungsunterschiede zwischen den Personen keine Rolle.</span>
</div>

> [!TIP] ✔️ Voraussetzungen
> - AV metrisch
> - dieselben Personen zweimal gemessen (Daten im Breitformat)
> - die <b>Differenzen</b> sind annähernd normalverteilt

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 2: dieselben Personen ohne und mit Musik</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Design:</b> 10 Sportstudierende laufen den Cooper-Test an zwei Tagen, einmal ohne und einmal mit Musik. Die Reihenfolge wird zufällig festgelegt, damit kein Übungseffekt das Ergebnis verfälscht.</p><p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die mittlere Differenz beträgt 0 m.</p><p style="margin: 0.5rem 0 0 0;"><b>Voraussetzung:</b> Shapiro-Wilk für die Differenzen <i>W</i> = 0,87, <i>p</i> = ,100 ➜ keine signifikante Abweichung.</p>
</div>

<div style="height: 15px;"></div>

<details>
<summary><b>👉 Klicke hier, um die Daten zu sehen (ausdauer_messwiederholung.csv).</b></summary>

Die Spalte `langsam` brauchst du erst im nächsten Kapitel. „Mit Musik“ ist hier die Spalte `schnell`.

``` text
Person,ohne,langsam,schnell
1,2400,2450,2480
2,2510,2500,2530
3,2350,2370,2440
4,2620,2640,2610
5,2450,2490,2530
6,2300,2310,2380
7,2580,2610,2600
8,2470,2470,2520
9,2390,2400,2430
10,2530,2580,2610
```

</details>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

</section>

---

#### Verbundener t-Test in JASP

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Lege die Datei <code>ausdauer_messwiederholung.csv</code> wie im Grundlagenkurs an und öffne sie in JASP.
</div>

<div style="height: 15px;"></div>

>[!TIP] 🧪 1. Analyse öffnen
> T-Tests ➜ Paired Samples T-Test.

>[!TIP] 🔗 2. Variablenpaar zuweisen
> `schnell` und `ohne` gemeinsam als Paar in „Variable Pairs“ ziehen.

>[!TIP] ☑️ 3. Optionen wählen
> Tests: Student · Additional Statistics: Effect size, Descriptives · Assumption Checks: Normality.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 2: Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Mittelwerte:</b> ohne Musik <i>M</i> = 2460 m (<i>SD</i> = 102,09), mit Musik <i>M</i> = 2513 m (<i>SD</i> = 80,28), mittlere Differenz 53 m.</p><p style="margin: 0.5rem 0 0 0;"><b>t und p:</b> <i>t</i>(9) = 4,88, <i>p</i> &lt; ,001 ➜ signifikant.</p><p style="margin: 0.5rem 0 0 0;"><b>Effektstärke:</b> <i>d</i> = 1,54 ➜ großer Effekt.</p>
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
<i>Mit Musik liefen die Teilnehmenden eine signifikant größere Strecke (M = 2513 m, SD = 80,28) als ohne Musik (M = 2460 m, SD = 102,09), t(9) = 4,88, p &lt; ,001, d = 1,54.</i>
</div>

<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Der Unterschied von 53 m ist kleiner als die 134 m in Variante 1 und trotzdem deutlich signifikant. Da jede Person mit sich selbst verglichen wird, fällt die Streuung zwischen den Personen weg.
</div>

---

### Wilcoxon-Test

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Wilcoxon-Test (Vorzeichen-Rang-Test) ist die nichtparametrische Alternative zum t-Test für verbundene Stichproben.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Auch hier werden zuerst die Differenzen gebildet. Diese werden nach ihrer Größe geordnet und erhalten Rangplätze. Dann prüft der Test, ob die Ränge der positiven Differenzen deutlich größer sind als die der negativen.</span>
</div>

>[!TIP] 🖥️ In JASP
> Im Fenster des Paired Samples T-Test unter „Tests“ <b>Wilcoxon signed-rank</b> anhaken.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 2: Wilcoxon-Test</b> 🏃🏾‍♀️<br>
<i>W</i> = 54, <i>p</i> = ,004, <i>r</i><sub>rb</sub> = ,96. Neun von zehn Personen liefen mit Musik weiter.
</div>

<div style="height: 10px;"></div>

<div style="font-size: 0.8em; opacity: 0.7;">Bei gleichen Differenzen (Rangbindungen) kann der <i>p</i>-Wert in JASP je nach Berechnungsmethode leicht abweichen.</div>

---

### Check-Up: Zwei abhängige Messungen

Beantworte die Fragen. Bei einigen Fragen hilft dir ein Hinweis, und nach dem Beantworten bekommst du eine kurze Erklärung.

<div style="height: 15px;"></div>

**Frage 1:** Wofür wird beim verbundenen t-Test die Normalverteilung geprüft?

- [( )] für jede Messung getrennt
- [(X)] für die Differenzen zwischen den Messungen
- [( )] für alle Werte zusammen

<details>
<summary><b>👉 Erklärung</b></summary>

Der verbundene t-Test rechnet mit den Differenzen. Deshalb müssen diese annähernd normalverteilt sein.

</details>

**Frage 2:** Wie müssen die Daten für einen verbundenen t-Test in JASP angeordnet sein?

- [( )] im Langformat: eine Spalte für die Bedingung, eine für die Strecke
- [(X)] im Breitformat: eine Spalte pro Messung
- [( )] Das ist egal.

<details>
<summary><b>👉 Erklärung</b></summary>

Bei abhängigen Stichproben müssen alle Messungen einer Person in derselben Zeile stehen.

</details>

**Frage 3:** Warum wird beim Messwiederholungsdesign die Reihenfolge der Bedingungen zufällig festgelegt?

- [(X)] Damit Übungs- oder Ermüdungseffekte das Ergebnis nicht verfälschen.
- [( )] Damit der Test einseitig gerechnet werden kann.
- [( )] Damit die Daten normalverteilt sind.

<details>
<summary><b>👉 Erklärung</b></summary>

Würden alle zuerst ohne Musik laufen, könnte ein Unterschied auch durch Übung am zweiten Tag entstehen.

</details>

---

## Mehr als zwei Gruppen oder Messungen

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Bei drei oder mehr Bedingungen reicht ein t-Test nicht mehr aus. Hier kommt die Varianzanalyse (ANOVA) ins Spiel.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Zwei unabhängige Gruppen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für unabhängige Stichproben</li>
<li style="margin-top:5px;">Mann-Whitney-U-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Zwei abhängige Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für verbundene Stichproben</li>
<li style="margin-top:5px;">Wilcoxon-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Mehr als zwei Gruppen / Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Einfaktorielle ANOVA</li>
<li style="margin-top:5px;">Kruskal-Wallis-Test</li>
<li style="margin-top:5px;">ANOVA mit Messwiederholung</li>
<li style="margin-top:5px;">Friedman-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Zusammenhänge</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Pearson-Korrelation</li>
<li style="margin-top:5px;">Spearman-Rangkorrelation</li>
<li style="margin-top:5px;">Lineare Regression</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Häufigkeiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Chi²-Test</li>
</ul>
</div>

</div>
</div>

<p style="text-align:center; color:#617080; font-size:13px;">Unterschiede und Zusammenhänge testen · parametrisch und nichtparametrisch</p>

---

### Einfaktorielle ANOVA

<section>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier lernst du, warum man nicht einfach mehrere t-Tests rechnet und wie die ANOVA stattdessen vorgeht.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Die <b>einfaktorielle Varianzanalyse (ANOVA)</b> prüft, ob sich die Mittelwerte von <b>drei oder mehr unabhängigen Gruppen</b> unterscheiden. Sie vergleicht die Streuung <b>zwischen</b> den Gruppen (Signal) mit der Streuung <b>innerhalb</b> der Gruppen (Rauschen). Das Verhältnis ist die Prüfgröße <i>F</i>.</span>
</div>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 15px; margin: 20px 0;">

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">⚠️</div>
<div style="text-align: center; font-size: 1.1em;"><b>Warum nicht mehrere t-Tests?</b></div>
<div style="font-size: 0.9em;">Jeder Test hat eine Irrtumswahrscheinlichkeit von 5 %. Bei drei t-Tests steigt die Gefahr, mindestens einmal fälschlich einen Effekt zu finden, auf etwa 14 % (<b>Alpha-Fehler-Kumulierung</b>).</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">🔍</div>
<div style="text-align: center; font-size: 1.1em;"><b>Omnibus-Test und Post-hoc-Tests</b></div>
<div style="font-size: 0.9em;">Die ANOVA sagt nur, <b>dass</b> es irgendwo einen Unterschied gibt. <b>Welche</b> Gruppen sich unterscheiden, zeigen anschließend Post-hoc-Tests (z. B. Tukey), die die Alpha-Fehler-Kumulierung korrigieren.</div>
</div>

</div>

> [!TIP] ✔️ Voraussetzungen
> - AV metrisch, drei oder mehr unabhängige Gruppen
> - AV in jeder Gruppe annähernd normalverteilt
> - gleiche Varianzen in allen Gruppen (Levene-Test)

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 3a: drei unabhängige Gruppen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Design:</b> 30 Sportstudierende werden zufällig drei Gruppen zugeteilt: ohne Musik, langsame Musik, schnelle Musik.</p><p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Alle drei Gruppen laufen im Mittel gleich weit.</p><p style="margin: 0.5rem 0 0 0;"><b>H1:</b> Mindestens zwei Gruppen unterscheiden sich.</p>
</div>

<div style="height: 15px;"></div>

<details>
<summary><b>👉 Klicke hier, um die Daten zu sehen (ausdauer_drei_gruppen.csv).</b></summary>

``` text
Person,Gruppe,Strecke
1,ohne,2350
2,ohne,2480
3,ohne,2410
4,ohne,2600
5,ohne,2290
6,ohne,2520
7,ohne,2450
8,ohne,2380
9,ohne,2550
10,ohne,2470
11,langsam,2420
12,langsam,2550
13,langsam,2460
14,langsam,2390
15,langsam,2610
16,langsam,2500
17,langsam,2440
18,langsam,2530
19,langsam,2480
20,langsam,2570
21,schnell,2500
22,schnell,2620
23,schnell,2480
24,schnell,2710
25,schnell,2440
26,schnell,2590
27,schnell,2650
28,schnell,2530
29,schnell,2760
30,schnell,2560
```

</details>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

</section>

---

#### ANOVA in JASP

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Datei <code>ausdauer_drei_gruppen.csv</code> liegt im Langformat vor, weil es sich um verschiedene Personen handelt.
</div>

<div style="height: 15px;"></div>

>[!TIP] 🧪 1. Analyse öffnen
> ANOVA ➜ ANOVA.

>[!TIP] 🔗 2. Variablen zuweisen
> Strecke in „Dependent Variable“, Gruppe in „Fixed Factors“.

>[!TIP] ☑️ 3. Optionen wählen
> Display: Descriptive statistics, Estimates of effect size (η²) · Assumption Checks: Homogeneity tests, Q-Q plot of residuals · Post Hoc Tests: Gruppe hinüberziehen, Tukey.

<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>

**ANOVA – Strecke**

<!-- data-type="none" -->
| Cases | Sum of Squares | df | Mean Square | F | p | η² |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: |
| Gruppe | 93 006,67 | 2 | 46 503,33 | 5,72 | ,009 | ,30 |
| Residuals | 219 690,00 | 27 | 8 136,67 | | | |

**Post Hoc Comparisons – Gruppe (Tukey)**

<!-- data-type="none" -->
| | Mean Difference | p<sub>tukey</sub> |
| :-- | :-: | :-: |
| langsam – ohne | 45,00 | ,513 |
| schnell – ohne | 134,00 | ,007 |
| schnell – langsam | 89,00 | ,088 |

<div style="font-size: 0.8em; opacity: 0.7;">Fiktive Daten, nachgebaut im Stil der JASP-Ausgabe.</div>

</details>

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 3a: Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Mittelwerte:</b> ohne <i>M</i> = 2450 m (<i>SD</i> = 94,75), langsam <i>M</i> = 2495 m (<i>SD</i> = 70,12), schnell <i>M</i> = 2584 m (<i>SD</i> = 102,55).</p><p style="margin: 0.5rem 0 0 0;"><b>Voraussetzungen:</b> Levene <i>F</i>(2, 27) = 0,68, <i>p</i> = ,518 ➜ gleiche Varianzen.</p><p style="margin: 0.5rem 0 0 0;"><b>ANOVA:</b> <i>F</i>(2, 27) = 5,72, <i>p</i> = ,009, <i>η</i>² = ,30 ➜ signifikant, großer Effekt.</p><p style="margin: 0.5rem 0 0 0;"><b>Post hoc:</b> Nur schnelle Musik unterscheidet sich signifikant von ohne Musik.</p>
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
<i>Die Musikbedingung hatte einen signifikanten Einfluss auf die gelaufene Strecke, F(2, 27) = 5,72, p = ,009, η² = ,30. Post-hoc-Tests nach Tukey zeigten, dass Teilnehmende mit schneller Musik (M = 2584 m) signifikant weiter liefen als Teilnehmende ohne Musik (M = 2450 m, p = ,007). Die übrigen Vergleiche waren nicht signifikant.</i>
</div>

---

### Kruskal-Wallis-Test

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Kruskal-Wallis-Test ist die nichtparametrische Alternative zur einfaktoriellen ANOVA. Er erweitert den Mann-Whitney-U-Test auf mehr als zwei Gruppen.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Alle Werte werden gemeinsam in eine Rangfolge gebracht. Der Test prüft, ob sich die mittleren Ränge der Gruppen unterscheiden. Die Prüfgröße heißt <i>H</i>. Ist er signifikant, folgen paarweise Vergleiche (in JASP: Dunn-Test).</span>
</div>

>[!TIP] 🖥️ In JASP
> Im ANOVA-Fenster unter „Nonparametrics“ Gruppe in das rechte Feld ziehen. Paarweise Vergleiche: „Dunn’s post hoc test“ unter „Post Hoc Tests“.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 3a: Kruskal-Wallis-Test</b> 🏃🏾‍♀️<br>
<i>H</i>(2) = 7,77, <i>p</i> = ,021 ➜ auch nichtparametrisch unterscheiden sich die Gruppen signifikant.
</div>

---

### ANOVA mit Messwiederholung

<section>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Laufen dieselben Personen unter drei oder mehr Bedingungen, wird die ANOVA mit Messwiederholung verwendet. Sie erweitert den verbundenen t-Test.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Die <b>ANOVA mit Messwiederholung</b> prüft, ob sich die Mittelwerte von <b>drei oder mehr Messungen derselben Personen</b> unterscheiden. Wie beim verbundenen t-Test werden Unterschiede zwischen den Personen herausgerechnet. Als Effektstärke wird das partielle <i>η</i>²<sub>p</sub> berichtet.</span>
</div>

> [!TIP] ✔️ Voraussetzungen
> - AV metrisch, dieselben Personen unter allen Bedingungen (Breitformat)
> - annähernde Normalverteilung
> - <b>Sphärizität</b>: Die Varianzen der Differenzen zwischen allen Bedingungspaaren sind gleich. Geprüft mit dem <b>Mauchly-Test</b> (H0: Sphärizität liegt vor).

> [!WARNING] 🔀 Wenn die Sphärizität verletzt ist
> Ist der Mauchly-Test signifikant, wird die <b>Greenhouse-Geisser-Korrektur</b> verwendet. Sie verringert die Freiheitsgrade, damit der <i>p</i>-Wert nicht zu klein ausfällt. Bei nur zwei Messungen gibt es keine Sphärizitätsprüfung.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 3b: dieselben Personen unter drei Bedingungen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Design:</b> Die 10 Personen aus Variante 2 laufen an drei Tagen in zufälliger Reihenfolge: ohne, mit langsamer und mit schneller Musik (Datei <code>ausdauer_messwiederholung.csv</code>).</p><p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Die mittlere Strecke ist unter allen drei Bedingungen gleich.</p>
</div>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

</section>

---

#### ANOVA mit Messwiederholung in JASP

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Bei der ANOVA mit Messwiederholung muss JASP zuerst wissen, welche Spalten zu welcher Bedingung gehören.
</div>

<div style="height: 15px;"></div>

>[!TIP] 🧪 1. Analyse öffnen
> ANOVA ➜ Repeated Measures ANOVA.

>[!TIP] 🏷️ 2. Faktor definieren
> Unter „Repeated Measures Factors“ den Faktor `Musik` nennen und die Stufen `ohne`, `langsam`, `schnell` eintragen.

>[!TIP] 🔗 3. Spalten zuweisen
> Die Spalten `ohne`, `langsam` und `schnell` in die passenden Felder unter „Repeated Measures Cells“ ziehen.

>[!TIP] ☑️ 4. Optionen wählen
> Display: Descriptive statistics, Estimates of effect size (partial η²) · Assumption Checks: Sphericity tests, Sphericity corrections (Greenhouse-Geisser) · Post Hoc Tests: Musik, Correction: Bonferroni.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 3b: Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Mittelwerte:</b> ohne <i>M</i> = 2460 m (<i>SD</i> = 102,09), langsam <i>M</i> = 2482 m (<i>SD</i> = 106,12), schnell <i>M</i> = 2513 m (<i>SD</i> = 80,28).</p><p style="margin: 0.5rem 0 0 0;"><b>Sphärizität:</b> Mauchly <i>W</i> = 0,72, <i>p</i> = ,266 ➜ nicht verletzt, keine Korrektur nötig.</p><p style="margin: 0.5rem 0 0 0;"><b>ANOVA:</b> <i>F</i>(2, 18) = 16,46, <i>p</i> &lt; ,001, <i>η</i>²<sub>p</sub> = ,65 ➜ signifikant, großer Effekt.</p><p style="margin: 0.5rem 0 0 0;"><b>Post hoc (Bonferroni):</b> Alle drei Bedingungen unterscheiden sich signifikant (ohne – langsam <i>p</i> = ,023; langsam – schnell <i>p</i> = ,037; ohne – schnell <i>p</i> = ,003).</p>
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
<i>Eine ANOVA mit Messwiederholung zeigte einen signifikanten Effekt der Musikbedingung auf die gelaufene Strecke, F(2, 18) = 16,46, p &lt; ,001, η²<sub>p</sub> = ,65. Die Sphärizitätsannahme war erfüllt (Mauchly W = 0,72, p = ,266). Bonferroni-korrigierte Post-hoc-Tests zeigten, dass die Teilnehmenden mit langsamer Musik weiter liefen als ohne Musik (p = ,023) und mit schneller Musik weiter als mit langsamer Musik (p = ,037).</i>
</div>

---

### Friedman-Test

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Der Friedman-Test ist die nichtparametrische Alternative zur ANOVA mit Messwiederholung.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Für jede Person werden die Bedingungen in eine Rangfolge gebracht (z. B. Rang 1 für die kürzeste, Rang 3 für die längste Strecke dieser Person). Der Test prüft, ob sich die mittleren Ränge der Bedingungen unterscheiden. Die Prüfgröße ist <i>χ</i>².</span>
</div>

>[!TIP] 🖥️ In JASP
> Im Fenster der Repeated Measures ANOVA unter „Nonparametrics“ den Faktor `Musik` in das rechte Feld ziehen. Paarweise Vergleiche: „Conover’s post hoc tests“.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 3b: Friedman-Test</b> 🏃🏾‍♀️<br>
<i>χ</i>²(2) = 10,82, <i>p</i> = ,004 ➜ auch nichtparametrisch ein signifikanter Unterschied.
</div>

<div style="height: 15px;"></div>

<details>
<summary><b>👉 Vertiefung: Mehrfaktorielle ANOVA</b></summary>

>[!TIP] Mehrere unabhängige Variablen
> Werden zwei oder mehr UV gleichzeitig untersucht, z. B. Musik (ohne / mit) und Geschlecht, wird eine <b>mehrfaktorielle ANOVA</b> gerechnet (ANOVA ➜ ANOVA mit mehreren „Fixed Factors“). Sie liefert:
> - einen <b>Haupteffekt</b> für jede UV (z. B. Laufen alle mit Musik weiter?)
> - einen <b>Interaktionseffekt</b> (z. B. Wirkt Musik bei Frauen anders als bei Männern?)

>[!TIP] Interaktion lesen
> Eine Interaktion liegt vor, wenn die Wirkung einer UV von der Ausprägung der anderen UV abhängt. Grafisch: Die Linien im Interaktionsdiagramm verlaufen nicht parallel.

</details>

---

#### Anwendung: Welche ANOVA?

> [!NOTE] **Aufgabe**
> Entscheide jeweils, welcher Test passt, und begründe kurz.
> 1. 45 Personen laufen in drei Gruppen mit 100, 130 oder 160 BPM. Die Strecken sind normalverteilt, der Levene-Test ist signifikant.
> 2. 12 Personen bewerten ihre Anstrengung (Borg-Skala) nach Läufen ohne, mit langsamer und mit schneller Musik.

| 🏃🏾‍♀️ Fall | Test und Begründung |
| :--- | :--- |
| 1 | <textarea rows="2" style="width:100%;"></textarea> |
| 2 | <textarea rows="2" style="width:100%;"></textarea> |

<details>
<summary><b>👉 Klicke hier, um die Musterlösung einzublenden</b></summary>

| 🏃🏾‍♀️ Fall | Test und Begründung |
| :--- | :--- |
| 1 | Einfaktorielle ANOVA: drei unabhängige Gruppen, metrische AV. Wegen ungleicher Varianzen in JASP die <b>Welch-Korrektur</b> wählen (Assumption Checks ➜ Homogeneity corrections: Welch) und Post hoc Games-Howell. |
| 2 | <b>Friedman-Test</b>: dieselben Personen unter drei Bedingungen, und die Borg-Skala ist als einzelnes Item ordinal. |

</details>

---

### Check-Up: Mehr als zwei Gruppen oder Messungen

Beantworte die Fragen. Bei einigen Fragen hilft dir ein Hinweis, und nach dem Beantworten bekommst du eine kurze Erklärung.

<div style="height: 15px;"></div>

**Frage 1:** Warum rechnet man bei drei Gruppen eine ANOVA statt drei t-Tests?

- [( )] Weil t-Tests nur für kleine Stichproben gelten.
- [(X)] Weil sonst die Wahrscheinlichkeit für einen Fehlalarm (Alpha-Fehler) steigt.
- [( )] Weil die ANOVA keine Voraussetzungen hat.

<details>
<summary><b>👉 Erklärung</b></summary>

Mit jedem zusätzlichen Test steigt die Gefahr, zufällig einen „signifikanten“ Unterschied zu finden (Alpha-Fehler-Kumulierung).

</details>

**Frage 2:** Die ANOVA ist signifikant. Was weißt du jetzt?

- [( )] Alle Gruppen unterscheiden sich voneinander.
- [(X)] Mindestens zwei Gruppen unterscheiden sich, welche, zeigen Post-hoc-Tests.
- [( )] Die erste Gruppe unterscheidet sich von der letzten.

<details>
<summary><b>👉 Erklärung</b></summary>

Die ANOVA ist ein Omnibus-Test. Welche Gruppen sich unterscheiden, klären erst die Post-hoc-Tests.

</details>

**Frage 3:** Der Mauchly-Test ist signifikant (<i>p</i> = ,012). Was tust du?

- [( )] einen t-Test rechnen
- [(X)] die Greenhouse-Geisser-Korrektur verwenden
- [( )] den Levene-Test rechnen

[[?]] Die H0 des Mauchly-Tests lautet: Sphärizität liegt vor.

<details>
<summary><b>👉 Erklärung</b></summary>

Die Sphärizität ist verletzt. Die Greenhouse-Geisser-Korrektur passt die Freiheitsgrade an.

</details>

---

## Zusammenhänge

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Bisher ging es um Unterschiede zwischen Gruppen. Jetzt fragen wir, ob zwei metrische Variablen zusammenhängen und ob man eine Variable aus anderen vorhersagen kann.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Zwei unabhängige Gruppen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für unabhängige Stichproben</li>
<li style="margin-top:5px;">Mann-Whitney-U-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Zwei abhängige Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für verbundene Stichproben</li>
<li style="margin-top:5px;">Wilcoxon-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Mehr als zwei Gruppen / Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Einfaktorielle ANOVA</li>
<li style="margin-top:5px;">Kruskal-Wallis-Test</li>
<li style="margin-top:5px;">ANOVA mit Messwiederholung</li>
<li style="margin-top:5px;">Friedman-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Zusammenhänge</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Pearson-Korrelation</li>
<li style="margin-top:5px;">Spearman-Rangkorrelation</li>
<li style="margin-top:5px;">Lineare Regression</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Häufigkeiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Chi²-Test</li>
</ul>
</div>

</div>
</div>

<p style="text-align:center; color:#617080; font-size:13px;">Unterschiede und Zusammenhänge testen · parametrisch und nichtparametrisch</p>

---

### Pearson-Korrelation

<section>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier lernst du den Korrelationskoeffizienten <i>r</i> kennen und wie man ihn liest.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Die <b>Pearson-Korrelation</b> beschreibt Stärke und Richtung des <b>linearen Zusammenhangs</b> zwischen zwei metrischen Variablen. Der Koeffizient <i>r</i> liegt zwischen −1 und +1.</span>
</div>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin: 20px 0;">

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">↗️</div>
<div style="text-align: center; font-size: 1.1em;"><b>r &gt; 0</b></div>
<div style="font-size: 0.9em;">positiver Zusammenhang: je mehr X, desto mehr Y</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">↘️</div>
<div style="text-align: center; font-size: 1.1em;"><b>r &lt; 0</b></div>
<div style="font-size: 0.9em;">negativer Zusammenhang: je mehr X, desto weniger Y</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">➖</div>
<div style="text-align: center; font-size: 1.1em;"><b>r ≈ 0</b></div>
<div style="font-size: 0.9em;">kein linearer Zusammenhang</div>
</div>

</div>

> [!TIP] ✔️ Voraussetzungen
> - zwei metrische Variablen
> - linearer Zusammenhang (im Streudiagramm prüfen)
> - beide Variablen annähernd normalverteilt, keine starken Ausreißer

<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Korrelation ist keine Kausalität. Ein Zusammenhang sagt nicht, welche Variable die andere beeinflusst, oder ob eine dritte Variable beide beeinflusst.
</div>

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 4: Musiktempo und Strecke</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Design:</b> 20 Sportstudierende wählen ihre Laufmusik selbst. Erfasst werden das Tempo der Musik (BPM), der wöchentliche Trainingsumfang (Stunden) und die Strecke.</p><p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Es gibt keinen Zusammenhang zwischen BPM und Strecke (<i>ρ</i> = 0 in der Population).</p>
</div>

<div style="height: 15px;"></div>

<details>
<summary><b>👉 Klicke hier, um die Daten zu sehen (ausdauer_tempo.csv).</b></summary>

``` text
Person,BPM,Training,Strecke
1,95,3,2340
2,100,5,2010
3,105,2,2200
4,110,4,2200
5,115,6,2300
6,120,3,2240
7,120,7,2210
8,125,4,2290
9,130,5,2290
10,130,8,2770
11,135,3,2340
12,140,6,2410
13,140,9,2520
14,145,4,2330
15,150,7,2420
16,150,5,2410
17,155,8,2610
18,160,6,2500
19,165,9,2730
20,170,7,2580
```

</details>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

</section>

---

#### Korrelation in JASP

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Lege die Datei <code>ausdauer_tempo.csv</code> an und öffne sie in JASP. Schau dir vor dem Test immer das Streudiagramm an.
</div>

<div style="height: 15px;"></div>

<!--
data-type="scatterplot"
data-title="Musiktempo und gelaufene Strecke"
data-xlabel="Musiktempo (BPM)"
data-ylabel="Strecke (m)"
-->
| BPM | Strecke |
| --- | --- |
| 95 | 2340 |
| 100 | 2010 |
| 105 | 2200 |
| 110 | 2200 |
| 115 | 2300 |
| 120 | 2240 |
| 120 | 2210 |
| 125 | 2290 |
| 130 | 2290 |
| 130 | 2770 |
| 135 | 2340 |
| 140 | 2410 |
| 140 | 2520 |
| 145 | 2330 |
| 150 | 2420 |
| 150 | 2410 |
| 155 | 2610 |
| 160 | 2500 |
| 165 | 2730 |
| 170 | 2580 |

>[!TIP] 🧪 1. Analyse öffnen
> Regression ➜ Correlation.

>[!TIP] 🔗 2. Variablen zuweisen
> BPM und Strecke in „Variables“ ziehen.

>[!TIP] ☑️ 3. Optionen wählen
> Sample Correlation Coefficient: Pearson’s r · Additional Options: Report significance · Plots: Scatter plots.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 4: Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Beschreibung:</b> BPM <i>M</i> = 133 (<i>SD</i> = 21,79), Strecke <i>M</i> = 2385 m (<i>SD</i> = 189,58).</p><p style="margin: 0.5rem 0 0 0;"><b>Korrelation:</b> <i>r</i> = ,72, <i>p</i> &lt; ,001 ➜ signifikanter, starker positiver Zusammenhang.</p><p style="margin: 0.5rem 0 0 0;"><b>Aber:</b> Person 10 läuft deutlich weiter als die anderen mit ähnlichem Tempo. Einzelne Ausreißer können <i>r</i> stark beeinflussen.</p>
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
<i>Das Musiktempo korrelierte signifikant positiv mit der gelaufenen Strecke, r(18) = ,72, p &lt; ,001.</i>
</div>

<div style="font-size: 0.8em; opacity: 0.7;">In Klammern stehen die Freiheitsgrade: <i>n</i> − 2.</div>

---

### Spearman-Rangkorrelation

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Spearman-Rangkorrelation ist die nichtparametrische Alternative zur Pearson-Korrelation.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Beide Variablen werden in Rangplätze umgewandelt, dann wird die Korrelation der Ränge berechnet. Der Koeffizient <i>ρ</i> (rho) beschreibt einen <b>monotonen</b> Zusammenhang: Steigt X, steigt auch Y, aber nicht unbedingt gleichmäßig. Er eignet sich für ordinale Daten, nicht normalverteilte Daten und bei Ausreißern.</span>
</div>

>[!TIP] 🖥️ In JASP
> Im selben Fenster unter „Sample Correlation Coefficient“ zusätzlich <b>Spearman’s rho</b> anhaken.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 4: Spearman</b> 🏃🏾‍♀️<br>
<i>ρ</i> = ,77, <i>p</i> &lt; ,001 ➜ ähnliches Ergebnis wie Pearson. Der Ausreißer verzerrt das Ergebnis also nicht stark.
</div>

---

### Lineare Regression

<section>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die Korrelation beschreibt, wie stark zwei Variablen zusammenhängen. Die Regression geht einen Schritt weiter: Sie sagt eine Variable aus einer oder mehreren anderen vorher.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Die <b>lineare Regression</b> legt eine Gerade durch die Punktwolke, die die AV (Kriterium) möglichst gut aus einer oder mehreren UV (Prädiktoren) vorhersagt:<br><b>Strecke = b<sub>0</sub> + b<sub>1</sub> · BPM + b<sub>2</sub> · Training</b><br>Mit einem Prädiktor spricht man von <b>einfacher</b>, mit mehreren von <b>multipler</b> Regression.</span>
</div>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin: 20px 0;">

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">b</div>
<div style="text-align: center; font-size: 1.1em;"><b>Regressionsgewicht b</b></div>
<div style="font-size: 0.9em;">Um wie viele Einheiten ändert sich die AV, wenn der Prädiktor um 1 steigt und die anderen gleich bleiben?</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">β</div>
<div style="text-align: center; font-size: 1.1em;"><b>Standardisiertes β</b></div>
<div style="font-size: 0.9em;">Dasselbe in Standardabweichungen. So lassen sich Prädiktoren mit unterschiedlichen Einheiten vergleichen.</div>
</div>

<div style="background: #f6f1fa; border: 2px solid #a74ebd; border-radius: 12px; padding: 15px; color: #1f2933;">
<div style="font-size: 2em; text-align: center;">R²</div>
<div style="text-align: center; font-size: 1.1em;"><b>Bestimmtheitsmaß R²</b></div>
<div style="font-size: 0.9em;">Anteil der Streuung der AV, der durch alle Prädiktoren zusammen erklärt wird (0 bis 1).</div>
</div>

</div>

> [!TIP] ✔️ Voraussetzungen
> - AV metrisch, linearer Zusammenhang
> - Residuen (Vorhersagefehler) annähernd normalverteilt und gleichmäßig gestreut
> - Prädiktoren nicht zu stark miteinander korreliert (keine Multikollinearität)

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

</section>

---

#### Regression in JASP

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Wir sagen die Strecke aus dem Musiktempo und dem Trainingsumfang vorher. Trainierte Personen könnten ja auch schnellere Musik wählen. Die multiple Regression trennt beide Einflüsse.
</div>

<div style="height: 15px;"></div>

>[!TIP] 🧪 1. Analyse öffnen
> Regression ➜ Linear Regression.

>[!TIP] 🔗 2. Variablen zuweisen
> Strecke in „Dependent Variable“, BPM und Training in „Covariates“.

>[!TIP] ☑️ 3. Optionen wählen
> Statistics: Estimates, Model fit, Collinearity diagnostics · Plots: Residuals vs. predicted, Q-Q plot standardized residuals.

<details>
<summary><b>👉 Klicke hier, um die JASP-Ausgabe zu sehen.</b></summary>

**Model Summary – Strecke**

<!-- data-type="none" -->
| R | R² | Adjusted R² |
| :-: | :-: | :-: |
| ,80 | ,64 | ,60 |

**ANOVA**: *F*(2, 17) = 14,98, *p* &lt; ,001

**Coefficients**

<!-- data-type="none" -->
| | Unstandardized (b) | Standard Error | Standardized (β) | t | p |
| :-- | :-: | :-: | :-: | :-: | :-: |
| (Intercept) | 1623,58 | 174,12 | | 9,32 | &lt; ,001 |
| BPM | 4,14 | 1,58 | ,48 | 2,63 | ,018 |
| Training | 38,06 | 16,43 | ,42 | 2,32 | ,033 |

<div style="font-size: 0.8em; opacity: 0.7;">Fiktive Daten, nachgebaut im Stil der JASP-Ausgabe.</div>

</details>

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 4: Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Modell:</b> <i>R</i>² = ,64 ➜ BPM und Training erklären zusammen 64 % der Streuung der Strecke, <i>F</i>(2, 17) = 14,98, <i>p</i> &lt; ,001.</p><p style="margin: 0.5rem 0 0 0;"><b>BPM:</b> <i>b</i> = 4,14 ➜ 10 BPM mehr gehen mit etwa 41 m mehr Strecke einher, auch bei gleichem Training (<i>p</i> = ,018).</p><p style="margin: 0.5rem 0 0 0;"><b>Training:</b> <i>b</i> = 38,06 ➜ eine Stunde Training mehr pro Woche geht mit etwa 38 m mehr einher (<i>p</i> = ,033).</p><p style="margin: 0.5rem 0 0 0;"><b>Vergleich:</b> Die β-Gewichte sind ähnlich groß (,48 vs. ,42) ➜ beide Prädiktoren tragen ähnlich viel bei.</p>
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
<i>Eine multiple Regression mit Musiktempo und wöchentlichem Trainingsumfang als Prädiktoren erklärte 64 % der Varianz der gelaufenen Strecke, R² = ,64, F(2, 17) = 14,98, p &lt; ,001. Sowohl das Musiktempo (β = ,48, p = ,018) als auch der Trainingsumfang (β = ,42, p = ,033) sagten die Strecke signifikant vorher.</i>
</div>

---

#### Anwendung: Regressionsgleichung

> [!NOTE] **Aufgabe**
> Nutze die Regressionsgleichung aus JASP: Strecke = 1623,58 + 4,14 · BPM + 38,06 · Training. Welche Strecke sagt das Modell für eine Person vorher, die mit 140 BPM läuft und 6 Stunden pro Woche trainiert?

<textarea rows="2" style="width:100%;"></textarea>

<details>
<summary><b>👉 Klicke hier, um die Musterlösung einzublenden</b></summary>

1623,58 + 4,14 · 140 + 38,06 · 6 = 1623,58 + 579,60 + 228,36 = **etwa 2432 m**

</details>

---

### Check-Up: Zusammenhänge

Beantworte die Fragen. Bei einigen Fragen hilft dir ein Hinweis, und nach dem Beantworten bekommst du eine kurze Erklärung.

<div style="height: 15px;"></div>

**Frage 1:** Eine Studie findet <i>r</i> = −,45 zwischen Körpergewicht und Cooper-Strecke. Was bedeutet das?

- [( )] Schwerere Personen laufen weiter.
- [(X)] Schwerere Personen laufen tendenziell weniger weit, der Zusammenhang ist mittel bis stark.
- [( )] Ein höheres Gewicht verursacht eine geringere Ausdauer.

[[?]] Achte auf das Vorzeichen und auf den Unterschied zwischen Zusammenhang und Ursache.

<details>
<summary><b>👉 Erklärung</b></summary>

Ein negatives <i>r</i> bedeutet: je mehr X, desto weniger Y. Über Ursache und Wirkung sagt eine Korrelation nichts.

</details>

**Frage 2:** Wann verwendest du die Spearman-Rangkorrelation statt Pearson?

- [[X]] bei ordinalen Daten
- [[X]] bei deutlichen Ausreißern oder nicht normalverteilten Daten
- [[ ]] bei zwei nominalen Variablen
- [[ ]] immer, wenn die Stichprobe größer als 30 ist

<details>
<summary><b>👉 Erklärung</b></summary>

Spearman rechnet mit Rängen und ist deshalb für ordinale Daten und bei Ausreißern geeignet. Für nominale Variablen wird der Chi²-Test verwendet.

</details>

**Frage 3:** Eine Regression ergibt <i>R</i>² = ,25. Was bedeutet das?

- [( )] 25 % der Personen werden richtig vorhergesagt.
- [(X)] Die Prädiktoren erklären 25 % der Streuung der AV.
- [( )] Die Korrelation beträgt ,25.

<details>
<summary><b>👉 Erklärung</b></summary>

<i>R</i>² ist der Anteil der Varianz der AV, der durch das Modell erklärt wird.

</details>

---

## Häufigkeiten

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Zum Schluss geht es um Variablen, die nur Kategorien haben. Hier gibt es keine Mittelwerte, sondern nur Häufigkeiten.
</div>

<div lang="de" style="margin:1.5em 0; font-family:system-ui,-apple-system,'Segoe UI',sans-serif; color:#253446;">
<div style="display:flex; align-items:stretch;">

<div style="flex:1 1 0; min-width:0; border:2px solid #24558a; border-radius:12px; padding:12px 9px 14px; background:#eff3f7; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#24558a; color:#fff; font-size:14px; font-weight:700;">01</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#24558a; margin:10px 0; min-height:38px;">Zwei unabhängige Gruppen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für unabhängige Stichproben</li>
<li style="margin-top:5px;">Mann-Whitney-U-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #009ead; border-radius:12px; padding:12px 9px 14px; background:#edf8f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#009ead; color:#fff; font-size:14px; font-weight:700;">02</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#009ead; margin:10px 0; min-height:38px;">Zwei abhängige Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>t-Test für verbundene Stichproben</li>
<li style="margin-top:5px;">Wilcoxon-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #8056a5; border-radius:12px; padding:12px 9px 14px; background:#f6f3f9; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#8056a5; color:#fff; font-size:14px; font-weight:700;">03</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#8056a5; margin:10px 0; min-height:38px;">Mehr als zwei Gruppen / Messungen</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Einfaktorielle ANOVA</li>
<li style="margin-top:5px;">Kruskal-Wallis-Test</li>
<li style="margin-top:5px;">ANOVA mit Messwiederholung</li>
<li style="margin-top:5px;">Friedman-Test</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #d77b24; border-radius:12px; padding:12px 9px 14px; background:#fcf6f0; min-height:200px; hyphens:auto; overflow-wrap:break-word; opacity:0.35;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#d77b24; color:#fff; font-size:14px; font-weight:700;">04</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#d77b24; margin:10px 0; min-height:38px;">Zusammenhänge</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Pearson-Korrelation</li>
<li style="margin-top:5px;">Spearman-Rangkorrelation</li>
<li style="margin-top:5px;">Lineare Regression</li>
</ul>
</div>

<div style="flex:0 0 18px; align-self:center; text-align:center; font-size:15px; color:#526475;" aria-hidden="true">➜</div>

<div style="flex:1 1 0; min-width:0; border:2px solid #c43d65; border-radius:12px; padding:12px 9px 14px; background:#fbf1f4; min-height:200px; hyphens:auto; overflow-wrap:break-word;">
<div style="display:flex; align-items:center; justify-content:center; width:32px; height:32px; border-radius:50%; background:#c43d65; color:#fff; font-size:14px; font-weight:700;">05</div>
<div style="font-size:15px; line-height:1.25; font-weight:700; color:#c43d65; margin:10px 0; min-height:38px;">Häufigkeiten</div>
<ul style="margin:0; padding-left:15px; font-size:13px; line-height:1.4;">
<li>Chi²-Test</li>
</ul>
</div>

</div>
</div>

<p style="text-align:center; color:#617080; font-size:13px;">Unterschiede und Zusammenhänge testen · parametrisch und nichtparametrisch</p>

---

### Chi²-Test

<section>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Hier lernst du, wie der Chi²-Test beobachtete und erwartete Häufigkeiten vergleicht.
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<span style="font-size: 1.0em;">Der <b>Chi²-Test (Unabhängigkeitstest)</b> prüft, ob zwei <b>nominale</b> Variablen zusammenhängen. Er vergleicht die <b>beobachteten</b> Häufigkeiten in einer Kreuztabelle mit den Häufigkeiten, die man <b>erwarten</b> würde, wenn es keinen Zusammenhang gäbe. Je größer die Abweichung, desto größer <i>χ</i>².</span>
</div>

> [!TIP] ✔️ Voraussetzungen
> - zwei nominale Variablen
> - jede Person zählt nur in einer Zelle (unabhängige Beobachtungen)
> - erwartete Häufigkeit in jeder Zelle mindestens 5, sonst den <b>exakten Test nach Fisher</b> verwenden

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 5: Cooper-Test bestanden?</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Design:</b> 60 Sportstudierende laufen ohne oder mit Musik (je 30). Wer mindestens 2500 m schafft, hat bestanden.</p><p style="margin: 0.5rem 0 0 0;"><b>H0:</b> Musik und Bestehen hängen nicht zusammen.</p>
</div>

<div style="height: 15px;"></div>

<span style="font-size: 1.1em;"><b>Kreuztabelle (beobachtet, in Klammern erwartet)</b></span>

<!-- data-type="none" -->
| | bestanden | nicht bestanden | gesamt |
| :-- | :-: | :-: | :-: |
| ohne Musik | 12 (16,5) | 18 (13,5) | 30 |
| mit Musik | 21 (16,5) | 9 (13,5) | 30 |
| gesamt | 33 | 27 | 60 |

<details>
<summary><b>👉 Vertiefung: So entstehen die erwarteten Häufigkeiten</b></summary>

Gäbe es keinen Zusammenhang, müsste in beiden Gruppen derselbe Anteil bestehen wie insgesamt: 33 von 60 = 55 %. Von 30 Personen pro Gruppe wären das 30 · 0,55 = **16,5** Personen.

Allgemein: erwartete Häufigkeit = (Zeilensumme · Spaltensumme) / Gesamtzahl, z. B. (30 · 33) / 60 = 16,5.

</details>

<div style="text-align: right; font-size: 0.85em; opacity: 0.8;">
📚 Eid, Gollwitzer & Schmitt (2017)
</div>

</section>

---

#### Chi²-Test in JASP

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Statt 60 einzelne Zeilen einzugeben, kannst du in JASP auch die Häufigkeiten pro Zelle angeben.
</div>

<div style="height: 15px;"></div>

<details>
<summary><b>👉 Klicke hier, um die Daten zu sehen (ausdauer_bestanden.csv).</b></summary>

``` text
Gruppe,Bestanden,Anzahl
ohne Musik,ja,12
ohne Musik,nein,18
mit Musik,ja,21
mit Musik,nein,9
```

</details>

>[!TIP] 🧪 1. Analyse öffnen
> Frequencies ➜ Contingency Tables.

>[!TIP] 🔗 2. Variablen zuweisen
> Gruppe in „Rows“, Bestanden in „Columns“, Anzahl in „Counts“.

>[!TIP] ☑️ 3. Optionen wählen
> Statistics: χ², Phi and Cramér’s V · Cells: Counts Expected, Percentages Row.

<div style="height: 10px;"></div>

<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
🏃🏾‍♀️ <b>Variante 5: Ergebnis lesen</b> 🏃🏾‍♀️<br>
<p style="margin: 0.5rem 0 0 0;"><b>Voraussetzung:</b> Alle erwarteten Häufigkeiten sind größer als 5.</p><p style="margin: 0.5rem 0 0 0;"><b>Prozente:</b> Ohne Musik bestanden 40 %, mit Musik 70 %.</p><p style="margin: 0.5rem 0 0 0;"><b>Test:</b> <i>χ</i>²(1, <i>N</i> = 60) = 5,45, <i>p</i> = ,020, <i>φ</i> = ,30 ➜ signifikanter, mittlerer Zusammenhang.</p>
</div>

<div style="height: 15px;"></div>

<div style="border-left: 6px solid #a74ebd; background: #f6f1fa; border-radius: 0 12px 12px 0; padding: 0.8rem 1.3rem; margin: 10px 0; color: #1f2933;">
✍️ <b>Musterbericht (APA):</b><br>
<i>Mit Musik bestanden signifikant mehr Teilnehmende den Cooper-Test (70 %) als ohne Musik (40 %), χ²(1, N = 60) = 5,45, p = ,020, φ = ,30.</i>
</div>

---

### Check-Up: Häufigkeiten

Beantworte die Fragen. Bei einigen Fragen hilft dir ein Hinweis, und nach dem Beantworten bekommst du eine kurze Erklärung.

<div style="height: 15px;"></div>

**Frage 1:** Was vergleicht der Chi²-Test?

- [( )] Mittelwerte zweier Gruppen
- [(X)] beobachtete und erwartete Häufigkeiten
- [( )] Rangplätze

<details>
<summary><b>👉 Erklärung</b></summary>

Der Chi²-Test prüft, wie stark die beobachteten Häufigkeiten von den Häufigkeiten abweichen, die ohne Zusammenhang zu erwarten wären.

</details>

**Frage 2:** In einer Zelle beträgt die erwartete Häufigkeit 3. Was tust du?

- [( )] Den Chi²-Test trotzdem rechnen.
- [(X)] Den exakten Test nach Fisher verwenden.
- [( )] Einen t-Test rechnen.

<details>
<summary><b>👉 Erklärung</b></summary>

Bei erwarteten Häufigkeiten unter 5 ist der Chi²-Test ungenau. Der exakte Test nach Fisher ist dann die bessere Wahl.

</details>

**Frage 3:** Ergänze: In einer 2 × 2-Tabelle mit 100 Personen bestehen insgesamt 40 %. In einer Gruppe mit 50 Personen beträgt die erwartete Anzahl Bestandener [[20]].

[[?]] erwartete Häufigkeit = Gruppengröße · Gesamtanteil

---

## Zusammenfassung

<div style="border: 2px solid #2b6cb0; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
**Unterschiede zwischen zwei Bedingungen**

Unabhängig: t-Test (Levene prüfen, sonst Welch) bzw. Mann-Whitney-U-Test. Abhängig: verbundener t-Test (Differenzen normalverteilt) bzw. Wilcoxon-Test. Effektstärke: *d* bzw. *r*<sub>rb</sub>.

</div>
<div style="border: 2px solid #805ad5; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
**Unterschiede zwischen mehr als zwei Bedingungen**

Unabhängig: einfaktorielle ANOVA bzw. Kruskal-Wallis-Test. Abhängig: ANOVA mit Messwiederholung (Sphärizität prüfen, sonst Greenhouse-Geisser) bzw. Friedman-Test. Bei Signifikanz Post-hoc-Tests. Effektstärke: *η*² bzw. *η*²<sub>p</sub>.

</div>
<div style="border: 2px solid #c05621; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
**Zusammenhänge**

Pearson-Korrelation *r* bzw. Spearman *ρ* für zwei Variablen. Lineare Regression zur Vorhersage einer AV aus einem oder mehreren Prädiktoren (*b*, *β*, *R*²). Korrelation ist keine Kausalität.

</div>
<div style="border: 2px solid #2f855a; border-radius: 8px; padding: 1rem 1.5rem; margin-bottom: 1rem;">
**Häufigkeiten**

Chi²-Test für zwei nominale Variablen (erwartete Häufigkeiten ≥ 5, sonst Fisher). Effektstärke: *φ* bzw. Cramérs *V*.

</div>

---

## Ausblick

<div style="border-left: 6px solid #4e66bd; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0; font-size: 1.05em;">
Du kennst jetzt die wichtigsten statistischen Tests und kannst sie in JASP durchführen und berichten. Damit hast du alle Schritte des Forschungskreislaufs einmal durchlaufen: von der <b>Forschungsfrage</b> über die <b>Datenerhebung</b> bis zur <b>Auswertung</b>.
</div>

<div style="text-align: center; font-size: 1.2em; font-weight: bold; color: #4e66bd; margin-top: 1.2rem;">
🎵 Musik hat einen Einfluss auf die Ausdauerleistung, zumindest in unseren fiktiven Daten. 🏃
</div>

---

## Literatur

* Cohen, J. (1988). <i>Statistical power analysis for the behavioral sciences</i> (2nd ed.). Lawrence Erlbaum.
* Döring, N. & Bortz, J. (2016). <i>Forschungsmethoden und Evaluation in den Sozial- und Humanwissenschaften</i> (5. Aufl.). Springer.
* Eid, M., Gollwitzer, M. & Schmitt, M. (2017). <i>Statistik und Forschungsmethoden</i> (5. Aufl.). Beltz.
* JASP Team (2024). <i>JASP</i> (Version 0.19) [Computer software]. https://jasp-stats.org/