---
title: Touren berechnen und exportieren für die Fahrer
description: Touren berechnen und bereits berechnete Touren ansehen. Export der Fahrerdokumente.
---

# 4. Touren

Unter **Touren** können Sie Touren optimieren und bereits berechnete Touren anzeigen lassen. 

## Tour berechnen

Zum Berechnen wählen Sie nun einmal die Planung (Mittwoch 13.03.2024) und die Flotte (Standardflotte) aus, mit denen Sie eine Tour optimieren möchten. 

Sie haben hier die Option noch weitere Parameter einzugeben, wie die Servicezeit oder das Routingprofil (PKW oder verschiedene LKW-Klassen). Ein Klick auf die kleine Waage ⚖️ lastet Ihre Fahrzeuge so gleich aus wie möglich. Mit "Berechnung starten" wird die Tour nun innerhalb von wenigen Sekunden berechnet.

![Touren berechnen](assets/touren_berechnen.png "Touren berechnen")

## Tour anzeigen

Klicken Sie auf das Ergebnis. Ihnen werden die berechneten Strecken und alle statistischen Informationen zur Tour angezeigt. 

![!](assets/strecken_v1.jpg)

In der Sidebar links können Sie mit einem Klick auf das Ordnersymbol alle bisher berechneten Touren anzeigen lassen.

![!](assets/berechnete_Touren.png)

## Strecken bei der nächsten Berechnung beibehalten

Möchten Sie Ihre Strecken "einfrieren" und nur wenige Aufträge hinzufügen/ändern/entfernen? 
Hierfür gibt es eine spezielle Funktion, die eben diese **Aufteilung der Aufträge auf die Strecken** bei den nächsten Berechnungen für Sie beibehält. 

Dies funktioniert über die sogenannte **Streckenzuordnung**, die in der Flotte auch schlicht mit der Raute (**#**) abgekürzt wird.

Gehen Sie zur Nutzung wie folgt vor:

1. In Ihrer Flotte erhält jedes Fahrzeug eine eigene **Streckenzuordnung**snummer. Hier 1-4. 

    ![image](https://user-images.githubusercontent.com/47481567/189370466-26fdadcf-c4a3-47b0-b5ca-b9f14b3c4128.png)

2. Laden Sie eine Planung ganz normal hoch, mit allen Parametern, die Sie sonst auch benutzen.

    ![!](https://user-images.githubusercontent.com/47481567/189369973-32178bae-a109-40cb-a9b6-b2f1843fc1f4.png)

3. Berechnen Sie die Ausgangstour, die später "eingefroren" werden soll.

    ![image](https://user-images.githubusercontent.com/47481567/189371248-54d71474-be00-4996-803f-8ee42e737bfb.png)

    In diesem Beispiel gibt es bspw. vier verschiedene Strecken, die fast exklusiv gewisse Gebiete zugewiesen bekommen haben. Weil sich die Strecken nicht überschneiden und auf Kundenbindung (gleicher Fahrer kommt immer beim gleichen Kunden vorbei) Wert legen, entscheiden Sie sich diese Tour "einzufrieren". 

4. Tour einfrieren und Strecken beibehalten

    Wählen Sie alle Strecken, die Sie beibehalten möchten unten rechts mit den Checkboxen aus. 

    Wenn Sie von diesen Strecken ggf. doch nur **Alex** und **Lisa** beibehalten und die restlichen Aufträge noch einmal neu verteilen möchten, aktivieren Sie nur diese Strecken auf der Karte. Wenn Sie alle beibehalten möchten, aktivieren Sie alle mit **Alle anzeigen**.

    ![image](https://user-images.githubusercontent.com/47481567/189372208-36ec035d-61c7-4e30-9c32-7c724356f9d1.png)

    In diesem Beispiel sollen also nur die Aufträge von **Alex** und **Lisa** beibehalten werden. 

    Klicken Sie nun auf das kleine blaue Bookmark-Icon [:material-bookmark:]() und bestätigen Sie. 

    ![Screenshot 2022-09-09 162510](https://user-images.githubusercontent.com/47481567/189373123-ab62679b-4df0-498f-bfdb-5f1184223f00.png)

    ![image](https://user-images.githubusercontent.com/47481567/189373608-dc3923c4-8f6b-4398-a139-affb64de35e0.png)

5. Neue Tour mit bestehenden Zuordnunen berechnen

    Wenn Sie nun Aufträge verändern, wird die Zuordnung der Aufträge von **Alex** und **Lisa** bei neuen Tourberechnungen automatisch beibehalten. Beide können aber noch Aufträge dazubekommen, falls die Optimierung es erlaubt. 

    Wenn Sie noch einmal neu "würfeln" möchten und die **Streckenzuordnungen** komplett ignorieren möchten, können Sie diese einfach bei der nächsten Tourberechnungn ignorieren. 

    ![image](https://user-images.githubusercontent.com/47481567/189374170-cc869671-0b5a-4e89-97f8-783153f6826c.png)

!!! warning "Achtung!"

    Da die Streckenzuordnungsnummern an den Aufträgen immer überschrieben werden, können Sie dies nicht rückgängig machen. Wir empfehlen, eine separate Datei zum Testen hochzuladen und mit dieser Planung zu experimentieren, bevor Sie das Feature für Ihre echte Planung benutzen. 


<hr style="border:2px solid gray"> </hr>

## Adresse in Touren suchen 

Mit einem Klick auf die Adressuche (Haussymbol) können Sie in den Touren Ihre eingelesenen Adressen suchen. 

![!](assets/Adresssuche_Touren.png)

## Aktuellen Kartenausschnitt drucken

Ein Klick auf den Drucker erzeugt einen druckbaren 💾 [PDF-Export](../assets/downloads/Kartendruck.pdf), den Sie sich ausdrucken können.

## Tour exportieren

Mit den Icons können Sie sich die Gesamttour oder die Einzelstrecken als interaktive Karte, PDF, Excel, gpx oder im Google-Maps-Format exportieren.
Unsere [Export-Formate](../tour/#tour-exportieren), wie bspw. der [Google-Maps-Export](https://tour.multiroute.de/google_maps?token=9C278CAECFE8C38CC7D82C26FADDFE06659BB20461FDD7F6FDADD0373EECC1E87CCFD70D623E7217E44031895C591BF37C23BA6F74AB8B5479DCBD45ACC4E58B) sowie unsere [Klick-Maps](https://tour.multiroute.de/klick_tour?token=9C278CAECFE8C38CC7D82C26FADDFE0680100C06D22D0401A0BA9BCC118CF3552893F1FBD92AF3F89846B5AD707C30477CE9A167C20315962CAF98022ECD3AEE) wurden dazu konzipiert, Änderungen schnell an Fahrer übermitteln zu können.

Wenn Sie mit sehr statischen Touren arbeiten und diese nur äußerst selten anpassen, kann es nützlich sein, sich die Touren in Google Maps *direkt* zu speichern, sodass man diese immer dabei hat. 

Das, was Sie auf unserer [Klick-Map](https://tour.multiroute.de/klick_tour?token=9C278CAECFE8C38CC7D82C26FADDFE0680100C06D22D0401A0BA9BCC118CF3552893F1FBD92AF3F89846B5AD707C30477CE9A167C20315962CAF98022ECD3AEE) sehen, können Sie nämlich in ähnlicher Form auch in Google Maps abbilden, sodass Sie beim Navigieren im Fahrzeug nie den Überblick verlieren wo der nächste Auftrag liegt. 


### Google Maps Export

Für das PKW-Routing bieten wir den bequemen Google und Apple Maps Export für Ihr Handy an.

![image](https://github.com/gbconsite/MultiRoute-Tour/assets/47481567/b094a151-9674-40b2-9ff3-0e198273db3e)

Klicken Sie <a href="https://tour.multiroute.de/google_maps?token=9C278CAECFE8C38CC7D82C26FADDFE06659BB20461FDD7F6FDADD0373EECC1E87CCFD70D623E7217E44031895C591BF37C23BA6F74AB8B5479DCBD45ACC4E58B" rel="nofollow noindex">hier</a> für die Beispielliste.


### Interaktive Karte

Klicken Sie 🗺️ <a href="https://tour.multiroute.de/klick_tour?token=9C278CAECFE8C38CC7D82C26FADDFE0680100C06D22D0401A0BA9BCC118CF3552893F1FBD92AF3F89846B5AD707C30477CE9A167C20315962CAF98022ECD3AEE" rel="nofollow noindex">hier</a> für die interaktive Karte oder scannen Sie den QR-Code mit dem Handy.

![!](assets/clickmap.gif).

### Excel, PDF, GPX

Klicken Sie zum Download für den 💾 [Excel-Export](../assets/downloads/Tourexport.xlsx) und den 💾 [PDF-Export](../assets/downloads/Tourexport.pdf) für alle Strecken. Wir bieten ebenfalls das GPX-Format an.
