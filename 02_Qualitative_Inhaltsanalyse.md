<!--
author: Tjari Klimpki
version: 0.0.1
language: de
narrator: Deutsch Female

import:  https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/refs/heads/main/config.md

import: https://raw.githubusercontent.com/LiaTemplates/citations/refs/heads/main/README.md

link: https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css

-->

# Qualitative Inhaltsanalyse

[![LiaScript](https://raw.githubusercontent.com/LiaScript/LiaScript/master/badges/course.svg)](https://liascript.github.io/course/?https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/refs/heads/main/02_Qualitative_Inhaltsanalyse.md)

| Parameter              | Kursinformationen                                                                                              |
| ---------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Veranstaltung:**     | @config.lecture                                                                                                |
| **Semester:**          | @config.semester                                                                                               |
| **Hochschule:**        | `Europa-Universität Flensburg`                                                                                 |
| **Inhalte:**           | `Qualitative Inhaltsanalyse`                                                                             |
| **Link auf GitHub:**   | https://github.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/blob/main/02_Qualitative_Inhaltsanalyse.md     |
| **Autoren:**           | @author                                                                                                        |

> **Überblick:** Dieses Skript führt in das kategorienbildende Verfahren der Qualitativen Inhaltsanalyse ein und gibt einen ersten Überblick über die Arbeitsschritte innerhalb eines solchen Forschungszyklus.

---

## Inhalt des Kurses

<section>
- **Qualitativer Forschungsprozess**
- **Transkription**
        - Transkriptionsregeln
        - KI-gestützte Transkription
- **Grundlagen der Qualitativen Inhaltsanalyse**
        - Kerneigenschaften des Verfahrens
        - Kategorien
        - Deduktive vs. induktive Kategorienbildung
        - Der Kodierleitfaden
        - Methodische Begriffe
- **Forschungszyklus nach Kuckartz (2018)**
        - 1. Initiierende Textarbeit
        - 2. Entwickeln thematischer Hauptkategorien
        - 3. Codieren des gesamten Materials mit Hauptkategorien
        - 4. Bündelung der codierten Textstellen
        - 5. Induktives Bestimmen von Subkategorien am Material
        - 6. Zweites Codieren des kompletten Materials
        - 7. Kategorienbasierte Auswertung & Interpretation
- **Weitere Auswertungsschritte**
- **Check-up**
- **Literatur**
</section>

## Lesehinweise für den Kurs
 
<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 In diesen Boxen stehen Hinweise, um den Ablauf des Kurses besser zu verstehen. Sie tauchen auf, wenn du den Kurs in den Lehrbuchmodus stellst. Klicke dafür auf der erste Symbol oben rechts in der Navigationsleiste.
</div>
<div style="height: 15px;"></div>

<details>
<summary><b>👉 Ausklappbare Bereiche (klicken) </b></summary>

 Hinter den ausklappbaren Bereichen findest du Vertiefungen, Rechenwege und Musterlösungen zum selbstständigen Erarbeiten.
</details>

<details>
<summary><b> Ausklappbare Bereiche: ⚙️ **MAXQDA** (klicken)</b></summary>

Hinter diesen ausklappbaren Bereichen findest du Illustrationen, wie die jeweiligen Schritte der qualitativen Inhaltsanalyse mit der Software MAXQDA unterstützt werden können und wie das Arbeiten darin aussieht.
</details>

 
<div style="border-left: 6px solid rgba(17, 46, 177, 0.62); background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
**Anwendungsbeispiel:**
Im Kurs "01 Grundlagen qualitatives Forschen" wurden im Rahmen eines hypothetischen qualitativen Forschungsprojekts, leitfadengestütze Interviews mit Kindern aus einem Volleyballverein geführt um die folgende Forschungsfrage zu beantworten:
<div style="display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-top:10px;">
<span style="background:#4e66bd;color:#fff;border-radius:10px;padding:4px 12px;">Welche Bedingungen und Handlungen erleben Kinder im Training als motivationsfördernd?</span>
<p>Dabei wurde ein *Beispielinterview* simuliert, welches wir in diesem Kurs nun mit der qualitativen Inhaltsanalyse analysieren wollen. Das Interview begleitet uns durch den ganzen Kurs. Nimm dir gerne jetzt schon eimal kurz Zeit und mache dich grob mit den Daten vertraut.</p>
</div>
</div>

<details>
<summary><b>👉 Anwendungsbeispiel (Klicken)</b></summary>

<div id="tv-widget"></div>

<script>
// ============================================================
// 1) DATEN: Metadaten und Transkript
// ============================================================
var META = [
  ['Kind', '14 Jahre, Volleyball'],
  ['Datum', '29.07.2026, 11:20'],
  ['Dauer', '23:05 Minuten'],
  ['Form', 'Nicht-standardisiertes Leitfadeninterview']
];
var FRAGE = 'Welche Bedingungen und Handlungen erleben Kinder im Training als motivationsfördernd?';

// HIER das komplette Transkript einfügen (ersetzt den Beispieltext).
// Format: Abschnittsüberschriften in eckigen Klammern, die mit
// Einstiegsphase, Themenblock oder Ausklang beginnen.
// Sprecherzeilen mit I: oder K:. Andere Zeilen in eckigen Klammern
// werden als Regieanweisung dargestellt.
var RAW = `
[Einstiegsphase, Warm-up]

I: Dann heiße ich dich hiermit nochmal ganz offiziell herzlich Willkommen. Vielen Dank, dass du dir die Zeit genommen hast, heute mit mir zu sprechen! Ich würde ja heute gerne etwas mehr über dein Volleyball-Training hier im <Vereinsname> erfahren. Magst du mir zuerst aber mal erzählen, wie du überhaupt zum Volleyball gekommen bist?
K: Mhm. Also, meine Schwester hat das schon gespielt ähm (--) und dann bin ich einfach mal mitgegangen zum Training, und dann hat’s mir gefallen und ich bin geblieben.
I: Ah, so ist das. Und wie lange spielst du schon Volleyball?
K: Seit zwei Jahren ungefähr.
I: Das ist ja schon eine lange Zeit. Was gefällt dir denn so daran?
K: Am meisten mag ich’s, wenn wir richtige Spiele gegeneinander machen. Das äh (.) ist immer cool.
I: Ja, das ist echt cool. Spielst du denn auch manchmal mit deiner Schwester zusammen?
K: Ähm (--) nee, nicht wirklich. Also (--) ich meine, hier im Training nicht, weil sie ist ja in einer anderen Gruppe. Aber sonst spielen wir oft im Garten bei uns oder auch ähm (.) so im Urlaub am Strand auch. Hier beim richtigen Training macht es mir aber mehr Spaß, weil wir dann ja auch richtige Spiele machen können und nicht nur so hin und her wie zu zweit.
I: Mhm, verstehe. Dann lass uns doch gerne mal genauer über dein Training im Verein sprechen, ja?
K: Okay.
I: Mich würde erstmal interessieren, wie so ein ganz normales Training bei euch abläuft. So von Anfang bis Ende.
K: Mh (--) also wir machen immer erst Aufwärmen mit so Laufen und Dehnen und so. Und dann zeigt uns der Trainer meistens irgendeine neue Übung oder wir machen halt Übungen, die wir schon kennen. Dann am Ende äh (.) spielen wir meistens noch so richtig gegeneinander.

[Themenblock 1: Autonomie]

I: Ah okay. Also der Trainer zeigt euch Sachen? Ich kann mir das nicht ganz so gut vorstellen, wie das genau abläuft. Kannst du mir das vielleicht nochmal genauer erklären?
K: Also meistens stehen wir nach dem Aufwärmen alle so in einem Kreis halt. Und ähm (.) der Trainer macht dann eine Ansage, welche Übung wir machen. Wenn wir die noch gar nicht kennen, dann macht er das einmal vor, wie das geht. Und dann machen wir das so nach, wie er das gemacht hat.
I: Und wer entscheidet eigentlich, was ihr im Training macht? Dürft ihr euch auch mal was aussuchen?
K: Meistens sagt der Trainer, was wir machen. Aber am Ende dürfen wir uns manchmal ein Spiel wünschen, und dann stimmen wir ab. Ich wünsch’ mir immer Zwei gegen Zwei, aber meistens gewinnt was anderes ((lacht)). Das ist schon deprimierend.
I: ((lacht)) Ach wie schade. Und wie findest du das, dass der Trainer meistens bestimmt, was gemacht wird?
K: Eigentlich okay. Aber manchmal würde ich schon gern mehr mitentscheiden. Letztens wollte ich lieber erstmal Baggern üben, aber dann hieß es einfach: ‚Wir machen jetzt Aufschlag.‘ Da kann man dann nichts machen, schon doof.
I: Gab es denn schon mal Situationen, wo du dir etwas aussuchen durftest?
K: Ja, bei manchen Übungen sagt der Trainer schon, dass wir uns da eine Variante aussuchen können. 
I: Fällt dir da ein Beispiel zu ein? 
K: Mh (--) weiß jetzt nicht genau. Also manchmal dürfen wir uns halt zum Beispiel aussuchen, ob wir lieber Pritschen oder Baggern. Oder (--) wenn wir eine Übung jetzt zu viert, fünft machen dann müssen wir ja meistens rotieren, die Rollen mal tauschen. Da dürfen wir auch ganz oft selber entscheiden, wann wir da wechseln. Genau (.) und manchmal sagt der Trainer dann schon so: „Nach fünf-mal wird gewechselt“, aber ehrlich gesagt (.) machen wir das dann oft einfach auch so wie wir wollen, wenn er gerade mal nicht aufpasst ((lacht)).
I: Ah, verstehe ((lacht)). Ihr entscheidet das also lieber selber? 
K: Genau, ja. Wenn wir da so die Wahl haben, so zwischen Pritschen und Baggern zum Beispiel auch, ähm (.) dann ist das alles ein bisschen entspannter. Ich kann dann halt das machen, was mir am meisten Spaß macht, also Pritsche ich dann oft. Manchmal habe ich aber auch mehr Lust auf Baggern, weil ich das noch üben will. 
I: Mhm, okay. Und gibt es denn auch Übungen im Training, auf die du eher keine Lust hast?
K: Ja, ähm (--) also manchmal hab’ ich nicht so viel Lust auf so Technikübungen.
I: Aha, okay. Magst du mir erzählen, wann dir das besonders so geht?
K: Mh (--) also wenn wir zum Beispiel Pritschen gegen die Wand machen sollen und der Trainer nur sagt: „Das machen wir jetzt zehn Minuten.“ Und man weiß gar nicht richtig, wofür das gut ist. Dann mach’ ich das halt, aber so richtig Lust hab’ ich dann nicht, weil ist ja auch langweilig irgendwann.
I: Und gibt es auch Situationen, in denen der Trainer erklärt, wofür etwas gut ist?
K: Ja, letztens, da hat er erklärt, warum wir beim Aufschlag die Füße so hinstellen müssen, wegen dem Gleichgewicht und so. Das hab’ ich dann gerne gemacht, weil ich verstanden habe, warum und es dann auch echt besser gemacht habe.

[Themenblock 2: Kompetenzerleben]

I: Okay. Du hast eben schon ein bisschen davon erzählt, dass ihr verschiedene Übungen macht. Magst du mir einmal genauer erzählen, was ihr da im Training so übt?
K: Ja, also wir machen ganz viel Aufschlagen und Baggern und Pritschen halt. Und manchmal halt auch so Spiele oder ähm (.) Aufgaben, wo man dann quasi alles zusammen braucht.
I: Mhm, okay. Und was davon machst du am liebsten?
K: Ich glaube, ähm (--), also Baggern üben finde ich schon cool. Schon komisch eigentlich (--) weil, äh, ich bin ja gar nicht so gut da drin.
I: Mhm. Gibt es denn andere Übungen, bei denen du denkst: Das kann ich richtig gut?
K: Mh (.) beim Aufschlag glaub’ ich bin ich richtig gut, weil ich den schon oft geübt habe. Mit meinem Papa im Garten auch. Und ähm (.) also Baggern klappt schon auch immer besser, seit der Trainer mir das mit den Armen gezeigt hat.
I: Habe ich das jetzt richtig verstanden, dass du beim Aufschlagen schon sehr gut bist, aber am liebsten magst du es, wenn ihr Baggern übt?
K: Ja, genau. Das ist irgendwie schon so. Ich ähm (--) weiß auch gar nicht wieso. Also natürlich übe ich auch super gerne Aufschlagen, weil äh (.) ich das ja gut kann. Und (--) und Aufschlagen kann halt schon auch schnell mal langweilig sein, ehrlich gesagt. Beim Baggern muss ich mich aber immer so richtig konzentrieren und tausend Dinge gleichzeitig beachten. Ähm (--) das ist voll anstrengend, aber ich mag das Gefühl danach, wenn man die Übung gemacht hat und dann vielleicht halt auch was gelernt hat und besser geworden ist.
I: Ah, ich verstehe! Das ist ja interessant. Wie lange macht ihr so eine Übung denn eigentlich so?
K: Mh (---) weiß nicht, ist unterschiedlich. Wenn wir Technik machen (.) so fünf bis zehn Minuten vielleicht.
I: Mhm. Geht dir das manchmal zu schnell oder zu langsam?
K: Mh (--) manchmal ist es schon zu schnell. Äh, zum Beispiel (.) wenn wir so Reihen-Übungen machen und man direkt wieder dran ist.
I: Kannst du mir das erklären? Ich weiß gar nicht, wie so eine Übung aussieht.
K: Na ja, also wir stehen dann alle in einer Reihe an der Seite und einer nach dem anderen rennt nach vorne, baggert den Ball und stellt sich hinten wieder an. Aber ähm (--) weil die Schlange so kurz ist, ist man sofort wieder dran und hat gar keine Zeit zum Durchatmen! Da kommt man total aus der Puste und (.) und ich schaff’s dann gar nicht mehr, die Arme richtig durchzustrecken, wie das halt richtig ist.
I: Aha, okay. Machen dir diese Übungen dann Spaß?
K: Naja (--) mh. Wenn das so schnell geht alles und ich nicht mitkomme, dann nervt das schon. Also ich fühle mich dann einfach schlecht, weil ich es nicht hinkriege, obwohl ich mich anstrenge. Und es stresst halt auch, wenn man so hektisch hin- und her rennen muss (--), also find’ ich.
I: Mhm, verstehe. Und wenn ihr die Übungen macht, was macht dein Trainer dann in dieser Zeit?
K: Der guckt uns immer genau zu und geht in der Halle rum. Wenn wir was falsch machen oder ähm (--) halt nicht so gut, dann hilft er uns.
I: Kommt er dann manchmal auch zu dir und hilft dir?
K: Ja, genau. Letzte Woche ähm (--) hat er mir sogar extra gezeigt, wie (.) also wie ich besser aufschlagen kann. Und er äh (.) hat sich dann so richtig Zeit dafür genommen, obwohl die anderen alle schon fertig waren.
I: Habe ich das richtig verstanden, dass es dir wichtig war, dass der Trainer dir extra Zeit gegeben hat?
K: Ja, schon, weil er mir dann genau gezeigt hat, was ich falsch mache. Danach habe ich die Übung halt auch echt besser gemacht so. Also mein Aufschlag hat sich so richtig dadurch verbessert, glaube ich. Das war so ein richtig cooles AHA-Erlebnis!
I: Hat er dich dabei auch mal gelobt?
K: Ja, er hat dann so ‚Genau so!‘ gesagt und den Daumen hochgehalten.
I: Das freut mich! Und gibt der Trainer auch mal Rückmeldungen? Also, dass er sagt, wie’s gelaufen ist?
K: Ja, schon. Meistens so ähm (.) kurz nach der Übung dann. Oder manchmal auch erst später.
I: Was meinst du mit später?
K: Ähm (---), naja wenn wir die Übung halt fertig haben. Da sammeln wir uns ja dann wieder im Kreis und äh (.) er sagt dann so allen zusammen, was gut war und was schlecht noch.
I: Achso, verstehe. Was findest du denn besser? Wenn er das so danach sagt oder schon während ihr die Übung macht?
K: Dabei.
I: Wieso?
K: Mh (--), weil ich das dann direkt besser machen kann, glaube ich.
I: Aha, verstehe! Erzähl mir doch mal von einem Moment im Training, auf den du richtig stolz warst.
K: Also letzte Woche ähm (.) da, also da hatten wir ein Turnier (.) und bei dem habe ich ein Ball gerettet so, der eigentlich schon viel zu weit weg war so. Da war ich richtig stolz auf mich, weil ich echt nicht gedacht hätte, dass ich den noch kriege.
I: Das klingt toll! 

[Themenblock 3: Soziale Eingebundenheit]

I: Ich würde sehr gerne noch etwas mehr über eure Gruppe erfahren. Stell dir mal vor, ein neues Kind würde zu euch ins Team kommen. Was würdest du ihm oder ihr über eure Gruppe erzählen?
K: Dass es einfach das Beste ist, mit allen zusammen zu spielen!
I: Aha, wieso ist das das Beste?
K: Mhm (--) naja. Wir sind halt eine coole Gruppe. Also ich mag die meisten richtig gerne und wir machen auch manchmal sogar so auch was zusammen in der Freizeit. Das Training macht mit denen gleich zehn Mal mehr Spaß!
I: Das ist ja schön. Seid ihr beim Training denn immer eine feste Gruppe, also immer die gleichen Leute?
K: Ja, genau. Manchmal aber (--) ähm teilen wir uns die Halle ja, aber auch mit so anderen Gruppen aus unserem Verein. Die sind dann meistens älter als wir. Und am Ende spielen wir dann auch mal mit denen zusammen.
I: Ah, okay. Und wie findest du das so?
K: Ehrlich gesagt (--), weiß nicht so recht. Am Anfang war das schon einschüchternd, weil die sich alle schon länger kennen und ich da nicht so richtig dazugehört habe. Aber letztens, da haben wir so ein kleines Turnier gespielt mit denen beim Training. DAS hat richtig Spaß gemacht.
I: Oh, wie cool. Wieso hat das so Spaß gemacht?
K: Wir haben da Teams gemischt mit den Älteren. Da habe ich dann mit ein paar aus meiner Mannschaft gespielt und auch mit ein paar Älteren. Die haben mich richtig mit einbezogen und mir die Bälle zugespielt, das war irgendwie schön.
I: Mhm. Du hast vorhin schon von dem Turnier erzählt, bei dem du den Ball gerettet hast. Wie haben die anderen aus deiner Mannschaft da reagiert?
K: Die ganze Mannschaft hat danach total gejubelt, das war richtig cool!
I: Wie war das für dich, als die anderen so gejubelt haben?
K: MEGA gut, also da fühlt man sich schon irgendwie wichtig (.) so für’s Team auch. Ich wollte direkt noch viel besser spielen!
I: Ja, sehr cool. Und wie ist es sonst so mit den anderen im Team, also aus deiner Mannschaft; helft ihr euch da gegenseitig?
K: Ja klar. Also wenn zum Beispiel, ähm (--) jemand was nicht so gut kann, zeigen die anderen das manchmal auch. Ich habe letztens da ’ner anderen meinen kleinen Trick für’s Baggern gezeigt. Hat danach auch besser geklappt!
I: Und wenn dir im Spiel mal ein Fehler passiert, wie reagieren die anderen dann?
K: Die sagen dann oft so ‚Nicht schlimm, nächstes Mal!‘, das hilft eigentlich auch und man fühlt sich viel besser danach. 
I: Mhm, okay. Und wie läuft das, wenn ihr zu zweit oder in Teams übt? Wer ist da mit wem?
K: Meistens suche ich mir <Name> aus, weil wir uns schon lange kennen und gut verstehen. Zu zweit macht das auch mehr Spaß als alleine, weil man sich gegenseitig helfen kann.
I: Mhm, verstehe. Und wie ist die Stimmung bei euch in der Gruppe?
K: Ja also (--) es ist halt schon alles eher so lustig und locker bei uns. Wäre auch voll blöd, wenn es so nur ernst wäre. Wir lachen ganz viel zusammen, auch mit dem Trainer. Der macht dann manchmal auch so Späße. Und wenn ich mal ’nen Ball verhaue, so richtig weit weg, dann äh (.) lache ich da ja auch drüber, und die anderen lachen mit, aber nicht gemein.
I: Das ist wirklich lustig. Und wie findest du denn eigentlich deinen Trainer so?
K: Er ist gut.
I: Fällt dir eine konkrete Situation ein, in der du das gemerkt hast?
K: Mh (---) ja. Also letztens hatte ich ein richtig schlechtes Spiel und war ziemlich niedergeschlagen. Da hat er mich nach dem Spiel kurz beiseitegenommen und gefragt, ob alles okay ist. Das war schon nett von ihm.

[Ausklang & Abschluss]

I: Ah okay, verstehe. Gut (--) danke, dass du mir so viele Sachen über dein Training erzählen konntest. Ich kann mir das jetzt schon viel besser vorstellen. Ich wollte dich noch eine letzte Sache fragen, wenn das okay ist?
K: Mhm.
I: Stell dir mal vor, du dürftest für einen Tag mal das Training selber zusammenstellen. Eins, in dem du dich so richtig gut und stark fühlst. Wie würde das aussehen?
K: Oh (.) mh. Also (--) auf jeden Fall würden wir ganz viel Aufschlag machen, weil ich da ja gut bin und das Spaß macht. Aber auch nicht nur! Auch so (.) Sachen, die ich noch nicht so kann, aber nicht zu schwer. Also so, dass man’s schafft, wenn man sich ein bisschen anstrengt. Und der Trainer würde zwischendurch immer mal kurz zu einem hinkommen und was sagen, so wie: „Das war schon gut“ oder so und dann zeigen, was man noch besser machen kann. Und ähm (.) wir würden ganz am Anfang schon ein Spiel machen, bei dem wir die Teams aber selber bestimmen können. Und, dass man auch mal selber entscheiden darf, was man üben will. Und wenn wir dann spielen, dass die anderen halt auch so mitjubeln, wenn was klappt, so wie beim Turnier. Das ist schon richtig nice, wenn man merkt, dass die sich mitfreuen. Das wär’ dann so (--) ja, das wär’ mein perfektes Training, wo ich richtig Bock darauf hätte!
I: Mhm, das klingt richtig gut. Du hast gesagt, du würdest merken, dass du etwas schaffst, wenn du dich ein bisschen anstrengst. Wie fühlt sich das für dich an?
K: So (.) stolz, irgendwie. Und auch so, ich kann das jetzt. Dann will man gleich noch mehr machen.
I: Danke dir, das war richtig schön zu hören. Gibt’s sonst noch was, das du mir erzählen möchtest?
K: Nee, eigentlich nicht. Doch (.) vielleicht noch, dass das Training eigentlich echt gut ist so, ich geh da immer gern hin.
I: Das freut mich. Dann danke ich dir ganz herzlich fürs Mitmachen <Name>.
`;

// ============================================================
// 2) AB HIER: Programmlogik, normalerweise nichts ändern
// ============================================================
var BLOCKS = [];
var cur = null;
var nr = 0;
var sel = -1;
var onlyKid = false;
var showNr = true;
var q = '';
// bewusst neutrale Farben: Blau, Orange und Grün bleiben den Codes vorbehalten
var TINTS = ['#e4e4e4', '#d8dcf0', '#e6d8f0', '#d8ecec', '#e4e4e4'];

function newBlock(title){
  cur = {title: title, items: []};
  BLOCKS.push(cur);
}
function parse(){
  var lines = RAW.split('\n');
  for(var i = 0; i < lines.length; i++){
    var l = lines[i].trim();
    if(!l) continue;
    var m = l.match(/^\[(Einstiegsphase|Themenblock|Ausklang)[^\]]*\]$/);
    if(m){ continue; } // Themenblock-Überschriften werden ignoriert
    if(!cur) newBlock('Beginn');
    var n = l.match(/^(S1|S2|I|K)\s*:\s*(.*)$/); // GEÄNDERT: erkennt S1/S2 und I/K
    if(n){
      nr++;
      cur.items.push({typ: 'turn', s: (n[1] === 'S2' || n[1] === 'K') ? 'K' : 'I', text: n[2], nr: nr}); // GEÄNDERT
    } else if(l.charAt(0) === '[' && l.charAt(l.length - 1) === ']'){
      cur.items.push({typ: 'note', text: l.slice(1, -1)});
    } else if(cur.items.length){
      var last = cur.items[cur.items.length - 1];
      if(last.typ === 'turn'){ last.text += ' ' + l; }
    }
  }
}
function esc(t){
  return String(t).split('&').join('&amp;').split('<').join('&lt;').split('>').join('&gt;');
}
function hl(text, query){
  if(!query) return esc(text);
  var low = text.toLowerCase();
  var ql = query.toLowerCase();
  var out = '';
  var i = 0;
  var j = low.indexOf(ql, i);
  while(j > -1){
    out += esc(text.slice(i, j)) + '<mark>' + esc(text.slice(j, j + query.length)) + '</mark>';
    i = j + query.length;
    j = low.indexOf(ql, i);
  }
  return out + esc(text.slice(i));
}
function shortTitle(t){
  var m = t.match(/^Themenblock\s*(\d+)\s*:\s*(.*)$/);
  if(m) return m[1] + ' · ' + m[2];
  if(t.indexOf('Einstieg') === 0) return 'Einstieg';
  return t;
}
function turnCount(b){
  var c = 0;
  for(var i = 0; i < b.items.length; i++){ if(b.items[i].typ === 'turn') c++; }
  return c;
}
function addCss(){
  if(document.getElementById('tv-css')) return;
  var s = document.createElement('style');
  s.id = 'tv-css';
  s.textContent =
    '.tv-card{background:#fafafa;color:#222;border:1px solid #ccc;border-radius:8px;padding:14px;margin:12px 0;line-height:1.55}' +
    '.tv-meta{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px}' +
    '.tv-meta div{background:#fff;border:1px solid #ddd;border-radius:6px;padding:6px 10px;font-size:0.9em}' +
    '.tv-meta span{display:block;font-size:0.75em;color:#777;text-transform:uppercase}' +
    '.tv-frage{font-size:0.9em;margin-bottom:12px;padding:8px 10px;border-left:4px solid #888;background:#f0f0f0}' +
    '.tv-bar{display:flex;flex-wrap:wrap;gap:4px}' +
    '.tv-seg{cursor:pointer;border-radius:6px;padding:6px 8px;font-size:0.85em;border:2px solid transparent;min-width:0}' +
    '.tv-seg b{display:block}' +
    '.tv-seg span{font-size:0.8em;color:#555}' +
    '.tv-seg.active{border-color:#333}' +
    '.tv-all{margin:8px 0;color:#222;border:1px solid #888;border-radius:6px;padding:4px 10px;cursor:pointer;background:#e8e8e8}' +
    '.tv-all.active{font-weight:bold;box-shadow:0 0 0 2px #333}' +
    '.tv-tools{display:flex;flex-wrap:wrap;gap:12px;align-items:center;margin:8px 0 12px 0;font-size:0.9em}' +
    '.tv-tools input[type=search]{padding:4px 8px;border:1px solid #aaa;border-radius:6px;color:#222;background:#fff}' +
    '.tv-bh{font-weight:bold;margin:16px 0 4px 0;padding:4px 8px;background:#e4e4e4;border-radius:4px}' +
    '.tv-row{display:flex;gap:8px;margin:6px 0}' +
    '.tv-nr{flex:0 0 2.2em;text-align:right;color:#888;font-size:0.8em;padding-top:8px}' +
    '.tv-wrap{flex:1;display:flex}' +
    '.tv-row.kid .tv-wrap{justify-content:flex-end}' +
    '.tv-bub{max-width:88%;padding:8px 12px;border-radius:12px}' +
    '.tv-row.int .tv-bub{background:#e9e9ee}' +
    '.tv-row.kid .tv-bub{background:#fff;border:1px solid #bbb}' +
    '.tv-who{font-size:0.7em;font-weight:bold;color:#666;margin-bottom:2px}' +
    '.tv-note{margin:8px 0;padding:6px 10px;font-size:0.85em;font-style:italic;color:#555;background:#f3f3f3;border-radius:6px;text-align:center}' +
    '.tv-card mark{background:#ffe066;color:#222}';
  document.head.appendChild(s);
}
function head(){
  var h = '<div class="tv-meta">';
  for(var i = 0; i < META.length; i++){
    h += '<div><span>' + esc(META[i][0]) + '</span>' + esc(META[i][1]) + '</div>';
  }
  h += '</div>';
  h += '<div class="tv-frage"><b>Forschungsfrage:</b> ' + esc(FRAGE) + '</div>';
  h += '<div class="tv-tools">' +
       '<label><input type="checkbox" data-opt="nr" checked> Zeilennummern</label>' +
       '<input type="search" id="tv-q" placeholder="Im Transkript suchen ...">' +
       '</div>';
  h += '<div id="tv-list"></div>';
  return h;
}
function nav(){
  var el = document.getElementById('tv-nav');
  if(!el) return;
  var h = '<div class="tv-bar">';
  for(var b = 0; b < BLOCKS.length; b++){
    var n = turnCount(BLOCKS[b]);
    h += '<div class="tv-seg' + (sel === b ? ' active' : '') + '" data-sel="' + b +
         '" style="flex:' + Math.max(n, 4) + ' 1 90px;background:' + TINTS[b % TINTS.length] + '">' +
         '<b>' + esc(shortTitle(BLOCKS[b].title)) + '</b><span>' + n + ' Beiträge</span></div>';
  }
  h += '</div>';
  h += '<button type="button" class="tv-all' + (sel === -1 ? ' active' : '') + '" data-sel="-1">Gesamtes Interview anzeigen</button>';
  el.innerHTML = h;
}
function list(){
  var el = document.getElementById('tv-list');
  if(!el) return;
  var ql = q.toLowerCase();
  var out = '';
  for(var b = 0; b < BLOCKS.length; b++){
    if(sel !== -1 && sel !== b) continue;
    var rows = '';
    var items = BLOCKS[b].items;
    for(var k = 0; k < items.length; k++){
      var it = items[k];
      if(it.typ === 'note'){
        if(!q){ rows += '<div class="tv-note">' + esc(it.text) + '</div>'; }
        continue;
      }
      if(onlyKid && it.s === 'I') continue; // GEÄNDERT
      if(q && it.text.toLowerCase().indexOf(ql) < 0) continue;
      var kid = (it.s === 'K'); // GEÄNDERT
      rows += '<div class="tv-row ' + (kid ? 'kid' : 'int') + '">' +
              (showNr ? '<span class="tv-nr">' + it.nr + '</span>' : '') +
              '<div class="tv-wrap"><div class="tv-bub"><div class="tv-who">' +
              (kid ? 'K · Kind' : 'I · Interviewerin') + '</div>' + hl(it.text, q) + '</div></div></div>'; // GEÄNDERT
    }
    if(rows){ out += rows; }
  }
  el.innerHTML = out || '<p>Keine Treffer.</p>';
}
function onClick(e){
  var el = e.target.closest('[data-sel]');
  if(!el) return;
  sel = parseInt(el.getAttribute('data-sel'), 10);
  nav();
  list();
}
function onChange(e){
  var o = e.target.getAttribute('data-opt');
  if(o === 'nr'){ showNr = e.target.checked; }
  if(o === 'kid'){ onlyKid = e.target.checked; }
  list();
}
function onInput(e){
  if(e.target.id === 'tv-q'){
    q = e.target.value.trim();
    list();
  }
}
function init(tries){
  var root = document.getElementById('tv-widget');
  if(!root){
    if(tries > 0){ setTimeout(function(){ init(tries - 1); }, 250); }
    return;
  }
  if(root.getAttribute('data-ready')) return;
  root.setAttribute('data-ready', '1');
  parse();
  addCss();
  root.innerHTML = '<div class="tv-card">' + head() + '</div>';
  nav();
  list();
  root.addEventListener('click', onClick);
  root.addEventListener('change', onChange);
  root.addEventListener('input', onInput);
}
init(40);
</script>
</details>

## Qualitativer Forschunsgprozess

<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
<p><b>💡 Vom Grundkurs zur Inhaltsanalyse</b></p>
Im Grundkurs "01 Grundlagen qualitatives Forschen" hast du kennengelernt, was qualitatives Forschen ausmacht, wann man es einsetzen kann und welche Methoden der <b>Datenerhebung</b> es gibt, z.B. qualitative Beobachtungen und Interviews.
<p>Erhobene qualitative Daten sind aber noch keine empirischen Befunde. Der nächste Schritt im Forschungsprozess ist die <b>Datenaufbereitung</b> mit einer anschließenden <b>Analyse und Interpretation</b>. Diese Schritte führen uns nun auch durch diesen Kurs, der eine Auswertungsmethode fokussiert, nämlich die <b>qualitative Inhaltsanalyse</b>.</p>
</div>
<div style="height: 15px;"></div>


> <section>

<div style="position: relative; margin: 30px 0 60px 0;">

  <div style="display: flex; gap: 15px; justify-content: space-between; align-items: center; flex-wrap: wrap;">

    <div class="animate__animated animate__fadeInUp" style="flex: 1; min-width: 200px; background: #f0f4f8; border-left: 5px solid #2b6cb0; padding: 15px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.05);">
      <strong style="color: #2b6cb0; font-size: 1.1em; display: block; margin-bottom: 5px;">1. Datenerhebung</strong>
      <span style="font-size: 0.9em; color: #4a5568;">z. B. Leitfadeninterviews, teilnehmende/nicht-teilnehmende Beobachtungen</span>
    </div>

    <div class="animate__animated animate__fadeInUp animate__delay-1s" style="font-size: 1.5em; color: #a0aec0; font-weight: bold;">➔</div>

    <div class="animate__animated animate__fadeInUp animate__delay-1s" style="flex: 1; min-width: 200px; background: #f0f4f8; border-left: 5px solid #2b6cb0; padding: 15px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.05);">
      <strong style="color: #2b6cb0; font-size: 1.1em; display: block; margin-bottom: 5px;">2. Datenaufbereitung</strong>
      <span style="font-size: 0.9em; color: #4a5568;">z. B. Transkription, Anonymisierung, Erstellung des Feldporträts</span>
    </div>

    <div class="animate__animated animate__fadeInUp animate__delay-2s" style="font-size: 1.5em; color: #a0aec0; font-weight: bold;">➔</div>

    <div class="animate__animated animate__fadeInUp animate__delay-2s" style="flex: 1; min-width: 200px; background: #f0f4f8; border-left: 5px solid #2b6cb0; padding: 15px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.05);">
      <strong style="color: #2b6cb0; font-size: 1.1em; display: block; margin-bottom: 5px;">3. Analyse & Interpretation</strong>
      <span style="font-size: 0.9em; color: #4a5568;">z. B. Kodierung, Typenbildung</span>
    </div>

  </div>

  <div style="position: absolute; right: 5%; left: 5%; bottom: -35px; height: 30px;">
    <svg width="100%" height="100%" viewBox="0 0 500 40" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="none">
      <path d="M 480 5 C 480 35, 20 35, 20 12" stroke="#2b6cb0" stroke-width="2" stroke-dasharray="4 3" fill="none" />
      <polygon points="15,14 20,4 25,14" fill="#2b6cb0" />
    </svg>
    <span style="position: absolute; bottom: -14px; left: 50%; transform: translateX(-50%); background: #ffffff; padding: 0 8px; font-size: 0.75em; color: #2b6cb0; font-weight: bold; border-radius: 4px;">
      evtl. zirkulärer Re-Analyseprozess
    </span>
  </div>

</div>
</section>

<style>
.lia-effect__circle {
  display: none !important;
}
</style>

----

## Transkription
<style>
.lia-effect__circle {
  display: none !important;
}
</style>


--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Nach der Durchführung von leitfadengestützten Interviews (oder anderen qualitativen Erhebungsmethoden) liegen umfangreiche Rohdaten vor (wie beispielsweise Audioaufnahmen). Diese gilt es zunächst mittels Transkription aufzubereiten, um sie für die Analyse vorzubereiten.
</div>
<div style="height: 15px;"></div>

>[!TIP] **Sicherung der Daten** 
>Die Transkription macht flüchtige Gespräche dauerhaft zugänglich und überprüfbar.

>[!NOTE] **Transparenz**
>Die Transkription ermöglicht es Außenstehenden, den Nachvollziehbarkeitsprozess der Interpretation Schritt für Schritt zu überprüfen.

>[!IMPORTANT] **Prazise Vorbereitung**
>Nur verschriftlichtes Material lässt sich effizient codieren, strukturieren und in Software wie z.B. MAXQDA importieren.


### Transkriptionsregeln

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Da beim Verschriftlichen immer Informationsverluste entstehen (z. B. Tonfall, Pausen, Betonung), braucht es **verbindliche Regeln** (Dresing & Pehl, 2024; Kuckartz & Rädiker, 2022), die zu der jewielig zu beantwortenden Forschungsfrage und dementsprechend gewählter Auswertungsmethode passen. Für eine inhaltlich-semantische Auswertung (Kuckartz, 2018) haben sich einfach lesbare Regeln bewährt:
</div>
<div style="height: 15px;"></div>

> [!TIP] **Wörtlich statt lautsprachlich**
> Es wird wörtlich transkribiert, Sprache und Zeichensetzung werden behutsam an das Schriftdeutsch geglättet, ohne den Sinn zu verfälschen (Kuckartz & Rädiker, 2022).

> [!NOTE] **Sprecherkennzeichnung & Absätze** 
> Jeder Sprechbeitrag erhält einen eigenen Absatz mit klaren Kürzeln (z. B. **I:** für Interviewende, **B:** für Befragte) und ggf. Anonymisierung.

> [!IMPORTANT] **Pausen, Betonungen & Auffälligkeiten** 
>Deutliche Pausen werden markiert (z. B. `(.)` oder `(…)` / Zeitangabe in Sekunden), besondere Betonungen hervorgehoben und relevante nonverbale Ereignisse oder unverständliche Stellen (`(unv.)`) vermerkt (Dresing & Pehl, 2018; Kuckartz & Rädiker, 2022).

> [!WARNING] **Quellenverweis im Methodenteil** 
>Lege vorab fest, nach welchem Regelwerk du transkribierst und verweise im Methodenteil darauf.

---

### KI-gestützte Transkription

<div style="border: 2px solid #1a9f8d; border-radius: 12px; padding: 1rem 1.4rem; margin: 1rem 0; background: #f0fdf4;">
<h4 style="color: #1a9f8d; margin-top: 0;">🤖 Automatisierte Unterstützung mit noScribe</h4>

Manuelles Abtippen kostet enorm viel Zeit. Mit <a href="https://noscribe.de/de/" target="_blank" rel="noopener noreferrer" style="color: #1a9f8d; font-weight: bold;">noScribe</a> steht eine kostenlose, Open-Source-Software zur KI-gestützten Transkription (u. a. auf Basis von Whisper) zur Verfügung, die speziell auf Bedarfe der qualitativen Forschung zugeschnitten ist.

- <strong>Datenschutzkonformität durch lokale Verarbeitung:</strong> Im Gegensatz zu vielen Cloud-Diensten läuft <strong>noScribe komplett lokal auf deinem eigenen Rechner</strong> – Audiodaten werden nicht an externe Server hochgeladen oder zum KI-Training externer Anbieter genutzt. Das ist gerade bei sensiblen Interviewdaten (z. B. mit Kindern, Jugendlichen oder Athlet:innen) ein großer Datenschutz-Vorteil.
- <strong>Wichtig:</strong> Auch bei datenschutzkonformer lokaler Verarbeitung bleiben Einwilligungen/Datenschutzhinweise der Teilnehmenden Pflicht, und das Roh-Transkript muss zwingend anhand der Audioaufnahme <strong>gegengehört und korrigiert</strong> werden (inkl. Anwendung deiner Transkriptionsregeln).
</div>

<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> Beachte, dass eine KI-gestützte Transkription fast immer noch mehrere Fehler enthält. Ein finales Überprüfen des Transkripts per Hand kann also niemals ersetzt werden.
</div>

<details> <summary>Übung: Fehler im KI-Transkript finden</summary>

> [!NOTE] **Aufgabe:** 
>Eine KI hat die Einstiegssequenz unseres Interviews transkribiert. Das Ergebnis siehst du unten. Hör dir die Audiodatei an, vergleiche sie mit dem Transkript und **notiere die Unstimmigkeiten in der Tabelle**. Vergleiche anschließend mit der Musterlösung. Es sind sechs Fehler enthalten - kannst du sie alle finden? 

<audio controls src="https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/Audios/Einstiegssequenz-Interview.mp3" style="width:100%;margin:8px 0;"></audio>

<details> <summary>Transkriptionsregeln</summary>

<table style="width:100%;border-collapse:collapse;margin:8px 0;">
<tr><th style="border:1px solid #4e66bd;padding:6px 10px;text-align:left;width:30%;">Zeichen</th><th style="border:1px solid #4e66bd;padding:6px 10px;text-align:left;">Bedeutung</th></tr>
<tr><td style="border:1px solid #4e66bd;padding:6px 10px;">(.)</td><td style="border:1px solid #4e66bd;padding:6px 10px;">Ganz kurze Pause, Absetzen</td></tr>
<tr><td style="border:1px solid #4e66bd;padding:6px 10px;">(--)</td><td style="border:1px solid #4e66bd;padding:6px 10px;">Mittlere Pause (bis ca. 0,5 Sek.)</td></tr>
<tr><td style="border:1px solid #4e66bd;padding:6px 10px;">(---)</td><td style="border:1px solid #4e66bd;padding:6px 10px;">Lange Pause (bis ca. 1 Sek.)</td></tr>
<tr><td style="border:1px solid #4e66bd;padding:6px 10px;">(30s)</td><td style="border:1px solid #4e66bd;padding:6px 10px;">Besonders lange Pause (ab 1 Sek.) mit Angabe der Dauer in Sekunden</td></tr>
<tr><td style="border:1px solid #4e66bd;padding:6px 10px;">Mhm, Mhmh</td><td style="border:1px solid #4e66bd;padding:6px 10px;">Bejahung, Zustimmung</td></tr>
<tr><td style="border:1px solid #4e66bd;padding:6px 10px;">Hm</td><td style="border:1px solid #4e66bd;padding:6px 10px;">Ablehnung</td></tr>
<tr><td style="border:1px solid #4e66bd;padding:6px 10px;">Ähm, äh etc.</td><td style="border:1px solid #4e66bd;padding:6px 10px;">Verzögerungssignal (Füllwort)</td></tr>
<tr><td style="border:1px solid #4e66bd;padding:6px 10px;"><Name></td><td style="border:1px solid #4e66bd;padding:6px 10px;">Anonymisierung</td></tr>
</table>

</details>

**KI-Transkript (Rohfassung)**

<div style="border:2px solid #888;border-radius:12px;padding:0.8rem 1.3rem;margin:0.8rem 0;">
<p style="margin:4px 0;"><b>I:</b> Dann heiße ich dich hiermit nochmal ganz offiziell herzlich Willkommen. Vielen Dank, dass du dir die Zeit genommen hast, heute mit mir zu sprechen! Ich würde ja heute gerne etwas mehr über dein Volleyball-Training hier im TSV Musterstadt erfahren. Magst du mir zuerst aber mal erzählen, wie du überhaupt zum Volleyball gekommen bist?</p>
<p style="margin:4px 0;"><b>K:</b> Hm. Also, meine Schwester hat das schon gespielt (.) und dann bin ich einfach mal mitgegangen zum Training, und dann hat’s mir gefallen und ich bin geblieben.</p>
<p style="margin:4px 0;"><b>I:</b> Ah, so ist das. Und wie lange spielst du schon Volleyball?</p>
<p style="margin:4px 0;"><b>K:</b> Seit drei Jahren ungefähr.</p>
<p style="margin:4px 0;"><b>I:</b> Das ist ja schon eine lange Zeit. Was gefällt dir denn so daran?</p>
<p style="margin:4px 0;"><b>K:</b> Am meisten mag ich’s, wenn wir richtige Spiele gegeneinander machen. Das ist immer cool.</p>
<p style="margin:4px 0;"><b>I:</b> Ja, das ist echt cool. Spielst du denn auch manchmal mit deiner Schwester zusammen?</p>
<p style="margin:4px 0;"><b>K:</b> Ähm (.) nee, nicht wirklich. Also ich meine, hier im Training nicht, weil sie ist ja in einer anderen Gruppe. Aber sonst spielen wir oft im Garten bei uns oder auch ähm (.) so im Urlaub am Stand auch. Hier beim richtigen Training macht es mir aber mehr Spaß, weil wir dann ja auch richtige Spiele machen können und nicht nur so hin und her wie zu zweit.</p>
<p style="margin:4px 0;"><b>I:</b> Mhm, verstehe. Dann lass uns doch gerne mal genauer über dein Training im Verein sprechen, ja?</p>
<p style="margin:4px 0;"><b>K:</b> Okay.</p>
<p style="margin:4px 0;"><b>I:</b> Mich würde erstmal interessieren, wie so ein ganz normales Training bei euch abläuft. So von Anfang bis Ende.</p>
</div>

| Fehler der KI | Verbesserung |
|---|---|
| <textarea rows="1" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> |
| <textarea rows="1" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> | 
| <textarea rows="1" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> |
| <textarea rows="1" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> |
| <textarea rows="1" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> | 
| <textarea rows="1" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> |


<details> <summary>✅ Musterlösung anzeigen</summary>

<p><span style="background:#ffd0d0;color:#222;text-decoration:line-through;border-radius:4px;padding:0 3px;">rot durchgestrichen</span> = Fehler der KI, <span style="background:#c9efc9;color:#222;border-radius:4px;padding:0 3px;">grün</span> = richtige Fassung</p>
<div style="border:2px solid #888;border-radius:12px;padding:0.8rem 1.3rem;margin:0.8rem 0;">
<p style="margin:4px 0;"><b>I:</b> Dann heiße ich dich hiermit nochmal ganz offiziell herzlich Willkommen. Vielen Dank, dass du dir die Zeit genommen hast, heute mit mir zu sprechen! Ich würde ja heute gerne etwas mehr über dein Volleyball-Training hier im <span style="background:#ffd0d0;color:#222;text-decoration:line-through;border-radius:4px;padding:0 3px;">TSV Musterstadt</span> <span style="background:#c9efc9;color:#222;border-radius:4px;padding:0 3px;">Vereinsname</span> erfahren. Magst du mir zuerst aber mal erzählen, wie du überhaupt zum Volleyball gekommen bist?</p>
<p style="margin:4px 0;"><b>K:</b> <span style="background:#ffd0d0;color:#222;text-decoration:line-through;border-radius:4px;padding:0 3px;">Hm</span> <span style="background:#c9efc9;color:#222;border-radius:4px;padding:0 3px;">Mhm</span>. Also, meine Schwester hat das schon gespielt <span style="background:#c9efc9;color:#222;border-radius:4px;padding:0 3px;">ähm</span> (.) und dann bin ich einfach mal mitgegangen zum Training, und dann hat’s mir gefallen und ich bin geblieben.</p>
<p style="margin:4px 0;"><b>I:</b> Ah, so ist das. Und wie lange spielst du schon Volleyball?</p>
<p style="margin:4px 0;"><b>K:</b> Seit <span style="background:#ffd0d0;color:#222;text-decoration:line-through;border-radius:4px;padding:0 3px;">drei</span> <span style="background:#c9efc9;color:#222;border-radius:4px;padding:0 3px;">zwei</span> Jahren ungefähr.</p>
<p style="margin:4px 0;"><b>I:</b> Das ist ja schon eine lange Zeit. Was gefällt dir denn so daran?</p>
<p style="margin:4px 0;"><b>K:</b> Am meisten mag ich’s, wenn wir richtige Spiele gegeneinander machen. Das <span style="background:#c9efc9;color:#222;border-radius:4px;padding:0 3px;">äh</span> ist immer cool.</p>
<p style="margin:4px 0;"><b>I:</b> Ja, das ist echt cool. Spielst du denn auch manchmal mit deiner Schwester zusammen?</p>
<p style="margin:4px 0;"><b>K:</b> Ähm (.) nee, nicht wirklich. Also ich meine, hier im Training nicht, weil sie ist ja in einer anderen Gruppe. Aber sonst spielen wir oft im Garten bei uns oder auch ähm (.) so im Urlaub am <span style="background:#ffd0d0;color:#222;text-decoration:line-through;border-radius:4px;padding:0 3px;">Stand</span> <span style="background:#c9efc9;color:#222;border-radius:4px;padding:0 3px;">Strand</span> auch. Hier beim richtigen Training macht es mir aber mehr Spaß, weil wir dann ja auch richtige Spiele machen können und nicht nur so hin und her wie zu zweit.</p>
<p style="margin:4px 0;"><small>Z. 9</small> <b>I:</b> Mhm, verstehe. Dann lass uns doch gerne mal genauer über dein Training im Verein sprechen, ja?</p>
<p style="margin:4px 0;"><small>Z. 10</small> <b>K:</b> Okay.</p>
<p style="margin:4px 0;"><small>Z. 11</small> <b>I:</b> Mich würde erstmal interessieren, wie so ein ganz normales Training bei euch abläuft. So von Anfang bis Ende.</p>
</div>

| Fehler der KI | Verbesserung |
|---|---|
| Fehlende Anonymisierung | '<Vereinsname>' statt 'TSV Musterstadt' |
| Falsches Füllwort (Hm = Ablehnung, Mhm = Bejahung) | 'Mhm' statt Hm' | 
| Füllwort nicht mittranskribiert | 'ähm' einfügen |
| Falsch verstandenes Wort | 'zwei' statt 'drei' Jahre |
| Füllwort nicht mittranskribiert | 'äh' einfügen | 
| Falsch verstandenes Wort | 'Strand' statt 'Stand' |

</details>

</details>


## Grundlagen der Qualitativen Inhaltsanalyse

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Die **Qualitative Inhaltsanalyse** gehört zu den am häufigsten eingesetzten Auswertungsverfahren in der Sportwissenschaft. Ihr Hauptziel ist die **Komplexitätsreduktion** bei gleichzeitiger Erhaltung des inhaltlichen Sinns.
</div>
<div style="height: 15px;"></div>

<div style="border: 2px solid rgb(26, 126, 159); border-radius: 12px; padding: 1rem 1.4rem; margin: 1rem 0; background: #f0fdf4;">
<h3 style="color:rgb(56, 103, 159); margin-top: 0;">Definition nach Kuckartz & Rädiker (2022, S. 39)</h3>

> „Unter **Qualitativer Inhaltsanalyse** wird die systematische und methodisch kontrollierte wissenschaftliche Analyse von Texten, Bildern, Filmen und anderen Inhalten von Kommunikation verstanden. Es werden nicht nur manifeste, sondern auch latente Inhalte analysiert. Im Zentrum stehen **Kategorien*, mit denen das gesamte für die Forschungsfrage bedeutsame Material codiert wird.“
</div>


### Kerneigenschaften des Verfahrens

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 15px; margin: 20px 0;">

  <div style="background: #f8fafc; border: 1px solid #e2e8f0; padding: 15px; border-radius: 8px;">
    <strong style="display: block; margin-bottom: 5px; color: #4e66bd;">📦 Komplexitätsreduktion</strong>
    <span style="font-size: 0.9em; color: #4a5568;">Große Textmengen werden kriteriengeleitet beschrieben und systematisch geordnet.</span>
  </div>

  <div style="background: #f8fafc; border: 1px solid #e2e8f0; padding: 15px; border-radius: 8px;">
    <strong style="display: block; margin-bottom: 5px; color: #4e66bd;">🔍 Manifeste & Latente Inhalte</strong>
    <span style="font-size: 0.9em; color: #4a5568;">Erfasst direkt Gesagtes (manifest) sowie zwischentönige Bedeutungen und Sinnzusammenhänge (latent).</span>
  </div>

  <div style="background: #f8fafc; border: 1px solid #e2e8f0; padding: 15px; border-radius: 8px;">
    <strong style="display: block; margin-bottom: 5px; color: #4e66bd;">🏷️ Kategorienbasierung</strong>
    <span style="font-size: 0.9em; color: #4a5568;">Kategorien bilden den zentralen Dreh- und Angelpunkt der gesamten Auswertung.</span>
  </div>

</div>


<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Merke:</b> **Manifest** meint das direkt und offen Ausgesprochene; **latent** bezeichnet dahinterliegende, nicht sofort offensichtliche Bedeutungen oder Sinnzusammenhänge (Kuckartz & Rädiker, 2022).
</div>


### Kategorien

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 
Eine **Kategorie** ist das Ergebnis der Zuordnung bzw. Klassifizierung von Textstellen nach bestimmten Merkmalen (z. B. Themen oder Aussagen). Sie bildet das zentrale Auswertungswerkzeug (Kuckartz & Rädiker, 2022).
</div>
<div style="height: 15px;"></div>


>**Begriffsunschärfe in der Methodenliteratur**
><p> „Der Frage, was nun genau eine Kategorie in der empirischen Forschung ist, wird in der Methodenliteratur – auch in der Spezialliteratur zur Inhaltsanalyse – nur geringe Aufmerksamkeit geschenkt. Es wird mehr oder weniger vorausgesetzt, dass man wohl schon wisse, was eine Kategorie sei.“ Kuckartz (2018, S. 32)</p>

<div style="background: #f0f7ff; border: 2px solid #3182ce; border-radius: 12px; padding: 1rem 1.3rem; margin: 1.1rem 0;">
  <div style="font-size: 0.95em; font-weight: 700; color: #1e3a5f; margin-bottom: 0.45rem;">🏷️ Thematische Kategorie nach Kuckartz (2018)</div>
  <p style="margin: 0 0 0.5rem 0; font-size: 0.92em; color: #2d3748;">
    Für den Typ der <strong>thematischen Kategorie</strong> formuliert Kuckartz (2018) aber eine konkrete Arbeitsdefinition:
  </p>
  <blockquote style="margin: 0; font-size: 0.92em; color: #1e3a5f;">
    „[E]ine Kategorie [bezeichnet] ein bestimmtes Thema, auch ein bestimmtes Argument, eine bestimmte Denkfigur etc. In den meisten Fällen handelt es sich in der qualitativen Inhaltsanalyse bei diesen inhaltlichen Kategorien um Themen, wie beispielsweise ‚Politisches Engagement‘, ‚Konsumverhalten‘, ‚Umweltwissen‘.“
    <footer style="margin-top: 0.35rem; font-size: 0.85em; color: #3b6998;">Kuckartz (2018, S. 34)</footer>
  </blockquote>
</div>


### Deduktive vs. induktive Kategorienbildung

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 
Kategorien entstehen nicht einfach „aus dem Nichts“. In der qualitativen Inhaltsanalyse unterscheiden wir grundsätzlich, woher die Kategorien stammen – oft werden beide Wege im Verlauf einer Analyse kombiniert (deduktiv-induktiv):
</div>
<div style="height: 15px;"></div>


<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 15px; margin: 20px 0;">

  <div class="animate__animated animate__slideInLeft" style="background: #f2f6fb; border: 2px solid #4e66bd; padding: 16px; border-radius: 10px;">
    <strong style="display: block; margin-bottom: 8px; color: #4e66bd; font-size: 1.05em;">🎯 Deduktive Kategorienbildung</strong>
    <p style="margin: 0 0 8px 0; font-size: 0.92em; color: #2d3748;">Deduktive Kategorien werden <strong>vorab aus der Theorie</strong> (a-priori), dem Forschungsstand, der Forschungsfrage oder dem Interviewleitfaden abgeleitet – unabhängig vom konkreten Textmaterial.</p>
    <span style="font-size: 0.85em; color: #4a5568;"><i>Beispiel:</i> Hauptkategorien wie „Autonomieerleben“ oder „Soziale Eingebundenheit“ werden vor der Textcodierung entlang einer theoretischen Folie (in unseren Falle der Selbstbestimmungstheorie nach Deci und Ryan (1996)) festgelegt.</span>
  </div>

  <div class="animate__animated animate__slideInRight" style="background: #f0fdf4; border: 2px solid #1a9f8d; padding: 16px; border-radius: 10px;">
    <strong style="display: block; margin-bottom: 8px; color: #1a9f8d; font-size: 1.05em;">🌱 Induktive Kategorienbildung</strong>
    <p style="margin: 0 0 8px 0; font-size: 0.92em; color: #2d3748;">Induktive Kategorien werden in einem aktiven Konstruktionsprozess <strong>direkt am empirischen Material</strong> (z. B. aus Interviewtranskripten) gebildet.</p>
    <span style="font-size: 0.85em; color: #4a5568;"><i>Beispiel:</i> Beim Lesen der Interviews taucht immer wieder „Lob nach Fehlversuchen“ oder „Vergleich mit Teamkolleg:innen“ auf und wird als induktive Subkategorie oder sogar induktive Hauptkategorie formuliert.</span>
  </div>

</div>

<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Kurz gesagt:</b> **Deduktiv** = theorie-/fragestellungsgeleitet *an das Material herantragen*. **Induktiv** = materialgeleitet *aus den Daten heraus entwickeln*.
<p>In der Praxis greifen beide Strategien oft ineinander, sodass eine ***deduktiv-induktive Kategorienbildung*** stattfindet.</p>
</div>

### Der Kodierleitfaden

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Während das **Kategoriensystem** die Gesamtstruktur der Kategorien abbildet, legt der **Kodierleitfaden** fest, wie jede einzelne Kategorie im Material anzuwenden ist. Er macht die Auswertung für andere nachvollziehbar und maximiert die Trennschärfe von Kategorien beim Codieren (Kuckartz, 2018; Kuckartz & Rädiker, 2022).
</div>
<div style="height: 15px;"></div>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 15px; margin: 20px 0;">

  <div style="background: #f8fafc; border: 1px solid #cbd5e1; padding: 15px; border-radius: 10px;">
    <strong style="display: block; margin-bottom: 6px; color: #2b6cb0;">📝 Inhaltliche Kategorienbeschreibung</strong>
    <span style="font-size: 0.9em; color: #334155;">Umschreibt inhaltlich, was unter der Kategorie verstanden wird und welche Textstellen bzw. Sinneinheiten dazugehören (bei deduktiven Kategorien mit theoretischer Anbindung).</span>
  </div>

  <div style="animation-delay: 0.3s; background: #f8fafc; border: 1px solid #cbd5e1; padding: 15px; border-radius: 10px;">
    <strong style="display: block; margin-bottom: 6px; color: #2b6cb0;">⚖️ Kodierregel</strong>
    <span style="font-size: 0.9em; color: #334155;">"*Kategorie xy* wird codiert, wenn..."</span>
  </div>

  <div style="animation-delay: 0.6s; background: #f8fafc; border: 1px solid #cbd5e1; padding: 15px; border-radius: 10px;">
    <strong style="display: block; margin-bottom: 6px; color: #2b6cb0;">📌 Ankerbeispiele</strong>
    <span style="font-size: 0.9em; color: #334155;">Typische, besonders treffende Originalstellen aus dem Material, die veranschaulichen, wie eine Kategorie konkret aussieht.</span>
  </div>

  <div style="animation-delay: 0.9s; background: #f8fafc; border: 1px solid #cbd5e1; padding: 15px; border-radius: 10px;">
    <strong style="display: block; margin-bottom: 6px; color: #2b6cb0;">❌ Abgrenzung zu anderen Kategorien (optional)</strong>
    <span style="font-size: 0.9em; color: #334155;">"Die *Kategorie xy* wird nicht codiert, wenn ... sondern in dem Fall wird *Kategorie yz* verwendet."</span>
  </div>

</div>

<div style="height: 10px;"></div>
<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
📌 <b>Praxistipp für Studium & Forschung:</b> Gerade bei induktiv entwickelten Subkategorien und im zweiten Codierdurchlauf hilft ein gepflegter Kodierleitfaden dabei, Entscheidungen konsistent zu halten und dient später im Methodenteil oder Anhang als transparenter Beleg für das Vorgehen.
</div>
<div style="height: 15px;"></div>

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Zusätzlich zu den Definitionen und Regeln der Kategorien, muss ebenfalls geklärt werden **wie (viel)** codiert wird.
</div>

<div style="border:2px solid #4e66bd;border-radius:12px;padding:12px 18px;margin:16px 0;"> <p><b>Umfang der Codierung: Die Kodiereinheit</b></p> In der Regel gilt: <i>„Lieber zu viel als zu wenig Text codieren"</i> <span style="font-style: normal; font-size: 0.85em; opacity: 0.7; margin-left: 0.35rem;">(Kuckartz & Rädiker, 2026, S. 55)</span> <p>Das heißt: Zusammenhängende Aussagen, sogenannte <b>Sinneinheiten</b>, sollten gemeinsam codiert werden, sodass sie auch später, außerhalb ihres Kontexts, noch verständlich sind.</p> <div style="border:1px dashed #4e66bd;border-radius:8px;padding:8px 14px;margin:8px 0;"> <p><b>Beispiel</b></p> <p style="margin:2px 0;"><small>Z. 59</small> <i>I: Achso, verstehe. Was findest du denn besser? Wenn er das so danach sagt oder schon während ihr die Übung macht?</i></p> <p style="margin:2px 0;"><small>Z. 60</small> K: Dabei.</p> <p style="margin:2px 0;"><small>Z. 61</small> <i>I: Wieso?</i></p> <p style="margin:2px 0;"><small>Z. 62</small> K: Mh (--), weil ich das dann direkt besser machen kann, glaube ich.</p> </div> <p>➔ Die Aussagen „Dabei" (Z. 60) und „[…] weil ich das dann direkt besser machen kann, glaube ich" (Z. 62) sind alleinstehend wenig aufschlussreich. Erst mit den Fragen der Interviewerin wird ihnen Kontext verliehen, weshalb hier die <b>Frage unbedingt mitcodiert</b> werden muss.</p> </div>

### Methodische Begriffe

| Begriff | Definition & Bedeutung im Forschungsprozess |
| :--- | :--- |
| **Kategorie** | Ergebnis der Klassifizierung von Einheiten (Aussagen, Handlungen, Ideen). Kann sich auf *Fakten*, *Themen*, *Evaluationen* oder *Analysen* beziehen. |
| **Kategoriensystem** | Gesamtheit aller definierten Kategorien, geordnet als hierarchischer Baum, Liste oder Netzwerk [coding frame]. |
| **Deduktiv** | Theorie-, fragestellungs- oder leitfadengeleitete Ableitung von Kategorien *vorab* (a priori), abhängig von dem theoretischen Hintegrund und unabhängig vom konkreten Textmaterial. |
| **Induktiv** | Materialgeleitete Entwicklung von Kategorien *aus den Daten heraus* während der Auseinandersetzung mit dem Material, unabhängig vom theoretischen Hintergrund und abhängig vom Datenmaterial. |
| **Codieren** | Der Prozess des Analysierens, Benennens, Zuordnens und theoretischen Einordnens von Textstellen. |
| **Kodiereinheit** | Ein konkretes Textsegment, das codiert wird. Muss so gewählt sein, dass es auch außerhalb des Kontextes verständlich bleibt. |
| **Kodierleitfaden** | Systematische Dokumentation der Kategorien (z. B. mit inhaltlicher Beschreibung, Ankerbeispielen und ggf. Kodierregeln), um das Codieren nachvollziehbar und regelgeleitet zu steuern. |
| **Memo** | Schriftliches Festhalten von Gedanken, Ideen, Vermutungen und Interpretationsansätzen während der Analyse (wie digitale Post-its). |

## Der Forschungszyklus nach Kuckartz (2018)

<div lang="de" style="margin: 1.5em 0; font-family: system-ui, -apple-system, 'Segoe UI', sans-serif; color: #253446;">
  <svg viewBox="0 0 820 620" width="100%" style="max-width: 820px; height: auto; display: block; margin: 0 auto;" role="img" aria-label="7-stufiger Forschungszyklus nach Kuckartz im Kreis mit gestricheltem Pfeil von Schritt 7 zu Schritt 1">
    <defs>
      <marker id="arrow-solid" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="7.5" markerHeight="7.5" orient="auto">
        <path d="M 0 1.5 L 9.5 5 L 0 8.5 z" fill="#2b6cb0" />
      </marker>
      <marker id="arrow-dashed" viewBox="0 0 10 10" refX="8.5" refY="5" markerWidth="7.5" markerHeight="7.5" orient="auto">
        <path d="M 0 1.5 L 9.5 5 L 0 8.5 z" fill="#4a77a8" />
      </marker>
    </defs>

    <!-- Hintergrund-Kreisbahn als Orientierung -->
    <circle cx="410" cy="310" r="205" fill="none" stroke="#dbeafe" stroke-width="2" />

    <!-- Zentrum -->
    <circle cx="410" cy="310" r="78" fill="#f0f7ff" stroke="#90cdf4" stroke-width="2" />
    <text x="410" y="303" text-anchor="middle" font-size="14" font-weight="700" fill="#1e3a5f">Forschungszyklus</text>
    <text x="410" y="323" text-anchor="middle" font-size="12" fill="#3b6998">Kuckartz (2018)</text>

    <!-- Schritt 01 (oben) -->
    <g transform="translate(320, 42)">
      <rect x="0" y="0" width="180" height="76" rx="12" fill="#ebf4ff" stroke="#3182ce" stroke-width="2" />
      <circle cx="24" cy="24" r="13" fill="#3182ce" />
      <text x="24" y="29" text-anchor="middle" font-size="12" font-weight="700" fill="#ffffff">01</text>
      <text x="108" y="33" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Initiierende</text>
      <text x="108" y="49" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Textarbeit</text>
    </g>

    <!-- Schritt 02 (oben rechts) -->
    <g transform="translate(525, 135)">
      <rect x="0" y="0" width="185" height="76" rx="12" fill="#ebf4ff" stroke="#3182ce" stroke-width="2" />
      <circle cx="24" cy="24" r="13" fill="#3182ce" />
      <text x="24" y="29" text-anchor="middle" font-size="12" font-weight="700" fill="#ffffff">02</text>
      <text x="110" y="33" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Entwicklung der</text>
      <text x="110" y="49" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Hauptkategorien</text>
    </g>

    <!-- Schritt 03 (unten rechts) -->
    <g transform="translate(575, 344)">
      <rect x="0" y="0" width="185" height="76" rx="12" fill="#ebf4ff" stroke="#3182ce" stroke-width="2" />
      <circle cx="24" cy="24" r="13" fill="#3182ce" />
      <text x="24" y="29" text-anchor="middle" font-size="12" font-weight="700" fill="#ffffff">03</text>
      <text x="110" y="33" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Codieren entlang</text>
      <text x="110" y="49" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">der Hauptkategorien</text>
    </g>

    <!-- Schritt 04 (unten rechts-mitte) -->
    <g transform="translate(435, 515)">
      <rect x="0" y="0" width="185" height="76" rx="12" fill="#ebf4ff" stroke="#3182ce" stroke-width="2" />
      <circle cx="24" cy="24" r="13" fill="#3182ce" />
      <text x="24" y="29" text-anchor="middle" font-size="12" font-weight="700" fill="#ffffff">04</text>
      <text x="110" y="33" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Bündelung der</text>
      <text x="110" y="49" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">codierten Textstellen</text>
    </g>

    <!-- Schritt 05 (unten links-mitte) -->
    <g transform="translate(200, 515)">
      <rect x="0" y="0" width="185" height="76" rx="12" fill="#ebf4ff" stroke="#3182ce" stroke-width="2" />
      <circle cx="24" cy="24" r="13" fill="#3182ce" />
      <text x="24" y="29" text-anchor="middle" font-size="12" font-weight="700" fill="#ffffff">05</text>
      <text x="110" y="33" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Induktives Bestimmen</text>
      <text x="110" y="49" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">von Subkategorien</text>
    </g>

    <!-- Schritt 06 (unten links) -->
    <g transform="translate(60, 344)">
      <rect x="0" y="0" width="185" height="76" rx="12" fill="#ebf4ff" stroke="#3182ce" stroke-width="2" />
      <circle cx="24" cy="24" r="13" fill="#3182ce" />
      <text x="24" y="29" text-anchor="middle" font-size="12" font-weight="700" fill="#ffffff">06</text>
      <text x="110" y="41" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Zweiter Codierdurchlauf</text>
    </g>

    <!-- Schritt 07 (oben links) -->
    <g transform="translate(110, 135)">
      <rect x="0" y="0" width="185" height="76" rx="12" fill="#ebf4ff" stroke="#3182ce" stroke-width="2" />
      <circle cx="24" cy="24" r="13" fill="#3182ce" />
      <text x="24" y="29" text-anchor="middle" font-size="12" font-weight="700" fill="#ffffff">07</text>
      <text x="110" y="33" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Auswertung &amp;</text>
      <text x="110" y="49" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a5f">Interpretation</text>
    </g>

    <!-- Pfeile 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 (im Vordergrund) -->
    <!-- 01 -> 02 -->
    <path d="M 508 98 A 195 195 0 0 1 564 130" fill="none" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#arrow-solid)" />

    <!-- 02 -> 03 -->
    <path d="M 653 222 A 205 205 0 0 1 664 334" fill="none" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#arrow-solid)" />

    <!-- 03 -> 04 -->
    <path d="M 624 430 A 205 205 0 0 1 571 505" fill="none" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#arrow-solid)" />

    <!-- 04 -> 05 -->
    <path d="M 432 572 A 205 205 0 0 1 395 572" fill="none" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#arrow-solid)" />

    <!-- 05 -> 06 -->
    <path d="M 248 505 A 205 205 0 0 1 196 430" fill="none" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#arrow-solid)" />

    <!-- 06 -> 07 -->
    <path d="M 156 334 A 205 205 0 0 1 167 222" fill="none" stroke="#2b6cb0" stroke-width="2.5" marker-end="url(#arrow-solid)" />

    <!-- Gestrichelter Pfeil 07 -> 01 -->
    <path d="M 256 130 A 195 195 0 0 1 312 98" fill="none" stroke="#4a77a8" stroke-width="2.5" stroke-dasharray="6,5" marker-end="url(#arrow-dashed)" />
  </svg>
</div>

---

### Schritt 1: Initiierende Textarbeit

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Nach der Aufbereitung deiner Daten, kannst du nun mit dem ersten Schritt der qualitativen Inhaltsanalyse beginnen: der initiierenden Textarbeit.
</div>
<div style="height: 15px;"></div>

> [!TIP] **Aktivität** 
>Ein intensives, sequenzielles Lesen des Transkripts unter gelegentlichem Reinhören in die Original-Audioaufnahme.

> [!NOTE] **Im Datensatz** 
>  - Wichtige Textpassagen markieren.
> - Erste Auffälligkeiten als **Memos** festhalten.
> - Fallzusammenfassungen (Postscripts) schreiben.

#### Anwendungsbeispiel

>[!NOTE] **Aufgabe:** 
>Führe nun die initiierende Textarbeit hypothetisch aus und gehe mittels sequenziellen lesens durch das Transkript. Lies dir ebenfalls die Beispielmemo unten durch!

<div style="border: 2px solid #4e66bd; border-radius: 12px; padding: 0.8rem 1.3rem;">
<p style="font-size: 1.0em;">So kannst du das Transkript erkunden:</p>

- Die **Zeilennummern** helfen dir beim Zitieren und Vergleichen (z. B. "Z. 17").
- Die **Suche** markiert alle Stellen mit einem Begriff, z. B. "Trainer" oder "Gruppe".
</div>

<div id="tv-widget"></div>

<script>
// ============================================================
// 1) DATEN: Metadaten und Transkript
// ============================================================
var META = [
  ['Kind', '14 Jahre, Volleyball'],
  ['Datum', '29.07.2026, 11:20'],
  ['Dauer', '23:05 Minuten'],
  ['Form', 'Nicht-standardisiertes Leitfadeninterview']
];
var FRAGE = 'Welche Bedingungen und Handlungen erleben Kinder im Training als motivationsfördernd?';

// HIER das komplette Transkript einfügen (ersetzt den Beispieltext).
// Format: Abschnittsüberschriften in eckigen Klammern, die mit
// Einstiegsphase, Themenblock oder Ausklang beginnen.
// Sprecherzeilen mit I: oder K:. Andere Zeilen in eckigen Klammern
// werden als Regieanweisung dargestellt.
var RAW = `
[Einstiegsphase, Warm-up]

I: Dann heiße ich dich hiermit nochmal ganz offiziell herzlich Willkommen. Vielen Dank, dass du dir die Zeit genommen hast, heute mit mir zu sprechen! Ich würde ja heute gerne etwas mehr über dein Volleyball-Training hier im <Vereinsname> erfahren. Magst du mir zuerst aber mal erzählen, wie du überhaupt zum Volleyball gekommen bist?
K: Mhm. Also, meine Schwester hat das schon gespielt ähm (--) und dann bin ich einfach mal mitgegangen zum Training, und dann hat’s mir gefallen und ich bin geblieben.
I: Ah, so ist das. Und wie lange spielst du schon Volleyball?
K: Seit zwei Jahren ungefähr.
I: Das ist ja schon eine lange Zeit. Was gefällt dir denn so daran?
K: Am meisten mag ich’s, wenn wir richtige Spiele gegeneinander machen. Das äh (.) ist immer cool.
I: Ja, das ist echt cool. Spielst du denn auch manchmal mit deiner Schwester zusammen?
K: Ähm (--) nee, nicht wirklich. Also (--) ich meine, hier im Training nicht, weil sie ist ja in einer anderen Gruppe. Aber sonst spielen wir oft im Garten bei uns oder auch ähm (.) so im Urlaub am Strand auch. Hier beim richtigen Training macht es mir aber mehr Spaß, weil wir dann ja auch richtige Spiele machen können und nicht nur so hin und her wie zu zweit.
I: Mhm, verstehe. Dann lass uns doch gerne mal genauer über dein Training im Verein sprechen, ja?
K: Okay.
I: Mich würde erstmal interessieren, wie so ein ganz normales Training bei euch abläuft. So von Anfang bis Ende.
K: Mh (--) also wir machen immer erst Aufwärmen mit so Laufen und Dehnen und so. Und dann zeigt uns der Trainer meistens irgendeine neue Übung oder wir machen halt Übungen, die wir schon kennen. Dann am Ende äh (.) spielen wir meistens noch so richtig gegeneinander.

[Themenblock 1: Autonomie]

I: Ah okay. Also der Trainer zeigt euch Sachen? Ich kann mir das nicht ganz so gut vorstellen, wie das genau abläuft. Kannst du mir das vielleicht nochmal genauer erklären?
K: Also meistens stehen wir nach dem Aufwärmen alle so in einem Kreis halt. Und ähm (.) der Trainer macht dann eine Ansage, welche Übung wir machen. Wenn wir die noch gar nicht kennen, dann macht er das einmal vor, wie das geht. Und dann machen wir das so nach, wie er das gemacht hat.
I: Und wer entscheidet eigentlich, was ihr im Training macht? Dürft ihr euch auch mal was aussuchen?
K: Meistens sagt der Trainer, was wir machen. Aber am Ende dürfen wir uns manchmal ein Spiel wünschen, und dann stimmen wir ab. Ich wünsch’ mir immer Zwei gegen Zwei, aber meistens gewinnt was anderes ((lacht)). Das ist schon deprimierend.
I: ((lacht)) Ach wie schade. Und wie findest du das, dass der Trainer meistens bestimmt, was gemacht wird?
K: Eigentlich okay. Aber manchmal würde ich schon gern mehr mitentscheiden. Letztens wollte ich lieber erstmal Baggern üben, aber dann hieß es einfach: ‚Wir machen jetzt Aufschlag.‘ Da kann man dann nichts machen, schon doof.
I: Gab es denn schon mal Situationen, wo du dir etwas aussuchen durftest?
K: Ja, bei manchen Übungen sagt der Trainer schon, dass wir uns da eine Variante aussuchen können. 
I: Fällt dir da ein Beispiel zu ein? 
K: Mh (--) weiß jetzt nicht genau. Also manchmal dürfen wir uns halt zum Beispiel aussuchen, ob wir lieber Pritschen oder Baggern. Oder (--) wenn wir eine Übung jetzt zu viert, fünft machen dann müssen wir ja meistens rotieren, die Rollen mal tauschen. Da dürfen wir auch ganz oft selber entscheiden, wann wir da wechseln. Genau (.) und manchmal sagt der Trainer dann schon so: „Nach fünf-mal wird gewechselt“, aber ehrlich gesagt (.) machen wir das dann oft einfach auch so wie wir wollen, wenn er gerade mal nicht aufpasst ((lacht)).
I: Ah, verstehe ((lacht)). Ihr entscheidet das also lieber selber? 
K: Genau, ja. Wenn wir da so die Wahl haben, so zwischen Pritschen und Baggern zum Beispiel auch, ähm (.) dann ist das alles ein bisschen entspannter. Ich kann dann halt das machen, was mir am meisten Spaß macht, also Pritsche ich dann oft. Manchmal habe ich aber auch mehr Lust auf Baggern, weil ich das noch üben will. 
I: Mhm, okay. Und gibt es denn auch Übungen im Training, auf die du eher keine Lust hast?
K: Ja, ähm (--) also manchmal hab’ ich nicht so viel Lust auf so Technikübungen.
I: Aha, okay. Magst du mir erzählen, wann dir das besonders so geht?
K: Mh (--) also wenn wir zum Beispiel Pritschen gegen die Wand machen sollen und der Trainer nur sagt: „Das machen wir jetzt zehn Minuten.“ Und man weiß gar nicht richtig, wofür das gut ist. Dann mach’ ich das halt, aber so richtig Lust hab’ ich dann nicht, weil ist ja auch langweilig irgendwann.
I: Und gibt es auch Situationen, in denen der Trainer erklärt, wofür etwas gut ist?
K: Ja, letztens, da hat er erklärt, warum wir beim Aufschlag die Füße so hinstellen müssen, wegen dem Gleichgewicht und so. Das hab’ ich dann gerne gemacht, weil ich verstanden habe, warum und es dann auch echt besser gemacht habe.

[Themenblock 2: Kompetenzerleben]

I: Okay. Du hast eben schon ein bisschen davon erzählt, dass ihr verschiedene Übungen macht. Magst du mir einmal genauer erzählen, was ihr da im Training so übt?
K: Ja, also wir machen ganz viel Aufschlagen und Baggern und Pritschen halt. Und manchmal halt auch so Spiele oder ähm (.) Aufgaben, wo man dann quasi alles zusammen braucht.
I: Mhm, okay. Und was davon machst du am liebsten?
K: Ich glaube, ähm (--), also Baggern üben finde ich schon cool. Schon komisch eigentlich (--) weil, äh, ich bin ja gar nicht so gut da drin.
I: Mhm. Gibt es denn andere Übungen, bei denen du denkst: Das kann ich richtig gut?
K: Mh (.) beim Aufschlag glaub’ ich bin ich richtig gut, weil ich den schon oft geübt habe. Mit meinem Papa im Garten auch. Und ähm (.) also Baggern klappt schon auch immer besser, seit der Trainer mir das mit den Armen gezeigt hat.
I: Habe ich das jetzt richtig verstanden, dass du beim Aufschlagen schon sehr gut bist, aber am liebsten magst du es, wenn ihr Baggern übt?
K: Ja, genau. Das ist irgendwie schon so. Ich ähm (--) weiß auch gar nicht wieso. Also natürlich übe ich auch super gerne Aufschlagen, weil äh (.) ich das ja gut kann. Und (--) und Aufschlagen kann halt schon auch schnell mal langweilig sein, ehrlich gesagt. Beim Baggern muss ich mich aber immer so richtig konzentrieren und tausend Dinge gleichzeitig beachten. Ähm (--) das ist voll anstrengend, aber ich mag das Gefühl danach, wenn man die Übung gemacht hat und dann vielleicht halt auch was gelernt hat und besser geworden ist.
I: Ah, ich verstehe! Das ist ja interessant. Wie lange macht ihr so eine Übung denn eigentlich so?
K: Mh (---) weiß nicht, ist unterschiedlich. Wenn wir Technik machen (.) so fünf bis zehn Minuten vielleicht.
I: Mhm. Geht dir das manchmal zu schnell oder zu langsam?
K: Mh (--) manchmal ist es schon zu schnell. Äh, zum Beispiel (.) wenn wir so Reihen-Übungen machen und man direkt wieder dran ist.
I: Kannst du mir das erklären? Ich weiß gar nicht, wie so eine Übung aussieht.
K: Na ja, also wir stehen dann alle in einer Reihe an der Seite und einer nach dem anderen rennt nach vorne, baggert den Ball und stellt sich hinten wieder an. Aber ähm (--) weil die Schlange so kurz ist, ist man sofort wieder dran und hat gar keine Zeit zum Durchatmen! Da kommt man total aus der Puste und (.) und ich schaff’s dann gar nicht mehr, die Arme richtig durchzustrecken, wie das halt richtig ist.
I: Aha, okay. Machen dir diese Übungen dann Spaß?
K: Naja (--) mh. Wenn das so schnell geht alles und ich nicht mitkomme, dann nervt das schon. Also ich fühle mich dann einfach schlecht, weil ich es nicht hinkriege, obwohl ich mich anstrenge. Und es stresst halt auch, wenn man so hektisch hin- und her rennen muss (--), also find’ ich.
I: Mhm, verstehe. Und wenn ihr die Übungen macht, was macht dein Trainer dann in dieser Zeit?
K: Der guckt uns immer genau zu und geht in der Halle rum. Wenn wir was falsch machen oder ähm (--) halt nicht so gut, dann hilft er uns.
I: Kommt er dann manchmal auch zu dir und hilft dir?
K: Ja, genau. Letzte Woche ähm (--) hat er mir sogar extra gezeigt, wie (.) also wie ich besser aufschlagen kann. Und er äh (.) hat sich dann so richtig Zeit dafür genommen, obwohl die anderen alle schon fertig waren.
I: Habe ich das richtig verstanden, dass es dir wichtig war, dass der Trainer dir extra Zeit gegeben hat?
K: Ja, schon, weil er mir dann genau gezeigt hat, was ich falsch mache. Danach habe ich die Übung halt auch echt besser gemacht so. Also mein Aufschlag hat sich so richtig dadurch verbessert, glaube ich. Das war so ein richtig cooles AHA-Erlebnis!
I: Hat er dich dabei auch mal gelobt?
K: Ja, er hat dann so ‚Genau so!‘ gesagt und den Daumen hochgehalten.
I: Das freut mich! Und gibt der Trainer auch mal Rückmeldungen? Also, dass er sagt, wie’s gelaufen ist?
K: Ja, schon. Meistens so ähm (.) kurz nach der Übung dann. Oder manchmal auch erst später.
I: Was meinst du mit später?
K: Ähm (---), naja wenn wir die Übung halt fertig haben. Da sammeln wir uns ja dann wieder im Kreis und äh (.) er sagt dann so allen zusammen, was gut war und was schlecht noch.
I: Achso, verstehe. Was findest du denn besser? Wenn er das so danach sagt oder schon während ihr die Übung macht?
K: Dabei.
I: Wieso?
K: Mh (--), weil ich das dann direkt besser machen kann, glaube ich.
I: Ah, verstehe! Erzähl mir doch mal von einem Moment im Training, auf den du richtig stolz warst.
K: Also letzte Woche ähm (.) da, also da hatten wir ein Turnier (.) und bei dem habe ich ein Ball gerettet so, der eigentlich schon viel zu weit weg war so. Da war ich richtig stolz auf mich, weil ich echt nicht gedacht hätte, dass ich den noch kriege.
I: Das klingt toll! 

[Themenblock 3: Soziale Eingebundenheit]

I: Ich würde sehr gerne noch etwas mehr über eure Gruppe erfahren. Stell dir mal vor, ein neues Kind würde zu euch ins Team kommen. Was würdest du ihm oder ihr über eure Gruppe erzählen?
K: Dass es einfach das Beste ist, mit allen zusammen zu spielen!
I: Aha, wieso ist das das Beste?
K: Mhm (--) naja. Wir sind halt eine coole Gruppe. Also ich mag die meisten richtig gerne und wir machen auch manchmal sogar so auch was zusammen in der Freizeit. Das Training macht mit denen gleich zehn Mal mehr Spaß!
I: Das ist ja schön. Seid ihr beim Training denn immer eine feste Gruppe, also immer die gleichen Leute?
K: Ja, genau. Manchmal aber (--) ähm teilen wir uns die Halle ja, aber auch mit so anderen Gruppen aus unserem Verein. Die sind dann meistens älter als wir. Und am Ende spielen wir dann auch mal mit denen zusammen.
I: Ah, okay. Und wie findest du das so?
K: Ehrlich gesagt (--), weiß nicht so recht. Am Anfang war das schon einschüchternd, weil die sich alle schon länger kennen und ich da nicht so richtig dazugehört habe. Aber letztens, da haben wir so ein kleines Turnier gespielt mit denen beim Training. DAS hat richtig Spaß gemacht.
I: Oh, wie cool. Wieso hat das so Spaß gemacht?
K: Wir haben da Teams gemischt mit den Älteren. Da habe ich dann mit ein paar aus meiner Mannschaft gespielt und auch mit ein paar Älteren. Die haben mich richtig mit einbezogen und mir die Bälle zugespielt, das war irgendwie schön.
I: Mhm. Du hast vorhin schon von dem Turnier erzählt, bei dem du den Ball gerettet hast. Wie haben die anderen aus deiner Mannschaft da reagiert?
K: Die ganze Mannschaft hat danach total gejubelt, das war richtig cool!
I: Wie war das für dich, als die anderen so gejubelt haben?
K: MEGA gut, also da fühlt man sich schon irgendwie wichtig (.) so für’s Team auch. Ich wollte direkt noch viel besser spielen!
I: Ja, sehr cool. Und wie ist es sonst so mit den anderen im Team, also aus deiner Mannschaft; helft ihr euch da gegenseitig?
K: Ja klar. Also wenn zum Beispiel, ähm (--) jemand was nicht so gut kann, zeigen die anderen das manchmal auch. Ich habe letztens da ’ner anderen meinen kleinen Trick für’s Baggern gezeigt. Hat danach auch besser geklappt!
I: Und wenn dir im Spiel mal ein Fehler passiert, wie reagieren die anderen dann?
K: Die sagen dann oft so ‚Nicht schlimm, nächstes Mal!‘, das hilft eigentlich auch und man fühlt sich viel besser danach. 
I: Mhm, okay. Und wie läuft das, wenn ihr zu zweit oder in Teams übt? Wer ist da mit wem?
K: Meistens suche ich mir <Name> aus, weil wir uns schon lange kennen und gut verstehen. Zu zweit macht das auch mehr Spaß als alleine, weil man sich gegenseitig helfen kann.
I: Mhm, verstehe. Und wie ist die Stimmung bei euch in der Gruppe?
K: Ja also (--) es ist halt schon alles eher so lustig und locker bei uns. Wäre auch voll blöd, wenn es so nur ernst wäre. Wir lachen ganz viel zusammen, auch mit dem Trainer. Der macht dann manchmal auch so Späße. Und wenn ich mal ’nen Ball verhaue, so richtig weit weg, dann äh (.) lache ich da ja auch drüber, und die anderen lachen mit, aber nicht gemein.
I: Das ist wirklich lustig. Und wie findest du denn eigentlich deinen Trainer so?
K: Er ist gut.
I: Fällt dir eine konkrete Situation ein, in der du das gemerkt hast?
K: Mh (---) ja. Also letztens hatte ich ein richtig schlechtes Spiel und war ziemlich niedergeschlagen. Da hat er mich nach dem Spiel kurz beiseitegenommen und gefragt, ob alles okay ist. Das war schon nett von ihm.

[Ausklang & Abschluss]

I: Ah okay, verstehe. Gut (--) danke, dass du mir so viele Sachen über dein Training erzählen konntest. Ich kann mir das jetzt schon viel besser vorstellen. Ich wollte dich noch eine letzte Sache fragen, wenn das okay ist?
K: Mhm.
I: Stell dir mal vor, du dürftest für einen Tag mal das Training selber zusammenstellen. Eins, in dem du dich so richtig gut und stark fühlst. Wie würde das aussehen?
K: Oh (.) mh. Also (--) auf jeden Fall würden wir ganz viel Aufschlag machen, weil ich da ja gut bin und das Spaß macht. Aber auch nicht nur! Auch so (.) Sachen, die ich noch nicht so kann, aber nicht zu schwer. Also so, dass man’s schafft, wenn man sich ein bisschen anstrengt. Und der Trainer würde zwischendurch immer mal kurz zu einem hinkommen und was sagen, so wie: „Das war schon gut“ oder so und dann zeigen, was man noch besser machen kann. Und ähm (.) wir würden ganz am Anfang schon ein Spiel machen, bei dem wir die Teams aber selber bestimmen können. Und, dass man auch mal selber entscheiden darf, was man üben will. Und wenn wir dann spielen, dass die anderen halt auch so mitjubeln, wenn was klappt, so wie beim Turnier. Das ist schon richtig nice, wenn man merkt, dass die sich mitfreuen. Das wär’ dann so (--) ja, das wär’ mein perfektes Training, wo ich richtig Bock darauf hätte!
I: Mhm, das klingt richtig gut. Du hast gesagt, du würdest merken, dass du etwas schaffst, wenn du dich ein bisschen anstrengst. Wie fühlt sich das für dich an?
K: So (.) stolz, irgendwie. Und auch so, ich kann das jetzt. Dann will man gleich noch mehr machen.
I: Danke dir, das war richtig schön zu hören. Gibt’s sonst noch was, das du mir erzählen möchtest?
K: Nee, eigentlich nicht. Doch (.) vielleicht noch, dass das Training eigentlich echt gut ist so, ich geh da immer gern hin.
I: Das freut mich. Dann danke ich dir ganz herzlich fürs Mitmachen <Name>.
`;

// ============================================================
// 2) AB HIER: Programmlogik, normalerweise nichts ändern
// ============================================================
var BLOCKS = [];
var cur = null;
var nr = 0;
var sel = -1;
var onlyKid = false;
var showNr = true;
var q = '';
// bewusst neutrale Farben: Blau, Orange und Grün bleiben den Codes vorbehalten
var TINTS = ['#e4e4e4', '#d8dcf0', '#e6d8f0', '#d8ecec', '#e4e4e4'];

function newBlock(title){
  cur = {title: title, items: []};
  BLOCKS.push(cur);
}
function parse(){
  var lines = RAW.split('\n');
  for(var i = 0; i < lines.length; i++){
    var l = lines[i].trim();
    if(!l) continue;
    var m = l.match(/^\[(Einstiegsphase|Themenblock|Ausklang)[^\]]*\]$/);
    if(m){ continue; } // Themenblock-Überschriften werden ignoriert
    if(!cur) newBlock('Beginn');
    var n = l.match(/^(S1|S2|I|K)\s*:\s*(.*)$/); // GEÄNDERT: erkennt S1/S2 und I/K
    if(n){
      nr++;
      cur.items.push({typ: 'turn', s: (n[1] === 'S2' || n[1] === 'K') ? 'K' : 'I', text: n[2], nr: nr}); // GEÄNDERT
    } else if(l.charAt(0) === '[' && l.charAt(l.length - 1) === ']'){
      cur.items.push({typ: 'note', text: l.slice(1, -1)});
    } else if(cur.items.length){
      var last = cur.items[cur.items.length - 1];
      if(last.typ === 'turn'){ last.text += ' ' + l; }
    }
  }
}
function esc(t){
  return String(t).split('&').join('&amp;').split('<').join('&lt;').split('>').join('&gt;');
}
function hl(text, query){
  if(!query) return esc(text);
  var low = text.toLowerCase();
  var ql = query.toLowerCase();
  var out = '';
  var i = 0;
  var j = low.indexOf(ql, i);
  while(j > -1){
    out += esc(text.slice(i, j)) + '<mark>' + esc(text.slice(j, j + query.length)) + '</mark>';
    i = j + query.length;
    j = low.indexOf(ql, i);
  }
  return out + esc(text.slice(i));
}
function shortTitle(t){
  var m = t.match(/^Themenblock\s*(\d+)\s*:\s*(.*)$/);
  if(m) return m[1] + ' · ' + m[2];
  if(t.indexOf('Einstieg') === 0) return 'Einstieg';
  return t;
}
function turnCount(b){
  var c = 0;
  for(var i = 0; i < b.items.length; i++){ if(b.items[i].typ === 'turn') c++; }
  return c;
}
function addCss(){
  if(document.getElementById('tv-css')) return;
  var s = document.createElement('style');
  s.id = 'tv-css';
  s.textContent =
    '.tv-card{background:#fafafa;color:#222;border:1px solid #ccc;border-radius:8px;padding:14px;margin:12px 0;line-height:1.55}' +
    '.tv-meta{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px}' +
    '.tv-meta div{background:#fff;border:1px solid #ddd;border-radius:6px;padding:6px 10px;font-size:0.9em}' +
    '.tv-meta span{display:block;font-size:0.75em;color:#777;text-transform:uppercase}' +
    '.tv-frage{font-size:0.9em;margin-bottom:12px;padding:8px 10px;border-left:4px solid #888;background:#f0f0f0}' +
    '.tv-bar{display:flex;flex-wrap:wrap;gap:4px}' +
    '.tv-seg{cursor:pointer;border-radius:6px;padding:6px 8px;font-size:0.85em;border:2px solid transparent;min-width:0}' +
    '.tv-seg b{display:block}' +
    '.tv-seg span{font-size:0.8em;color:#555}' +
    '.tv-seg.active{border-color:#333}' +
    '.tv-all{margin:8px 0;color:#222;border:1px solid #888;border-radius:6px;padding:4px 10px;cursor:pointer;background:#e8e8e8}' +
    '.tv-all.active{font-weight:bold;box-shadow:0 0 0 2px #333}' +
    '.tv-tools{display:flex;flex-wrap:wrap;gap:12px;align-items:center;margin:8px 0 12px 0;font-size:0.9em}' +
    '.tv-tools input[type=search]{padding:4px 8px;border:1px solid #aaa;border-radius:6px;color:#222;background:#fff}' +
    '.tv-bh{font-weight:bold;margin:16px 0 4px 0;padding:4px 8px;background:#e4e4e4;border-radius:4px}' +
    '.tv-row{display:flex;gap:8px;margin:6px 0}' +
    '.tv-nr{flex:0 0 2.2em;text-align:right;color:#888;font-size:0.8em;padding-top:8px}' +
    '.tv-wrap{flex:1;display:flex}' +
    '.tv-row.kid .tv-wrap{justify-content:flex-end}' +
    '.tv-bub{max-width:88%;padding:8px 12px;border-radius:12px}' +
    '.tv-row.int .tv-bub{background:#e9e9ee}' +
    '.tv-row.kid .tv-bub{background:#fff;border:1px solid #bbb}' +
    '.tv-who{font-size:0.7em;font-weight:bold;color:#666;margin-bottom:2px}' +
    '.tv-note{margin:8px 0;padding:6px 10px;font-size:0.85em;font-style:italic;color:#555;background:#f3f3f3;border-radius:6px;text-align:center}' +
    '.tv-card mark{background:#ffe066;color:#222}';
  document.head.appendChild(s);
}
function head(){
  var h = '<div class="tv-meta">';
  for(var i = 0; i < META.length; i++){
    h += '<div><span>' + esc(META[i][0]) + '</span>' + esc(META[i][1]) + '</div>';
  }
  h += '</div>';
  h += '<div class="tv-frage"><b>Forschungsfrage:</b> ' + esc(FRAGE) + '</div>';
  h += '<div class="tv-tools">' +
       '<label><input type="checkbox" data-opt="nr" checked> Zeilennummern</label>' +
       '<input type="search" id="tv-q" placeholder="Im Transkript suchen ...">' +
       '</div>';
  h += '<div id="tv-list"></div>';
  return h;
}
function nav(){
  var el = document.getElementById('tv-nav');
  if(!el) return;
  var h = '<div class="tv-bar">';
  for(var b = 0; b < BLOCKS.length; b++){
    var n = turnCount(BLOCKS[b]);
    h += '<div class="tv-seg' + (sel === b ? ' active' : '') + '" data-sel="' + b +
         '" style="flex:' + Math.max(n, 4) + ' 1 90px;background:' + TINTS[b % TINTS.length] + '">' +
         '<b>' + esc(shortTitle(BLOCKS[b].title)) + '</b><span>' + n + ' Beiträge</span></div>';
  }
  h += '</div>';
  h += '<button type="button" class="tv-all' + (sel === -1 ? ' active' : '') + '" data-sel="-1">Gesamtes Interview anzeigen</button>';
  el.innerHTML = h;
}
function list(){
  var el = document.getElementById('tv-list');
  if(!el) return;
  var ql = q.toLowerCase();
  var out = '';
  for(var b = 0; b < BLOCKS.length; b++){
    if(sel !== -1 && sel !== b) continue;
    var rows = '';
    var items = BLOCKS[b].items;
    for(var k = 0; k < items.length; k++){
      var it = items[k];
      if(it.typ === 'note'){
        if(!q){ rows += '<div class="tv-note">' + esc(it.text) + '</div>'; }
        continue;
      }
      if(onlyKid && it.s === 'I') continue; // GEÄNDERT
      if(q && it.text.toLowerCase().indexOf(ql) < 0) continue;
      var kid = (it.s === 'K'); // GEÄNDERT
      rows += '<div class="tv-row ' + (kid ? 'kid' : 'int') + '">' +
              (showNr ? '<span class="tv-nr">' + it.nr + '</span>' : '') +
              '<div class="tv-wrap"><div class="tv-bub"><div class="tv-who">' +
              (kid ? 'K · Kind' : 'I · Interviewerin') + '</div>' + hl(it.text, q) + '</div></div></div>'; // GEÄNDERT
    }
    if(rows){ out += rows; }
  }
  el.innerHTML = out || '<p>Keine Treffer.</p>';
}
function onClick(e){
  var el = e.target.closest('[data-sel]');
  if(!el) return;
  sel = parseInt(el.getAttribute('data-sel'), 10);
  nav();
  list();
}
function onChange(e){
  var o = e.target.getAttribute('data-opt');
  if(o === 'nr'){ showNr = e.target.checked; }
  if(o === 'kid'){ onlyKid = e.target.checked; }
  list();
}
function onInput(e){
  if(e.target.id === 'tv-q'){
    q = e.target.value.trim();
    list();
  }
}
function init(tries){
  var root = document.getElementById('tv-widget');
  if(!root){
    if(tries > 0){ setTimeout(function(){ init(tries - 1); }, 250); }
    return;
  }
  if(root.getAttribute('data-ready')) return;
  root.setAttribute('data-ready', '1');
  parse();
  addCss();
  root.innerHTML = '<div class="tv-card">' + head() + '</div>';
  nav();
  list();
  root.addEventListener('click', onClick);
  root.addEventListener('change', onChange);
  root.addEventListener('input', onInput);
}
init(40);
</script>

<details> <summary>⚙️ **Beispielmemo**</summary> 

<div style="background: #e6f1ff; border-left: 4px solid #0b9ff5; padding: 12px; border-radius: 4px; margin: 15px 0;">**Beim Lesen des Folgenden Textausschnitts**</div>
<div style="border:1px dashed #4e66bd;border-radius:8px;padding:8px 14px;margin:8px 0;"><p style="margin:2px 0;"><small>Z. 17</small> <i>I: Und wie findest du das, dass der Trainer meistens bestimmt, was gemacht wird?</i></p> <p style="margin:2px 0;"><small>Z. 18</small> K: Eigentlich okay. Aber manchmal würde ich schon gern mehr mitentscheiden. Letztens wollte ich lieber erstmal Baggern üben, aber dann hieß es einfach: ‚Wir machen jetzt Aufschlag.‘ Da kann man dann nichts machen, schon doof.</p></div>
<div style="background: #e6f1ff; border-left: 4px solid #0b9ff5; padding: 12px; border-radius: 4px; margin: 15px 0;">➔ **sind dir erste Interpretationsideen in den Kopf gekommen. Um diese nicht zu vergessen, hast du folgende Memo erstellt:**</div>
<div style="border:1px dashed #4e66bd;border-radius:8px;padding:8px 14px;margin:8px 0;">**Auffälligkeit:** Das Kind relativiert zuerst („Eigentlich okay“) und äußert den Wunsch erst danach, abgeschwächt („schon gern“). „Da kann man dann nichts machen“ klingt resigniert. Die Anweisung des Trainers wird wörtlich zitiert, die Situation scheint sich eingeprägt zu haben.
<p>**Gedanke:** Das Kind formuliert den Wunsch nach Mitsprache nur vorsichtig, möglicherweise aus Rücksicht auf den Trainer oder weil die Frage der Interviewerin ein wenig nahelegt, dass sich das Kind etwas anderes wünschen könnte. Vorsicht bei der Interpretation. Kontrast zu Z. 19–24: Dort werden Wahlmöglichkeiten positiv erwähnt („dann ist das alles ein bisschen entspannter“).</p>
<p>**Vorläufige Idee:** Entscheidungsfreiheit wird im Material von zwei Seiten sichtbar, über vorhandene Wahl und über fehlenden Einfluss. Später prüfen, ob beides zusammengehört.</p></div> 
<div style="background: #e6f1ff; border-left: 4px solid #0b9ff5; padding: 12px; border-radius: 4px; margin: 15px 0;">**⚙️ MAXQDA**</div>
<div style="border:2px dashed #4e66bd;border-radius:12px;padding:24px;text-align:center;margin:8px 0;"><img src="https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/img/ErsteMemo.gif"></div>

</details>

---

### Schritt 2: Entwickeln thematischer Hauptkategorien

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Nach der ersten initiierten Textarbeit erfolgt der zweite Schritt: die Entwicklung thematischer Hauptkategorien.
</div>

<div style="display:flex;flex-wrap:wrap;gap:12px;align-items:stretch;margin:12px 0;">
<div style="flex:1 1 260px;border:2px solid #4e66bd;border-radius:12px;padding:12px 18px;">
<p style="margin:0 0 6px 0;"><b>📌 Was sind Hauptkategorien?</b></p>
<p style="margin:0;">Die thematischen Oberkategorien, mit denen wir das Material ordnen. Sie bilden das Grundgerüst, an dem entlang codiert wird.</p>
</div>
<div style="flex:1 1 260px;border:2px solid #4e66bd;border-radius:12px;padding:12px 18px;">
<p style="margin:0 0 6px 0;"><b>🧭 Woher kommen sie?</b></p>
<p style="margin:0;">Ein Teil der Hauptkategorien wird <b>deduktiv</b> (theoriegeleitet) direkt aus dem theoretischen Hintergrund abgeleitet.</p>
<div style="display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-top:10px;">
<span style="background:#4e66bd;color:#fff;border-radius:10px;padding:2px 12px;">Theorie</span>
<span style="color:#4e66bd;font-size:1.3em;">➜</span>
<span style="background:#4e66bd;color:#fff;border-radius:10px;padding:2px 12px;">deduktive Hauptkategorien</span>
</div>
</div>
</div>
<div style="height: 15px;"></div>

> [!TIP] **Aktivität** 
> ...

> [!NOTE] **Handeln im Text** 
> ...

(hier noch Inhalte der Pilotierung einfügen)

- **Probelauf (Pilotierung):** Dieses **deduktive** Kategoriensystems wird zunächst an ca. 10–25 % des Datenmaterials getestet. Hierbei wird auf folgende **Güte und Qualitätkriterien für Hauptkategorien** geachtet:
> * **Forschungsfragenbezug:** Enge Anbindung an das wissenschaftliche Erkenntnisinteresse.
> * **Erschöpfung:** Für jeden bedeutsamen Aspekt im Text existiert eine Kategorie.
> * **Trennschärfe:** Eindeutige Abgrenzbarkeit zwischen den einzelnen Kategorien.
> * **Innere Kohärenz (Gestalt):** Kategorien bilden ein schlüssiges Gesamtbild.
> * **Verständlichkeit:** Klare Benennungen für Forschende und Leser:innen.

Erfüllt das Codieren im Probelauf die Gütekriterien, so können die Hauptkategorien als gesetzt gewertet werden.
Erfüllt das Codieren im Probelauf die Gütekriterien *nicht*, so kann dies beispielsweise bei unzureichender Erschöpfung ein Zeichen für eine induktive Hauptkategorie sein, die in den Daten steckt. 

<!-- class="animate__animated animate__fadeInUp" -->
> **Kurz gesagt:** 
> In Schritt 2 werden die **deduktiven Hauptkategorien** an einem **Teil der Daten** geprüft. In diesem Schritt kann sich bereits zeigen, dass *deduktive* Hauptkategorien vielleicht *nicht* in den Daten stecken oder *weitere* *induktive* Hauptkategorien in den Daten stecken.

#### Anwendungsbeispiel

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Um nun deduktive Hauptkategorien für unsere Forschungsfrage abzuleiten, greifen wir auf die Selbstbestimmungstheorie nach Deci und Ryan (1993) zurück. Unter den verschiedenen Motivationstheorien im Sport passt sie besonders gut zu unserem Erkenntnisinteresse, weil sie Motivation direkt über die Erfüllung grundlegender Bedürfnisse sowie die konkreten Handlungen und Rahmenbedingungen im Trainingsumfeld erklärt.
</div>
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #e0a526; background: rgba(224,165,38,0.14); border-radius: 8px; padding: 0.7rem 1.2rem;">
**⚠️ Hinweis zum theoretischen Rahmen:** Unsere Beispielforschung dient der Veranschaulichung. Wir beziehen uns im Folgenden auf die Grundbedürfnisse der Selbstbestimmung (Deci & Ryan, 1993). Diese ist wiederum nur eine von vielen Theorien zu Motivation im Sport. In einer realen Forschung wäre der theoretische Rahmen deutlich ausführlicher dargelegt und würde verschiedene Theorien und Studien einbeziehen sowie eine entlang der Forschungsfrage geleitete Begründung für die Auswahl dieser Theorie beinhalten.
</div>
<div style="height: 15px;"></div>

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #4e66bd; border-radius: 12px; padding: 0.4rem 1rem;">**Unser theoretischer Hintergrund: die Selbstbestimmungstheorie von Deci und Ryan (1993)** 
<p style="opacity:0.7;font-size:0.85em;">Forschungsfrage: Welche Bedingungen und Handlungen erleben Kinder im Training als motivationsfördernd?</p>
</span>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
<p style="margin:0 0 4px 0;">**Kerngedanke der Selbstbestimmungstheorie**</p>
<p style="margin:0;"><i>Die Befriedigung der Grundbedürfnisse **Autonomieerleben**, **Kompetenzerleben** und **Erleben sozialer Eingebundenheit** fördert die intrinsische Motivation.</i> <span style="opacity:0.7;font-size:0.85em;">(Deci & Ryan, 1993)</span></p>
Die drei Grundbedürnisse sind (Deci & Ryan, 1993, S. 229): 
</div>

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:12px 0;">
<div style="flex:1 1 200px;background:#a6cee3;color:#222;border-radius:12px;padding:12px 16px;">
<p style="margin:0 0 6px 0;"><b>Autonomieerleben</b></p>
<p style="margin:0;font-size:0.9em;">„sich persönlich autonom und initiativ zu erfahren“</p>
</div>
<div style="flex:1 1 200px;background:#fdbf6f;color:#222;border-radius:12px;padding:12px 16px;">
<p style="margin:0 0 6px 0;"><b>Kompetenzerleben</b></p>
<p style="margin:0;font-size:0.9em;">„in [einem] Milieu effektiv zu wirken (zu funktionieren)“</p>
</div>
<div style="flex:1 1 200px;background:#b2df8a;color:#222;border-radius:12px;padding:12px 16px;">
<p style="margin:0 0 6px 0;"><b>Erleben sozialer Eingebundenheit</b></p>
<p style="margin:0;font-size:0.9em;">„sich mit anderen Personen in einem sozialen Milieu verbunden zu fühlen“</p>
</div>
</div>

➜ **Diese drei Grundbedürfnisse dienen uns nun als deduktive Hauptkategorien, anhand derer wir unsere Codierung starten.**
<div style="height: 15px;"></div>

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #4e66bd; border-radius: 12px; padding: 0.4rem 1rem;">**Der Codierleitfaden**</span>

<div style="border-left: 6px solid #11b11fff; background: #f2f6fb; border-radius: 0 12px 12px 0; padding: 1rem 1.4rem; margin: 1rem 0;">
>Aus der Theorie und dem Interviewleitfaden konnten **drei deduktive Hauptkategorien** herausgestellt werden.<p>Bevor wir damit codieren können, brauchen wir allerdings noch:</p>

- Klare **Kategoriendefinitionen**, welche die inhaltlichen Zuordnungen einer Kategorie zu den Textstellen regeln.
- Klare **Codierregeln**, durch die eine genaue Abgrenzung zu anderen Kategorien gezogen wird.
<p> **➔ Dafür gibt es den Codierleitfaden!**</p>
</div>

<table style="width:100%;border-collapse:collapse;margin:12px 0;"> <tr> <th style="border:1px solid #4e66bd;padding:8px;text-align:left;width:18%;">Kategorie</th> <th style="border:1px solid #4e66bd;padding:8px;text-align:left;width:41%;">Definition</th> <th style="border:1px solid #4e66bd;padding:8px;text-align:left;width:41%;">Codierregel</th> </tr> <tr> <td style="border:1px solid #4e66bd;padding:8px;background:#a6cee3;color:#222;"><b>K1 Autonomieerleben</b></td> <td style="border:1px solid #4e66bd;padding:8px;">„sich persönlich autonom und initiativ zu erfahren“<br><i><div style="font-style: normal; font-size: 0.85em; opacity: 0.7; margin-left: 0.35rem;">(Deci & Ryan, 1993, S. 229)</div></i></td> <td style="border:1px solid #4e66bd;padding:8px;">Codiere alle Aussagen, in denen das Kind beschreibt, wer im Training über Inhalte und Abläufe entscheidet: ob es auswählen oder mitbestimmen darf und ob etwas frei gewählt oder vorgegeben wird.</td> </tr> <tr> <td style="border:1px solid #4e66bd;padding:8px;background:#fdbf6f;color:#222;"><b>K2 Kompetenzerleben</b></td> <td style="border:1px solid #4e66bd;padding:8px;">„in [einem] Milieu effektiv zu wirken (zu funktionieren)“<br><i><div style="font-style: normal; font-size: 0.85em; opacity: 0.7; margin-left: 0.35rem;">(Deci & Ryan, 1993, S. 229)</div></i></td> <td style="border:1px solid #4e66bd;padding:8px;">Codiere alle Aussagen, in denen das Kind beschreibt, wie gut es etwas kann oder schafft und was dabei hilft oder hindert: ob Anforderungen zu leicht, zu schwer oder passend sind, wie Rückmeldungen ausfallen (positiv wie negativ) und ob Erfolge und Fortschritte spürbar werden.</td> </tr> <tr> <td style="border:1px solid #4e66bd;padding:8px;background:#b2df8a;color:#222;"><b>K3 Erleben sozialer Eingebundenheit</b></td> <td style="border:1px solid #4e66bd;padding:8px;">„sich mit anderen Personen in einem sozialen Milieu verbunden zu fühlen“<br><i><div style="font-style: normal; font-size: 0.85em; opacity: 0.7; margin-left: 0.35rem;">(Deci & Ryan, 1993, S. 229)</div></i></td> <td style="border:1px solid #4e66bd;padding:8px;">Codiere alle Aussagen, in denen das Kind beschreibt, wie es zu anderen im Training steht (Team, Trainer): ob es dazugehört, wie die Stimmung ist, ob es Unterstützung und Anerkennung bekommt oder ausgegrenzt wird.</td> </tr> </table> 

<div style="border:2px solid #4e66bd;border-radius:12px;padding:0.6rem 1.3rem;margin:0.8rem 0;">**❗️ Allgemeine Regel:** Codiert werden positive wie negative Aussagen, also die Erfüllung und die Einschränkung des Bedürfnisses. </div>
<div style="height: 15px;"></div>

<details> <summary>⚙️ MAXQDA: Code-System-Memo</summary> 

<div style="background: #ebf4ff; border-left: 4px solid #0b9ff5; padding: 12px; border-radius: 4px; margin: 15px 0;">**Auch in MAXQDA kann man die Codierregeln abspeichern. Vor allem für die Zusammenarbeit im Team kann das sehr hilfreich sein. Mit Alt + Umschalten + M annst du die Codesystem-Memo öffnen und dort deinen Codierleitfaden hinterlegen!**
</div>
<div style="border:2px dashed #4e66bd;border-radius:12px;padding:24px;text-align:center;margin:8px 0;"><img src="img\Codesystem-Memo.png"></div>

</details> 
<div style="height: 15px;"></div>

### Schritt 3: Codieren des gesamten Materials mit Hauptkategorien

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Mit unseren gebildeten Hauptkategorien (inkl. unserem Kodierleitfaden) können wir nun an das Datenmaterial gehen und das gesamte Datenmaterial mit unseren Hauptkategorien aus Schritt 2 codieren.
</div>
<div style="height: 15px;"></div>

> [!TIP] **Aktivität**
> Das gesamte Datenmaterial Kodiereinheit für Kodiereinheit durchgearbeitet.**

> [!NOTE] **Im Datensatz**
> Relevante Stellen (Kodiereinheiten) den passenden Hauptkategorien zuordnen.<br>
> <span style="background:#a6cee3;color:#222;border-radius:10px;padding:2px 10px;font-size:0.85em;">Autonomieerleben</span><span style="background:#fdbf6f;color:#222;border-radius:10px;padding:2px 10px;font-size:0.85em;">Kompetenzerleben</span><span style="background:#b2df8a;color:#222;border-radius:10px;padding:2px 10px;font-size:0.85em;">Erleben sozialer Eingebundenheit</span>

<details><summary>⚙️ MAXQDA</summary> <div style="background: #ebf4ff; border-left: 4px solid #0b9ff5; padding: 12px; border-radius: 4px; margin: 15px 0;">**In MAXQDA kann eine Kodierung beispielsweise so aussehen:**
</div>
<div style="border:2px dashed #4e66bd;border-radius:12px;padding:24px;text-align:center;margin:8px 0;"><img src="https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/img/CodierungHK.png"></div>
<div style="background: #ebf4ff; border-left: 4px solid #0b9ff5; padding: 12px; border-radius: 4px; margin: 15px 0;">
<b>Pro-Tipp:</b> Textstelle im Dokument-Browser markieren und direkt per **Drag & Drop** auf die gewünschte Hauptkategorie im Code-System ziehen!
</div>
<div style="border:2px dashed #4e66bd;border-radius:12px;padding:24px;text-align:center;margin:8px 0;"><img src="https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/img/DragAndDrop.gif"></div> </details> 

#### Anwendungsbeispiel

>[!NOTE] **Aufgabe**
>Unten siehst du vier kurze Ausschnitte aus unserem Anwendungsbeispiel, die bereits in Sinneinheiten gegliedert sind. Markiere diese Sinneinheiten farbig und ordne sie damit einer deduktiven Hauptkategorie zu.

<div style="border: 2px solid #4e66bd; border-radius: 12px; padding: 0.8rem 1.3rem;">
<p style="font-size: 1.0em;">So geht's:</p>

1. Wähle oben einen Markierstift (Blau = K1, Orange = K2, Grün = K3).
2. Klicke auf eine Sinneinheit, um sie zu markieren. Erneutes Klicken entfernt die Markierung.
3. Eine Sinneinheit kann Frage und Antwort umfassen. Du codierst sie immer als Ganzes. Einheiten ohne Bezug zur Forschungsfrage bleiben unmarkiert.
4. Klicke auf **Auswerten**, um die Musterlösung zu sehen.
</div>

<div style="height: 15px;"></div>
<details>
<summary><b>👉 Unser Codierleitfaden</b></summary>

| Kategorie | Definition | Codierregel |
| ----------| --------------------------------------------|------------ |
| **K1 Autonomie** | Das Bedürfnis, das eigene Handeln selbst zu bestimmen und frei zu wählen, statt sich von außen gesteuert zu fühlen. | Codiere alle Aussagen, in denen das Kind beschreibt, wer im Training über Inhalte und Abläufe entscheidet: ob es auswählen oder mitbestimmen darf und ob etwas frei gewählt oder vorgegeben wird. |
| **K2 Kompetenzerleben** | Das Bedürfnis, sich als fähig und wirksam zu erleben, Anforderungen zu bewältigen und Fortschritte zu machen. | Codiere alle Aussagen, in denen das Kind beschreibt, wie gut es etwas kann oder schafft und was dabei hilft oder hindert: ob Anforderungen zu leicht, zu schwer oder passend sind, wie Rückmeldungen ausfallen (positiv wie negativ) und ob Erfolge und Fortschritte spürbar werden. |
| **K3 Soziale Eingebundenheit** | Das Bedürfnis, sich anderen zugehörig, angenommen und verbunden zu fühlen. | Codiere alle Aussagen, in denen das Kind beschreibt, wie es zu anderen im Training steht (Team, Trainer): ob es dazugehört, wie die Stimmung ist, ob es Unterstützung und Anerkennung bekommt oder ausgegrenzt wird. |
</details>

<div id="qd-widget"></div>

<script>
// ============================================================
// KATEGORIEN
// ============================================================
var KAT = {
  k1: {n: 'K1: Autonomie', kurz: 'K1', farbe: '#a6cee3', rand: '#1f78b4'},
  k2: {n: 'K2: Kompetenzerleben', kurz: 'K2', farbe: '#fdbf6f', rand: '#d9730d'},
  k3: {n: 'K3: Soziale Eingebundenheit', kurz: 'K3', farbe: '#b2df8a', rand: '#33a02c'}
};

// ============================================================
// DATEN
// Einheit = [Zeilen, Kategorie|null, Erklärung]
// ============================================================
var AUS = [
  {titel: 'Ausschnitt 1', units: [
    [[['S1', 'Gab es denn schon mal Situationen, wo du dir etwas aussuchen durftest?'],
      ['S2', 'Ja, bei manchen Übungen sagt der Trainer schon, dass wir uns da eine Variante aussuchen können.'],
      ['S1', 'Fällt dir da ein Beispiel zu ein?'],
      ['S2', 'Mh (--) weiß jetzt nicht genau. Also manchmal dürfen wir uns halt zum Beispiel aussuchen, ob wir lieber Pritschen oder Baggern. Oder (--) wenn wir eine Übung jetzt zu viert, fünft machen dann müssen wir ja meistens rotieren, die Rollen mal tauschen. Da dürfen wir auch ganz oft selber entscheiden, wann wir da wechseln. Genau (.) und manchmal sagt der Trainer dann schon so: „Nach fünf-mal wird gewechselt“, aber ehrlich gesagt (.) machen wir das dann oft einfach auch so wie wir wollen, wenn er gerade mal nicht aufpasst ((lacht)).']],
     'k1', 'Hier geht es um Autonomie, weil das Kind davon erzählt, dass es sich Übungen aussuchen und selbst entscheiden darf, wann gewechselt wird, und sogar eigene Wege geht, wenn der Trainer nicht aufpasst.']
  ]},
  {titel: 'Ausschnitt 2', units: [
    [[['S1', 'Ach so ist das, mhm, okay. Erzähl mir doch mal von einem Moment im Training, auf den du richtig stolz warst.'],
      ['S2', 'Also letzte Woche ähm (.) da, also da hatten wir ein Turnier (.) und bei dem habe ich ein Ball gerettet so, der eigentlich schon viel zu weit weg war so. Da war ich richtig stolz auf mich, weil ich echt nicht gedacht hätte, dass ich den noch kriege.']],
     'k2', 'Hier geht es um Kompetenzerleben, weil das Kind von einem Erfolgserlebnis erzählt und stolz darauf ist, etwas geschafft zu haben, womit es selbst nicht gerechnet hätte.']
  ]},
  {titel: 'Ausschnitt 3', units: [
    [[['S1', 'Ich würde sehr gerne noch etwas mehr über eure Gruppe erfahren. Stell dir mal vor, ein neues Kind würde zu euch ins Team kommen. Was würdest du ihm oder ihr über eure Gruppe erzählen?'],
      ['S2', 'Dass es einfach das Beste ist, mit allen zusammen zu spielen!'],
      ['S1', 'Aha, wieso ist das das Beste?'],
      ['S2', 'Mhm (--) naja. Wir sind halt eine coole Gruppe. Also ich mag die meisten richtig gerne und wir machen auch manchmal sogar so auch was zusammen in der Freizeit. Das Training macht mit denen gleich zehn Mal mehr Spaß!']],
     'k3', 'Hier geht es um soziale Eingebundenheit, weil das Kind davon erzählt, dass es sich in der Gruppe wohlfühlt, die anderen mag und auch in der Freizeit etwas mit ihnen unternimmt.']
  ]},
  {titel: 'Ausschnitt 4', units: [
    [[['S1', 'Stell dir mal vor, du dürftest für einen Tag mal das Training selber zusammenstellen. Eins, in dem du dich so richtig gut und stark fühlst. Wie würde das aussehen?'],
      ['S2', 'Oh (.) mh. Also (--) auf jeden Fall würden wir ganz viel Aufschlag machen, weil ich da ja gut bin und das Spaß macht. Aber auch nicht nur! Auch so (.) Sachen, die ich noch nicht so kann, aber nicht zu schwer. Also so, dass man’s schafft, wenn man sich ein bisschen anstrengt. Und der Trainer würde zwischendurch immer mal kurz zu einem hinkommen und was sagen, so wie: „Das war schon gut“ oder so und dann zeigen, was man noch besser machen kann.']],
     'k2', 'Hier geht es um Kompetenzerleben, weil das Kind sich Anforderungen wünscht, die zu seinem Können passen (fordernd, aber schaffbar), und Rückmeldungen des Trainers, die zeigen, was es noch besser machen kann.'],
    [[['S2', 'Und ähm (.) wir würden ganz am Anfang schon ein Spiel machen, bei dem wir die Teams aber selber bestimmen können. Und, dass man auch mal selber entscheiden darf, was man üben will.']],
     'k1', 'Hier geht es um Autonomie, weil das Kind sich wünscht, die Teams selbst zu bestimmen und selbst zu entscheiden, was geübt wird.'],
    [[['S2', 'Und wenn wir dann spielen, dass die anderen halt auch so mitjubeln, wenn was klappt, so wie beim Turnier. Das ist schon richtig nice, wenn man merkt, dass die sich mitfreuen.']],
     'k3', 'Hier geht es um soziale Eingebundenheit, weil das Kind davon erzählt, wie schön es ist, wenn die anderen mitjubeln und sich mit ihm freuen.'],
    [[['S2', 'Das wär’ dann so (--) ja, das wär’ mein perfektes Training, wo ich richtig Bock darauf hätte!']],
     null, 'Diese Einheit bleibt unmarkiert, weil das Kind hier nur allgemein sagt, dass es Lust auf dieses Training hätte, ohne sich auf Mitbestimmung, Können oder Beziehungen zu anderen zu beziehen.']
  ]}
];

// ============================================================
// AB HIER: Programmlogik, normalerweise nichts ändern
// ============================================================
var segs = [];
var marks = {};
var done = false;
var tool = 'k1';
var SYM = {
  ok: '<span class="qd-ok">✓</span>',
  bad: '<span class="qd-bad">✗</span>'
};
function esc(t){
  return String(t).split('&').join('&amp;').split('<').join('&lt;').split('>').join('&gt;');
}
function prep(){
  for(var a = 0; a < AUS.length; a++){
    var us = AUS[a].units;
    for(var i = 0; i < us.length; i++){
      var d = us[i];
      var o = {idx: segs.length, n: i + 1, lines: d[0], k: d[1] || null, e: d[2] || '', a: a};
      us[i] = o;
      segs.push(o);
    }
  }
}
function chip(k, text){
  var st = k ? ' style="background:' + KAT[k].farbe + ';border-color:' + KAT[k].rand + '"' : '';
  return '<span class="qd-chip"' + st + '>' + esc(text) + '</span>';
}
function unitHtml(o){
  var m = marks[o.idx] || null;
  var st = '';
  var tag = '';
  if(AUS[o.a].units.length > 1){ tag += '<span class="qd-nr">Einheit ' + o.n + '</span>'; }
  if(m){
    var c = KAT[m];
    st = ' style="background:' + c.farbe + ';border:1px solid ' + c.rand + ';border-left:6px solid ' + c.rand + '"';
    tag += '<span class="qd-tag">' + c.kurz + '</span>';
  }
  var h = '<div class="qd-unit' + (done ? ' locked' : '') + '" data-seg="' + o.idx + '"' + st + '>' + tag;
  for(var i = 0; i < o.lines.length; i++){
    h += '<div class="qd-ln ' + (o.lines[i][0] === 'S1' ? 's1' : 's2') + '"><b>' + o.lines[i][0] + ':</b> ' + esc(o.lines[i][1]) + '</div>';
  }
  h += '</div>';
  if(done && (m || o.k)){ h += '<div class="qd-x">' + SYM[m === o.k ? 'ok' : 'bad'] + '</div>'; }
  return h;
}
function fbHtml(a){
  var h = '';
  for(var i = 0; i < segs.length; i++){
    var o = segs[i];
    if(o.a !== a) continue;
    var m = marks[o.idx] || null;
    h += '<div class="qd-fbi">' + (AUS[a].units.length > 1 ? '<b>Einheit ' + o.n + '</b> ' : '') + SYM[m === o.k ? 'ok' : 'bad'] +
         '<div class="qd-small">Deine Codierung: ' + chip(m, m ? KAT[m].n : 'nicht markiert') +
         ' Auflösung: ' + chip(o.k, o.k ? KAT[o.k].n : 'unmarkiert') + '</div>' +
         '<div>' + esc(o.e) + '</div></div>';
  }
  return '<div class="qd-fb"><b>Auflösung</b>' + h + '</div>';
}
function scoreHtml(){
  var ok = 0;
  for(var i = 0; i < segs.length; i++){
    if((marks[segs[i].idx] || null) === segs[i].k){ ok++; }
  }
  return '<div class="qd-score"><b>' + ok + ' von ' + segs.length + '</b> Einheiten stimmen mit der Auflösung überein. Die Auflösung ist ein Vorschlag und Anlass zum Vergleich im Plenum.</div>';
}
function addCss(){
  if(document.getElementById('qd-css')) return;
  var s = document.createElement('style');
  s.id = 'qd-css';
  s.textContent =
    '.qd-card{background:#fafafa;color:#222;border:1px solid #ccc;border-radius:8px;padding:14px;margin:12px 0;line-height:1.6}' +
    '.qd-top{position:sticky;top:0;z-index:5;background:#fafafa;padding-bottom:8px;border-bottom:1px solid #ddd;margin-bottom:10px}' +
    '.qd-bar{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-bottom:6px}' +
    '.qd-tool{color:#222;border:2px solid #888;border-radius:6px;padding:5px 10px;cursor:pointer;background:#eee;font-size:0.9em}' +
    '.qd-tool.active{box-shadow:0 0 0 3px #333;font-weight:bold}' +
    '.qd-step{font-size:0.9em}' +
    '.qd-aus{margin:16px 0;padding:10px;border:1px solid #ddd;border-radius:8px;background:#fff}' +
    '.qd-h{font-weight:bold;margin-bottom:6px}' +
    '.qd-unit{position:relative;border:1px dashed #999;border-radius:6px;padding:8px 10px;margin:8px 0 0 0;cursor:pointer;background:#fff;color:#222}' +
    '.qd-unit:hover{background-color:#f1f1f1}' +
    '.qd-unit.locked{cursor:default}' +
    '.qd-nr{display:block;font-size:0.7em;color:#777;margin-bottom:2px}' +
    '.qd-tag{position:absolute;top:6px;right:10px;font-size:0.75em;font-weight:bold}' +
    '.qd-ln.s1{color:#555;font-style:italic}' +
    '.qd-x{margin:2px 0 6px 6px}' +
    '.qd-ok{color:#1a7f37;font-weight:bold}' +
    '.qd-bad{color:#cf222e;font-weight:bold}' +
    '.qd-chip{display:inline-block;border:1px solid #999;border-radius:10px;padding:0 8px;background:#eee;color:#222;font-size:0.9em}' +
    '.qd-actions{margin-top:14px;display:flex;flex-wrap:wrap;gap:8px}' +
    '.qd-btn{color:#222;border:1px solid #888;border-radius:6px;padding:6px 14px;cursor:pointer;background:#e8e8e8}' +
    '.qd-fb{margin-top:12px;border-top:2px solid #999;padding-top:8px}' +
    '.qd-fbi{margin:8px 0;padding:8px;background:#fafafa;border:1px solid #ddd;border-radius:6px;color:#222}' +
    '.qd-small{font-size:0.9em;color:#444;margin:4px 0}' +
    '.qd-score{margin-top:16px;padding:10px;background:#fff;border:2px solid #999;border-radius:8px;color:#222}';
  document.head.appendChild(s);
}
function render(){
  var root = document.getElementById('qd-widget');
  if(!root) return;
  var h = '<div class="qd-card"><div class="qd-top">';
  if(!done){
    h += '<div class="qd-bar"><b>Markierstift:</b>';
    var keys = Object.keys(KAT);
    for(var k = 0; k < keys.length; k++){
      var c = KAT[keys[k]];
      h += '<button type="button" class="qd-tool' + (tool === keys[k] ? ' active' : '') + '" data-tool="' + keys[k] +
           '" style="background:' + c.farbe + ';border-color:' + c.rand + '">' + esc(c.n) + '</button>';
    }
    h += '<button type="button" class="qd-tool' + (tool === 'none' ? ' active' : '') + '" data-tool="none">Radierer</button></div>';
  }
  h += '<div class="qd-step">' + (done ? '<b>Auflösung:</b> ✓ stimmt &middot; ✗ weicht ab' : 'Wähle einen Markierstift und klicke auf einen Block bzw. eine Einheit.') + '</div></div>';
  for(var a = 0; a < AUS.length; a++){
    h += '<div class="qd-aus"><div class="qd-h">' + esc(AUS[a].titel) + '</div>';
    var us = AUS[a].units;
    for(var i = 0; i < us.length; i++){ h += '<div data-w="' + us[i].idx + '">' + unitHtml(us[i]) + '</div>'; }
    if(done){ h += fbHtml(a); }
    h += '</div>';
  }
  if(done){ h += scoreHtml(); }
  h += '<div class="qd-actions">';
  if(!done){ h += '<button type="button" class="qd-btn" data-act="check">Auswerten</button>'; }
  h += '<button type="button" class="qd-btn" data-act="reset">Neu starten</button></div></div>';
  root.innerHTML = h;
}
function onClick(e){
  var el = e.target.closest('[data-tool],[data-seg],[data-act]');
  if(!el) return;
  var root = document.getElementById('qd-widget');
  if(el.hasAttribute('data-tool')){
    tool = el.getAttribute('data-tool');
    var bs = root.querySelectorAll('[data-tool]');
    for(var b = 0; b < bs.length; b++){ bs[b].classList.toggle('active', bs[b].getAttribute('data-tool') === tool); }
  } else if(el.hasAttribute('data-seg')){
    if(done) return;
    var i = parseInt(el.getAttribute('data-seg'), 10);
    var old = marks[i] || null;
    marks[i] = (tool === 'none' || old === tool) ? null : tool;
    root.querySelector('[data-w="' + i + '"]').innerHTML = unitHtml(segs[i]);
  } else {
    var act = el.getAttribute('data-act');
    if(act === 'check'){ done = true; }
    if(act === 'reset'){ marks = {}; done = false; }
    render();
    root.scrollIntoView();
  }
}
function init(tries){
  var root = document.getElementById('qd-widget');
  if(!root){
    if(tries > 0){ setTimeout(function(){ init(tries - 1); }, 250); }
    return;
  }
  if(root.getAttribute('data-ready')) return;
  root.setAttribute('data-ready', '1');
  prep();
  addCss();
  render();
  root.addEventListener('click', onClick);
}
init(40);
</script>

### Schritt 4: Bündelung der codierten Textstellen

> [!NOTE] **Im Datensatz**
>Systematisierung: Alle Textstellen verschiedener Interviews, die mit derselben Hauptkategorie versehen wurden, werden zusammengestellt.
>Man erhält eine sortierte Übersicht aller Aussagen zu einem spezifischen Themenkomplex.

<details><summary>⚙️ MAXQDA</summary> <div style="background: #e6f1ff; border-left: 4px solid #0b9ff5; padding: 12px; border-radius: 4px; margin: 15px 0;">**In MAXQDA kannst du dir die Kategorien / Codierungen einfach per Doppelklick gebündelt anzeigen lassen:**
</div>
<div style="border:2px dashed #4e66bd;border-radius:12px;padding:24px;text-align:center;margin:8px 0;"><img src="https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/img/BuendelungHK.gif"></div> </details> 

#### Das Beispielinterview

> [!NOTE] **Aufgabe**
> Hier siehst du das gesamte Interview mit den Codierungen entlang der drei **Hauptkategorien**. Klicke dich jeweils durch die verschiedenen Hauptkategorien, um dir die Bündlung der Textstellen anzeigen zu lassen.
<div style="height: 15px;"></div>

<div style="border: 2px solid #4e66bd; border-radius: 12px; padding: 0.8rem 1.3rem;">
So kannst du das Material erkunden:

- Die **Farben** zeigen die Hauptkategorie: Blau = Autonomie, Orange = Kompetenz, Grün = Soziale Eingebundenheit.
- **Kein Häkchen** bei den Kategorien zeigt das ganze Interview. Setzt du ein Häkchen, siehst du **nur** die Aussagen dieser Kategorie.
- **Grenzfälle** sind in mehreren Farben dargestellt.
</div>

<div id="tv-widget"></div>

<script>
// ============================================================
// 1) DATEN: Metadaten und codiertes Transkript
// ============================================================
var META = [
  ['Kind', '14 Jahre, Volleyball'],
  ['Datum', '29.07.2026, 11:20'],
  ['Dauer', '23:05 Minuten'],
  ['Form', 'Nicht-standardisiertes Leitfadeninterview']
]
var FRAGE = 'Welche Bedingungen und Handlungen erleben Kinder im Training als motivationsfördernd?';

// HIER das komplette codierte Transkript einfügen (ersetzt den Beispieltext).
// Überschriften in eckigen Klammern, die mit Einstiegsphase, Themenblock
// oder Ausklang beginnen. Sprecherzeilen mit I: oder K:.
// CODE am Zeilenende (mit Leerzeichen davor):
//   B = Autonomie, O = Kompetenz, G = Soziale Eingebundenheit
//   Grenzfall = zwei Buchstaben mit Schrägstrich, z. B. O/B
//   keine Codierung = kein Buchstabe
// Eine K-Zeile mit mehreren Codes bitte in mehrere K-Zeilen aufteilen.
var RAW = `
I: Dann heiße ich dich hiermit nochmal ganz offiziell herzlich Willkommen. Vielen Dank, dass du dir die Zeit genommen hast, heute mit mir zu sprechen! Ich würde ja heute gerne etwas mehr über dein Volleyball-Training hier im <Vereinsname> erfahren. Magst du mir zuerst aber mal erzählen, wie du überhaupt zum Volleyball gekommen bist?
K: Mhm. Also, meine Schwester hat das schon gespielt ähm (--) und dann bin ich einfach mal mitgegangen zum Training, und dann hat’s mir gefallen und ich bin geblieben.
I: Ah, so ist das. Und wie lange spielst du schon Volleyball?
K: Seit zwei Jahren ungefähr.
I: Das ist ja schon eine lange Zeit. Was gefällt dir denn so daran?
K: Am meisten mag ich’s, wenn wir richtige Spiele gegeneinander machen. Das äh (.) ist immer cool.
I: Ja, das ist echt cool. Spielst du denn auch manchmal mit deiner Schwester zusammen?
K: Ähm (--) nee, nicht wirklich. Also (--) ich meine, hier im Training nicht, weil sie ist ja in einer anderen Gruppe. Aber sonst spielen wir oft im Garten bei uns oder auch ähm (.) so im Urlaub am Strand auch. Hier beim richtigen Training macht es mir aber mehr Spaß, weil wir dann ja auch richtige Spiele machen können und nicht nur so hin und her wie zu zweit.
I: Mhm, verstehe. Dann lass uns doch gerne mal genauer über dein Training im Verein sprechen, ja?
K: Okay.
I: Mich würde erstmal interessieren, wie so ein ganz normales Training bei euch abläuft. So von Anfang bis Ende.
K: Mh (--) also wir machen immer erst Aufwärmen mit so Laufen und Dehnen und so. Und dann zeigt uns der Trainer meistens irgendeine neue Übung oder wir machen halt Übungen, die wir schon kennen. Dann am Ende äh (.) spielen wir meistens noch so richtig gegeneinander.

I: Ah okay. Also der Trainer zeigt euch Sachen? Ich kann mir das nicht ganz so gut vorstellen, wie das genau abläuft. Kannst du mir das vielleicht nochmal genauer erklären?
K: Also meistens stehen wir nach dem Aufwärmen alle so in einem Kreis halt. Und ähm (.) der Trainer macht dann eine Ansage, welche Übung wir machen. Wenn wir die noch gar nicht kennen, dann macht er das einmal vor, wie das geht. Und dann machen wir das so nach, wie er das gemacht hat.
I: Aha, und wer entscheidet eigentlich, was ihr im Training macht? Dürft ihr euch auch mal was aussuchen? B
K: Meistens sagt der Trainer, was wir machen. Aber am Ende dürfen wir uns manchmal ein Spiel wünschen, und dann stimmen wir ab. Ich wünsch’ mir immer Zwei gegen Zwei, aber meistens gewinnt was anderes ((lacht)). Das ist schon deprimierend. B
I: ((lacht)) Ach wie schade. Und wie findest du das, dass der Trainer meistens bestimmt, was gemacht wird? B
K: Eigentlich okay. Aber manchmal würde ich schon gern mehr mitentscheiden. Letztens wollte ich lieber erstmal Baggern üben, aber dann hieß es einfach: ‚Wir machen jetzt Aufschlag.‘ Da kann man dann nichts machen, schon doof. B
I: Gab es denn schon mal Situationen, wo du dir etwas aussuchen durftest? B
K: Ja, bei manchen Übungen sagt der Trainer schon, dass wir uns da eine Variante aussuchen können. B
I: Fällt dir da ein Beispiel zu ein? B
K: Mh (--) weiß jetzt nicht genau. Also manchmal dürfen wir uns halt zum Beispiel aussuchen, ob wir lieber Pritschen oder Baggern. Oder (--) wenn wir eine Übung jetzt zu viert, fünft machen dann müssen wir ja meistens rotieren, die Rollen mal tauschen. Da dürfen wir auch ganz oft selber entscheiden, wann wir da wechseln. Genau (.) und manchmal sagt der Trainer dann schon so: „Nach fünf-mal wird gewechselt“, aber ehrlich gesagt (.) machen wir das dann oft einfach auch so wie wir wollen, wenn er gerade mal nicht aufpasst ((lacht)). B
I: Ah, verstehe ((lacht)). Ihr entscheidet das also lieber selber? B
K: Genau, ja. Wenn wir da so die Wahl haben, so zwischen Pritschen und Baggern zum Beispiel auch, ähm (.) dann ist das alles ein bisschen entspannter. Ich kann dann halt das machen, was mir am meisten Spaß macht, also Pritsche ich dann oft. Manchmal habe ich aber auch mehr Lust auf Baggern, weil ich das noch üben will. B
I: Mhm, okay. Und gibt es denn auch Übungen im Training, auf die du eher keine Lust hast?
K: Ja, ähm (--) also manchmal hab’ ich nicht so viel Lust auf so Technikübungen.
I: Aha, okay. Magst du mir erzählen, wann dir das besonders so geht? O/B
K: Mh (--) also wenn wir zum Beispiel Pritschen gegen die Wand machen sollen und der Trainer nur sagt: „Das machen wir jetzt zehn Minuten“ und man weiß gar nicht richtig, wofür das gut ist. Dann mach’ ich das halt, aber so richtig Lust hab’ ich dann nicht, weil ist ja auch langweilig irgendwann. O/B
I: Und gibt es auch Situationen, in denen der Trainer erklärt, wofür etwas gut ist? O
K: Ja, letztens, da hat er erklärt, warum wir beim Aufschlag die Füße so hinstellen müssen, wegen dem Gleichgewicht und so. Das hab’ ich dann gerne gemacht, weil ich verstanden habe, warum und es dann auch echt besser gemacht habe. O

I: Okay. Du hast eben schon ein bisschen davon erzählt, dass ihr verschiedene Übungen macht. Magst du mir einmal genauer erzählen, was ihr da im Training so übt?
K: Ja, also wir machen ganz viel Aufschlagen und Baggern und Pritschen halt. Und manchmal halt auch so Spiele oder ähm (.) Aufgaben, wo man dann quasi alles zusammen braucht.
I: Mhm, okay. Und was davon machst du am liebsten? O
K: Ich glaube, ähm (--), also Baggern üben finde ich schon cool. Schon komisch eigentlich (--) weil, äh, ich bin ja gar nicht so gut da drin. O
I: Mhm. Gibt es denn andere Übungen, bei denen du denkst: Das kann ich richtig gut? O
K: Mh (.) beim Aufschlag glaub’ ich bin ich richtig gut, weil ich den schon oft geübt habe. Mit meinem Papa im Garten auch. Und ähm (.) also Baggern klappt schon auch immer besser, seit der Trainer mir das mit den Armen gezeigt hat. O
I: Habe ich das jetzt richtig verstanden, dass du beim Aufschlagen schon sehr gut bist, aber am liebsten magst du es, wenn ihr Baggern übt? O
K: Ja, genau. Das ist irgendwie schon so. Ich ähm (--) weiß auch gar nicht wieso. Also natürlich übe ich auch super gerne Aufschlagen, weil äh (.) ich das ja gut kann. Und (--) und Aufschlagen kann halt schon auch schnell mal langweilig sein, ehrlich gesagt. Beim Baggern muss ich mich aber immer so richtig konzentrieren und tausend Dinge gleichzeitig beachten. Ähm (--) das ist voll anstrengend, aber ich mag das Gefühl danach, wenn man die Übung gemacht hat und dann vielleicht halt auch was gelernt hat und besser geworden ist. O
I: Ah, ich verstehe! Das ist ja interessant. Wie lange macht ihr so eine Übung denn eigentlich so?
K: Mh (---) weiß nicht, ist unterschiedlich. Wenn wir Technik machen (.) so fünf bis zehn Minuten vielleicht.
I: Mhm. Geht dir das manchmal zu schnell oder zu langsam? O
K: Mh (--) manchmal ist es schon zu schnell. Äh, zum Beispiel (.) wenn wir so Reihen-Übungen machen und man direkt wieder dran ist. O
I: Kannst du mir das erklären? Ich weiß gar nicht, wie so eine Übung aussieht. O
K: Na ja, also wir stehen dann alle in einer Reihe an der Seite und einer nach dem anderen rennt nach vorne, baggert den Ball und stellt sich hinten wieder an. Aber ähm (--) weil die Schlange so kurz ist, ist man sofort wieder dran und hat gar keine Zeit zum Durchatmen! Da kommt man total aus der Puste und (.) und ich schaff’s dann gar nicht mehr, die Arme richtig durchzustrecken, wie das halt richtig ist. O
I: Aha, okay. Machen dir diese Übungen dann Spaß? O
K: Naja (--) mh. Wenn das so schnell geht alles und ich nicht mitkomme, dann nervt das schon. Also ich fühle mich dann einfach schlecht, weil ich es nicht hinkriege, obwohl ich mich anstrenge. Und es stresst halt auch, wenn man so hektisch hin- und her rennen muss (--), also find’ ich. O
I: Mhm, verstehe. Und wenn ihr die Übungen macht, was macht dein Trainer dann in dieser Zeit? O
K: Der guckt uns immer genau zu und geht in der Halle rum. Wenn wir was falsch machen oder ähm (--) halt nicht so gut, dann hilft er uns. O
I: Kommt er dann manchmal auch zu dir und hilft dir? O
K: Ja, genau. Letzte Woche ähm (--) hat er mir sogar extra gezeigt, wie (.) also wie ich besser aufschlagen kann. Und er äh (.) hat sich dann so richtig Zeit dafür genommen, obwohl die anderen alle schon fertig waren. O
I: Habe ich das richtig verstanden, dass es dir wichtig war, dass der Trainer dir extra Zeit gegeben hat? O
K: Ja, schon, weil er mir dann genau gezeigt hat, was ich falsch mache. Danach habe ich die Übung halt auch echt besser gemacht so. Also mein Aufschlag hat sich so richtig dadurch verbessert, glaube ich. Das war so ein richtig cooles AHA-Erlebnis. O
I: Hat er dich dabei auch mal gelobt? O
K: Ja, er hat dann so ‚Genau so!‘ gesagt und den Daumen hochgehalten. O
I: Das freut mich! Und gibt der Trainer auch mal Rückmeldungen? Also, dass er sagt, wie’s gelaufen ist? O
K: Ja, schon. Meistens so ähm (.) kurz nach der Übung dann. Oder manchmal auch erst später. O
I: Was meinst du mit später? O
K: Ähm (---), naja wenn wir die Übung halt fertig haben. Da sammeln wir uns ja dann wieder im Kreis und äh (.) er sagt dann so allen zusammen, was gut war und was schlecht noch. O
I: Achso, verstehe. Was findest du denn besser? Wenn er das so danach sagt oder schon während ihr die Übung macht? O
K: Dabei. O
I: Wieso? O
K: Mh (--), weil ich das dann direkt besser machen kann, glaube ich. O
I: Ah, verstehe! Erzähl mir doch mal von einem Moment im Training, auf den du richtig stolz warst. O
K: Also letzte Woche ähm (.) da, also da hatten wir ein Turnier (.) und bei dem habe ich ein Ball gerettet so, der eigentlich schon viel zu weit weg war so. Da war ich richtig stolz auf mich, weil ich echt nicht gedacht hätte, dass ich den noch kriege. O
I: Das klingt toll! 

I: Ich würde sehr gerne noch etwas mehr über eure Gruppe erfahren. Stell dir mal vor, ein neues Kind würde zu euch ins Team kommen. Was würdest du ihm oder ihr über eure Gruppe erzählen? G
K: Dass es einfach das Beste ist, mit allen zusammen zu spielen! G
I: Aha, wieso ist das das Beste? G
K: Mhm (--) naja. Wir sind halt eine coole Gruppe. Also ich mag die meisten richtig gerne und wir machen auch manchmal sogar so auch was zusammen in der Freizeit. Das Training macht mit denen gleich zehn Mal mehr Spaß! G
I: Das ist ja schön. Seid ihr beim Training denn immer eine feste Gruppe, also immer die gleichen Leute? G
K: Ja, genau. Manchmal aber (--) ähm teilen wir uns die Halle ja, aber auch mit so anderen Gruppen aus unserem Verein. Die sind dann meistens älter als wir. Und am Ende spielen wir dann auch mal mit denen zusammen. G
I: Ah, okay. Und wie findest du das so? G
K: Ehrlich gesagt (--), weiß nicht so recht. Am Anfang war das schon einschüchternd, weil die sich alle schon länger kennen und ich da nicht so richtig dazugehört habe. Aber letztens, da haben wir so ein kleines Turnier gespielt mit denen beim Training. DAS hat richtig Spaß gemacht. G
I: Oh, wie cool. Wieso hat das so Spaß gemacht? G
K: Wir haben da Teams gemischt mit den Älteren. Da habe ich dann mit ein paar aus meiner Mannschaft gespielt und auch mit ein paar Älteren. Die haben mich richtig mit einbezogen und mir die Bälle zugespielt, das war irgendwie schön. G
I: Mhm. Du hast vorhin schon von dem Turnier erzählt, bei dem du den Ball gerettet hast. Wie haben die anderen aus deiner Mannschaft da reagiert? G
K: Die ganze Mannschaft hat danach total gejubelt, das war richtig cool! G
I: Wie war das für dich, als die anderen so gejubelt haben? G
K: MEGA gut, also da fühlt man sich schon irgendwie wichtig (.) so für’s Team auch. Ich wollte direkt noch viel besser spielen! G
I: Ja, sehr cool. Und wie ist es sonst so mit den anderen im Team, also aus deiner Mannschaft; helft ihr euch da gegenseitig? G
K: Ja klar. Also wenn zum Beispiel, ähm (--) jemand was nicht so gut kann, zeigen die anderen das manchmal auch. Ich habe letztens da ’ner anderen meinen kleinen Trick für’s Baggern gezeigt. Hat danach auch besser geklappt! G
I: Und wenn dir im Spiel mal ein Fehler passiert, wie reagieren die anderen dann? G
K: Die sagen dann oft so ‚Nicht schlimm, nächstes Mal!‘, das hilft eigentlich auch und man fühlt sich viel besser danach. G
I: Mhm, okay. Und wie läuft das, wenn ihr zu zweit oder in Teams übt? Wer ist da mit wem? G
K: Meistens suche ich mir <Name> aus, weil wir uns schon lange kennen und gut verstehen. Zu zweit macht das auch mehr Spaß als alleine, weil man sich gegenseitig helfen kann. G
I: Mhm, verstehe. Und wie ist die Stimmung bei euch in der Gruppe? G
K: Ja also (--) es ist halt schon alles eher so lustig und locker bei uns. Wäre auch voll blöd, wenn es so nur ernst wäre. Wir lachen ganz viel zusammen, auch mit dem Trainer. Der macht dann manchmal auch so Späße. Und wenn ich mal ’nen Ball verhaue, so richtig weit weg, dann äh (.) lache ich da ja auch drüber, und die anderen lachen mit, aber nicht gemein. G
I: Das ist wirklich lustig. Und wie findest du denn eigentlich deinen Trainer so?
K: Er ist gut.
I: Fällt dir eine konkrete Situation ein, in der du das gemerkt hast? G/O
K: Mh (---) ja. Also letztens hatte ich ein richtig schlechtes Spiel und war ziemlich niedergeschlagen. Da hat er mich nach dem Spiel kurz beiseitegenommen und gefragt, ob alles okay ist. Das war schon nett von ihm. G/O

I: Ah okay, verstehe. Gut (--) danke, dass du mir so viele Sachen über dein Training erzählen konntest. Ich kann mir das jetzt schon viel besser vorstellen. Ich wollte dich noch eine letzte Sache fragen, wenn das okay ist?
K: Mhm.
I: Stell dir mal vor, du dürftest für einen Tag mal das Training selber zusammenstellen. Eins, in dem du dich so richtig gut und stark fühlst. Wie würde das aussehen?
K: Oh (.) mh. Also (--) auf jeden Fall würden wir ganz viel Aufschlag machen, weil ich da ja gut bin und das Spaß macht. Aber auch nicht nur! Auch so (.) Sachen, die ich noch nicht so kann, aber nicht zu schwer. Also so, dass man’s schafft, wenn man sich ein bisschen anstrengt. Und der Trainer würde zwischendurch immer mal kurz zu einem hinkommen und was sagen, so wie: „Das war schon gut“ oder so und dann zeigen, was man noch besser machen kann. O
K: Und ähm (.) wir würden ganz am Anfang schon ein Spiel machen, bei dem wir die Teams aber selber bestimmen können. Und, dass man auch mal selber entscheiden darf, was man üben will. B
K: Und wenn wir dann spielen, dass die anderen halt auch so mitjubeln, wenn was klappt, so wie beim Turnier. Das ist schon richtig nice, wenn man merkt, dass die sich mitfreuen. G
K: Das wär’ dann so (--) ja, das wär’ mein perfektes Training, wo ich richtig Bock darauf hätte!
I: Mhm, das klingt richtig gut. Du hast gesagt, du würdest merken, dass du etwas schaffst, wenn du dich ein bisschen anstrengst. Wie fühlt sich das für dich an? O
K: So (.) stolz, irgendwie. Und auch so, ich kann das jetzt. Dann will man gleich noch mehr machen. O
I: Danke dir, das war richtig schön zu hören. Gibt’s sonst noch was, das du mir erzählen möchtest?
K: Nee, eigentlich nicht. Doch (.) vielleicht noch, dass das Training eigentlich echt gut ist so, ich geh da immer gern hin.
I: Das freut mich. Dann danke ich dir ganz herzlich fürs Mitmachen <Name>.
`;

// ============================================================
// 2) AB HIER: Programmlogik, normalerweise nichts ändern
// ============================================================
var KAT = {
  B: {n: 'Autonomie', farbe: '#a6cee3', rand: '#1f78b4'},
  O: {n: 'Kompetenz', farbe: '#fdbf6f', rand: '#d9730d'},
  G: {n: 'Soziale Eingebundenheit', farbe: '#b2df8a', rand: '#33a02c'}
};
var BLOCKS = [];
var cur = null;
var nr = 0;
var sel = -1;
var onlyKid = false;
var showNr = true;
var q = '';
var filt = {B: false, O: false, G: false, gf: false, none: false};
var cnt = {B: 0, O: 0, G: 0, gf: 0, none: 0};
// neutrale Farben für die Übersichtsleiste, damit sie die Kategorien nicht verdecken
var TINTS = ['#e4e4e4', '#d8dcf0', '#e6d8f0', '#d8ecec', '#e4e4e4'];

function newBlock(title){
  cur = {title: title, items: []};
  BLOCKS.push(cur);
}
function parse(){
  newBlock('');
  var lines = RAW.split('\n');
  for(var i = 0; i < lines.length; i++){
    var l = lines[i].trim();
    if(!l) continue;
    var m = l.match(/^\[(Einstiegsphase|Themenblock|Ausklang)[^\]]*\]$/);
    if(m){ newBlock(l.slice(1, -1)); continue; }
    var n = l.match(/^(S1|S2|I|K)\s*:\s*(.*)$/);
    if(n){
      var text = n[2];
      var codes = [];
      var cm = text.match(/\s+([BOG])(?:\/([BOG]))?\s*$/);
      if(cm){
        codes.push(cm[1]);
        if(cm[2]){ codes.push(cm[2]); }
        text = text.slice(0, cm.index);
      }
      nr++;
      cur.items.push({typ: 'turn', s: (n[1] === 'S2' || n[1] === 'K') ? 'K' : 'I', text: text, nr: nr, codes: codes});
      for(var c = 0; c < codes.length; c++){ cnt[codes[c]]++; }
      if(codes.length > 1){ cnt.gf++; }
      if(codes.length === 0){ cnt.none++; }
    } else if(l.charAt(0) === '[' && l.charAt(l.length - 1) === ']'){
      cur.items.push({typ: 'note', text: l.slice(1, -1)});
    } else if(cur.items.length){
      var last = cur.items[cur.items.length - 1];
      if(last.typ === 'turn'){ last.text += ' ' + l; }
    }
  }
}
function esc(t){
  return String(t).split('&').join('&amp;').split('<').join('&lt;').split('>').join('&gt;');
}
function hl(text, query){
  if(!query) return esc(text);
  var low = text.toLowerCase();
  var ql = query.toLowerCase();
  var out = '';
  var i = 0;
  var j = low.indexOf(ql, i);
  while(j > -1){
    out += esc(text.slice(i, j)) + '<mark>' + esc(text.slice(j, j + query.length)) + '</mark>';
    i = j + query.length;
    j = low.indexOf(ql, i);
  }
  return out + esc(text.slice(i));
}
function shortTitle(t){
  var m = t.match(/^Themenblock\s*(\d+)\s*:\s*(.*)$/);
  if(m) return m[1] + ' · ' + m[2];
  if(t.indexOf('Einstieg') === 0) return 'Einstieg';
  return t;
}
function turnCount(b){
  var c = 0;
  for(var i = 0; i < b.items.length; i++){ if(b.items[i].typ === 'turn') c++; }
  return c;
}
function visible(it){
  var any = filt.B || filt.O || filt.G || filt.gf || filt.none;
  if(!any) return true;
  if(filt.none && it.codes.length === 0) return true;
  if(filt.gf && it.codes.length > 1) return true;
  for(var i = 0; i < it.codes.length; i++){ if(filt[it.codes[i]]) return true; }
  return false;
}
function bubStyle(codes){
  if(!codes.length) return '';
  var a = KAT[codes[0]];
  if(codes.length === 1){ return ' style="background:' + a.farbe + ';border:1px solid ' + a.rand + '"'; }
  var b = KAT[codes[1]];
  return ' style="background:linear-gradient(135deg,' + a.farbe + ' 50%,' + b.farbe + ' 50%);border:2px dashed #555"';
}
function tagText(codes){
  if(!codes.length) return '';
  var t = [];
  for(var i = 0; i < codes.length; i++){ t.push(KAT[codes[i]].n); }
  return t.join(' / ') + (codes.length > 1 ? ' ?' : '');
}
function addCss(){
  if(document.getElementById('tv-css')) return;
  var s = document.createElement('style');
  s.id = 'tv-css';
  s.textContent =
    '.tv-card{background:#fafafa;color:#222;border:1px solid #ccc;border-radius:8px;padding:14px;margin:12px 0;line-height:1.55}' +
    '.tv-meta{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:10px}' +
    '.tv-meta div{background:#fff;border:1px solid #ddd;border-radius:6px;padding:6px 10px;font-size:0.9em}' +
    '.tv-meta span{display:block;font-size:0.75em;color:#777;text-transform:uppercase}' +
    '.tv-frage{font-size:0.9em;margin-bottom:12px;padding:8px 10px;border-left:4px solid #888;background:#f0f0f0}' +
    '.tv-bar{display:flex;flex-wrap:wrap;gap:4px}' +
    '.tv-seg{cursor:pointer;border-radius:6px;padding:6px 8px;font-size:0.85em;border:2px solid transparent;min-width:0}' +
    '.tv-seg b{display:block}' +
    '.tv-seg span{font-size:0.8em;color:#555}' +
    '.tv-seg.active{border-color:#333}' +
    '.tv-all{margin:8px 0;color:#222;border:1px solid #888;border-radius:6px;padding:4px 10px;cursor:pointer;background:#e8e8e8}' +
    '.tv-all.active{font-weight:bold;box-shadow:0 0 0 2px #333}' +
    '.tv-filter{display:flex;flex-wrap:wrap;gap:6px 14px;align-items:center;margin:8px 0;padding:8px 10px;background:#fff;border:1px solid #ddd;border-radius:6px;font-size:0.9em}' +
    '.tv-dot{display:inline-block;width:0.9em;height:0.9em;border-radius:3px;margin:0 4px -2px 4px;border:1px solid #888}' +
    '.tv-hint{font-size:0.8em;color:#666}' +
    '.tv-tools{display:flex;flex-wrap:wrap;gap:12px;align-items:center;margin:8px 0 12px 0;font-size:0.9em}' +
    '.tv-tools input[type=search]{padding:4px 8px;border:1px solid #aaa;border-radius:6px;color:#222;background:#fff}' +
    '.tv-bh{font-weight:bold;margin:16px 0 4px 0;padding:4px 8px;background:#e4e4e4;border-radius:4px}' +
    '.tv-row{display:flex;gap:8px;margin:6px 0}' +
    '.tv-nr{flex:0 0 2.2em;text-align:right;color:#888;font-size:0.8em;padding-top:8px}' +
    '.tv-wrap{flex:1;display:flex}' +
    '.tv-row.kid .tv-wrap{justify-content:flex-end}' +
    '.tv-bub{max-width:88%;padding:8px 12px;border-radius:12px;color:#222}' +
    '.tv-row.int .tv-bub{background:#e9e9ee}' +
    '.tv-row.kid .tv-bub{background:#fff;border:1px solid #bbb}' +
    '.tv-who{font-size:0.7em;font-weight:bold;color:#444;margin-bottom:2px}' +
    '.tv-note{margin:8px 0;padding:6px 10px;font-size:0.85em;font-style:italic;color:#555;background:#f3f3f3;border-radius:6px;text-align:center}' +
    '.tv-card mark{background:#ffe066;color:#222}';
  document.head.appendChild(s);
}
function head(){
  var h = '<div class="tv-meta">';
  for(var i = 0; i < META.length; i++){
    h += '<div><span>' + esc(META[i][0]) + '</span>' + esc(META[i][1]) + '</div>';
  }
  h += '</div>';
  h += '<div class="tv-frage"><b>Forschungsfrage:</b> ' + esc(FRAGE) + '</div>';
  h += '<div id="tv-nav"></div>';
  h += '<div class="tv-filter"><b>Anzeigen:</b>';
  var keys = ['B', 'O', 'G'];
  for(var k = 0; k < keys.length; k++){
    h += '<label><input type="checkbox" data-f="' + keys[k] + '"><span class="tv-dot" style="background:' + KAT[keys[k]].farbe + '"></span>' +
         esc(KAT[keys[k]].n) + ' (' + cnt[keys[k]] + ')</label>';
  }
  h += '<label><input type="checkbox" data-f="gf"><span class="tv-dot" style="background:linear-gradient(135deg,#a6cee3 50%,#fdbf6f 50%)"></span>Grenzfälle (' + cnt.gf + ')</label>';
  h += '<label><input type="checkbox" data-f="none">ohne Code (' + cnt.none + ')</label>';
  h += '<div class="tv-tools">' +
       '<label><input type="checkbox" data-opt="nr" checked> Zeilennummern</label>' +
       '<input type="search" id="tv-q" placeholder="Im Transkript suchen ...">' +
       '</div>';
  h += '<div id="tv-list"></div>';
  return h;
}
function nav(){
  var el = document.getElementById('tv-nav');
  if(!el) return;
  var h = '<div class="tv-bar">';
  for(var b = 0; b < BLOCKS.length; b++){
    var n = turnCount(BLOCKS[b]);
    h += '<div class="tv-seg' + (sel === b ? ' active' : '') + '" data-sel="' + b +
         '" style="flex:' + Math.max(n, 4) + ' 1 90px;background:' + TINTS[b % TINTS.length] + '">' +
         '<b>' + esc(shortTitle(BLOCKS[b].title)) + '</b><span>' + n + ' Beiträge</span></div>';
  }
  h += '</div>';
  h += '<button type="button" class="tv-all' + (sel === -1 ? ' active' : '') + '" data-sel="-1">Gesamtes Interview anzeigen</button>';
  el.innerHTML = h;
}
function list(){
  var el = document.getElementById('tv-list');
  if(!el) return;
  var ql = q.toLowerCase();
  var anyFilter = filt.B || filt.O || filt.G || filt.gf || filt.none;
  var out = '';
  for(var b = 0; b < BLOCKS.length; b++){
    if(sel !== -1 && sel !== b) continue;
    var rows = '';
    var lastS = '';
    var items = BLOCKS[b].items;
    for(var k = 0; k < items.length; k++){
      var it = items[k];
      if(it.typ === 'note'){
        if(!q && !anyFilter){ rows += '<div class="tv-note">' + esc(it.text) + '</div>'; lastS = ''; }
        continue;
      }
      if(onlyKid && it.s === 'I') continue;
      if(q && it.text.toLowerCase().indexOf(ql) < 0) continue;
      if(!visible(it)) continue;
      var kid = (it.s === 'K');
      var who = (lastS !== it.s) ? (kid ? 'K · Kind' : 'I · Interviewerin') : '';
      var tag = tagText(it.codes);
      var top = who + (who && tag ? ' · ' : '') + tag;
      lastS = it.s;
      rows += '<div class="tv-row ' + (kid ? 'kid' : 'int') + '">' +
              (showNr ? '<span class="tv-nr">' + it.nr + '</span>' : '') +
              '<div class="tv-wrap"><div class="tv-bub"' + bubStyle(it.codes) + '>' +
              (top ? '<div class="tv-who">' + esc(top) + '</div>' : '') + hl(it.text, q) + '</div></div></div>';
    }
    if(rows){ out += (BLOCKS[b].title ? '<div class="tv-bh">' + esc(BLOCKS[b].title) + '</div>' : '') + rows; }
  }
  el.innerHTML = out || '<p>Keine Treffer.</p>';
}
function onClick(e){
  var el = e.target.closest('[data-sel]');
  if(!el) return;
  sel = parseInt(el.getAttribute('data-sel'), 10);
  nav();
  list();
}
function onChange(e){
  var f = e.target.getAttribute('data-f');
  var o = e.target.getAttribute('data-opt');
  if(f){ filt[f] = e.target.checked; }
  if(o === 'nr'){ showNr = e.target.checked; }
  if(o === 'kid'){ onlyKid = e.target.checked; }
  list();
}
function onInput(e){
  if(e.target.id === 'tv-q'){
    q = e.target.value.trim();
    list();
  }
}
function init(tries){
  var root = document.getElementById('tv-widget');
  if(!root){
    if(tries > 0){ setTimeout(function(){ init(tries - 1); }, 250); }
    return;
  }
  if(root.getAttribute('data-ready')) return;
  root.setAttribute('data-ready', '1');
  parse();
  addCss();
  root.innerHTML = '<div class="tv-card">' + head() + '</div>';
  nav();
  list();
  root.addEventListener('click', onClick);
  root.addEventListener('change', onChange);
  root.addEventListener('input', onInput);
}
init(40);
</script>

### Schritt 5: Induktives Bestimmen von Subkategorien am Material

--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Für jede Hauptkategorie haben wir nun die codierten Stellen zusammengestellt und uns hiervon einen ersten Überblick verschafft. Nun gilt es, diese codierten Einheiten von jeder Hauptkategorie in thematische Subkategorie zu untergliedern, die die Fragestellung beantworten und sich bedeutsam im Datenmaterial zeigen.
</div>

<div style="height: 15px;"></div>

> [!TIP] **Aktivität**
> Blick ins Material: Aus den gebündelten Textstellen einer Hauptkategorie werden nun **induktiv** (materialnah) Subkategorien herausgearbeitet.

> [!NOTE] **Im Datensatz**
> Relevante Stellen (Codiereinheiten) werden den passenden Hauptkategorien zugewiesen.
>   1. Ähnliche Aussagen zusammenfassen. 
>   2. Subkategorien benennen und definieren.
>   3. Ankerbeispiele (prägnante Zitate) zur Illustration für jede Subkategorie festlegen.

<details><summary>⚙️ MAXQDA</summary> <div style="background: #e6f1ff; border-left: 4px solid #0b9ff5; padding: 12px; border-radius: 4px; margin: 15px 0;">**Entdeckst du eine neue Subkategorie, kannst du sie bei MAXQDA direkt erstellen und der passenden Hauptkategorie zuordnen. Entweder: Modus 'Offenes Codieren' auswählen und Textabschnitt markieren (siehe Beispielvideo)**
<p> **oder Textabschitt markieren und Tastenkombination Alt + W**</p>
</div>
<div style="border:2px dashed #4e66bd;border-radius:12px;padding:24px;text-align:center;margin:8px 0;"><img src="https://raw.githubusercontent.com/EUF-SpoWis/Wissenschaftliches-Arbeiten/main/img/InduktiveKategorie.gif"></div> </details> 

#### Anwendungsbeispiel


--{{0}}--<div style="border-left: 6px solid #2e9e5b; background: rgba(46,158,91,0.12); border-radius: 8px; padding: 0.7rem 1.2rem;">
💡 Unsere ersten beiden Hauptkategorien, **Autonomieerleben** und **Kompetenzerleben** haben den Prozess der induktiven Subkategorienfindung bereits schon durchlaufen. Aus dem Material konnten jeweils **zwei Subkategorien** für sie gebildet werden. Auch diese müssen mit einer **Definition, Codierregel und einem Ankerzitat** versehen und dem Codierleitfaden hinzugefügt werden.
</div>
<div style="height: 15px;"></div>

> [!NOTE] **Aufgabe**
> Mache dich mit den gefundenen Subkategorien vertraut.

<section>

#### <span style="background: linear-gradient(transparent 55%, rgba(17, 46, 177, 0.62) 150%);">Autonomieerleben (K1)</span>.

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #1f78b4; border-radius: 12px; padding: 0.4rem 1rem;">**K1.1 Wahl- und Mitbestimmungsmöglichkeiten** </span>
<div style="height: 15px;"></div>

- **Definition**: Wahl- und Mitbestimmungsmöglichkeiten sind Momente sowie Strukturen im Training sowie in dessen Kontext, in denen und durch die die teilnehmenden Kinder selbst mitgestalten können. Ihnen werden sowohl individuelle als auch strukturelle Entscheidungen übertragen.
- **Codierregel**: Codiere alle Aussagen, in denen das Kind beschreibt, dass es etwas auswählen, abstimmen oder selbst entscheiden darf.
- **Ankerzitat:** *"Wenn wir da so die Wahl haben, so zwischen Pritschen und Baggern zum Beispiel auch, ähm (.) dann ist das alles ein bisschen entspannter. Ich kann dann halt das machen, was mir am meisten Spaß macht, also Pritsche ich dann oft."* (Z. 24)

<details>
<summary>👉 Weitere Beiträge zu K1.1</summary>
- Z. 20: „Ja, bei manchen Übungen sagt der Trainer schon, dass wir uns da eine Variante aussuchen können."
- Z. 22: „[...]. Da dürfen wir auch ganz oft selber entscheiden, wann wir da wechseln. Genau (.) und manchmal sagt der Trainer dann schon so: „Nach fünf-mal wird gewechselt“, aber ehrlich gesagt (.) machen wir das dann oft einfach auch so wie wir wollen, wenn er gerade mal nicht aufpasst."
- Z. 95: "Und ähm (.) wir würden ganz am Anfang schon ein Spiel machen, bei dem wir die Teams aber selber bestimmen können. Und, dass man auch mal selber entscheiden darf, was man üben will. "
</details>

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #1f78b4; border-radius: 12px; padding: 0.4rem 1rem;">**K1.2 Fremdbestimmung und fehlender Einfluss** </span>
<div style="height: 15px;"></div>

- **Definition**: Fremdbestimmung und fehlender Einfluss sind Momente sowie Strukturen im Training sowie in dessen Kontext, in denen und bei denen die teilnehmenden Kinder nicht selbst mitgestalten können. Für sie werden sowohl individuelle oder strukturelle Entscheidungen von anderen (z.B. den Trainierenden) getroffen.
- **Codierregel**: Codiere alle Aussagen, in denen das Kind beschreibt, dass andere über Inhalte und Abläufe bestimmen, ohne dass es mitentscheiden kann, oder in denen es sich mehr Mitsprache wünscht.
- **Ankerzitat:** *"Aber manchmal würde ich schon gern mehr mitentscheiden. Letztens wollte ich lieber erstmal Baggern üben, aber dann hieß es einfach: ‚Wir machen jetzt Aufschlag.‘ Da kann man dann nichts machen, schon doof."* (Z. 18)

<details>
<summary>👉 Weitere Beiträge zu K1.2</summary>
- Z. 16: "Meistens sagt der Trainer, was wir machen. Aber am Ende dürfen wir uns manchmal ein Spiel wünschen, und dann stimmen wir ab. Ich wünsch’ mir immer Zwei gegen Zwei, aber meistens gewinnt was anderes ((lacht)). Das ist schon deprimierend."
</details>


<details>
<summary>❗Ein Beitrag bleibt ohne Subkategorie </summary>
- Z. 28: " [...] wenn wir zum Beispiel Pritschen gegen die Wand machen sollen und der Trainer nur sagt: ‚Das machen wir jetzt zehn Minuten‘ und man weiß gar nicht richtig, wofür das gut ist. Dann mach’ ich das halt, aber so richtig Lust hab’ ich dann nicht, weil ist ja auch langweilig irgendwann."
Das Thema **„Sinn und Begründung"** kommt nur in dieser einen Stelle vor. Für eine eigene Subkategorie reicht das nicht. Nicht jeder Beitrag braucht eine Subkategorie, einzelne Stellen dürfen offen bleiben.
<p>**Aber**: In der echten Forschung gibt es natürlich mehr als nur ein Interviewtranskript. In diesem Fall würde es sich lohnen, diese Überlegung für eine weitere Subkategorie nicht gleich zu verwerfen, sondern sie in Form einer Memo festzuhalten. So kann geht der Gedanke nicht verloren und kann in der Analyse weitere Interviews wiederverwendet werden!</p>
</details>

</section>

<hr style="border: none; height: 2px; background: linear-gradient(to right, transparent, #4e66bd, transparent); margin: 1.5rem 0;">
<div style="height: 15px;"></div>

<section>

#### <span style="background: linear-gradient(transparent 55%, rgb(222, 129, 36) 150%);">Kompetenzerleben (K2)</span>

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #d9730d; border-radius: 12px; padding: 0.4rem 1rem;">**K2.1 Passung der Anforderungen** </span>
<div style="height: 15px;"></div>

- **Definition:** Passung der Anforderungen beschreibt, dass die Anforderungen, die z.B. eine Aufgabenstellung oder Übung im Training beinhalten, ein für das individuelle Kind angemessenes Anforderungsniveau haben. Dies umfasst also die inhaltliche Ebene sowie die organisationale Ebene der Übungen, Aufgaben und Anforderungen im Training.
- **Codierregel:** Codiere alle Aussagen, in denen das Kind beschreibt, dass Schwierigkeit, Tempo oder Umfang einer Übung zu schwer, zu leicht oder genau passend sind.
- **Ankerzitat:** "Wenn das so schnell geht alles und ich nicht mitkomme, dann nervt das schon. Also ich fühle mich dann einfach schlecht, weil ich es nicht hinkriege, obwohl ich mich anstrenge. Und es stresst halt auch, wenn man so hektisch hin- und her rennen muss (--), also find’ ich." (Z. 46)

<details>
<summary>👉 Weitere Beiträge zu K2.1</summary>
- Z. 42: "Mh (--) manchmal ist es schon zu schnell. Äh, zum Beispiel (.) wenn wir so Reihen-Übungen machen und man direkt wieder dran ist."
- Z. 44: " [...]. Aber ähm (--) weil die Schlange so kurz ist, ist man sofort wieder dran und hat gar keine Zeit zum Durchatmen! Da kommt man total aus der Puste und (.) und ich schaff’s dann gar nicht mehr, die Arme richtig durchzustrecken, wie das halt richtig ist."
- Z. 95: "Also (--) auf jeden Fall würden wir ganz viel Aufschlag machen, weil ich da ja gut bin und das Spaß macht. Aber auch nicht nur! Auch so (.) Sachen, die ich noch nicht so kann, aber nicht zu schwer. Also so, dass man’s schafft, wenn man sich ein bisschen anstrengt."
</details>

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #d9730d; border-radius: 12px; padding: 0.4rem 1rem;">**K2.2 Rückmeldung** </span>
<div style="height: 15px;"></div>

- **Definition:** Rückmeldungen umfassen jegliches Feedback (verbal und nonverbal; von den Trainierenden, den Peers oder den Eltern/Significant Others), die das Kind im Training selbst sowie im Kontext des Trainings (inkl. Wettkämpfe, Gespräche über die Sportart) erhält.
- **Codierregel:** Codiere alle Aussagen, in denen das Kind beschreibt, wie der Trainer Leistung, Fehler oder Technik lobt, korrigiert, kommentiert oder erklärt.
- **Ankerzitat:** "Ja, letztens, da hat er erklärt, warum wir beim Aufschlag die Füße so hinstellen müssen, wegen dem Gleichgewicht und so. Das hab’ ich dann gerne gemacht, weil ich verstanden habe, warum und es dann auch echt besser gemacht habe." (Z. 30)

<details><summary>👉 Weitere Beiträge zu K2.2</summary>
- Z. 52: "Ja, schon, weil er mir dann genau gezeigt hat, was ich falsch mache. Danach habe ich die Übung halt auch echt besser gemacht so. Also mein Aufschlag hat sich so richtig dadurch verbessert, glaube ich."
- Z. 56: "Also meistens sagt er einfach, wie man’s besser machen kann. Nicht so, dass er schimpft oder so. Wenn es dann besser klappt, ist das ja auch voll gut."
- Z. 95: " Und der Trainer würde zwischendurch immer mal kurz zu einem hinkommen und was sagen, so wie: 'Das war schon gut' oder so und dann zeigen, was man noch besser machen kann."
</details>

</section>

##### Übung

> [!NOTE] **Aufgabe**
>Jetzt bist du dran! Die kodierten Einheiten der Hauptkategorie **Erleben sozialer Eingebundenheit** wurden unten bereits nach Gemeinsamkeiten in induktive Subkategorien vorsortiert.
>1. Formuliere eine **Definition** und eine **Codierregel** für die Subkategorie.
>2. Wähle ein **Ankerbeispiel** (mit Zeilennummer) aus.

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #33a02c; border-radius: 12px; padding: 0.4rem 1rem;">**K3.1** </span>
<div style="height: 15px;"></div>

- Z. 67: „Dass es einfach das Beste ist, mit allen zusammen zu spielen!"
- Z. 69: „Wir sind halt eine coole Gruppe. Also ich mag die meisten richtig gerne und wir machen auch manchmal sogar so auch was zusammen in der Freizeit. Das Training macht mit denen gleich zehn Mal mehr Spaß!."
- Z. 73: „Am Anfang war das schon einschüchternd, weil die sich alle schon länger kennen und ich da nicht so richtig dazugehört habe."
- Z. 87: "[...] es ist halt schon alles eher so lustig und locker bei uns. Wäre auch voll blöd, wenn es so nur ernst wäre. Wir lachen ganz viel zusammen, auch mit dem Trainer."
- Z. 75: „Die haben mich richtig mit einbezogen und mir die Bälle zugespielt, das war irgendwie schön."

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #33a02c; border-radius: 12px; padding: 0.4rem 1rem;">**K3.2** </span>
<div style="height: 15px;"></div>

- Z. 81: „Also wenn zum Beispiel, ähm (--) jemand was nicht so gut kann, zeigen die anderen das manchmal auch. Ich habe letztens da ’ner anderen meinen kleinen Trick für’s Baggern gezeigt. Hat danach auch besser geklappt!"
- Z. 83: „Die sagen dann oft so ‚Nicht schlimm, nächstes Mal!‘, das hilft eigentlich auch und man fühlt sich viel besser danach."

<span style="display: inline-block; font-size: 1.1em; font-weight: bold; border: 2px solid #33a02c; border-radius: 12px; padding: 0.4rem 1rem;">**K3.3** </span>
<div style="height: 15px;"></div>

- Z. 77: „Die ganze Mannschaft hat danach total gejubelt, das war richtig cool!"
- Z. 79: „MEGA gut, also da fühlt man sich schon irgendwie wichtig so für’s Team auch. Ich wollte direkt noch viel besser spielen!"
- Z. 91: „Also letztens hatte ich ein richtig schlechtes Spiel und war ziemlich niedergeschlagen. Da hat er mich nach dem Spiel kurz beiseitegenommen und gefragt, ob alles okay ist. Das war schon nett von ihm."
- Z. 95: „Und wenn wir dann spielen, dass die anderen halt auch so mitjubeln, wenn was klappt, so wie beim Turnier. Das ist schon richtig nice, wenn man merkt, dass die sich mitfreuen."
<div style="height: 15px;"></div>

<div style="border-left: 6px solid #33a02c; background: rgb(230, 253, 229); border-radius: 8px; padding: 0.7rem 1.2rem;">
✏️ **Trage deine Ergebnisse in die Tabelle ein und vergleiche anschließend mit der Musterlösung!**
</div>


| Subkategorie | Bezeichnung | Definition | Codierregel | Ankerbeispiel |
|---|---|---|---|---|
| K3.1 | <textarea rows="2" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> | 
| K3.2 | <textarea rows="2" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> | <textarea rows="3" style="width:100%;"></textarea> | <textarea rows="3" style="width:100%;"></textarea> | 
| K3.3 | <textarea rows="2" style="width:100%;"></textarea> | <textarea rows="2" style="width:100%;"></textarea> | <textarea rows="4" style="width:100%;"></textarea> | <textarea rows="4" style="width:100%;"></textarea> |
<details>
<summary><b>👉 Musterlösung anzeigen</b></summary>

| Subkategorie | Bezeichnung | Definition | Codierregel | Ankerbeispiel |
|---|---|---|---|---|
| K3.1 | Zugehörigkeit und Gruppenklima | Zugehörigkeit und Gruppenklima umfasst die Atmosphäre sowie die Stimmung des soozialen Miteinanders im Training. | Codiere alle Aussagen, in denen das Kind beschreibt, ob es zur Gruppe dazugehört, wie die Stimmung im Team ist und ob Team oder Trainer es anerkennen, beachten oder sich ihm persönlich zuwenden. | „Die haben mich richtig mit einbezogen und mir die Bälle zugespielt, das war irgendwie schön.“ (Z. 87) |
| K3.2 | Unterstützung | Unterstützung umfasst ein zugewandtes und nicht-zugewandtes Verhalten der Trainierenden sowie der Mittrainierenden gegenüber dem interviewten Kind im Training. dies kann helfend oder hindernd sein. | Codiere alle Aussagen, in denen das Kind beschreibt, dass Mitspielende ihm helfen, Tipps oder Zuspruch geben, oder dass es selbst anderen hilft. | „Die sagen dann oft so ‚Nicht schlimm, nächstes Mal!‘, das hilft eigentlich auch und man fühlt sich viel besser danach." (Z. 83) |
| K3.3 | Wertschätzung und Beziehungen | Wertschätzung und Beziehungen umfasst das Verhalten der Trainierenden sowie der Mittrainierenden gegenüber dem interviewten Kind, welches sich auf die soziale Beziehung zwischen ihnen bezieht. | Kodiere alle Aussagen, in denen das Kind beschreibt, dass Team oder Trainer es anerkennen, beachten oder sich ihm persönlich zuwenden. | „MEGA gut, also da fühlt man sich schon irgendwie wichtig so für’s Team auch. Ich wollte direkt noch viel besser spielen!" (Z. 79) |
</details>

<details>
<summary>❗ Grenzälle</summary>

Dieser Beiträge passen nicht eindeutig:
- Z. 85: „Meistens suche ich mir [Name] aus, weil wir uns schon lange kennen und gut verstehen. Zu zweit macht das auch mehr Spaß als alleine, weil man sich gegenseitig helfen kann." Zugehöigkeit (Partnerwahl) (K3.1) oder Unterstützung (K3.2)
Solche Fälle sind normal. Wichtig ist, dass du begründen kannst, welchen Schwerpunkt du siehst, und dass die Entscheidung im Team einheitlich getroffen wird.
</details>

---

### Schritt 6: Zweites Codieren des kompletten Materials

> [!TIP] **Im Datensatz**
>Feincodierung: Das gesamte Datenmaterial wird nun nochmals mit dem vollständig ausdifferenzierten Kategoriensystem (Haupt- + Subkategorien) codiert.


> [!NOTE] **Ergebnis**
> **Eine präzise Zuordnung aller relevanten Abschnitte im Datenmaterial.**

---

### Schritt 7: Kategorienbasierte Auswertung & Interpretation

- **Ergebnisanalyse:** 
  - Haupt- und Subkategorien in eine logische Darstellungsreihenfolge bringen.
  - Ankerzitate als Belege einbinden und wissenschaftlich interpretieren.
  - Rückbindung der Befunde an den aktuellen Forschungsstand und die ursprüngliche Forschungsfrage.

<!-- class="animate__animated animate__fadeIn" -->
Ein gut geführter **Codierleitfaden** ist bereits die halbe Miete für das finale Aufschreiben der Ergebnisse: Durch Definitionen, Codierregeln und Ankerbeispiele liegen schon zentrale Textbausteine vor, die nun in eine typische Struktur für das Ergebniskapitel einer qualitativen Arbeit überführt werden.

<div style="background: #f8fafc; border-left: 4px solid #3182ce; border-radius: 0 10px 10px 0; padding: 1rem 1.3rem; margin: 1.1rem 0;">
  <div style="font-size: 0.92em; font-weight: 700; color: #1e3a5f; margin-bottom: 0.5rem;">🗂️ Typischer Aufbau eines qualitativen Ergebniskapitels</div>
  <p style="margin: 0 0 0.6rem 0; font-size: 0.9em; color: #334155;">
    Zunächst wird das Kategoriensystem (Haupt- und Subkategorien) in einer übersichtlichen Abbildung dargestellt, die eine Antwort auf die Forschungsfrage strukturiert. Danach folgt die erste Hauptkategorie mit einer kurzen Beschreibung und darunter nacheinander jede Subkategorie nach dem Schema <strong>Beschreibung → Ankerzitat → Interpretation</strong> – anschließend genauso mit der zweiten und weiteren Hauptkategorien:
  </p>
  <ul style="margin: 0; padding-left: 1.2rem; font-size: 0.88em; color: #2d3748; line-height: 1.55;">
    <li><strong>4. Ergebnisse</strong> <em>[kurze Nennung aller Hauptkategorien, ggf. Wiederholung der Forschungsfrage und Verweis auf die Übersichtsabbildung]</em></li>
    <li><strong>4.1 Hauptkategorie 1</strong> <em>[Beschreibung von HK1]</em></li>
    <li><strong>4.1.1 Subkategorie 1.1</strong> <em>[Beschreibung, Ankerzitat, Interpretation]</em></li>
    <li><strong>4.1.2 Subkategorie 1.2</strong> <em>[Beschreibung, Ankerzitat, Interpretation]</em> …</li>
    <li><strong>4.2 Hauptkategorie 2</strong> <em>[Beschreibung von HK2]</em></li>
    <li><strong>4.2.1 Subkategorie 2.1</strong> <em>[Beschreibung, Ankerzitat, Interpretation]</em></li>
    <li><strong>4.2.2 Subkategorie 2.2</strong> <em>[Beschreibung, Ankerzitat, Interpretation]</em> …</li>
  </ul>
</div>

<!-- class="animate__animated animate__fadeInUp" -->
> **Ergebnisse vs. Diskussion – zwei gängige Wege:** In wissenschaftlichen Arbeiten wird unterschiedlich gehandhabt, ob der Vergleich mit dem theoretischen Forschungsstand und die weiterführende Diskussion bereits direkt in das Ergebniskapitel integriert werden oder erst im Diskussionskapitel erfolgen. Für beide Vorgehensweisen gibt es gute Argumente (z. B. Lesefluss und unmittelbare Einordnung vs. klare Trennung von empirischem Befund und theoretischer Deutung). Entscheidend ist weniger, welchen Weg du wählst, sondern dass du dich bewusst festlegst und **stringent bei deiner Entscheidung bleibst**.

#### Das Beispielinterview

<div style="height: 15px;"></div>
<div style="border: 2px solid #ebe82b; border-radius: 12px; padding: 0.8rem 1.3rem;">
❓ Unsere Forschungsfrage<br>
Welche Bedingungen und Handlungen erleben Kinder im Training als motivationsfördernd?
</div>


##### Unser finaler Codierleitfaden

| Kategorie | Subkategorie | Definition | Codierregel | Ankerbeispiel |
|---|---|---|---|---|
| **K1 Autonomieerleben** | **K1.1 Wahl- und Mitbestimmungsmöglichkeiten** | Wahl- und Mitbestimmungsmöglichkeiten sind Momente sowie Strukturen im Training sowie in dessen Kontext, in denen und durch die die teilnehmenden Kinder selbst mitgestalten können. Ihnen werden sowohl individuelle als auch strukturelle Entscheidungen übertragen. | Codiere alle Aussagen, in denen das Kind beschreibt, dass es etwas auswählen, abstimmen oder selbst entscheiden darf. | Wenn wir da so die Wahl haben, so zwischen Pritschen und Baggern zum Beispiel auch, ähm (.) dann ist das alles ein bisschen entspannter. Ich kann dann halt das machen, was mir am meisten Spaß macht, also Pritsche ich dann oft. (Z. 24) | 
| **K1 Autonomieerleben** | **K1.2 Fremdbestimmung und fehlender Einfluss** | Fremdbestimmung und fehlender Einfluss sind Momente sowie Strukturen im Training sowie in dessen Kontext, in denen und bei denen die teilnehmenden Kinder nicht selbst mitgestalten können. Für sie werden sowohl individuelle oder strukturelle Entscheidungen von anderen (z.B. den Trainierenden) getroffen. | Codiere alle Aussagen, in denen das Kind beschreibt, dass andere über Inhalte und Abläufe bestimmen, ohne dass es mitentscheiden kann, oder in denen es sich mehr Mitsprache wünscht. | "Aber manchmal würde ich schon gern mehr mitentscheiden. Letztens wollte ich lieber erstmal Baggern üben, aber dann hieß es einfach: ‚Wir machen jetzt Aufschlag.‘. Da kann man dann nichts machen, schon doof. (Z. 18) |
| **K2 Kompetenzerleben** | **K2.1 Passung der Anforderungen** | Passung der Anforderungen beschreibt, dass die Anforderungen, die z.B. eine Aufgabenstellung oder Übung im Training beinhalten, ein für das individuelle Kind angemessenes Anforderungsniveau haben. Dies umfasst also die inhaltliche Ebene sowie die organisationale Ebene der Übungen, Aufgaben und Anforderungen im Training. | Codiere alle Aussagen, in denen das Kind beschreibt, dass Schwierigkeit, Tempo oder Umfang einer Übung zu schwer, zu leicht oder genau passend sind. | "Wenn das so schnell geht alles und ich nicht mitkomme, dann nervt das schon. Also ich fühle mich dann einfach schlecht, weil ich es nicht hinkriege, obwohl ich mich anstrenge. Und es stresst halt auch, wenn man so hektisch hin- und her rennen muss (--), also find’ ich." (Z. 46) |
| **K2 Kompetenzerleben** | **K2.2 Rückmeldung** | Rückmeldungen umfassen jegliches Feedback (verbal und nonverbal; von den Trainierenden, den Peers oder den Eltern/Significant Others), die das Kind im Training selbst sowie im Kontext des Trainings (inkl. Wettkämpfe, Gespräche über die Sportart) erhält. | Codiere alle Aussagen, in denen das Kind beschreibt, wie der Trainer Leistung, Fehler oder Technik lobt, korrigiert, kommentiert oder erklärt. | "Ja, letztens, da hat er erklärt, warum wir beim Aufschlag die Füße so hinstellen müssen, wegen dem Gleichgewicht und so. Das hab’ ich dann gerne gemacht, weil ich verstanden habe, warum und es dann auch echt besser gemacht habe." (Z. 30) |
| **K3 Erleben sozialer Eingebundenheit** | **K3.1 Zugehörigkeit und Gruppenklima** | Zugehörigkeit und Gruppenklima umfasst die Atmosphäre sowie die Stimmung des soozialen Miteinanders im Training. | Codiere alle Aussagen, in denen das Kind beschreibt, ob es zur Gruppe dazugehört, wie die Stimmung im Team ist und ob Team oder Trainer es anerkennen, beachten oder sich ihm persönlich zuwenden. | „Die haben mich richtig mit einbezogen und mir die Bälle zugespielt, das war irgendwie schön.“ (Z. 87) |
| **K3 Erleben sozialer Eingebundenheit** | **K3.2 Unterstützung** | Unterstützung umfasst ein zugewandtes und nicht-zugewandtes Verhalten der Trainierenden sowie der Mittrainierenden gegenüber dem interviewten Kind im Training. dies kann helfend oder hindernd sein. | Codiere alle Aussagen, in denen das Kind beschreibt, dass Mitspielende ihm helfen, Tipps oder Zuspruch geben, oder dass es selbst anderen hilft. | „Die sagen dann oft so ‚Nicht schlimm, nächstes Mal!‘, das hilft eigentlich auch und man fühlt sich viel besser danach." (Z. 83) |
| **K3 Erleben sozialer Eingebundenheit** | **K3.3 Wertschätzung und Beziehungen** | Wertschätzung und Beziehungen umfasst das Verhalten der Trainierenden sowie der Mittrainierenden gegenüber dem interviewten Kind, welches sich auf die soziale Beziehung zwischen ihnen bezieht. | Kodiere alle Aussagen, in denen das Kind beschreibt, dass Team oder Trainer es anerkennen, beachten oder sich ihm persönlich zuwenden. | „MEGA gut, also da fühlt man sich schon irgendwie wichtig so für’s Team auch. Ich wollte direkt noch viel besser spielen!" (Z. 79) |

##### Übersichtsabbildung der Kategorien zur Forschungsfrage

<div lang="de" style="margin: 1.5em 0; font-family: system-ui, -apple-system, 'Segoe UI', sans-serif;">
  <svg viewBox="0 0 860 410" width="100%" style="max-width: 860px; height: auto; display: block; margin: 0 auto;" role="img" aria-label="Übersicht der Haupt- und Subkategorien zur Forschungsfrage: Welche Bedingungen und Handlungen erleben Kinder im Training als motivationsfördernd?">
    <!-- Forschungsfrage oben -->
    <rect x="70" y="14" width="720" height="62" rx="12" fill="#eff6ff" stroke="#2563eb" stroke-width="2" />
    <text x="430" y="36" text-anchor="middle" font-size="11.5" font-weight="700" fill="#2563eb">FORSCHUNGSFRAGE</text>
    <text x="430" y="57" text-anchor="middle" font-size="14" font-weight="700" fill="#1e293b">„Welche Bedingungen und Handlungen erleben Kinder im Training als motivationsfördernd?“</text>

    <!-- Verbindungslinien von Forschungsfrage zu K1, K2, K3 -->
    <line x1="430" y1="76" x2="430" y2="102" stroke="#94a3b8" stroke-width="2" />
    <line x1="155" y1="102" x2="705" y2="102" stroke="#94a3b8" stroke-width="2" />
    <line x1="155" y1="102" x2="155" y2="122" stroke="#94a3b8" stroke-width="2" />
    <line x1="430" y1="102" x2="430" y2="122" stroke="#94a3b8" stroke-width="2" />
    <line x1="705" y1="102" x2="705" y2="122" stroke="#94a3b8" stroke-width="2" />

    <!-- K1 Autonomieerleben -->
    <rect x="30" y="122" width="250" height="44" rx="10" fill="#2b6cb0" />
    <text x="155" y="149" text-anchor="middle" font-size="13" font-weight="700" fill="#ffffff">K1 Autonomieerleben</text>
    <line x1="155" y1="166" x2="155" y2="275" stroke="#93c5fd" stroke-width="2" />

    <line x1="155" y1="205" x2="173" y2="205" stroke="#93c5fd" stroke-width="2" />
    <rect x="173" y="182" width="107" height="46" rx="8" fill="#f0f7ff" stroke="#60a5fa" stroke-width="1.5" />
    <text x="226" y="201" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">K1.1 Wahl- &amp;</text>
    <text x="226" y="215" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">Mitbestimmung</text>

    <line x1="155" y1="262" x2="173" y2="262" stroke="#93c5fd" stroke-width="2" />
    <rect x="173" y="239" width="107" height="46" rx="8" fill="#f0f7ff" stroke="#60a5fa" stroke-width="1.5" />
    <text x="226" y="258" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">K1.2 Fremdbestim-</text>
    <text x="226" y="272" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">mung &amp; Einfluss</text>

    <!-- K2 Kompetenzerleben -->
    <rect x="305" y="122" width="250" height="44" rx="10" fill="#2b6cb0" />
    <text x="430" y="149" text-anchor="middle" font-size="13" font-weight="700" fill="#ffffff">K2 Kompetenzerleben</text>
    <line x1="430" y1="166" x2="430" y2="275" stroke="#93c5fd" stroke-width="2" />

    <line x1="430" y1="205" x2="448" y2="205" stroke="#93c5fd" stroke-width="2" />
    <rect x="448" y="182" width="107" height="46" rx="8" fill="#f0f7ff" stroke="#60a5fa" stroke-width="1.5" />
    <text x="501" y="201" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">K2.1 Passung der</text>
    <text x="501" y="215" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">Anforderungen</text>

    <line x1="430" y1="262" x2="448" y2="262" stroke="#93c5fd" stroke-width="2" />
    <rect x="448" y="239" width="107" height="46" rx="8" fill="#f0f7ff" stroke="#60a5fa" stroke-width="1.5" />
    <text x="501" y="258" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">K2.2 Rückmeldung</text>
    <text x="501" y="272" text-anchor="middle" font-size="10.5" fill="#3b6998">(Feedback)</text>

    <!-- K3 Soziale Eingebundenheit -->
    <rect x="580" y="122" width="250" height="44" rx="10" fill="#2b6cb0" />
    <text x="705" y="149" text-anchor="middle" font-size="13" font-weight="700" fill="#ffffff">K3 Soziale Eingebundenheit</text>
    <line x1="705" y1="166" x2="705" y2="332" stroke="#93c5fd" stroke-width="2" />

    <line x1="705" y1="205" x2="723" y2="205" stroke="#93c5fd" stroke-width="2" />
    <rect x="723" y="182" width="107" height="46" rx="8" fill="#f0f7ff" stroke="#60a5fa" stroke-width="1.5" />
    <text x="776" y="201" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">K3.1 Zugehörigkeit</text>
    <text x="776" y="215" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">&amp; Gruppenklima</text>

    <line x1="705" y1="262" x2="723" y2="262" stroke="#93c5fd" stroke-width="2" />
    <rect x="723" y="239" width="107" height="46" rx="8" fill="#f0f7ff" stroke="#60a5fa" stroke-width="1.5" />
    <text x="776" y="258" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">K3.2 Unterstützung</text>
    <text x="776" y="272" text-anchor="middle" font-size="10.5" fill="#3b6998">(Peers / Leitung)</text>

    <line x1="705" y1="319" x2="723" y2="319" stroke="#93c5fd" stroke-width="2" />
    <rect x="723" y="296" width="107" height="46" rx="8" fill="#f0f7ff" stroke="#60a5fa" stroke-width="1.5" />
    <text x="776" y="315" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">K3.3 Wertschätzung</text>
    <text x="776" y="329" text-anchor="middle" font-size="11" font-weight="700" fill="#1e3a5f">&amp; Beziehungen</text>

    <!-- Fußnote zur Einordnung -->
    <text x="430" y="388" text-anchor="middle" font-size="11.5" fill="#475569">Ermöglichende und hemmende Bedingungen bzw. Handlungen im Training wirken auf drei zentrale Erlebensbereiche.</text>
  </svg>
</div>

##### Beispiel: Aufschreiben einer Subkategorie im Ergebnisteil

<div style="background: #ffffff; border: 1px solid #cbd5e1; border-radius: 12px; padding: 1.2rem 1.4rem; margin: 1rem 0;">
  <div style="font-size: 0.82em; font-weight: 700; text-transform: uppercase; letter-spacing: 0.04em; color: #2b6cb0; margin-bottom: 0.5rem;">Beispiel für den Textaufbau im Ergebniskapitel (mit Belassen des Vergleichs mit dem theoretischen Hintergrund ausschließlich in der Diskussion)</div>
  <h6 style="margin: 0 0 0.75rem 0; font-size: 1em; color: #0f172a;">4.1.1 Wahl- und Mitbestimmungsmöglichkeiten (K1.1)</h6>

  <p style="margin: 0 0 0.7rem 0; font-size: 0.92em; color: #334155; line-height: 1.6;">
    <strong>Beschreibung:</strong> Die Subkategorie <em>Wahl- und Mitbestimmungsmöglichkeiten</em> umfasst Trainingsmomente und -strukturen, in denen das befragte Kind selbst auswählen, abstimmen oder mitgestalten kann sowohl bei einzelnen Übungselementen als auch bei der Gestaltung des Trainingsablaufs. Die Kinder beschreiben solche Momente als motivationsfördernd, wie folgendes Ankerzitat verdeutlichen soll:
  </p>

  <blockquote style="margin: 0 0 0.7rem 0; padding: 0.65rem 1rem; background: #f8fafc; border-left: 3px solid #2b6cb0; border-radius: 0 6px 6px 0; font-size: 0.9em; color: #1e293b; line-height: 1.55;">
    „Wenn wir da so die Wahl haben, so zwischen Pritschen und Baggern zum Beispiel auch, ähm (.) dann ist das alles ein bisschen entspannter. Ich kann dann halt das machen, was mir am meisten Spaß macht, also Pritsche ich dann oft.“ (Z. 24)
  </blockquote>

  <p style="margin: 0; font-size: 0.92em; color: #334155; line-height: 1.6;">
     Die Aussage zeigt, dass Wahlmöglichkeiten in der Übungsauswahl von dem Kind mit einer geringeren Anspannung („ein bisschen entspannter“) und unmittelbarer Freude („was mir am meisten Spaß macht“) verknüpft werden. Indem das Kind selbst entscheiden kann, welche Technik es bevorzugt übt, entsteht eine positive emotionale Färbung der Trainingssituation, die das freiwillige Dranbleiben an der Aufgabe stützt. <em>(Hinweis: Die theoretische Rückbindung an die Selbstbestimmungstheorie und den Forschungsstand erfolgt hier erst im anschließenden Diskussionskapitel.)</em>
  </p>
</div>

---

## Weiterführende Auswertungsschritte

- **Über die reine Kategorienbildung hinaus:** Die inhaltlich strukturierende Inhaltsanalyse ist kein absoluter Endpunkt einer qualitativen Studie. Es können weitergehende Analyseschritte wie z.B. eine Typenbildung erfolgen.
- **Ziel der Typenbildung:** 
  - Zusammenführung mehrerer Kategorien zur Identifikation von homogenen Gruppen oder Handlungs-Typen der Fälle (in unserem Fall: interviewte Personen).
  - *Beispiel aus der Sportwissenschaft:* Identifikation von Typen von Sportlehrkräften im Umgang mit Störungen (z. B. „Der/die gelassene Organisator:in“ vs. „Der/die autoritäre Regulierer:in“).

---

### methodische Autor:innen

* **Mayring:** Sehr regelgeleiteter, klassischer Ansatz. Unterscheidet z. B. zwischen *zusammenfassender*, *explizierender* und *strukturierender* Inhaltsanalyse.
* **Kuckartz:** Fokussiert auf die *thematisch strukturierende qualitative Inhaltsanalyse*. Sehr praxistauglich und optimal abgestimmt auf CAQDAS-Software (z. B. MAXQDA).
* **Braun & Clarke (Thematic Analysis):** Sehr flexibler, reflexiver Ansatz zur Erfassung und Musterbildung von Themen im Datenmaterial (vor allem im angloamerikanischen Raum verbreitet).

---

## Check-Up: Wissenstest zur Qualitativen Inhaltsanalyse

{{1}} <section>
### 1. Ziel der Inhaltsanalyse

Was ist der primäre pragmatische Sinn einer qualitativen Inhaltsanalyse nach Früh (2004)?

[[ ]] Die statistische Überprüfung von Vorab-Hypothesen an repräsentativen Stichproben.
[[X]] Die Reduktion von Komplexität durch kriteriengeleitete Klassifizierung von Textmaterial.
[[ ]] Das bloße Abzählen von Wörtern in Transkripten.
[[?]] **Erklärung:** Das Hauptziel besteht darin, vielschichtiges Datenmaterial systematisch zu reduzieren und in aussagekräftige Kategorien einzuordnen.
</section>

{{2}} <section>
### 2. Induktive vs. Deduktive Kategorienbildung

Was unterscheidet die *deduktive* von der *induktiven* Kategorienbildung?

[[X]] Deduktive Kategorien werden vorab aus der Theorie abgeleitet, induktive direkt am empirischen Material entwickelt.
[[ ]] Induktive Kategorien entstehen vor der Datenerhebung, deduktive erst ganz am Ende.
[[ ]] Es gibt keinen Unterschied; beide Begriffe bezeichnen exakt denselben Prozess.
[[?]] **Erklärung:** Deduktiv = von der Theorie ins Material (a priori); Induktiv = aus dem empirischen Material heraus konstruiert.
</section>

{{3}} <section>
### 3. Qualitätskriterien von Hauptkategorien

Welche Eigenschaft beschreibt das Qualitätskriterium der **Trennschärfe** von Kategorien?

[[ ]] Für absolut jede Aussage im Text gibt es mindestens drei Kategorien.
[[X]] Es ist stets möglichst eindeutig, welche Kategorie einem Textabschnitt zugeordnet wird und welche nicht.
[[ ]] Die Kategorien sind besonders lang und kompliziert benannt.
[[?]] **Erklärung:** Trennschärfe sorgt dafür, dass Kategorien überschneidungsfrei gegeneinander abgegrenzt sind.
</section>

{{4}} <section>
### 4. Der Forschungszyklus nach Kuckartz

In welchem Schritt des Forschungszyklus nach Kuckartz werden die **Subkategorien** gebildet?

[[ ]] Direkt in Schritt 1 während der initiierenden Textarbeit.
[[X]] In Schritt 5, induktiv an den zuvor gebündelten Textstellen der Hauptkategorien.
[[ ]] Erst ganz am Ende nach der Verfassung des Forschungsberichts.
[[?]] **Erklärung:** Subkategorien werden in Schritt 5 induktiv aus den gesammelten Materialien der jeweiligen Hauptkategorie herausdifferenziert.
</section>

## Literatur

wird nächste Woche noch final befüllt:)

Dresing, T., & Pehl, T. (2024) Praxisbuch Interview, Transkription & Analyse. Anleitungen und Regelsysteme für qualitativ Forschende. 9. Auflage. Marburg: Eigenverlag.

Kuckartz, U., & Rädiker, S. (2022). Qualitative Inhaltsanalyse: Methoden, Praxis, Computerunterstützung (5. Aufl.). Beltz Juventa.

