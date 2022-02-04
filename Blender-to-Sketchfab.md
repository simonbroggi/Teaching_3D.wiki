Sketchfab ist ein webbasierter 3D-Modell-Viewer.

Um eigene Modelle hoch zu laden muss zuerst ein Account erstellt werden: https://www.sketchfab.com/

Das Hochladen von Modellen gibt es verschiedene Optionen:

### Drag&Drop der .blend Datei

Das hochladen von Blender Modellen ist via drag & drop der gesammten Blender Datei möglich.

Der Nachteil dabei ist, dass man nicht nur ausgewählten Inhalt der Blender Datei hochladen kann, sondern immer alles hochgeladen wird. Das ist ein Problem wenn zum Beispiel Referenzbilder als 3D Objekte in das Blender File geladen werden, oder wenn mit Hilfsobjekten gearbeitet wird, die nicht exportiert werden sollen.


### Blender Plugin für Sketchfab Export

Es gibt ein Plugin, welches in Blender installiert werden kann, um direkt aus Blender ein Modell auf Sketchfab hochzuladen.

Um es zu installieren, zuerst die zip Datei runterladen (**nicht** entpacken, Blender kann Plugins direkt von der .zip Datei installieren)

Dann in Blender `Edit/Prefferences` öffnen

[[/screenshot/blender-to-sketchfab/open-user-prefs.png]]

Links `Addons` auswählen und `Install` drücken

[[screenshot/blender-to-sketchfab/install-addon.png]]

Die zuvor runtergeladene .zip Datei auswählen und `Install Addon` drücken

[[screenshot/blender-to-sketchfab/select-addon.png]]

Das installierte Addon mit der Checkbox aktivieren.

[[screenshot/blender-to-sketchfab/enable-addon.png]]

Jetzt kann das Addon im 3D Viewport in der Sidebar (N taste drücken um die Sidebar ein / auszublenden) geöffnet werden.

Um direkt hoch zu laden mit dem zuvor erstellten Account einloggen.

[[screenshot/blender-to-sketchfab/login.png]]

Dann kann unter `Export` hochgeladen werden.

[[screenshot/blender-to-sketchfab/selection-only-export.png]]

Wenn die `Draft` checkbox aktiviert ist wird das 3D Modell nicht gleich veröffentlicht, sondern es können zuerst auf Sketchfab noch diverse Einstellungen gesetzt werden. (Diese können allerdings auch noch nach der Veröffentlichung geändert werden.)

Mit der option `Selection only` werden nur die Objekte hochgeladen die selektiert sind. So lässt sich vermeiden das alfällige Hilfsobjekte exportiert werden.

[Das exportierte Modell auf Sketchfab](https://skfb.ly/osqTU)

[Sketchfab Upload Dokumentation](https://help.sketchfab.com/hc/en-us/articles/202508836-Uploading?utm_source=website&utm_campaign=upload_hints)
