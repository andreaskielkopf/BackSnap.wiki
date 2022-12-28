Willkommen im BackSnap-Wiki!

Hier ist Platz für eine Wunschliste:

* Snapshots auf Backup-Medium löschen, wenn der Speicherplatz knapp wird
   Mögliche Strategien sind:
   * Es bleiben nur die Snapshots übrig, die sich tatsächlich auf dem PC befinden

     Dies ist nur eine Sicherung. Wir müssen nicht mehr Schnappschüsse als auf dem PC speichern.
     Die Snapshots auf dem PC werden bereits von snapper-config oder Timeshift verwaltet.
    
   * Löschen zwischenzeitlicher Snapshots, die nicht mehr auf dem PC vorhanden sind.

     Dies kann einige Metadaten und ein wenig Platz sparen (täglich wechselnde Dinge wie Caches ...).
     Und es hält die schiere Anzahl der Snapshots niedrig.

   * Löschen jedes ältesten Snapshots, wenn er nicht mehr auf dem PC vorhanden ist

     Dies kann viel Platz sparen, da der älteste Snapshot viele veraltete Daten enthält.