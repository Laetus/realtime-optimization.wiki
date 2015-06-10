Datum: 10.06.15
Zeit: 09:00 - 10:10

Teilnehmer: Philipp Simon Sebastian

Protokollant: Philipp

* Besprochene Themen: 
    * Zusätzliche Nebenbedingungen sind im Riccati Ansatz schwierig, da nicht notwendigerweise invertierbare Matrizen invertiert werden müssen. Lösung: Nur die states betreffende Nebenbedingungen werden als zusätzliche DGL in die Dynamik geschrieben. Somit wird die Bedingung norm(Quaternionen) = 1 auch in jedem Zeitpunkt erfüllt und nicht nur zu den diskreten Zeitschritten. -> Im Optimalsteuerungsproblem gibt es nur Nebenbedingungen für die controls, nicht für states. Dadurch wird dann auch die Riccati Rekursion einfach möglich. 
    * Aktive Menge: zu jeder Iteration werden die Ungleichungsnebenbedingungen und die entsprechenden Lagrange Multiplikatoren geprüft.