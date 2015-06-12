Datum: 12.06.15
Zeit: 12:00 - 13:00

Teilnehmer: Annika Benedikt (Sebastian)

Protokollant: Annika

* Besprochene Themen:
   * Reshape-Operator
   * Nebenbedingung für Quaternionen
      * in jetztiger Form als DAE im Modell enthalten
      * Lösung (des kompletten Modells) mit MATLAB-Routine (ode15i)
      * Toleranz der ODE-Löser aus MATLAB gröber einstellen (ca. 10^-4)
      * DAE-Löser braucht auch Anfangswert für die erste Ableitung
         - diesen Anfangswert x_0' zB. ausrechnen, indem man x (Lösung aus Multiple-shooting Schritt) in rechte Seite einsetzt, dabei muss Norm(q)=1 sein
   * Bewegtes Inertialsystem "in" Skifahrer?! -> Ableitungen ins Modell reinnehmen
   * Wind
      * höhere Priorität als Constraints (Penalty-Terme in der Zielfunktion)
      * erst einmal zufällige Fräfte, Drehmomente vorgeben)
      * "Fahrtwind" aus Gescheindigkeit des Skifahrers (-> bewegtes Inertialsystem)
      * Visualisierung überlegen (Pfeile auf "Boden" der Box plotten?)
   * Abstract
      * "Teaser" für die "Konferenz" (Vortrags-Tag)
      * Länge ca. 10 Sätze (wird in E-Mail noch genau festgelegt)
      * mathematische Stichworte (Riccati, Realtime) evtl. auch wichtigste Quallen
      * Beispiele vom letzten Jahr: http://www.ma.tum.de/SCoNDO/ (unter dem Zeitplan)
   * Vortrag
      * Zielpublikum: Studenten -> diese sollen weitestgehend mitkommen, angesprochen werden (Stichwort "Diskrete" als Unwissenste)
      * Betreuer stellen Fragen (ca. 15-20 min) -> Devise: "Nicht alles in den Vortrag, aber auf alles eine Antwort"
      * je mehr Fragen aus dem Publikum, desto "besser" der Vortrag (Absprechen mit andern Teams)
      * Zeigen in Präsentation (Möglichkeiten):
         * wo geht Zeit durch MATLAB-interne Funktionen verloren? -> diese sozusagen "rausrechenbar"
         * Unterschied vorberechnete Optimallösung vs. Realtime-Ansatz -> Rechenzeit, Abweichung von optimaler Trajektorie, ...
      * Zeit  für die Präsentation der Ergebnisse: < 1/2 Präsentation (ca.10 min)
      * wie Wind zeigen??? (Wie induziertes Drehmoment zeigen?)
      * Falls Skifahrer als bewegtes Bezugssystem -> genau erkären