In der inferenziellen Statistik (auch: schließende Statistik) werden Hypothesen auf eine bestimmte Verteilung, auf einen Zusammenhang und auf einen signifikanten Unterschied innerhalb der betrachteten Merkmale getestet.

Die Varianzanalyse, auch ANOVA SPSS genannt (Analysis of Variance), testet den Einfluss einer unabhängigen kategorialen Variable (mit nominalem Skalenniveau) auf ein abhängiges metrisch (kardinal) skaliertes Merkmal. Da für das kardinale Merkmal die empirische Verteilung ermittelt werden kann, zählt die Varianzanalyse / ANOVA in [SPSS](https://novustat.com/statistik-glossar/spss-software.html) zu den parametrischen Testverfahren.

Nachfolgend wird zunächst der mathematische Hintergrund des Verfahrens erläutert, bevor der Ablauf einer Varianzanalyse-SPSS anhand eines Beispiels gezeigt wird.

**Sollten Sie Unterstützung bei Ihrer Auswertung mit SPSS benötigen, helfen unsere Statistiker Ihnen gerne weiter. Nutzen Sie einfach unser [Kontaktformular](https://novustat.com/anfrage.html) für eine kostenlose Beratung & ein unverbindliches Angebot – oder rufen Sie uns an**

## Die Varianzanalyse – der mathematische Hintergrund

Zunächst sei daran erinnert, dass in der [deskriptiven Statistik](https://novustat.com/statistik-glossar/univariate-statistik-in-spss.html) drei Messniveaus unterschieden werden: nominal, ordinal und metrisch (kardinal).

Während für das metrisch skalierte Merkmal die empirische Varianz anhand der Formel

![Formel_SQT](https://novustat.com/wp-content/uploads/2015/04/Formel_SQT.png.webp)<br>
ermittelt werden kann, unterteilt das unabhängige Merkmal die Stichprobe in Gruppen – für diese kann jeweils die gruppeninterne Varianz ermittelt werden.

So lässt sich die Berechnung der gesamten Varianz wie folgt zerlegen: SQT = SQE + SQR
SQR entspricht der residualen Varianz innerhalb der Gruppen, SQE der externen Varianz zwischen den Gruppen, die erst durch die Gruppenbildung auftritt.

Im Rahmen der ANOVA SPSS werden beide Größen ermittelt und daraus die Kenngröße

![Formel_VAR](https://novustat.com/wp-content/uploads/2015/04/Formel_VAR.png.webp)<br>
abgeleitet – diese gibt die Stärke des Einflusses der unabhängigen Variablen auf die abhängige Variable an.

## Die Varianzanalyse SPSS
Um für die Varianzanalyse SPSS zu nutzen, wird der Pfad: „Analysieren → [Mittelwerte](https://novustat.com/statistik-glossar/univariate-statistik-in-spss.html) vergleichen → Einfaktorielle Varianzanalyse“ gewählt.

![Vari_Pfad-300x120](https://novustat.com/wp-content/uploads/2015/04/Vari_Pfad-300x120.png.webp)<br>

Nach der Bestätigung werden das metrische abhängige Merkmal und das nominal (oder ordinal) skalierte unabhängige Merkmal (Faktor) aus der Liste gewählt, hier konkret das Einkommen als abhängige Variable und die Zufriedenheit mit dem Job als Faktorvariable.

![Vari-300x167](https://novustat.com/wp-content/uploads/2015/04/Vari-300x167.png.webp)<br>

In der ersten Spalte der Ausgabetabelle der Varianzanalyse SPSS finden sich die erklärten Quadratsummen SQE, SQR und SQT, in der letzten Spalte die Signifikanz.
Da der Wert unterhalb von 5% liegt, kann die Nullhypothese verworfen und damit angenommen werden, dass die Zufriedenheit mit dem Job einen signifikanten Einfluss auf das jährliche Einkommen hat.

## Weiterführende Links

[Uni Würzburg – Varianzanalyse – ANOVA](https://www.uni-wuerzburg.de/fileadmin/10040800/user_upload/hain/SPSS/ANOVA.pdf)

[Uni Zürich – Einfaktorielle Varianzanalyse (ohne Messwiederholung)](https://www.methodenberatung.uzh.ch/de/datenanalyse_spss/unterschiede/zentral/evarianz.html)