Idol Showdown Access 1.2.0
==========================

English first, German below. / Deutsche Anleitung weiter unten.

Accessibility mod for Idol Showdown: spoken menus, character select, opponent
locator sounds, warning sounds and spoken on-screen texts. For blind players,
with controller or keyboard.


NEW IN VERSION 1.2.0
--------------------
- The opponent locator follows the fighting-game standard of all Grybyx mods:
  the pitch shows the opponent's health (high = full, low = weakened), the
  tempo shows the distance, in the air the sound is higher and rises.
- Side switch: three bright bells from the opponent's new direction (instead
  of the noise). Optionally also "Opponent left/right".
- New: short falling tone from the opponent's side when they crouch.
- New: bright double tone when the fight starts ("Go").
- Every sound group has its own volume (0 to 200 percent). The opponent
  locator volume is independent of the volume of all sounds.
- New option "Swap left and right", in case fight sounds are reversed.
- Announcements: "Final round", "Perfect", "Time over", "Opponent weakened".
- F5 also tells the opponent's position and stance (standing, crouching, in
  the air).
- The mod menu is locked in online mode (it would stop the game).
- The fight part of the mod menu is split into "Opponent locator", "Fight
  sounds" and "Fight announcements".
- One bilingual README instead of two files.
- After this update the mod menu opens once by itself.

Not yet tested in the game: crouch tone, fight start tone, the new locator
pitch, "Perfect", "Time over" and "Final round".


INSTALLATION
------------
1. Open the Idol Showdown game folder.
   In Steam: right-click Idol Showdown, Manage, Browse local files.
   IdolShowdown.exe is in this folder.
2. Unpack the whole content of this ZIP archive into exactly this folder.
   If Windows asks whether to replace files: yes.
3. Run IdolShowdownAccess_Installieren.bat in the game folder.
   It downloads two small ZIP files from unity.bepinex.dev once: the complete
   .NET and Unity libraries. The game ships stripped libraries; without the
   complete ones it hangs at the epilepsy warning with the mod. At the end it
   says "Installation complete". Run it again after every update.
4. Start Idol Showdown through Steam as usual. While loading, the mod says
   "Idol Showdown Access 1.2.0 loaded".

If the download fails, download these two files yourself:
  https://unity.bepinex.dev/corlibs/2020.3.49.zip
  https://unity.bepinex.dev/libraries/2020.3.49.zip
From the first, unpack all DLL files; from the second only UnityEngine.dll and
the UnityEngine.<Name>Module.dll files, into the folder unstripped_corlib in the
game folder.

Speech needs at least one 32-bit SAPI voice (e.g. Microsoft David or Zira
Desktop for English, Microsoft Hedda Desktop for German). They come with
Windows.


LANGUAGE AND VOICE
------------------
All announcements use the 32-bit Windows speech (SAPI), independent of your
screen reader. The small helper ISAccessSapi32.exe runs in the background for
this, because the 64-bit game cannot load the 32-bit voices itself. In the mod
menu you can switch to output through your screen reader (NVDA, JAWS).

The mod speaks the game's language: if the game runs in English, announcements
and mod menu are English and an English voice speaks. German is used when the
game runs in German. A fixed language can be chosen in the mod menu. Choose the
voice under "Voice for <language>"; it is remembered per language.

A new announcement, such as a newly selected menu item, always interrupts the
previous one. Control on its own stops any announcement.

Audio ducking: while the mod speaks, the game gets quieter (default 60 percent)
and then fades back. The mod sounds stay loud.


THE MOD MENU
------------
Open: F11, or hold the View button on the controller. During an offline fight
the mod pauses the game first. It opens by itself at the first start and after
updates with new entries. In online mode it is locked.

  Up / Down              Select entry (controller also LB / RB)
  Left / Right           Change value (controller also X to decrease)
  Enter, Space, A        Toggle, trigger, open submenu
  Backspace, Escape, B   Up one level; on the main level: discard
  F1 or Y                Explain entry
  F11                    Save and close
  Home / End             First / last entry
  Control                Stop speech

Main level:
- Mod enabled
- Language and voice: mod language, speech output, voice for the current
  language, speech rate, voice volume, ducking while speaking, ducking for
  sounds, game volume while ducking
- Reading: spoken menus, position in menus, descriptions and dialog texts,
  character select with jumping cursor, dialogues, tutorial and notices
- Opponent locator: locator sound and its volume, pitch shows opponent's
  health, announce side switch (off, bells, bells and speech) and its volume,
  sound when the opponent crouches and its volume, swap left and right, your
  side in local versus
- Fight sounds: fight start, corner, projectiles, invincibility, big damage
  (from percent), health warnings and heartbeat (below percent), each with its
  own volume
- Fight announcements: rounds, time and result; opponent health; super, burst
  and collab ready
- Sounds and volume: volume of all sounds, play sounds in the menu, play all
  sounds
- Controls: controller shortcuts, buttons for status, opponent position,
  repeat and stop speech (with Xbox and PlayStation names), hear key bindings
- Advanced: open the menu at every start, detailed log
- Donation: opens https://buymeacoffee.com/blindretrogamer/
- Accessibility Mods by Grybyx: opens https://github.com/grybyx/
- Save and close
- Discard: restores all values to how they were when the menu opened


KEYS IN THE GAME
----------------
Keyboard:
  Control  stop speech (always, also with JAWS)
  F1       help
  F2       details: info and stats of the character in character select, the
           menu item with its description, the current tutorial task
  F5       match status: your health, opponent, opponent's position and
           stance, time, rounds, super, burst, collab
  F6       opponent position: left or right, distance, standing, crouching or
           in the air, corner
  F7       locator sound on or off
  F8       whole mod on or off
  F9       repeat last announcement
  F10      stop speech
  F11      mod menu

Controller (Xbox names, PlayStation in brackets; changeable in the mod menu):
  Tap View (Share)            match status in a fight, otherwise details
  Hold View (Share)           mod menu
  Press left stick (L3)       opponent position in a fight, otherwise repeat
  Press right stick (R3)      repeat last announcement
  Stop speech                 off by default, choose in the mod menu


CHARACTER SELECT
----------------
The game's free cursor snaps: each direction press jumps to the next character
or button and its name is announced. A short low tone marks the edge. Confirm
selects. Then: costume (up/down, left/right changes page), collab partner
(up/down), then "Ready" with character and partner. F2 or View: description and
stats of the character.


SOUNDS IN A FIGHT
-----------------
Fight start ("Go"): bright rising double tone. All other sounds start only
then and end with the round.
- Opponent on the ground: round plop from their direction. The closer, the
  faster. The pitch shows their health: high = full, low = weakened.
- Opponent in the air: the same sound higher and rising.
- Opponent right next to you: rough buzz from the center.
- Side switch: three bright bells from the opponent's new direction.
- Opponent crouches: short falling tone from their side.
- Corner: two dull knocks on the side of the wall.
- Opponent's projectile: two hard short beeps from their side.
- You are invincible: two bright chimes; end: soft falling tone. Super armor:
  metallic clink.
- Big damage in one combo (default from 15 percent): deep impact, then e.g.
  "Minus 23 percent".
- Critical health (default below 25 percent): heartbeat, faster below
  10 percent.
Announcements: "Bijou versus Fubuki. Round 1", "Final round", round won or
lost with score, "Perfect", "Time over", victory or defeat, 30 and 10 seconds
left, half health, health critical, opponent below half, opponent weakened,
super ready, burst ready, collab call-in ready, off-collab ready.
In the mod menu under "Sounds and volume, Play all sounds" you hear every sound
with an explanation.


COLLAB PARTNER IN A FIGHT
-------------------------
- Collab call-in: hold forward and press the collab button. Costs super meter.
- Off-collab: collab button alone. Costs the colorful superchat meter.
Neither works during hit stun or block stun. F5 tells you what is ready.


ONLINE PLAY
-----------
The mod only reads the game and never changes inputs that the game sends to
the other player. In online mode the mod menu is locked, because it would stop
the game. Sounds, announcements and F-keys keep working. Playing online with
the mod is at your own risk.


REPORTING BUGS
--------------
1. In the mod menu under "Advanced", turn on the detailed log.
2. Play until the problem happens. Note the time.
3. Quit the game and run IdolShowdownAccess_Daten_sammeln.bat in the game
   folder. It puts a ZIP with date and time on your desktop.
4. Send the ZIP with one sentence about the problem.


TROUBLESHOOTING
---------------
Game hangs at the warning screen: the folder unstripped_corlib must contain
mscorlib.dll and UnityEngine.CoreModule.dll. Otherwise run the installer again.
No announcement at start: check whether BepInEx\LogOutput.log is created. If
not, BepInEx does not start (usually winhttp.dll or doorstop_config.ini is
missing).
Sounds but no speech: IdolShowdownAccessVoices.txt (plugin folder) lists the
voices found. If it is empty, a 32-bit voice is missing. In the mod menu you can
switch speech output to screen reader.
Fight sounds come from the wrong side: in the mod menu under "Opponent
locator", turn on "Swap left and right".


UNINSTALL
---------
Delete winhttp.dll in the game folder; this turns the mod off. To remove it
completely, also delete doorstop_config.ini, .doorstop_version, the folders
BepInEx and unstripped_corlib and the IdolShowdownAccess_* files.


LINKS
-----
Donation:                     https://buymeacoffee.com/blindretrogamer/
Accessibility Mods by Grybyx: https://github.com/grybyx/
Source code:                  https://github.com/grybyx/Idol-Showdown-Access
Game on Steam:                https://store.steampowered.com/app/1742020/Idol_Showdown/


LICENSES
--------
The mod is under the MIT license (BepInEx\plugins\IdolShowdownAccess\
LICENSE.txt). Bundled: BepInEx 5.4.23.2 with HarmonyX, MonoMod and Mono.Cecil,
Unity Doorstop, Tolk and the NVDA Controller Client; details in
THIRD_PARTY_NOTICES.txt and the licenses folder next to it. The mod is a fan
project and not affiliated with the game's developers.



==============================================================================
DEUTSCH
==============================================================================

Barrierefreiheits-Mod für Idol Showdown: gesprochene Menüs, Charakterauswahl,
Gegnerortung per Ton, Warntöne und vorgelesene Einblendungen. Für blinde
Spielerinnen und Spieler, mit Controller oder Tastatur.


NEU IN VERSION 1.2.0
--------------------
- Die Gegnerortung folgt dem Kampfspiel-Standard aller Grybyx-Mods: Die
  Tonhöhe zeigt die Energie des Gegners (hoch = voll, tief = geschwächt), das
  Tempo den Abstand, in der Luft klingt der Ton höher und steigt.
- Seitenwechsel: drei helle Glockentöne aus der neuen Richtung des Gegners
  (statt Rauschen). Auf Wunsch zusätzlich "Gegner links/rechts".
- Neu: kurzer, abwärts gleitender Ton von der Seite des Gegners, wenn er sich
  duckt.
- Neu: heller Doppelton bei Kampfbeginn ("Go").
- Jede Tongruppe hat eine eigene Lautstärke (0 bis 200 Prozent). Die
  Lautstärke der Gegnerortung ist unabhängig von der Lautstärke aller Töne.
- Neuer Schalter "Links und rechts vertauschen", falls Kampftöne
  seitenverkehrt sind.
- Ansagen: "Letzte Runde", "Perfekt", "Zeit abgelaufen", "Gegner geschwächt".
- F5 nennt zusätzlich Position und Haltung des Gegners (steht, duckt sich, in
  der Luft).
- Das Mod-Menü ist im Online-Modus gesperrt (es würde das Spiel anhalten).
- Der Kampfteil des Mod-Menüs ist aufgeteilt in "Gegnerortung", "Kampftöne"
  und "Kampfansagen".
- Eine zweisprachige Anleitung statt zwei Dateien.
- Nach diesem Update öffnet sich das Mod-Menü einmal von selbst.

Im Spiel noch ungetestet: Duck-Ton, Kampfbeginn-Ton, die neue Tonhöhe der
Ortung, "Perfekt", "Zeit abgelaufen" und "Letzte Runde".


INSTALLATION
------------
1. Öffne den Spielordner von Idol Showdown.
   In Steam: Rechtsklick auf Idol Showdown, Verwalten, Lokale Dateien durchsuchen.
   Dort liegt die Datei IdolShowdown.exe.
2. Entpacke den kompletten Inhalt dieses ZIP-Archivs in genau diesen Ordner.
   Wenn Windows fragt, ob Dateien ersetzt werden sollen: Ja.
3. Starte im Spielordner IdolShowdownAccess_Installieren.bat.
   Sie lädt einmalig zwei kleine ZIP-Dateien von unity.bepinex.dev: die
   vollständigen .NET- und Unity-Bibliotheken. Das Spiel bringt gekürzte
   Bibliotheken mit; ohne die vollständigen bleibt es mit dem Mod beim
   Epilepsie-Warnhinweis hängen. Am Ende: "Installation abgeschlossen".
   Nach jedem Update erneut ausführen.
4. Starte Idol Showdown wie gewohnt über Steam. Beim Laden sagt der Mod
   "Idol Showdown Access 1.2.0 geladen".

Falls der Download nicht klappt, lade diese zwei Dateien selbst herunter:
  https://unity.bepinex.dev/corlibs/2020.3.49.zip
  https://unity.bepinex.dev/libraries/2020.3.49.zip
Aus der ersten alle DLL-Dateien, aus der zweiten nur UnityEngine.dll und die
Dateien UnityEngine.<Name>Module.dll in den Ordner unstripped_corlib im
Spielordner entpacken.

Voraussetzung für die Sprache: mindestens eine 32-Bit-SAPI-Stimme (z. B.
Microsoft Hedda Desktop für Deutsch, Microsoft David oder Zira Desktop für
Englisch). Die sind bei Windows dabei.


SPRACHE UND STIMME
------------------
Alle Ansagen kommen über die 32-Bit-Windows-Sprachausgabe (SAPI), unabhängig
von deinem Screenreader. Dafür läuft der kleine Helfer ISAccessSapi32.exe im
Hintergrund, weil das 64-Bit-Spiel die 32-Bit-Stimmen nicht selbst laden kann.
Im Mod-Menü lässt sich auf Ausgabe über den Screenreader (NVDA, JAWS)
umstellen.

Der Mod spricht die Sprache des Spiels: Läuft es auf Englisch, sind Ansagen
und Mod-Menü englisch und eine englische Stimme spricht. Deutsch gibt es, wenn
das Spiel auf Deutsch läuft. Im Mod-Menü lässt sich die Sprache fest wählen.
Unter "Stimme für <Sprache>" wählst du die Stimme; sie wird je Sprache gemerkt.

Eine neue Ansage, etwa ein neu angewählter Menüpunkt, unterbricht immer die
vorherige. Strg allein bricht jede Ansage ab.

Audio-Ducking: Solange der Mod spricht, wird das Spiel leiser (Standard auf
60 Prozent) und danach sanft wieder lauter. Die Mod-Töne bleiben laut.


DAS MOD-MENÜ
------------
Öffnen: F11 oder am Controller die Ansicht-Taste gedrückt halten. Im
laufenden Offline-Kampf pausiert der Mod dabei das Spiel. Beim ersten Start
und nach Updates mit neuen Einträgen öffnet es sich einmal von selbst. Im
Online-Modus ist es gesperrt.

  Hoch / Runter          Eintrag wählen (Controller auch LB / RB)
  Links / Rechts         Wert ändern (Controller auch X für weniger)
  Eingabe, Leertaste, A  Umschalten, auslösen, Untermenü öffnen
  Rücktaste, Escape, B   Eine Ebene zurück; auf der Hauptebene verwerfen
  F1 oder Y              Eintrag erklären
  F11                    Speichern und schließen
  Pos1 / Ende            Erster / letzter Eintrag
  Strg                   Sprache stoppen

Hauptebene:
- Mod aktiv
- Sprache und Stimme: Sprache des Mods, Sprachausgabe, Stimme für die aktuelle
  Sprache, Sprechtempo, Lautstärke der Stimme, Ducking bei Sprache, Ducking bei
  Tönen, Spiel-Lautstärke beim Ducking
- Vorlesen: Sprechende Menüs, Position im Menü, Beschreibungen und
  Fenstertexte, Charakterauswahl mit springendem Cursor, Dialoge, Tutorial und
  Hinweise
- Gegnerortung: Ortungston und seine Lautstärke, Tonhöhe zeigt Energie des
  Gegners, Seitenwechsel melden (aus, Glockentöne, Glockentöne und Ansage) und
  seine Lautstärke, Ton beim Ducken des Gegners und seine Lautstärke, Links und
  rechts vertauschen, deine Seite im lokalen Versus
- Kampftöne: Kampfbeginn, Ecke, Geschosse, Unverwundbarkeit, großer Schaden
  (ab Prozent), Gesundheitswarnungen und Herzschlag (ab Prozent), jeweils mit
  eigener Lautstärke
- Kampfansagen: Runden, Zeit und Ergebnis; Gegner-Gesundheit; Super, Burst
  und Kollab bereit
- Töne und Lautstärke: Lautstärke aller Töne, Töne im Menü vorspielen, Alle
  Töne vorspielen
- Steuerung: Controller-Kürzel, Tasten für Status, Gegnerposition,
  Wiederholen und Sprache stoppen (mit Xbox- und PlayStation-Namen),
  Tastenbelegung anhören
- Erweitert: Menü bei jedem Start öffnen, Ausführliches Protokoll
- Donation: öffnet https://buymeacoffee.com/blindretrogamer/
- Accessibility Mods by Grybyx: öffnet https://github.com/grybyx/
- Speichern und schließen
- Verwerfen: stellt alle Werte auf den Stand beim Öffnen zurück


TASTEN IM SPIEL
---------------
Tastatur:
  Strg   Sprache unterbrechen (immer, auch mit JAWS)
  F1     Hilfe
  F2     Details: Infos und Werte zur Figur in der Charakterauswahl, im Menü
         der Eintrag mit Beschreibung, im Tutorial die aktuelle Aufgabe
  F5     Kampfstatus: deine Gesundheit, Gegner, Position und Haltung des
         Gegners, Zeit, Runden, Super, Burst, Kollab
  F6     Gegnerposition: links oder rechts, Entfernung, steht, duckt sich oder
         in der Luft, Ecke
  F7     Ortungston an oder aus
  F8     ganzen Mod an oder aus
  F9     letzte Ansage wiederholen
  F10    Sprache stoppen
  F11    Mod-Menü

Controller (Xbox-Namen, PlayStation in Klammern; im Mod-Menü änderbar):
  Ansicht (Share) kurz      im Kampf Kampfstatus, sonst Details
  Ansicht (Share) halten    Mod-Menü
  Linken Stick drücken (L3) im Kampf Gegnerposition, sonst Wiederholen
  Rechten Stick drücken (R3) letzte Ansage wiederholen
  Sprache stoppen           standardmäßig aus, im Mod-Menü wählbar


CHARAKTERAUSWAHL
----------------
Der freie Zeiger des Spiels rastet ein: Jeder Richtungsdruck springt zur
nächsten Figur oder Schaltfläche, ihr Name wird angesagt. Am Rand kommt ein
kurzer tiefer Ton. Bestätigen wählt. Danach: Kostüm (Hoch/Runter, Links/Rechts
blättert), Kollab-Partner (Hoch/Runter), dann "Bereit" mit Figur und Partner.
F2 oder Ansicht-Taste: Beschreibung und Werte der Figur.


TÖNE IM KAMPF
-------------
Kampfbeginn ("Go"): heller, steigender Doppelton. Alle anderen Töne starten
erst dann und enden mit der Runde.
- Gegner am Boden: runder Plopp aus seiner Richtung. Je näher, desto
  schneller. Die Tonhöhe zeigt seine Energie: hoch = voll, tief = geschwächt.
- Gegner in der Luft: derselbe Ton höher und nach oben gleitend.
- Gegner direkt bei dir: raues Schnarren aus der Mitte.
- Seitenwechsel: drei helle Glockentöne aus der neuen Richtung des Gegners.
- Gegner duckt sich: kurzer, abwärts gleitender Ton von seiner Seite.
- Ecke: zweimal dumpfes Klopfen auf der Seite der Wand.
- Geschoss des Gegners: zwei harte, kurze Töne von seiner Seite.
- Du bist unverwundbar: zwei helle Glockentöne; Ende: leiser Ton abwärts.
  Super-Rüstung: metallisches Kling.
- Großer Schaden in einer Trefferserie (Standard ab 15 Prozent): tiefer
  Einschlag, danach z. B. "Minus 23 Prozent".
- Kritische Gesundheit (Standard unter 25 Prozent): Herzschlag, unter
  10 Prozent schneller.
Ansagen: "Bijou gegen Fubuki. Runde 1", "Letzte Runde", Runde gewonnen oder
verloren mit Stand, "Perfekt", "Zeit abgelaufen", Sieg oder Niederlage, noch
30 und 10 Sekunden, Hälfte deiner Gesundheit, Gesundheit kritisch, Gegner
unter der Hälfte, Gegner geschwächt, Super bereit, Burst bereit, Kollab-Ruf
bereit, Off-Kollab bereit.
Im Mod-Menü unter "Töne und Lautstärke, Alle Töne vorspielen" hörst du alle
Töne mit Erklärung.


KOLLAB-PARTNER IM KAMPF
-----------------------
- Kollab-Ruf: Vorwärts halten und Kollab-Taste. Kostet Super-Leiste.
- Off-Kollab: Kollab-Taste allein. Kostet die bunte Superchat-Leiste.
In Treffer- oder Blockstarre geht beides nicht. F5 sagt, was bereit ist.


ONLINE SPIELEN
--------------
Der Mod liest das Spiel nur aus und ändert keine Eingaben, die das Spiel an
den anderen Spieler schickt. Im Online-Modus ist das Mod-Menü gesperrt, weil
es das Spiel anhalten würde. Töne, Ansagen und F-Tasten funktionieren weiter.
Online spielen mit dem Mod geschieht auf eigenes Risiko.


FEHLER MELDEN
-------------
1. Im Mod-Menü unter "Erweitert" das ausführliche Protokoll einschalten.
2. Spielen, bis der Fehler auftritt. Uhrzeit merken.
3. Spiel beenden und IdolShowdownAccess_Daten_sammeln.bat im Spielordner
   starten. Sie legt eine ZIP mit Datum und Uhrzeit auf den Desktop.
4. Die ZIP mit einem Satz zum Fehler schicken.


PROBLEME
--------
Spiel bleibt beim Warnhinweis hängen: Im Ordner unstripped_corlib müssen
mscorlib.dll und UnityEngine.CoreModule.dll liegen. Sonst den
Installationshelfer erneut starten.
Keine Ansage beim Start: Prüfen, ob BepInEx\LogOutput.log entsteht. Fehlt es,
startet BepInEx nicht (meist fehlt winhttp.dll oder doorstop_config.ini).
Töne, aber keine Sprache: In IdolShowdownAccessVoices.txt (Pluginordner)
stehen die gefundenen Stimmen. Ist sie leer, fehlt eine 32-Bit-Stimme. Im
Mod-Menü kann die Sprachausgabe auf Screenreader umgestellt werden.
Kampftöne kommen von der falschen Seite: Im Mod-Menü unter "Gegnerortung"
"Links und rechts vertauschen" einschalten.


DEINSTALLATION
--------------
Lösche im Spielordner winhttp.dll; dann ist der Mod abgeschaltet. Für eine
komplette Entfernung zusätzlich doorstop_config.ini, .doorstop_version, die
Ordner BepInEx und unstripped_corlib sowie die Dateien IdolShowdownAccess_*
löschen.


LINKS
-----
Donation:                     https://buymeacoffee.com/blindretrogamer/
Accessibility Mods by Grybyx: https://github.com/grybyx/
Quellcode:                    https://github.com/grybyx/Idol-Showdown-Access
Spiel auf Steam:              https://store.steampowered.com/app/1742020/Idol_Showdown/


LIZENZEN
--------
Der Mod steht unter der MIT-Lizenz (BepInEx\plugins\IdolShowdownAccess\
LICENSE.txt). Mitgeliefert werden BepInEx 5.4.23.2 mit HarmonyX, MonoMod und
Mono.Cecil, Unity Doorstop, Tolk und der NVDA Controller Client; Details in
THIRD_PARTY_NOTICES.txt und im Ordner licenses daneben. Der Mod ist ein
Fanprojekt und steht in keiner Verbindung zu den Entwicklern des Spiels.
