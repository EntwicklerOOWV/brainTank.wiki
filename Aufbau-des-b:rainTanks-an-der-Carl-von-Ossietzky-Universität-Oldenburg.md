Dieser Bericht gibt Einblicke und Hinweise über Erkenntnisse, die wir beim Aufbau des b:rainTanks an der Carl von Ossietzky Universität Oldenburg sammeln konnten. Der Aufbau erfolgte hierbei im Rahmen der Forschungskooperation AWARD (Advanced Water Analytics for Research and Development) zwischen der universitären Abteilung VLBA und dem Oldenburgisch-Ostfriesischen Wasserverband (OOWV). In diesem Bericht werden wir auf folgende Punkte eingehen:
1.	Standort des Tanks
2.	Einkauf der Bauteile
3.	Aufbau des Kontrollers

## Standort des Tanks 

Zunächst mussten wir uns Gedanken darüber machen, an welcher Stelle der intelligente Wassertank aufgebaut werden soll und ob dort alle Voraussetzungen erfüllt sind oder ob wir uns alternative Lösungen überlegen und testen müssen.
Voraussetzungen:
1.	Regenrohr mit der Möglichkeit zur Installation eines Regendiebs
2.	W-LAN 
3.	Stromquelle

Generell ist der b:rainTank bisher auf private Haushalte, wie z.B. Einfamilienhäuser, ausgelegt. Hier sollten die drei oben genannten Voraussetzungen in der Regel kein Problem darstellen. Bei einer Universität sind die Gegebenheiten jedoch etwas anders. Die Universität hat am Campus Haarentor hauptsächlich größere Gebäude mit Flachdächern und kaum Möglichkeiten dort den Wassertank an Regenrohre anzuschließen. Außerdem hat man an vielen Orten recht viel Publikumsverkehr, sodass dort auch andere Gründe gegen das Aufstellen eines Tanks sprechen. 

Wir haben schließen bei einem älteren Teil der Universität in einem kleinen Innenhof einen einigermaßen passenden Platz gefunden, an dem auch ein Regenrohr zum Anschließen des Wassertanks an ein Schrägdach zur Verfügung steht, hier in der Abbildung 1 zu sehen. Das nächste Problem hier war jedoch die Größe des Fallrohres. Dieses hatte einen etwas größeren Durchmesser als die Größen, die vom Regendieb aus der Anleitung unterstützt werden. Somit musste hier ein passender Regendieb gefunden und bestellt werden. Im Abschnitt zum Einkauf der Bauteile wird dieser einmal mit aufgeführt.

Da wir an der Universität nicht so einfach selbst das Regenrohr aufschneiden und den Regendieb einsetzen dürfen, haben wir uns hier Hilfe vom Gebäudemanagement der Universität geholt. Diese habe uns bereits bei der Standortsuche unterstützt, uns benötigte Informationen bereitgestellt und alle benötigten Absprachen mit den Hausmeistern getroffen, die den Regendieb für uns entsprechend verbaut und am Wassertank angeschlossen haben. 

<img width="945" height="436" alt="image" src="https://github.com/user-attachments/assets/78a484f6-54c6-4b2d-a2e1-064e8a158931" />

Abbildung 1: b:rainTank an der UOL

Der Kontroller des b:rainTanks benötigt eine W-LAN-Verbindung, um die aufgenommenen Daten zum Server schicken zu können und damit man sich über die b:rainTank-App mit seinem Wassertank verbinden kann. Die Angaben zur W-LAN-Verbindung, also Netzwerkname und Passwort, können wie in der Anleitung beschrieben einfach bei der Installation des Kontrollers eingetragen werden. 

An der Universität gibt es grundsätzlich für WLAN einen Zugang über eduroam. Der Zugang hierzu ist jedoch nicht so einfach wie bei einem haushaltsüblichen W-LAN-Netzwerk. Man benötigt für eduroam eine entsprechende Kennung seiner Institution. An der Universität Oldenburg braucht man dementsprechend ein Universitätskonto, bei dem man als Benutzername eine solche Kennung erhält.  Damit kann man sich dann für seine Endgeräte wie Laptop und Smartphone über die Anwendung easyroam Zertifikate generieren lassen, mit denen die Verbindung dann hergestellt werden kann. 
Somit ist es nicht so einfach einen Kontroller, wie in diesem Fall einen Raspberry Pi, mit eduroam zu verbinden. Man kann nicht so einfach bei der Installation die Netzwerkangaben eintragen und müsste schauen, ob und wie man den Kontroller konfigurieren kann, sodass eine eduroam-Verbindung aufgebaut werden kann. Eine Anwendung wie easyroam gibt es für solche Kontroller nämlich nicht. 

Die Abteilung VLBA hat hingegen an der Universität ein WLAN-Netzwerk von den IT-Diensten zur Verfügung gestellt bekommen, bei dem man sich auf dem üblichen Weg über einen Netzwerknamen und ein Passwort verbinden kann. Dieses Netzwerk steht jedoch nur in den Räumlichkeiten der VLBA zur Verfügung, da es nur dort von den WLAN-Routern verbreitet wird. Der Wassertank steht jedoch an einer anderen Stelle der Universität. Die IT-Dienste haben dieses Netzwerk dann auf einem dem Standort des b:rainTanks naheliegendem Router zur Verfügung gestellt, sodass wir den Kontroller über unser Abteilungsnetzwerk mit dem WLAN verbinden können.

Das Abteilungsnetzwerk ist jedoch nur ein Subnetz des universitären Netzwerks. Dies führte zu einem weiteren großen Problem. Nach der Installation des Raspberry Pi Kontrollers ist einem noch nicht die IP-Adresse bekannt, die dem Kontroller zugeteilt wurde und über die einem es möglich ist, sich über SSH mit diesem zu verbinden. Bei einem Heimnetzwerk kann diese einfach über den Router ermittelt werden, da in einem Heimnetzwerk nicht allzu viele Geräte mit diesem verbunden sein sollten und man die IP des Raspberry Pi somit notfalls über Ausprobieren oder Ausschlussverfahren finden sollte. Bei einem öffentlichen Netzwerk gestaltet sich das aufgrund der Vielzahl von Geräten und IP-Adressen jedoch etwas schwieriger. Hier haben uns die IT-Dienste am Ende eine stetige IP-Adresse für den Kontroller eingerichtet, sodass dieser immer dieselbe IP zugeteilt bekommt und wir diese im Vorfeld schon kennen.

Zum Betrieb des Kontrollers wird neben W-LAN auch Strom benötigt. An dem ausgewählten Standort steht jedoch leider keine stetige Stromquelle zur Verfügung. Um den smarten Wassertank ohne Unterbrechungen betreiben zu können, empfiehlt es sich, einen Standort mit Außensteckdose in der Nähe zu wählen. Da die Gebäude der Universität öffentlich sind, sind hier jedoch keine Außensteckdosen vorhanden. Somit muss hier nach einer alternativen Lösung geschaut werden. 

Als Lösungsansatz wurde sich hier für eine solargetriebene Stromversorgung entschieden. Hierzu wurde ein kleines, mobiles Solarpanel besorgt. Da der Standort des Wassertanks jedoch etwas schattig ist und ein Solarpanel bei schlechtem Wetter nicht unbedingt genügend oder überhaupt Strom bringt, wurde sich dazu entschieden, zudem als Akku eine Powerbank zu verwenden. Beide Komponenten sind in der Einkaufsliste im nächsten Abschnitt aufgeführt.
Die Idee hier ist es, den Kontroller über die Powerbank zu betreiben. Da die Powerbank jedoch nur eine gewisse Kapazität hat und nach gewisser Zeit wieder aufgeladen werden muss, soll die Powerbank wiederum über das Solarpanel zeitgleich aufgeladen werden.  Laut Berechnungen sollte die Powerbank den Kontroller ungefähr eine Woche mit Strom versorgen können, wenn sie dabei selbst nicht wieder aufgeladen wird. Inwiefern dies als Puffer ausreicht und ob das Solarpanel die Powerbank während sonniger Phasen genügend wieder aufladen kann, sodass ein möglichst ununterbrochener Betrieb des Kontrollers gewährleistet werden kann, muss sich erst noch in der Praxis zeigen. 

Gegebenenfalls muss die Powerbank zwischendurch mal an einer Steckdose aufgeladen werden. Da der Kontroller in dieser Zeit jedoch nicht läuft, würde dies zu Datenlücken führen. Eine weitere Option hier wäre es eine zweite Powerbank zur Verfügung zu haben, sodass diese bei Bedarf ausgetauscht  und beide im Wechsel aufgeladen werden können. Diese Lösung wäre jedoch sehr wartungsaufwändig, weswegen im Notfall nochmals nach alternativen Lösungsansätzen geschaut werden müsste. 

## Einkauf der Bauteile
In der Anleitung zum b:rainTank ist bereits eine Einkaufsliste für die benötigte Hardware angegeben. Diese Liste wird im Folgenden noch etwas erweitert. Beim Einrichten des smarten Wassertanks an der Universität Oldenburg war aufgrund der bereits beschriebenen Gegebenheiten noch zusätzliche Hardware erforderlich. Zudem werden hier auch noch ein paar Werkzeuge aufgelistet, die wir beim Aufbau benötigt haben und die in der Liste nicht explizit bzw. erst später in der Anleitung genannt werden.

Erweiterung der Einkaufsliste:

-	Lötkolben inkl. Lötzinn: [https://www.amazon.de/Lötkolben](https://www.amazon.de/Elektronik-Temperatur-Einstellbar-Entl%C3%B6tpumpe-L%C3%B6tkolbenst%C3%A4nder/dp/B09B3GRVTM/ref=sr_1_3?crid=3EXPYM1LJGQYR&dib=eyJ2IjoiMSJ9.abVn_XEgvMuBFGfbU5uaixAkAtnBBpki96VHzfbOMw_-0BM8_a84_T5tZ_0daC6tBkkgpbhJEc2cBZoBAFSQKlCxSotNv9Yqgd_9HFXx3u_5FZyBHiNGX4UmSGGp2UFuETklwzbtFc3VwYTTenneDQywUtyQSuqGjAlNFUQrg6ZwUEndnT03QezLOiYQ5d-0SnqpiyqXxPZ_-M42gNPY-P14BEA_h_1UpddzhviPKNA.r-qHzufBw55KadKprDmLHdEaIZMhvzJJcyZSzIBiTbo&dib_tag=se&keywords=l%C3%B6tkolben&qid=1742463362&sprefix=l%C3%B6%2Caps%2C154&sr=8-3)
-	Lötleisten: [https://www.amazon.de/Lötleisten](https://www.amazon.de/ANGEEK-stiftleisten-l%C3%B6tleisten-Raspberry-Elektronik/dp/B07XM71CHT/ref=sr_1_6?__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=1NIZKREKBD7GD&dib=eyJ2IjoiMSJ9.9S4dcSq_QjxNncwZaJt6LTGATB6HTyCHZNlH-K3U1MKjFSG5gDPKuxwj0o_a8K7fWh_sl9a8gbCQpPdcils92tCTMhIzeudcdyJCuJ6ThsjvLUwPb1DUbYokasb9846YlbER7k7yX7wyWHofW2oDyqUr_6-QpjUh4uwdPd1xTChZUAcjmbo7tIkAGHSSSiv3b7JGeC_HVsf3eonbxGrutag1UxjajZcoM-LCoJ0aX9fuNQCrbff2BSirmBFQPgk63oz1sHBWKoBHG5C-kT1MyDR4wruT6BXMKE7fGVRZOOWCyiV35cn4yT0ONeYiu0NsRWTeex7SiESJyaY2z_AIYT8iwzsbDOb299MBeOrODzwQabKv0-5vV_b98eI1P4Oa87B5ES8PkZceVST_t0vUIKoWVgZR8HH0b2uVDXzdvHVrLYijlKk8ysqwMHN_Crg4.kLCXiDF3kkZJHjMRCtYEKmcrmO6StLA3hZ7uoG_QCQU&dib_tag=se&keywords=pinleiste&qid=1742462745&sprefix=pinleiste%2Caps%2C97&sr=8-6)
-	Digitalmultimeter:
https://www.amazon.de/Crenova-Automatisch-Pr%C3%BCfvorrichtung-LCD-Anzeige-Hintergrundlicht/dp/B01825GBK2 
-	Schraubenzieher (Kreuz - & Schlitzschraubenzieher)
-	Powerbank: 
https://www.amazon.de/dp/B0F8MWM3QV/?th=1 
-	Solarmodul: 
https://www.amazon.de/dp/B0D9PZNNJX/?th=1 
-	Gartenschlauch
-	Verbindungsstücke für Kugelhahn zum Gartenschlauch (hier am besten im Baumarkt direkt schauen, welche man braucht)
-	Elektronik-Kabel:
https://www.obi.de/p/8525214/schlauchleitung-h03vvh2-f-2-x-0-75-schwarz-10-m 
-	Micro-USB-Kabel: [https://www.amazon.de/Micro-USB-Kabel](https://www.amazon.de/SIZUKA-Android-Ladekabel-Samsung-Motorola/dp/B0C8FZZB83/ref=sr_1_2_sspa?crid=18JZDVGTAZ84I&dib=eyJ2IjoiMSJ9.tgUxGIZXu7CT_CqNh4L2RK1r1yl5I0rOkRfafcormg9KoHfjh2jO4Wib_hQbTjumhHH237coBzgvvZXOLYstX28CrSNaS4T_O7NoVWbbCI5wcycZI28uM3ZritixZmINQAOWxBOTZl4UbobRky2dh08ozOaK-uQ3TYDmjiFI_eL3eJwcoxr2h2yrchai7S-vWwm-9SL5Qm2rudbFnznjCTjHOsiZERagDVsXfweXnYrZLDu--Qqnqy8KkASS55P0tunAt5FbRshVFHzxF_5gcXd1VtymJ22Owm9JmBNGyPM.8mpHCAX_ZXfaOZCFckNmbZelnXsBb9fAWRbrSEOsL5o&dib_tag=se&keywords=micro+usb+kabel&qid=1753949779&s=ce-de&sprefix=micro+usb%2Celectronics%2C104&sr=1-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&psc=1)

## Aufbau des Kontrollers

Beim Aufbau des Kontrollers sind wir nach der Anleitung aus dem GitHub-Repository vorgegangen. Im Folgenden werden wir dabei auf Probleme und Fehler eingehen, die bei uns dabei aufgetreten sind. Hierbei gehen wir auf Probleme beim Löten, Schwierigkeiten beim Verstehen des Schaltplans und Herausforderungen beim Kalibrieren der Wandler und des Sensors ein.

Bei der Bestellung der Hardware habe wir nicht alle Komponenten über die empfohlenen Links bestellt, da wir an der Universität über ein Einkaufsportal bestellen müssen, bei dem man Partnerseiten zunächst bevorzugen muss. Nur in begründeten Ausnahmen dürfen wir über andere Seiten bestellen. Daher trat bei uns schon das Problem auf, dass wir einen Raspberry Pi Zero W ohne Pinleiste bestellt hatten. Diese mussten wir somit nochmal extra nachbestellen und dann auch am Raspberry Pi Board anlöten. Hier muss man beim Löten etwas aufpassen, dass man keine Pins aus Versehen zusammenlötet. Dies kann beim Betrieb ansonsten zu Fehlern führen. Dann muss man im Nachhinein erstmal erkennen, dass diese Probleme aufgrund von solchen Lötfehlern entstehen. 

Nach dem Zusammenstecken der Komponenten mit den Jumperkabel müssen diese noch befestigt werden. Die Kabel an sich sind zwar Stecker, die auf die Pins gesteckt werden, jedoch halten sie nicht zuverlässig. Wir haben daher versucht diese zu verlöten. Auf der nachfolgenden Abbildung sieht man die gelöteten Jumperkabel auf dem Raspberry Pi Board. 

<img width="783" height="436" alt="image" src="https://github.com/user-attachments/assets/9f10e00b-3e50-4fd4-9e77-6ec9c8299621" />

Abbildung 2: Gelötete Jumperkabel

Man sieht hier, dass die Jumperkabel nach dem Löten teilweise ziemlich mitgenommen sind. Die Stecker sind mit Kunststoff ummantelt und beim Löten schmilzt dieser und bis man die Kabel richtig festgelötet bekommt, kann das etwas dauern. Aufgrund dieser Probleme würden wir empfehlen, diese Kabel lieber nicht zu verlöten und doch eher mit einer Heißklebepistole an die Pins zu verkleben. 

Bevor man die Kabel entweder verlötet oder verklebt, sollte man sich jedoch sicher sein, dass man die Bauteile korrekt miteinander verbunden hat und alles richtig funktioniert. Hierzu ist in der Anleitung ein Schaltplan angegeben. Für Laien, die zuvor eher wenig oder gar nicht mit solcher Hardware zu tun hatten, kann dieser Schaltplan jedoch etwas schwierig zu lesen sein. Die roten (Strom) und schwarzen (Ground) Verbindungen enthalten nämlich Verzweigungen. Um diese umzusetzen, muss man mehrere Kabel und Pins nutzen als eingezeichnet. Damit man die korrekten Pins verwendet, ist es hilfreich, sich näher mit den Pins zu beschäftigen und sich einmal das Pinout eines Raspberry Pi Zero W anzuschauen (Abbildung 3). Hier kann man dann auch sehen, dass man mehrere Pins für Strom (Power) und Ground hat, die man nutzen kann, um die Komponenten entsprechend des Schaltplans miteinander zu verkabeln.

<img width="781" height="1418" alt="image" src="https://github.com/user-attachments/assets/9b14d92c-3b7e-4ccc-8421-c8b501f3ed12" />

Abbildung 3: Raspberry Pi Zero W – Pinout (https://www.pi4j.com/1.2/pins/model-zerow-rev1.html)

Nachdem Zusammenbau des Kontrollers, müssen die Wandler und der Sensor noch entsprechend der Anleitung kalibriert werden. Der Aufwärtswandler sollte in der Regel wie in der Anleitung beschrieben eingestellt werden können. Sollte man an den Pins jedoch keine sinnvollen Werte messen können, dann ist wahrscheinlich beim Zusammenbau etwas schiefgelaufen. Wir hatten wie schon beschrieben beim Löten der Pins diese teilweise zusammengelötet und so auch einmal einen Power-Pin und Ground-Pin. Somit war kein korrekter Stromkreis mehr möglich und es führte so zu diesem Fehler. 

Beim Kalibrieren des Sensors über den Spannungswandler, kann es dann schon etwas schwieriger werden. In der Anleitung steht, dass man zum Kalibrieren ein 1m tiefes Rohr mit Wasser befüllen soll. Wir haben jedoch so etwas nicht einfach zur Hand gehabt und mussten uns somit eine andere Möglichkeit überlegen. Wir haben schließlich einfach eine Flasche genommen, die eine Öffnung groß genug für den Sensor hatte, und diese mit Wasser befüllt. Die Flasche hatte eine Tiefe von 0,2m. Somit hatten wir die benötigte maximale Spannung aus der Anleitung durch fünf geteilt und den Spannungswandler entsprechend eingestellt. Auch wenn es anzunehmen ist, dass der Sensor nicht ganz linear je nach Wassertiefe misst, sollte der Messfehler so nur minimal sein. Dies sollte bei den Messungen für einen Haushaltswassertank vernachlässigbar sein.
