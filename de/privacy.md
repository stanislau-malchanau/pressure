---
title: Datenschutzerklärung des Blutdrucktagebuchs
lang: de
---

# Datenschutzerklärung von Blood Pressure Diary & Report

*Dies ist eine Übersetzung. Weicht sie von der [englischen Fassung](../privacy) ab, ist die englische Fassung maßgeblich.*

Gültig ab: 2026-12-24

Diese Erklärung beschreibt, wie Blood Pressure Diary & Report (auf deinem Home-Bildschirm „Blutdruckpass“, die „App“), entwickelt von Stanislau Malchanau („wir“, „uns“), mit deinen Informationen umgeht. Kurz gesagt: **Wir erheben, verkaufen oder teilen deine personenbezogenen Daten nicht. Deine Messungen bleiben auf deinem iPhone und in Apple Health, wenn du es verbindest. Kein Blutdruck- oder Pulswert wird jemals an uns, an unsere Nutzungsanalyse oder an sonst jemanden gesendet. Die App misst keinen Blutdruck, ist kein Medizinprodukt und gibt keine medizinische Beratung.**

## 1. Daten, die die App speichert

Die App speichert Folgendes auf deinem Gerät:

- deine Messungen: den systolischen und den diastolischen Wert, den Puls, Datum, Uhrzeit und Zeitzone, den Arm, deine Haltung, ob dein Messgerät einen unregelmäßigen Puls angezeigt hat und woher die Messung stammt (eingegeben, vom Display des Messgeräts abgelesen oder aus Apple Health übernommen, mit dem Namen der App, die sie dort geschrieben hat);
- was du zu einer Messreihe hinzufügst: morgens, am Tag oder abends, vor oder nach der Einnahme eines Medikaments, eine Notiz;
- deine Messpläne (zum Beispiel 7 Tage, morgens und abends) und wie weit du damit bist;
- was du in den Einstellungen angibst: wann du aufstehst und schlafen gehst, deinen üblichen Arm und deine übliche Haltung, den Zielwert von deinem Arzt, die Namen deiner Medikamente, deine Erinnerungen, die Referenzskala, die Textgröße, Ton und Vibration, die Sperre mit Face ID;
- deinen Namen, nur wenn du ihn für den Kopf des Berichts eingibst;
- deine Antworten auf die Fragen beim ersten Start.

Gelöschte Messungen warten 30 Tage in „Zuletzt gelöscht“, damit du sie zurückholen kannst.

Viele Gesetze behandeln solche Einträge als Gesundheitsdaten. Sie verlassen dein Gerät nie, außer an die Orte, die du selbst wählst: Apple Health (Abschnitt 2) und eine Datei, die du sendest (Abschnitt 8). Wir betreiben keine Server, die deine Messungen empfangen, wir haben keinen Zugriff darauf, und die App sendet sie nie an einen Online-KI-Dienst.

## 2. Apple Health

Apple Health ist freiwillig; das Tagebuch funktioniert auch ohne. Wenn du es erlaubst,

- schreibt die App Blutdruck und Puls jeder Messung, die du in der App hinzufügst, in Apple Health;
- liest die App Blutdruck und Puls aus Apple Health, damit Messungen aus der App deines Messgeräts (zum Beispiel OMRON connect oder Withings) ins Tagebuch kommen; sie kann im Hintergrund geweckt werden, wenn eine neue Messung eintrifft;
- liest die App deine Schritte und deinen Schlaf, nur wenn du auf der Seite „Auswertung“ darum bittest, sie mit deinen Messungen zu vergleichen;
- liest die App, ob dir die Apple Watch eine Mitteilung über möglichen Bluthochdruck gesendet hat, damit sie dir eine Woche mit Messungen zu Hause anbieten kann, die du deinem Arzt zeigst.

Was die App aus Apple Health liest, bleibt auf deinem iPhone. Gesundheitsdaten werden nie für Werbung oder Marketing verwendet, nie verkauft, nie an unsere Nutzungsanalyse gesendet (Abschnitt 6), von der App nie in iCloud gespeichert (Abschnitt 3) und nie mit jemandem geteilt. Apple Health speichert und synchronisiert seine eigenen Daten gemäß der Datenschutzrichtlinie von Apple (https://www.apple.com/legal/privacy/). Was die App lesen und schreiben darf, kannst du jederzeit in den iOS-Einstellungen > „Datenschutz & Sicherheit“ > „Health“ > „Blutdruckpass“ oder in der Health-App ändern.

## 3. iCloud

Wenn du bei iCloud angemeldet bist, kann die App diejenigen ihrer Einstellungen, die nichts über deinen Blutdruck aussagen (etwa Aufsteh- und Schlafenszeiten, die Art der Erinnerungen und deinen üblichen Arm), über CloudKit von Apple in der privaten Datenbank deines eigenen iCloud-Accounts synchronisieren, damit sie auch auf einem anderen iPhone da sind. Deine Messungen, Notizen, Medikamente und den Zielwert von deinem Arzt speichert die App nie in iCloud; auf einem neuen iPhone kommen die Messungen aus Apple Health zurück, das sie selbst zwischen deinen Geräten überträgt. Wir können deine iCloud-Daten weder sehen noch lesen. Wenn sich eine Einstellung ändert, kann der Push-Dienst von Apple die App wecken, damit sie die Änderung abruft; diese Mitteilung enthält keine deiner Daten. Auch das iCloud-Backup deines iPhone kann die Daten der App enthalten, gemäß den Bedingungen von Apple.

## 4. Mitteilungen, Widgets und Live-Aktivitäten

Erinnerungen ans Messen werden auf deinem iPhone geplant, und nur, wenn du Mitteilungen erlaubst. Sie enthalten keine Werte. Widgets lesen die Daten der App auf deinem Gerät; auf dem Sperrbildschirm blenden sie Werte aus, bis das iPhone entsperrt ist.

Wenn du die Live-Aktivität für die Morgen und Abende deines Messplans einschaltest, erscheint sie zu dieser Zeit auf deinem Sperrbildschirm, auch wenn die App nicht läuft. Dafür sendet die App unserem kleinen Relay-Server das Push-Token von Apple zum Starten der Live-Aktivität, die von dir gewählten Uhrzeiten und deine Zeitzone. Es werden kein Blutdruck, kein Puls, kein Name, keine E-Mail-Adresse, kein Account und keine Gerätekennung gesendet. Zu dieser Zeit bittet der Server den Push-Dienst von Apple, die Live-Aktivität auf deinem iPhone zu starten. Der Server bewahrt das Token und den Zeitplan nur auf, solange diese Live-Aktivität eingeschaltet ist, und löscht beides, wenn du sie ausschaltest. Der Server läuft auf Cloudflare Workers; wie jeder Internetdienst sieht Cloudflare die IP-Adresse einer Anfrage, während es sie zustellt, und kann gemäß seiner eigenen Datenschutzrichtlinie (https://www.cloudflare.com/privacypolicy/) kurzlebige technische Protokolle für Sicherheit und Zuverlässigkeit aufbewahren; wir speichern diese Adresse nicht. Wenn du Live-Aktivitäten für die App in den iOS-Einstellungen ausschaltest, wird nichts gesendet.

Wenn du die App während der Pause zwischen zwei Messungen verlässt, bleibt ein Countdown auf deinem Sperrbildschirm. Damit er rechtzeitig umspringt und wieder verschwindet, sendet die App demselben Server das Push-Token dieses Countdowns, den Satz der Giraffe und die Endzeit; der Server löscht sie direkt danach. Die Werte, die du gerade eingetragen hast, verlassen dein iPhone nicht. Wenn du die Erinnerungen in der App ausschaltest, sind beide Live-Aktivitäten aus.

## 5. Käufe

Abonnements werden von Apple über den App Store verkauft und abgewickelt. Wir erhalten deine Zahlungsdaten nicht. Apple teilt der App mit, ob dein Abonnement aktiv ist, welches Abo du zu welchem Preis gewählt hast, ob die Verlängerung eingeschaltet ist und ob für deinen Apple Account ein Angebot verfügbar ist. Apple teilt außerdem unserem Relay-Server mit, wenn ein Abonnement verlängert, gekündigt, beendet oder erstattet wird; wir nutzen das nur als Statistik. Abschnitt 6 beschreibt, was davon an unsere Nutzungsanalyse geht.

## 6. Nutzungsanalyse und Absturzberichte

Um zu erfahren, welche Funktionen helfen und wo die App im Weg steht, sendet die App anonyme Nutzungssignale an TelemetryDeck, einen Analysedienst der TelemetryDeck GmbH (Augsburg, Deutschland) mit Servern in der EU. Abgesehen von der quelloffenen Godot-Engine, die die Welt der Giraffe zeichnet und nichts sendet, ist sein Code der einzige in der App, der nicht von Apple oder von uns stammt.

Ein Signal benennt eine Aktion in der App: zum Beispiel, dass ein Schritt des ersten Starts abgeschlossen wurde, was dich an anderen Tagebuch-Apps gestört hat (aus einer Liste, etwa „Werbung“ oder „Verlorene Einträge“), welcher Messplan gestartet wurde, ob Erinnerungen und Apple Health eingeschaltet wurden, dass in der App eine Messung hinzugefügt wurde (nur wie: eingegeben oder vom Display des Messgeräts abgelesen), dass eine Ansicht geöffnet oder ein Bericht geteilt wurde, dass der Abo-Bildschirm oder ein Angebot angezeigt, ein Abo ausgewählt oder ein Abonnement begonnen, verlängert, wiederhergestellt, beendet oder erstattet wurde, dass die App um eine Bewertung gebeten hat oder, als kurzer Fehlercode, dass etwas nicht funktioniert hat, etwa dass der App Store nicht geantwortet hat. Dazu kommen ein auf die Stunde gerundeter Zeitstempel und allgemeine technische Angaben: die Versionen der App und von iOS, das Gerätemodell, Sprache, Region und Zeitzone sowie Einstellungen für Anzeige und Bedienungshilfen wie Dunkelmodus oder Textgröße. Wenn ein Abonnement beginnt oder sich verlängert, enthält sein Signal außerdem das Abo, seinen in US-Dollar umgerechneten Preis, die Währung und das Land deines App Store, damit wir sehen, welche Abos gewählt werden.

Ein Signal enthält nie deinen Blutdruck, deinen Puls, deine Mittelwerte, den Zielwert von deinem Arzt, Medikamente, Notizen, den Grund, warum du das Tagebuch führst, irgendetwas, das die App aus Apple Health liest, deinen Namen, deine E-Mail-Adresse, deinen Apple Account oder deinen Standort. Deine Installation wird nur durch eine zufällige Kennung bezeichnet, die die App vor dem Senden mit einem Salt versieht und hasht, sodass die Signale nicht zu dir zurückverfolgt oder über Apps hinweg verfolgt werden können. TelemetryDeck speichert keine IP-Adressen und verwendet keine Cookies. Wir betrachten diese Signale nur als Statistik, um die App zu verbessern; wir verkaufen sie nicht, geben sie nicht an Werbetreibende weiter und nutzen sie nicht, um dich zu verfolgen. Die App enthält keinen Werbe- oder Tracking-Code und verfolgt dich nicht über andere Apps oder Websites hinweg.

Unabhängig davon kann Apple uns zusammengefasste, anonyme Nutzungsstatistiken und Absturzberichte geben, wenn du dich in den iOS-Einstellungen > „Datenschutz & Sicherheit“ > „Analyse & Verbesserungen“ dafür entscheidest, Analysedaten mit App-Entwicklern zu teilen. Sie identifizieren dich nicht.

## 7. Game Center

Wenn du bei Game Center angemeldet bist, werden Erfolge für das regelmäßige Führen des Tagebuchs und für abgeschlossene Messpläne unter deinem Game Center-Account an Game Center von Apple gemeldet und gemäß der Datenschutzrichtlinie von Apple behandelt. Ein Erfolg sagt nur, dass ein Meilenstein erreicht wurde; Blutdruck und Puls werden nicht gesendet, und es gibt keine Bestenlisten. Deine Game Center-Identität erhalten wir nicht.

## 8. Kamera, Face ID und die Dateien, die du sendest

- **Kamera.** Wenn du die Werte vom Display deines Messgeräts ablesen lässt, wird das Bild auf deinem iPhone verarbeitet, nur im Arbeitsspeicher. Es wird nie gesichert, nie zu „Fotos“ hinzugefügt und nie irgendwohin gesendet.
- **Face ID oder Touch ID.** Wenn du das Tagebuch sperrst, prüft iOS selbst, wer du bist, und teilt der App nur Ja oder Nein mit. Die App erhält nie Daten deines Gesichts oder deines Fingerabdrucks.
- **Der Bericht.** Das PDF für deinen Arzt und die CSV-Tabelle entstehen auf deinem Gerät und gehen nur dorthin, wohin du sie über das Teilen-Menü sendest. Sie enthalten die Messungen, Uhrzeiten, Vermerke, Notizen, Medikamente und den Zielwert des gewählten Zeitraums und deinen Namen, wenn du ihn eingegeben hast. Teile sie deshalb nur mit Menschen, denen du vertraust.

## 9. Gesundheitsinformationen

Die App ist ein Tagebuch für die Werte deines eigenen Blutdruckmessgeräts und ein Bericht für deinen Arzt. **Das iPhone misst keinen Blutdruck, und die App auch nicht.** Die App versieht deine Messungen nicht mit Bewertungen wie „hoch“ oder „Stadium 1“. Die Mittelwerte sind reine Arithmetik. Die Seite darüber, wie Ärzte zu Hause gemessene Werte lesen, zeigt veröffentlichte Referenzskalen (American Heart Association, Europäische Gesellschaft für Kardiologie, Japanische Gesellschaft für Hypertonie), und die „Auswertung“ beschreibt, was in deinen Einträgen zu sehen ist, neben veröffentlichter Forschung; beides ist allgemeine Information und kein Urteil über dich. Die App ist kein Medizinprodukt, sie dient nicht dazu, Erkrankungen zu diagnostizieren, zu behandeln oder ihnen vorzubeugen, und sie gibt keine medizinische Beratung. Sprich über deinen Blutdruck und deine Medikamente immer mit einem Arzt.

## 10. Was die App nicht tut

Die App liest weder deinen Standort noch deine Kontakte, deine Fotomediathek oder dein Mikrofon, und sie hat kein Konto, keine Anmeldung, keine Werbung, keinen Chat und keinen öffentlichen Feed.

## 11. Kinder

Die App richtet sich nicht an Kinder unter 13 Jahren und erhebt wissentlich keine personenbezogenen Informationen von irgendjemandem, auch nicht von Kindern unter 13 Jahren (oder dem entsprechenden Alter in deinem Land). Alles, was eine Person eingibt, bleibt auf ihrem Gerät und in ihrem eigenen Apple Health.

## 12. Aufbewahrung und Löschung von Daten

Die Daten bleiben, solange du sie behältst. Du kannst eine Messung in der App jederzeit löschen; sie wartet 30 Tage in „Zuletzt gelöscht“ und ist dann aus der App verschwunden. Eine Messung, die die App in Apple Health geschrieben hat, wird dort im selben Moment gelöscht (und erneut geschrieben, wenn du sie zurückholst); eine Messung aus einer anderen App kannst du im Tagebuch ausblenden und in der Health-App löschen. Alles, was die App aufbewahrt, löschst du, indem du die App löschst, und ihre Einstellungen in iCloud in den iOS-Einstellungen > [dein Name] > „iCloud“ > „Speicher“ > „Blutdruckpass“. Da wir keine Kopie haben, gibt es für uns nichts weiter zu löschen. Nutzungssignale sind anonym und können dir nicht zugeordnet werden, und unser Relay-Server bewahrt keinen Zeitplan einer Live-Aktivität auf, sobald du sie ausgeschaltet hast. Deshalb gibt es von beidem keinen persönlichen Datensatz, den man nachschlagen oder löschen könnte.

## 13. Deine Rechte

Je nachdem, wo du lebst (zum Beispiel nach der DSGVO in der EU, der UK GDPR, dem CCPA/CPRA in Kalifornien, dem My Health My Data Act des US-Bundesstaats Washington, dem APPI in Japan, dem PIPA in Korea oder dem LGPD in Brasilien), hast du möglicherweise das Recht auf Auskunft, Berichtigung, Löschung oder Übertragung deiner personenbezogenen Daten sowie das Recht, ihrer Verarbeitung zu widersprechen oder sie einschränken zu lassen. Da wir deine Daten nicht besitzen, kannst du diese Rechte direkt auf deinem Gerät, in Apple Health und in iCloud ausüben, wie oben beschrieben; die CSV-Datei und der eigene Export von Apple Health geben dir deine Messungen. Du kannst dich mit jeder Bitte oder Frage auch an uns wenden und dich bei deiner örtlichen Datenschutzbehörde beschweren.

Wir verkaufen oder teilen keine personenbezogenen Informationen im Sinne des CCPA/CPRA, und wir verkaufen keine Gesundheitsdaten von Verbrauchern.

## 14. Änderungen

Wenn sich diese Erklärung ändert, aktualisieren wir das Gültigkeitsdatum oben und informieren dich bei wesentlichen Änderungen in der App.

## 15. Kontakt

Stanislau Malchanau, Belarus
E-Mail: 7tam.official@gmail.com
