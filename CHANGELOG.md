# Änderungen

Jede Version hier ist ein Release auf https://github.com/Sazzlez/DirkDraft/releases; installierte
Kopien melden sie beim nächsten Start.

## 2.4.0 — 2026-12-16

Anlass war der Wunsch nach einer Skala, die aussagekräftig sagt, wer im Teamfight stärker ist.

- **Die Skala „Du gegen …“ kennt die Champions und den Spielabschnitt.** In den ersten Leveln zählt
  ein Level- oder Item-Vorsprung viel mehr als später; bisher rechnete die Skala überall mit den
  Gewichten aus Minute 10 und war früh zu vorsichtig. „Leicht stärker“ hieß in den ersten Minuten in
  Wahrheit 71 % gewonnene Duelle statt 63 %. Jetzt rechnet sie je Lane und Abschnitt und dazu mit der
  Duell-Stärke beider Champions. Gemessen an rund 390.000 Duellen; die Stufen stimmen auf ein bis zwei
  Prozentpunkte.
- **Neu darunter: „Dieses Duell“.** Für früh, Mitte und spät steht, welcher Champion bei gleichem
  Level und gleichen Items stärker ist, oder „offen“. Die laufende Phase ist hervorgehoben.
- **Ab Minute 14: „Euer Team im Teamfight“.** Statt nur Level und Items beider Teams nebeneinander
  zeigt die Kachel jetzt eine Skala: Würde es jetzt zum Teamfight fünf gegen fünf kommen, welches Team
  gewinnt ihn eher? Darunter steht, wie oft Teams in dieser Lage den Teamfight gewonnen haben, und
  woraus sich die Stufe zusammensetzt: Gold- und Level-Vorsprung, Baron, Elder, Drachen, Seele und die
  Champions in dieser Spielphase. Gold auf ADC, Mid und Top zählt dabei gut doppelt so viel wie auf
  Jungle und Support. Ein gegnerischer ADC mit weniger Gold als euer Support ist also trotzdem der
  größere Faktor. Gemessen an rund 45.000 Teamfights. Wer gerade tot ist, zählt bewusst nicht, und
  es gibt keine Timer.

## 2.3.0 — 2026-11-18

Anlass war ein Code-Review von 2.2.0 und des Sammlers.

- **Die Bann-Liste ist kurz.** Sie zeigt höchstens drei Vorschläge statt einer langen Liste fast
  gleicher Zeilen. Liegen die besten gleichauf oder ist der beste Bann weniger als 0,5 Punkte wert,
  steht darunter „kaum Unterschied – bann, was dich stört“. Rechnung und Reihenfolge sind dieselben,
  der Team-Bann-Plan bleibt, wie er ist.
- **Namen, Preise und Bilder passen zum Client.** Sie kommen für den Patch, den dein Client gerade
  spielt, und werden nach einem Client-Patch neu geladen; bisher blieb bis zum Neustart der alte Stand.
  Startet die App ohne Netz, nimmt sie die Kopie von der Platte und lädt nach, sobald es wieder geht;
  bisher blieben die Namen bis zum nächsten Start leer. Items, die es auf dem Patch oder auf der Karte
  nicht zu kaufen gibt, stehen nicht mehr im Build.
- **Updates ohne Neustart der App.** Die App sucht alle sechs Stunden nach einer neuen Version, nie im
  Champ Select oder im Spiel. Neben dem Update-Hinweis öffnet „Was ist neu“ die Notizen zum Release.
- **Runen übernehmen überschreibt die Seite.** Bisher wurde die alte DirkRunen-Seite gelöscht und eine
  neue angelegt; lehnte der Client die neue ab, war die alte weg. Jetzt wird die Seite an Ort und
  Stelle überschrieben. Nimmt der Client das nicht an, läuft der bisherige Weg.
- **Im Spiel der Build deiner Lane.** Wurde die App erst im Spiel gestartet, bekam ein Flex-Pick den
  Build seiner meistgespielten Lane. Jetzt zählt die Position, die das Spiel nennt.
- **Der Draft bleibt stehen.** Startet der Client mitten im Champ Select neu, kommt der Draft wieder,
  statt bis zum Ende leer zu bleiben. Ein einzelnes leeres Feld vom Client leert das Brett nicht mehr
  und verwirft nicht mehr von Hand gesetzte Lanes und die Plan-Wahl.
- **Neue Modi bekommen keine Lanes angedichtet.** Ob ein Draft Lanes hat, entscheidet die Karte, die
  der Client nennt. Ein Modus, den DirkDraft noch nicht kennt, zeigt abseits von Summoner’s Rift keine
  Pick-Liste und keinen Build mehr.
- **Einstellungen gehen nicht verloren.** War die Datei beim Start kurz gesperrt, schrieb die nächste
  Änderung eine fast leere Datei über alle Einstellungen. Jetzt wird in so einem Lauf nichts
  überschrieben.
- **Weniger Arbeit im Hintergrund.** Die halbstündliche Suche nach neuen Daten las und schrieb auch
  ohne neue Daten jedes Mal alle Dateien (rund 40 MB). Jetzt wird nur geladen, was sich geändert hat.
- **Daten.** Die Traits neuer Champions kommen mit den Daten statt erst mit dem nächsten Release. Nach
  einem Rework oder Hotfix lässt sich ein Champion neu zählen, statt alte und neue Spiele zu mischen.
  Der Sammler überspringt einzelne Spiele, die Riot nicht herausgibt, statt den Lauf abzubrechen, und
  veröffentlicht keine Zählung mehr, die nach einem verlorenen Stand bei null begonnen hat.

## 2.2.0 — 2026-11-15

Anlass war eine Prüfung aus Spielersicht an sieben aufgezeichneten Ranked-Drafts und drei Spielen.

- **Die Bann-Liste rechnet ehrlich.** Der Bann-Wert stand rund zwanzigmal zu hoch: Er rechnete die
  Winrate mal einem Faktor, der ab 12,5 % Pickrate schon bei 1 stand, und er übersah, dass ein Bann den
  Champion auch dem eigenen Team nimmt. Jetzt ist er eine Erwartung: wie oft der Gegner den Champion
  pickt, mal dem, was er ihm bringt (Lane-Winrate, Matchup gegen euren gezeigten Champion, Paare über
  die Lanes). Es zählt nur, was allein den Gegner trifft: deine eigene Lane und die Lanes, auf denen
  ein Teammate schon einen Champion zeigt. Hoverst du vor dem Bann deinen Pick, rückt vor, was ihn
  schlägt („schlägt deinen Braum“). Vor dem ersten Pick liegt ein Bann bei rund 0,1 Punkten, und die
  Liste sagt, welche Banns gleichauf liegen. Ein Bann, der unter deinen ersten drei Picks steht, ist
  markiert. Nur mit eigenen Daten; ob solche Banns öfter gewinnen, lässt sich nicht messen, weil die
  Spieldaten keine Banns kennen (`docs/modellpruefung.md`, Messung 31).
- **Nach der Lane-Phase: Team gegen Team.** Die Stärke-Skala ist um Minute 10 geprüft und galt in
  Minute 35 immer noch dem Lane-Gegner. Ab Minute 14, oder wenn es keinen Lane-Gegner gibt, zeigt die
  Kachel jetzt beide Teams: Level und Itemwert als Summe, mit Balken und ohne Urteil, weil das nicht
  gemessen ist. Die Gegnerliste nennt Stufe und Itemwert jedes Gegners und markiert, wer die meisten
  Items hat. Das Draft-Urteil („Ihr skaliert besser“) bleibt im Spiel stehen.
- **Der Draft ist kürzer.** Am Hover steht statt „Platz 23 von 79“ der Abstand zum besten Pick in
  Punkten: „passt · gleichauf mit Thresh“, „geht · 1,7 Punkte hinter Leona“ oder „klar schlechter“.
  Darunter steht, welche Lücke des Teams der Pick offen lässt („Frontline bleibt offen“). Die
  Draft-Chance ist eine Zeile mit der Zahl neben dem Titel, die Aufschlüsselung liegt hinter
  „Woraus?“. Der Comp-Vergleich zeigt Lücken, Plan und AD/AP-Balken ohne die Punktreihen. Weg sind die
  Schrittliste unter der Uhr, die Legende und die Fußzeile der Pick-Liste; was die Balken bedeuten,
  steht als Tooltip am Balken.
- **Einkaufsliste.** Der benutzte Armschutz des Suchenden zählt als Teil von Zhonyas; bisher empfahl
  die Liste dessen Teile ein zweites Mal (1.100 Gold). Der Hinweis „Magieresistenz lohnt sich“ nennt
  das passende Item aus deinem Build. Im Kaufkasten steht eine gemessene Alternative zu dem Item, auf
  das du gerade sparst („Merkurs Schuhe statt Beschichtete Stahlkappen“). Späte Items rücken im Build
  vor, wenn Spieler deines Champions sie gegen diese Aufstellung klar öfter kaufen; das trifft 11 von
  348 Plänen (Messung 30).
- **Der Schadensanteil der Gegner zählt Schaden, nicht Köpfe.** Lulu macht 6.000 magischen Schaden je
  Spiel, Veigar 26.400; beide zählten als „ein magischer Champion“. Der Hinweis im Spiel rechnet jetzt
  wie der Comp-Vergleich im Draft mit dem gemessenen Schaden je Champion (Messung 33).
- **Items 4 bis 6: das Meistgespielte führt.** Die Zählung später Items ist nicht nach dem Kern davor
  getrennt, deshalb gewann bei Kai'Sa ein Crit-Item aus 3,6 % der Käufe gegen Zhonyas aus 59 %. Fünf
  Pläne wechseln auf das Meistgespielte (Messung 34).
- **Combo-Hinweise am Pick.** Neben dem Namen steht, mit wem der Champion zusammenpasst: „Wombo mit
  Amumu“, „Knock-up für Yasuo“, „Enchanter für Kog'Maw“. Das sind Hinweise ohne Gewicht; gemessen
  bringen die Combos nichts über die Stärke der Champions hinaus (Messung 28).
- **Der Team-Bedarf ist neu gemessen.** Offene Plätze zählen als das, was auf diesen Lanes gepickt
  wird: „AD fehlt“ feuerte bei offenem Bot und Jungle in 18,5 % der Teams und stimmte in 1,9 % davon.
  Frontline ist nur noch, wer das Tank-Tag trägt. Assassinen gegen ein Team ohne Frontline und
  Tank-Shred gegen zwei Frontliner zählen, wie gemessen; Disengage ist ein Hinweis ohne Gewicht
  (Messung 29).

## 2.1.0 — 2026-11-13

- **Stärke-Skala im Spiel: du gegen deinen Lane-Gegner.** Eine Kachel in der Spielansicht zeigt, wer
  nach Level und Items gerade stärker ist: „Ausgeglichen“, „Leicht stärker“, „Stärker“ oder „Deutlich
  stärker“ (genauso als „schwächer“), darunter Level und Itemwert beider Seiten. Auf der Botlane zählen
  ADC und Support zusammen, zwei gegen zwei. Gerechnet wird nur mit dem, was die Anzeigetafel zeigt —
  kein Gold in der Tasche, keine Cooldowns. Die Skala beschreibt den Stand und gibt keine Anweisung.
  Geprüft an 2.768 Lane-Duellen, die die Rechnung nie gesehen hat: Wer „Leicht stärker“ ist, gewinnt
  das nächste Duell in 65 % der Fälle, „Stärker“ in 76 %, „Deutlich stärker“ in 85 % — so oft, wie die
  Stufe sagt. Gemessen ist das bisher an Duellen um Minute 10; die frühe und die späte Phase folgen
  mit den neu gesammelten Duellen (`docs/modellpruefung.md`, Messung 27).
- **Die Draft-Chance rechnet mit gemessenen Gewichten.** An 145.741 eigenen Platin-Spielen gemessen und an
  29.143 davon geprüft, die das Modell nie gesehen hat: Die Chance lag bisher 4,6-mal zu nah an 50 %,
  weil sie Stärke und Matchups über die Lanes gemittelt hat; gemessen zählt die Summe. Ein Draft, der
  als „51 %“ dastand, ist eher einer mit 54 oder 55 %. Dazu zählen jetzt das Botlane-Duo, das
  Botlane-Kreuz (ADC gegen Support), weitere Gegner-Paare über Lanes hinweg und, was dem Team fehlt.
  Die Kachel zeigt die Teile in Punkten und die Chance mit dem ersten Vorschlag („mit Ornn 46,1 %“).
  „55 %“ gewinnt auf den Prüfspielen wirklich rund 55 %. Zahlen in `docs/modellpruefung.md`,
  Messung 13 und 21.
- **Die Pick-Liste zählt, was sich in unseren Spielen zeigt.** Drei Gewichte waren geschätzt und sind
  jetzt gemessen: Gegner außerhalb der eigenen Lane kommen aus gezählten Paaren statt aus geborgten
  Lane-Matchups; von den Synergien trägt nur das Botlane-Duo, die anderen Paare verschieben die Zahl
  nicht mehr; fehlender AP- oder AD-Schaden kostet rund 7 Punkte statt höchstens 4, kein Engage 5,5,
  wenig Waveclear gut einen. Tank-Shred und Timing haben in den Spielen keine Wirkung gezeigt und sind
  nur noch Hinweise. Matchups sind je Lane geglättet: auf Top zählen sie mehr als bisher, auf Bot und
  Support weniger.
- **Situative Items übernehmen nur noch aus Lagen der Aufstellung.** „Die Gegner haben viel Rüstung
  gebaut“, „viel Magieresistenz“ und „heilen sich“ heben in unseren Spielen dieselben Items — sie
  messen vor allem, dass das Spiel schon lange läuft. Solche Vorschläge bleiben die Alternative neben
  dem Build. Gegen viel AD, viel AP, Tanks und harte Kontrolle übernehmen situative Items weiter von
  selbst (Messung 20).
- **Der Build wählt keine Zufallstreffer mehr.** Mit wachsender Datenmenge standen dünne Optionen im
  Plan: Jinx bekam Boots of Swiftness aus 35 Spielen statt Berserker's Greaves aus 11.994, Ahri
  Mejai's als viertes Item. Jetzt führt die meistgespielte Option. Eine andere übernimmt nur, wenn
  sie klar besser ist, und bei Schuhen und Items nur, wenn das auch im selben Spielstand gilt
  (ausgeglichen, vorn, hinten). Mejai's wird fast nur aus der Führung gekauft und zählt deshalb nie
  als „besser“. Zahlen in `docs/modellpruefung.md`, Messung 16.
- **„Jetzt kaufen“ ist eine Einkaufsliste fürs Gold, das du gerade hast.** Bisher stand dort ein
  einzelner Kauf, und zwar immer zuerst ein fertiges Paar Schuhe. Jetzt steht dort alles, was das Gold
  hergibt, in Reihenfolge: mit 650 Gold beim ersten Recall „Stiefel + Langschwert“ statt „Boots of
  Swiftness — noch 350 Gold“, darunter der Rest. Teile zählen einzeln: Braucht ein Rezept zwei
  Langschwerter und eins ist da, wird das zweite vorgeschlagen. Die Liste steht oben in der
  Build-Kachel und sieht aus wie im Shop: Teil + Teil → Item, darunter eine Goldleiste, die zeigt,
  was jeder Kauf von deinem Gold nimmt und was übrig bleibt. Reicht das Gold für nichts, zeigt die
  Leiste, wie weit es noch bis zum nächsten Kauf ist.
- **Wann die Schuhe dran sind, zählt der Sammler jetzt mit.** Je Champion und Lane: nach wie vielen
  fertigen Items das Paar gekauft wird, und wie viel die Items wert sind, wenn die ersten Stiefel
  gekauft werden. Die Stiefel kommen auf die Liste, sobald dein Inventar so viel wert ist wie bei der
  Hälfte der Spieler; das Paar steht an der Stelle, an der die meisten es kaufen. Bis die Zahlen da
  sind (und für Champions mit zu wenigen Spielen): Paar nach dem ersten Item, Stiefel mit dem Gold,
  das nach den Teilen übrig bleibt. Im Build-Pfad stehen die Schuhe weiter als eigener Platz vorn.
  Spieler mit „Magisches Schuhwerk“ zählen dabei nicht mehr mit: Sie bekommen ihre Stiefel geschenkt
  und standen bisher als sehr späte Käufer in der Zählung (im Jungle 40 % der Spiele, auf Bot 31 %).
- **Situative Items stehen jetzt von selbst im Build.** Bisher standen sie nur als Alternative daneben,
  und die Einkaufsliste folgte weiter dem Grundbuild. Jetzt gilt: Kaufen Spieler deines Champions ein
  Item in der Lage klar öfter als ein Item aus dem Plan, übernimmt es dessen Platz für dieses Spiel —
  gegen viel magischen Schaden etwa Mercury's Treads statt Plated Steelcaps (Irelia: 55 % gegen 39 %).
  Im Build-Pfad trägt es einen orangen Punkt, in der Einkaufsliste steht „situativ“, die Kachel sagt
  „im Build · statt …“. Was seltener gekauft wird als das Plan-Item, bleibt eine Alternative. Einmal
  übernommen, bleibt ein Item für das Spiel im Build, auch nach dem Kauf. Das erste Item wird wegen
  der Items der Gegner nie ersetzt. Zahlen in `docs/modellpruefung.md`, Messung 20.
- **Situative Items passen zum Champion.** Talon bekam Rabadon's Deathcap und Irelia Zhonya's
  vorgeschlagen, weil andere Champions ihrer Klasse sie kaufen. Verglichen wird jetzt Gleiches mit
  Gleichem, und vorgeschlagen wird nur, was Spieler des Champions selbst schon gekauft haben
  (Messung 17).
- Die Glättung der Build-Zahlen ist neu gemessen (Messung 16). Sie hatte in sechs Slots „kein
  Unterschied“ gemeldet, wo es einen gibt.
- **Keine doppelten Bans mehr.** In Ranked bannt das ganze Team gleichzeitig. Was ein Teammate gerade
  als Ban hovert, fehlt jetzt in deinen Ban-Vorschlägen, und die Ban-Reihe zeigt seinen Hover blass
  hinter den fertigen Bans. Dein eigener Ban-Hover bleibt in deiner Liste.
- **Die Comp-Kachel sagt oben, was eurem Team noch fehlt:** „Eurem Team fehlt noch: Frontline,
  AP-Schaden und Engage“ — alle Lücken, die wichtigste zuerst, für den Sitz, der als Nächstes pickt.
  Sein eigener Hover zählt dabei nicht mit, sonst wäre die Lücke schon vor dem Pick „gefüllt“. Unten
  steht, was dem Gegnerteam fehlt. Bisher zeigte die Kachel nur eine einzige Lücke.
- **Waveclear zählt mit.** Die Comp-Kachel zeigt, wie viele Champions je Team guten Waveclear haben.
  Hat von vier oder mehr Champions keiner guten Waveclear, heißt der Befund „wenig Waveclear“, und
  Kandidaten mit gutem Waveclear bekommen den Chip „guter Waveclear“ und ein kleines Plus innerhalb
  der Teamcomp-Wertung (+0,8 Punkte; die Obergrenze von etwa 4 Punkten für die ganze Comp bleibt).
  Gemessen ist das noch nicht, die Messung nach dem Sammeln prüft es.
- **AD/AP nach Schaden statt nach Köpfen.** Eine Leona bringt nicht so viel AP wie eine Syndra. Die
  Daten tragen jetzt je Champion den durchschnittlichen Schaden an Champions je Spiel, und die
  AD/AP-Anteile in der Comp-Kachel und in den Befunden („AP-Schaden fehlt“) richten sich danach. Wo
  die Zahl fehlt (ältere Datei, neuer Champion), wird für diese Seite wie bisher nach Köpfen gezählt.
- **Pick-Position.** Pickst du früh und ist dein Lane-Gegner noch offen, bekommt in der
  Gleichauf-Gruppe der Pick mit den wenigsten offenen Countern das Etikett „sicherer Blind Pick“. Ist der Lane-Gegner bekannt
  oder pickst du als Letzter deines Teams, steht dort stattdessen, was eurem Team noch fehlt.
- **Timing im eigenen Team.** Will euer Team teils früh, teils spät gewinnen (mindestens ein Early-
  und ein Late-Game-Champion, zusammen drei), zeigt die Comp-Kachel „Gemischtes Timing“, und Picks,
  die zur Mehrheit passen, bekommen den Chip „passt zum Late Game eures Teams“ (oder Early Game) mit
  einem kleinen Plus in der Teamcomp. Die Einordnung früh/spät ist grob und noch nicht gemessen; der
  Hinweis sagt das.
- **Win Condition.** Die Comp-Kachel ordnet beide Teams einem Plan zu — Teamfight, Pick, Poke, Protect
  oder Splitpush — und sagt, was jede Seite will: „Euer Plan: Poke · Ihr Plan: Pick“. Ein Plan steht
  nur da, wenn er klar vorn liegt. Picks, die euren Plan verstärken, tragen den Chip „passt zu eurem
  Poke-Plan“; er zählt nicht in die Prozentzahl. Dafür kennen die Champion-Merkmale jetzt auch
  Poke, Splitpush und Pick (nur Champions mit klarem Profil).
- **Tank-Shred.** Hat der Gegner zwei oder mehr Frontliner, bekommen Picks, die auf ihrer Lane meistens
  Items gegen Rüstung, Magieresistenz oder Leben bauen (Black Cleaver, Lord Dominik’s, Void Staff,
  Liandry’s …), den Chip „Tank-Shred“ und ein kleines Plus in der Teamcomp. Wer das baut, steht in
  unseren eigenen Build-Daten, nicht in einer Liste von Hand. Assassinen sind ausgenommen.
- **Flex-Picks.** Ist ein Vorschlag auf mindestens zwei Lanes stark, die in eurem Team noch offen
  sind, trägt er den Chip „Flex: Top oder Mid“. Der Gegner sieht dann den Champion, aber nicht seine
  Lane. Zählt nicht in die Prozentzahl.
- **Team-Modus: DirkDraft erkennt deine Party.** Spielst du im Duo oder mit mehreren in Flex, plant
  die Kachel „Team-Plan“ eure offenen Plätze gemeinsam — die beste Kombination ohne doppelte
  Champions, mit der Synergie zwischen euren Picks — und schlägt eine Reihenfolge vor: zuerst der
  Pick mit den wenigsten offenen Countern (Flex-Picks zählen einen weniger), zuletzt der am
  leichtesten zu kontern ist. Hat niemand offene Counter, steht keine Reihenfolge da. Der Platz
  deines Partners heißt „dein Duo“, bei mehreren „Party“; die Kachel sagt „geplant für euch 3“. Die
  anderen Teammates bleiben, wie sie sind: Was sie hovern, gilt als vergeben. Spielst du allein,
  ändert sich nichts. Der Modus ist an und lässt sich in den Einstellungen abschalten. Wer zur
  Party gehört, liest DirkDraft aus der Lobby, bevor Namen und Kennungen entfernt werden; in der
  App selbst steht nur „in der Party: ja“ am Platz, kein Name.
- **Team-Banns** (im Team-Modus): eine Kachel mit einem Set für eure Party statt derselben Liste für
  jeden — die stärksten Banns eurer Plätze, höchstens zwei je Lane, so viele, wie ihr Plätze habt.
  Was ihr schon hovert, ist gesetzt, und dein eigener ist markiert; was ein anderer Teammate hovert,
  wird nicht noch einmal vorgeschlagen. In den Bann-Vorschlägen steht außerdem, wenn ein Champion
  euren Plan bedroht: „bedroht euren Teamfight-Plan“ (Disengage) oder „bedroht euren Poke-Plan“
  (hartes Engage). Zählt nicht in den Bann-Wert.
- **Plan vor dem Draft, für den festen Fünfer.** Seid ihr zu fünft in der Party, steht oben links,
  über der Pick-Liste, die Kachel „Euer Plan“ mit der Frage „Was wollt ihr spielen?“ und fünf Knöpfen — Teamfight, Pick,
  Poke, Protect oder Splitpush, jeder mit einer Zeile, was er meint. Picks, die den Plan bringen,
  tragen „passt zum gewählten Plan“ und bekommen ein kleines Plus in der Teamcomp, auch schon vor dem
  ersten Pick. Ein Klick auf den gewählten Plan hebt die Wahl auf; mit dem Draft ist sie vorbei,
  gespeichert wird nichts. Allein, im Duo und zu dritt oder viert gibt es die Auswahl nicht: Mit
  Randoms lässt sich kein Plan durchziehen. Der erkannte Plan steht dort weiter als Hinweis im
  Comp-Vergleich.
- **Ruhigere Draft-Ansicht.** Was eure Picks und Banns betrifft, steht jetzt an einer Stelle: Team-Plan
  und Team-Banns links unter der Pick-Liste statt in der rechten Spalte. Rechts bleibt der Vergleich
  der beiden Comps. Die Kachel „Draft-Chance“ erscheint erst, wenn es etwas zu vergleichen gibt, und
  der Erklärtext unter Team-Plan und Team-Banns klappt hinter „Wie ist das gerechnet?“ ein.
- Die Chips sprechen League: „Frontline“ statt „steht vorne“, „Peel“ statt „schützt deine Carrys“,
  „Disengage“ statt „hält ihr Engage auf“. Der Hinweis darunter erklärt weiter, was gemeint ist.
- Das Draft-Urteil sagt „Gegner skalieren besser“ statt „Sie skalieren besser“, ebenso bei Engage
  und beim Plan der Gegner: „Sie“ las sich wie eine Anrede.
- **Oben nur noch zwei Bereiche, Draft und Spiel.** Der Build-Tab ist weg: Runen, Zauber und Items
  stehen ohnehin in der Matchup-Kachel und in der Spielansicht.
- **Ein Klick auf einen Teammate, der gelockt hat, zeigt sein Matchup** wie das eigene nach dem
  Lock: Lane-Gegner, Winrate, Stichprobe. Ohne Build und ohne Import-Knopf, denn der würde seine
  Runen in deinen Client schreiben.
- Weniger Füllzeilen: kein Sekunden-Ring mehr (der Timer steht im Client), keine Quellzeile im
  Matchup, kein Rauschen-Hinweis unter der Draft-Chance, kein „n× so oft gekauft wie sonst“ bei den
  Items. Die Kacheln im Spiel heißen jetzt „Situative Items“ und „Gegner“, und der Schadenshinweis
  sagt ausdrücklich, dass es um das Gegnerteam geht.
- **Besser lesbar.** Kleine graue Texte (Fußnoten, „Teammate 2“, Skill-Stufen) und farbige Texte
  erreichen jetzt überall mindestens 4,5:1 Kontrast, hell wie dunkel; keine Schrift ist mehr kleiner
  als 10,5 px. Das Lane-Menü unter den Gegnern und die Plan-Knöpfe lassen sich leichter treffen. Die
  vier Balkenfarben (Lane, Matchup, Synergie, Team-Bedarf) unterscheiden sich jetzt auch in der
  Helligkeit.
- Die Nebenkacheln im Draft schließen in zwei Spalten ohne Lücke aneinander. Die Draft-Chance zeigt
  keine leere Skala mehr, solange nichts vergleichbar ist, und die AD/AP-Balken im Comp-Vergleich
  haben eine Legende.
- Im Spiel steht der nächste Skillpunkt nur noch im Skill-Raster der Build-Kachel. Die Zeile „Jetzt
  skillen“ erscheint nur noch, wenn es kein Raster gibt (DirkDraft erst im Spiel geöffnet).
- Nach einem Update zeigt auch die Taskleiste das neue Icon. Bisher blieb dort das alte aus 1.x
  stehen, weil Windows es für denselben Programmpfad zwischenspeichert.

## 2.0.0 — 2026-11-07

DirkDraft ist neu gebaut: neues Fenster, eigene Zahlen statt OP.GG, eine Spielansicht aus dem
laufenden Spiel. Das Update kommt wie jedes andere („Version 2.0.0 ist da" → Jetzt aktualisieren);
Einstellungen, Fensterplatz und Pin bleiben.

Fenster:

- **Ein Fenster für alles, das sich der Breite anpasst.** Breit (ab 1.100 Pixel) Board mit beiden
  Teams und Kacheln daneben, mittel (720–1.099) dasselbe kompakter, schmal (ab 340) eine Spalte mit
  Avatar-Leiste — das Fenster passt auch neben den Client. Oben drei Bereiche, **Draft · Build ·
  Spiel**, die von selbst wechseln: Champ Select zeigt den Draft, das Spiel die Spielansicht; ein
  Klick hält bis zum nächsten Moment.
- **Einstellungen** hinter dem Zahnrad: bei Champ Select und Spielstart einblenden, nach dem Draft
  ausblenden, immer im Vordergrund, Blitz-Taste, auch nicht gekaufte Champions vorschlagen. Alles
  wird sofort gespeichert, in derselben Datei wie bisher; der Fensterplatz aus 1.x wird übernommen.
- **Diagnose** für die Fehlersuche: ein kleines Log (ohne Namen) und auf Wunsch eine Aufzeichnung der
  letzten Drafts und Spiele; „Diagnose speichern“ legt beides als Ordner auf den Desktop.
- Unter Windows 11 mit Glas-Effekt (Mica, in den Einstellungen abschaltbar), unter Windows 10 deckend.

Zahlen:

- **Eigene Zahlen statt OP.GG.** Ein Sammler zählt rund um die Uhr Ranked-Spiele in Platin (Solo/
  Duo, EUW) über die offizielle Riot-API und veröffentlicht daraus Lane-Winrates, alle Duelle, Duos,
  Banns, Schadensarten und Builds. DirkDraft holt sie von selbst alle 30 Minuten — **nie während
  Draft oder Spiel**; der Knopf „Daten aktualisieren" entfällt. Das Modell selbst ist unverändert:
  auf denselben Zahlen rechnet 2.0 auf neun Nachkommastellen genau wie 1.5. Neu gemessen auf den eigenen Zahlen
  ist nur die Glättung der Lane-Winrates (800 statt 300 Pseudospiele): Ohne sie standen Champions
  mit 30 Spielen oben, weil die eigenen Zahlen pro Lane noch dünn sind.
- **Builds aus diesen Spielen:** je Champion und Lane die Wahl mit der besten Winrate, die ihre
  Spiele hergeben (Runen, Zauber, Start, Schuhe, Kern, spätere Items, Skill-Reihenfolge,
  Support-Item). Solange die Zahlen zwischen zwei Optionen keinen messbaren Unterschied tragen —
  heute in jedem Slot so —, steht die meistgespielte vorn statt eines Glückstreffers aus acht
  Spielen. Zu wenige Spiele auf einer Lane: Build der Hauptlane, mit Hinweis.
- **ARAM und Mayhem:** Die Bank „Behalten oder tauschen?" rechnet mit unserer eigenen ARAM-Zählung,
  dazu ein ARAM-Build. Mayhem-Spiele gibt die Riot-API nicht heraus, deshalb stehen dort die Zahlen
  aus normalem ARAM — die App sagt das dazu. Eine Augment-Liste gibt es deshalb nicht mehr.

Draft:

- Vorschläge stehen wie gewohnt mit Begründung, Gleichauf-Gruppe und Fehlerbalken; dazu „Dein
  Hover", Banns mit Grund, Draft-Chance, Comp-Vergleich und „Dem Gegner fehlt noch".
- **Klick auf einen Teammate** zeigt seine Vorschläge, bis die Uhr weiterzieht — wie in 1.x. **Lanes
  von Hand:** ein Klick auf die Lane eines Gegners (oder eines Verbündeten ohne feste Position, etwa
  im Blind Pick) setzt sie fest oder gibt sie mit „automatisch" an die Schätzung zurück.
- Die Schrittleiste unter der Uhr folgt der echten Zugfolge (Ranked, Turnier-Draft, Blind Pick);
  jeder Modus steht mit seinem Namen da, Flex mit „Zahlen aus Solo/Duo".
- Spielt der Client schon den nächsten Patch, während die Zahlen noch vom alten sind, sagt der Draft
  das und rechnet mit entsprechend breiteren Fehlerbalken.
- **Nur Champions, die du spielen kannst** (besitzt oder gerade gratis) — abschaltbar.
- **„Runen und Zauber übernehmen"**: derselbe Klick setzt jetzt auch die Beschwörerzauber. **Blitz
  kommt immer auf F** (in den Einstellungen auf D umstellbar), auch wenn er vorher auf D lag.
- Im Blind Pick stehen keine Bann-Schritte mehr; im Ladebildschirm bleibt dein Matchup stehen.

Spiel:

- **Spielansicht aus dem laufenden Spiel** (Riots Live-Client-Schnittstelle): nächster Kauf gegen
  dein aktuelles Gold, der Build-Pfad mit Häkchen, der nächste Skillpunkt, die Items der Gegner mit
  ihrer Schadensart. Namen anderer Spieler erreichen die Anzeige nie.
- **„Für dieses Spiel"**: bis zu drei Items, die Spieler deines Champions gegen genau diese Gegner
  deutlich öfter kaufen als sonst — als Alternative neben deinem Build, nie als Ersatz, und sie
  folgen den Items der Gegner bis zum Ende des Spiels. Was schon im Build steht, wird nicht noch
  einmal vorgeschlagen; Stiefel nur, solange noch keine gekauft sind.

Unter der Haube: das Programm ist ein Bruchteil so groß wie bisher (rund 10 statt 78 MB); die Verbindung zum Client prüft
weiter Riots Zertifikat; außer Runen und Zaubern auf deinen Klick schreibt DirkDraft nichts in den
Client.

## 1.5.0 — 2026-10-09

Fenster und Draft:

- **Winrate des gehoverten Champions.** Sobald du im Champ Select einen Champion hoverst, steht
  über der Liste „DEIN HOVER" mit seiner geschätzten Winrate in diesem Draft und seinem Platz auf
  deiner Lane, z. B. „Teemo · Platz 11 von 58 auf Toplane · deutlich hinter Platz 1 · 53 % WR".
  Die Zahl kommt aus derselben Rechnung wie die Liste — gleiche Kriterien, gleiche Nachkommastellen,
  gemessen am selben Platz 1 —, gilt aber auch für Champions jenseits der ersten acht. Das Hover
  meldet der Client live: gemessen an einer echten Aufzeichnung wechselt `championPickIntent` mit
  jedem Klick im Raster (266 → 893 → 266), lange bevor gelockt wird. Ohne OP.GG-Zahlen auf der Lane
  steht dort „keine OP.GG-Zahlen" statt einer Prozentzahl, bei einem gebannten Champion „gebannt".
- **Minimieren in die Taskleiste.** Neuer Knopf links neben dem X. Das X legt das Fenster weiter in
  den Infobereich; der neue Knopf in die Taskleiste. Die automatische Rückholung beim Spielstart
  (das Spiel minimiert fremde Fenster mit) lässt ein von Hand minimiertes Fenster in Ruhe.
- **Die Fenstergröße lässt sich an allen Rändern und Ecken ziehen** und wird beim nächsten Start
  wiederhergestellt — auch über einen Monitorwechsel, dann passend gekürzt. Mindestens 1000 × 640:
  Darunter schneidet die aufgeklappte Begründung ihre Urteile ab („star…" statt „stark dagegen"),
  gemessen an Screenshots in 960, 1000, 1040 und 1060 Breite. Was nicht ins Fenster passt — Team
  und Build links, die Gegner rechts, die Spielansicht —, scrollt jetzt, statt abgeschnitten zu
  werden. Maximieren bleibt aus: Ein randloses Fenster ragt maximiert über den Bildschirmrand und
  hätte keinen Knopf zum Zurückholen.
- **Nicht mehr immer im Vordergrund.** Bisher lag das Fenster fest über allen anderen, ohne
  Schalter. Jetzt ist das aus, und ein Pin in der Titelleiste schaltet es bei Bedarf ein (er färbt
  sich, solange es an ist). Die alte Einstellung `alwaysOnTop` stand in jeder gespeicherten Datei
  auf `true`, ohne dass sie je jemand gewählt hätte — sie heißt deshalb jetzt `keepOnTop` und
  beginnt bei „aus".

Modellprüfung: Sind die Vorschläge wirklich die besten, und reicht die Datengrundlage? Gemessen
statt behauptet, alle Zahlen in `docs/modellpruefung.md`. Nach dem Update einmal **Daten
aktualisieren**: Erst dann trägt die Datei die Duell-Linie für ihr Rang-Bracket (siehe unten);
eine ältere Datei läuft weiter, mit der bisherigen Erwartung.

- **Die Empfehlungen haben Matchups und Duos deutlich überschätzt.** Beispiel Top gegen Jax: vorher
  „Singed 60 %", jetzt fünf Champions gleichauf bei 52–53 %. Zwei Ursachen, beide gemessen.
  - **Duelle aus Auswahl-Listen.** OP.GG nennt pro Champion die drei auffälligsten Gegner. Am
    selben Tag mit der vollständigen Liste verglichen, weichen diese Werte im Mittel 5,0 statt 2,3
    Punkte ab, und nur etwa ein Achtel davon findet sich unabhängig wieder.
  - **Duos mit doppelter Einzelstärke.** Eine Duo-Winrate enthält rund 0,4 der Stärke beider
    Champions; die wurde zusätzlich zur Lane-Stärke gezählt.
- **Vollständige Duell-Listen für jeden aufgedeckten Gegner.** Der Draft holt jetzt pro Gegner
  dessen komplette Duell-Liste auf seiner Lane, 39 bis 57 Gegner statt 3. Gegen den echten
  Lane-Gegner hat damit fast jeder Kandidat eine Zahl, vorher nur 14 bis 23 %. Bei Doppelungen gilt
  die vollständige Liste. Jungle ausgenommen, dafür liefert OP.GG keine Liste.
- **Glättung gemessen statt geschätzt.** Duelle zählen jetzt mit Gewicht 1.000 (vorher 150), Duos
  mit 750 (vorher 100). Duos werden zur Erwartung aus beiden Lane-Raten gezogen, und nur die
  Abweichung davon zählt. Folge: Ein einzelnes dünnes Duo oder Duell kann die Spitze nicht mehr
  allein entscheiden. Im Jungle mit Yasuo bleibt Platz 1 jetzt in 97 % der Neuziehungen derselbe,
  vorher in 24 %.
- **Ehrliche Zahlen in den Texten.** Wo „aus N Games" steht, steht jetzt der gemessene Wert. Die
  Prozentzahl daneben ist die Schätzung, mit der gerechnet wird, und der Tooltip sagt, warum beide
  sich unterscheiden.
- **Rang-Abgleich der vollständigen Duell-Listen.** Diese Listen kennen keinen Rangfilter und
  beschreiben OP.GGs Standard-Bracket (Emerald+). Gegen Gold-Lane-Raten gelesen, folgen ihre Duelle
  den Stärke-Unterschieden nur etwa 0,7-fach; mit der bisherigen Erwartung (1-fach) las sich jeder in
  Gold starke Champion gegen jeden aufgedeckten Gegner als schwächer, als er ist. Jedes
  Aktualisieren holt jetzt 32 solcher Listen (die acht meistgespielten Champions je Lane, ohne
  Jungle, rund 8 % mehr Abrufe) und misst daran die Linie für das eigene Bracket: in Gold
  0,66 ± 0,06, über alle Ränge 0,98 ± 0,07, dort also praktisch keine Änderung.
  `Tools -- inspect` zeigt die gemessene Linie.
- **Gespiegelte Duelle hatten das falsche Vorzeichen beim Versatz.** Fast jedes Duell gegen den
  Lane-Gegner liest der Kandidat aus der Liste des Gegners, also von der anderen Seite. Der
  Versatz einer Liste gehört aber zu der Richtung, in der OP.GG sie aufgeschrieben hat. Mit
  gleichem Vorzeichen bekam jeder Champion, den die Auswahl-Liste eines Gegners nannte, je nach
  Datei 0,7 bis 1,5 Punkte geschenkt — ohne jede Aussage über das Duell. Bevorzugt wurden so die
  besser dokumentierten Picks, nicht die besseren.
- **Daten eines älteren Patches zählen unsicherer.** Über zwei Patches verschoben sich die
  Lane-Raten jenseits des Rauschens um 0,7 Punkte, und von den fünf stärksten einer Lane blieben im
  Schnitt zwei (`Tools -- patchdrift`). Spielt der Client einen neueren Patch als die Daten, wächst
  der Fehlerbalken jeder Lane-Zahl mit jedem Patch Rückstand — die Kopfzeile meldet dann eher
  „gleichauf" —, und ein Chip nennt beide Patches.
- **Datenstand-Stempel:** Wo OP.GG eine Reihe von Datenständen liefert, gilt jetzt der jüngste nach
  Datum, nicht der letzte Eintrag. Der Matchup-Guide liefert seine Reihe neueste zuerst.
- **Neue Messwerkzeuge:** `Tools -- priors`, `coverage`, `guidecheck`, `patchdrift` und
  `recommend … --live`.

Korrekturen an 1.4.0, gefunden bei einer vollständigen Durchsicht aller Änderungen seit 1.3.0:

- **Augmente fehlten oder standen im falschen Modus.** ARAM und ARAM Chaos teilten sich eine
  Cache-Datei pro Champion. Wer einen Champion zuerst in normalem ARAM spielte, bekam ihn in Chaos
  für den Rest des Patches ohne Augmente; umgekehrt standen Augmente im normalen ARAM, wo es keine
  gibt. Chaos hat jetzt einen eigenen Cache-Eintrag, und ein Plan, dessen Augment-Abruf scheiterte,
  wird gar nicht erst gespeichert — sonst käme der Abruf nie wieder. Alte Cache-Dateien werden
  einmalig neu geholt.
- **Die Spielansicht ohne Build zeigte Reste des vorigen Spiels**: Skill-Tabelle und Augmente eines
  anderen Champions direkt unter „Für dieses Spiel liegt kein Build vor".
- **Keine erfundene Lane-Übersicht mehr in ARAM, ARAM Chaos und Arena.** Die Spielansicht druckte
  dort „Toplane: Darius" usw., obwohl die Teamspalten Lanes in diesen Modi längst ausblenden.
- **Die Tooltips am Augment-Block** beschrieben noch das verworfene Modell („sortiert nach
  Siegquote, geglättet", „Spielzahl zurückgerechnet"). Sie sagen jetzt, was tatsächlich passiert.
- **`Tools -- ingame` schrieb zwei Namen ungeschützt mit**: den eigenen Riot-Namen aus
  `/liveclientdata/activeplayername` (der Endpunkt antwortet mit einem nackten String, nicht mit
  einem Objekt) und den Spieler im `FirstBlood`-Event (Feld `Recipient`). Beides wird jetzt ersetzt.
- Aus der Fenster-Änderung, nie ausgeliefert: Nach dem Draft lag die leere Scroll-Fläche der linken
  Spalte über der ganzen Spielansicht und schluckte jeden Klick — Schließen-Knopf, Tooltips und
  Scrollen der Spielansicht wären tot gewesen. Per Treffertest am laufenden Fenster gefunden und
  behoben.

## 1.4.0 — 2026-09-19

- **Augmente im Spielbildschirm**, für ARAM Chaos. Acht Zeilen mit OP.GGs Tier und OP.GGs Wert,
  sortiert nach dem Wert. Bewusst **ohne** Siegquote und ohne Fehlerbalken: Der Wert sieht aus wie
  eine Siegquote mal 170 — bei `popular = 0` ist er exakt 170 × 1/1, 2/3, 1/4 und so fort — ist
  aber keine. Über sieben Champions geprüft, traf die Umrechnung bei einem und lag bei den anderen
  2,5 bis 9,2 Punkte daneben. Eine Stichprobe gibt es auch nicht: `popular` müsste sich auf
  höchstens sechs summieren, Lee Sins Werte summieren sich auf 9,09. Gefiltert wird trotzdem, und
  aus den Daten heraus — Zeilen, deren Wert sich exakt als Bruch über höchstens 40 Beobachtungen
  darstellen lässt, fliegen raus (ihre mittlere Beliebtheit ist 0,001 gegen 0,127 bei den übrigen),
  und von den verbliebenen bleibt, was mindestens die Median-Beliebtheit dieses Champions erreicht.
  Ohne diese zwei Regeln stünden bei Seraphine neun Augmente auf makellosen 170 ganz oben, die
  niemand je gespielt hat.
- **Die Kopfzeile im Spielbildschirm nannte den Modus doppelt** und schnitt den Titel nicht ab, was
  sich zu „Darius · ARAM M" überlappte. Das Label erscheint jetzt nur noch, wenn der Titel den
  Modus nicht schon trägt.
- **Custom-Spiele behalten ihren Modus.** Ein ARAM-Chaos-Spiel aus einer eigenen Lobby wurde als
  „Custom Game" geführt und damit wie ein Kluft-Spiel behandelt — mit Lane-Empfehlungen für die
  Heulende Schlucht. Ursache: Die Modus-Erkennung fragte die Custom-Kennzeichnung vor der
  Queue-ID, obwohl eine Custom-Lobby die ID ihres echten Modus mitschickt. Jetzt entscheidet die
  ID, und die Kennzeichnung nur noch dort, wo gar keine ID kommt. Dazu zwei in 1.3.0 fehlende
  Mayhem-Queues ergänzt: 3270 und 3280, beide aus dem laufenden Client gelesen.
- **`Tools -- ingame`**: schreibt mit, was die API des *laufenden Spiels* (Port 2999) hergibt —
  jedes Feld und jedes Event beim ersten Auftreten, dazu die Endpunkte aus dem Schema des Spiels.
  Spielernamen werden vor dem Schreiben ersetzt. Damit gemessen: einen Augment-**Endpunkt** gibt es
  nicht, weder im Client noch im Spiel. Ob ein Augment-**Feld** auftaucht, ist noch offen — der
  erste Durchlauf lief in einer Custom-Lobby, die gar keine Augments vergab (siehe
  `docs/augments.md`).

## 1.3.0 — 2026-09-19

- **Der Spielmodus wird erkannt und steht oben rechts.** Ranked Solo/Duo, Ranked Flex, ARAM und
  ARAM Mayhem, dazu Swiftplay, Clash und die übrigen — aus der Queue-ID, die der Client ohnehin
  mitschickt. Die IDs sind nicht geraten, sondern aus dem Client selbst gelesen
  (`/lol-game-queues/v1/queues`, alle 88 Queues mit Modus und Karte): Mayhem heißt dort
  „ARAM: Chaos", läuft unter 2400 (plus 2410 Turnier und 2450 „fast klassisch") und auf derselben
  Karte wie ARAM. Nebenbei korrigiert: 480 ist Swiftplay, Arena läuft heute unter 1750.
- **Der Modus entscheidet jetzt, welche Zahlen geholt werden.** Solo/Duo, Flex und ARAM sind bei
  OP.GG drei getrennte Datenbestände hinter einem Parameter — bisher schickte das Tool dort immer
  das, was in den Einstellungen stand, also im Zweifel die Zahlen einer Queue, die gar nicht
  gespielt wurde. Counter- und Build-Abrufe folgen jetzt der erkannten Queue. Die Einstellung
  bleibt für den großen Datenabruf zuständig (der passiert, bevor irgendwer weiß, was gequeued
  wird) und kennt jetzt auch `aram`; weicht die gespeicherte Tierlist von der gespielten Queue ab,
  sagt das Fenster das als Chip.
- **Für ARAM Mayhem führt OP.GG keine eigenen Zahlen.** Nachgeprüft am Schema: der `game_mode` ist
  ein Enum aus fünf Werten, Mayhem ist keiner davon. Das Tool nimmt deshalb die ARAM-Daten
  derselben Karte — und sagt es: ein Stern hinter dem Modusnamen, ein Chip neben dem Build. Erfinden
  ist keine Option, schweigen auch nicht.
- **Der Build folgt dem Matchup — und wenn es keins gibt, der besten Winrate.** Der geratene
  Ersatzgegner ist gelöscht. Bisher galt: kein aufgedeckter Lane-Gegner → Build gegen den auf dieser
  Lane häufigsten Champion, mit dem Hinweis, dass das nur eine Richtung ist. Jetzt kommt in genau
  dieser Lage der Build, den der eigene Champion auf dieser Lane insgesamt am besten fährt. Der
  Unterschied ist die Stichprobe: bei Darius Top trägt der Matchup-Kern gegen Jax **11 Games**, der
  Lane-Build je nach Bracket **8.800 bis 40.000**. Zwei Folgen, beide erwünscht: der Build steht
  jetzt schon direkt nach dem eigenen Lock statt erst nach dem gegnerischen Pick (und damit auch der
  Runen-Knopf), und in Blind Pick und Swiftplay ist er zum ersten Mal echt.
- Wo OP.GG mehrere Varianten eines Build-Slots mit Winrate liefert **und** die Stichproben es
  hergeben, wird nach Winrate sortiert — über die Wilson-Untergrenze, nicht über die rohe Zahl. Der
  Unterschied ist nicht akademisch: in den Matchup-Daten stehen 13 Games mit 61,5 % neben 113 Games
  mit 48,7 %, und jede Regel, die das erste nach oben schiebt, schiebt Rauschen nach oben. Der
  Matchup-Build bleibt deshalb bei „meistgespielt" — dort sind alle Stichproben zu dünn. Die
  situative Schuhwahl kommt darüber ausdrücklich **nicht** zurück.
- `Tools -- watch` und `replay` zeigen den erkannten Modus in derselben Zeile wie das Fenster:
  Name, welche OP.GG-Quelle daraus folgt, ob Lanes gelten, und den Mayhem-Vorbehalt.

- **ARAM und Mayhem bekommen endlich eine Empfehlung: die Bank.** Das Tool zeigte dort Build und
  Comps und schwieg zu der einzigen Entscheidung, die es auf der Heulenden Schlucht überhaupt gibt —
  behalten oder tauschen. Jetzt stehen dein Champion und alle auf der Bank in einer Liste, nach
  ARAM-Winrate sortiert, jeder mit seiner Stichprobe, dein eigener als solcher markiert. Dieselben
  Zeilen, dieselben Fehlerbalken und dieselbe Gleichauf-Markierung wie auf der Kluft.
  Die Feldnamen der Bank stammen aus dem Schema des Clients selbst (`/help?format=Full`, Typ
  `BenchChampion`) und nicht aus einer Vermutung über das Payload.
  Die Zahlen sind gröber als überall sonst und die Liste sagt es: OP.GG liefert für ARAM nur eine
  auf zwei Nachkommastellen gerundete Winrate, und `positions` — die Quelle, aus der sich die
  Rift-Zahlen exakt rekonstruieren lassen — kommt dort leer zurück (gemessen 19.09.2026). Die
  Rundung ist als eigener Fehleranteil eingerechnet, damit sub-Prozentpunkt-Unterschiede ehrlich
  als „gleichauf" erscheinen. Ein voller Prozentpunkt bleibt unterscheidbar.
  Getauscht wird nichts automatisch; die verbleibenden Rerolls stehen in der Kopfzeile.

### Behoben

- **Der Build-Cache konnte Solo/Duo und Flex nicht auseinanderhalten.** Seit es den Build ohne
  Gegner gibt, hängt der an Queue **und** Rang-Bracket — der Dateiname kannte aber nur Patch,
  Champion, Lane und Gegner. Ein in Flex geholter Build wurde damit im nächsten Solo/Duo-Draft
  wortlos weitergereicht. Pläne tragen jetzt eine Variante (`ranked-gold`) im Dateinamen;
  Matchup-Pläne behalten ihren alten Namen, weil ihre Quelle weder Queue noch Bracket kennt. Alte
  Cache-Dateien werden verworfen statt falsch beschriftet.
- **Der Build-Abruf hatte keine Obergrenze.** Gezählt wurde er gegen das Draft-Budget, geprüft
  nicht — eine flackernde Lane-Vorhersage konnte beliebig viele Anfragen an einen fremden Server
  erzeugen. Jetzt gilt dieselbe Grenze wie für die Counter.
- **Eine angenommene eigene Lane durfte einen Gegner auswählen.** Nennt weder Client noch Vorhersage
  eine Lane, fällt der Build auf die Hauptlane des Champions zurück. Als Position ist das richtig;
  als Grundlage für „wer steht mir gegenüber" verkettet es zwei Vermutungen zu einer konkreten
  Behauptung über ein Duell. Dort gibt es jetzt nur noch den gegnerlosen Build.
- **Kopfzeile und Markierung widersprachen sich bei der Gleichauf-Gruppe.** Lag Platz 1 mit
  niemandem gleichauf, schwieg die Kopfzeile („erst ab zwei"), die Zeile trug aber trotzdem die
  Akzentkante bzw. im Testwerkzeug das `=`, das „statistisch nicht zu trennen" bedeutet. Die Regel
  liegt jetzt in `CountLeadingTies` selbst: entweder eine Gruppe ab zwei, oder keine.
- **In Modi ohne Lanes wurden Counter geholt, die nirgends angezeigt werden.** ARAM, Mayhem und
  Arena zeigen weder Vorschlagsliste noch Matchup-Panel noch Duell-Zahlen — die bis zu fünf
  Counter-Abrufe pro Draft liefen trotzdem, und auf der Heulenden Schlucht antwortet OP.GG darauf
  ohnehin mit „insufficient matchup sample". Fällt weg; der Build wird dort weiter geholt.
- Zusammengeführt: `MainLaneLogOdds` und der Build-Pfad beantworteten „auf welcher Lane spielt
  dieser Champ eigentlich" mit zwei getrennten Schleifen. Der Kommentar an der Stelle warnt genau
  davor — jetzt gibt es eine Implementierung.

## 1.2.1 — 2026-09-19

- **An der App ändert sich nichts.** Diese Version ist verhaltensgleich zu 1.2.0; sie existiert, um
  den reparierten Veröffentlichungsweg einmal echt zu gehen. Repariert wurde das, was 1.2.0 fast
  zerlegt hätte: Windows PowerShell 5.1 verpackt jede stderr-Zeile eines aufgerufenen Programms in
  einen Fehler, sobald die Ausgabe des Skripts umgeleitet wird — und Git schreibt dort
  Routinemeldungen hin („LF will be replaced by CRLF"). Der Lauf brach deshalb ab, nachdem der
  Installer fertig gepackt war und bevor Commit, Tag und Upload liefen; den Rest musste ich von
  Hand nachziehen. `release.ps1` und `publish.ps1` bewerten jedes aufgerufene Programm jetzt nur
  noch an seinem Exitcode, dem Einzigen, was es über seinen Erfolg zusagt.
- Das Testwerkzeug zeigt dieselbe Liste wie das Fenster: `Tools -- recommend` druckt jetzt
  Fehlerbalken und markiert mit `=`, was von Platz 1 statistisch nicht zu trennen ist, `--terms`
  legt jedes Kriterium einzeln offen. Ein `-` steht für „niemand" — ein leeres `""` verschluckt die
  Shell, und die nächste Liste rutschte dann unbemerkt in den Gegner-Platz.

## 1.2.0 — 2026-09-19

- **Das Fenster spricht jetzt League.** Die Texte standen in Lehrbuch-Deutsch da, während im Client
  daneben und im Voice-Chat andere Wörter fallen: aus „Siegquote" wird **Winrate**, aus „Duell"
  **Matchup**, aus „Bot" **Botlane**, aus „Konter" **Counter**, aus „Bann" **Ban**, aus „physisch /
  magisch" **AD / AP**, aus „Rüstung / Magieresistenz / Zähigkeit" **Armor / MR / Tenacity**, aus
  „Aufstellung" **Comp**, aus „Nahkampf" **Melee**, aus „Spiele" **Games** und aus „Mitspieler"
  **Teammate**. Die Teamfight-Tabelle heißt ihre Zeilen jetzt CC, Engage, Peel, Ranged und Scaling;
  der Build zeigt Start, Boots, Core und Late, die Shards Adaptive Force und Attack Speed. Im Score
  heißt die Zeile „Matchup" statt „Matchup mit Gegner" und „Enemy-Team" statt „Übrige Gegner", und
  Platz 1 ist der **beste Pick der Liste**, nicht die beste Wahl.
- **Die gegnerische Comp zählt jetzt mit.** Sie wurde die ganze Zeit berechnet, nach dem
  Lock in der Vergleichstabelle gezeichnet — und für jede Empfehlung weggeworfen: der
  Comp-Term sah ausschließlich Lücken im *eigenen* Team. Vier Regeln stellen die
  Spiegelfrage, was der Pick gegen das ausrichtet, was sie mitgebracht haben: steht ihre Backline
  ohne Frontline da, kann jemand von ihnen einen Kampf eröffnen, sind sie alle Melees, wird
  ihr Team erst spät gefährlich. Dazu das Gegengewicht — zwei Frontline-Körper kosten einen
  Assassinen Punkte. Gemessen an einem Top-Draft gegen Jax/Viego/Syndra (Frontline 0): Tryndamere,
  Pantheon und Yone kommen in die ersten acht, Teemo, Kayle und Ornn fallen heraus, Quinn gewinnt
  1,2 Punkte. Die gemessenen Matchups an der Spitze bleiben unverändert — die Regeln teilen sich die
  Deckelung des vorhandenen Terms, der Anteil ohne Winrate-Grundlage wächst also nicht.
- **Die Einordnung steht jetzt in der Liste, nicht hinter einem Pfeil.** „bester Pick der Liste",
  „gleichauf mit Platz 1", „knapp dahinter", „deutlich dahinter" wurde die ganze Zeit berechnet und
  nur *innerhalb* der aufgeklappten Aufschlüsselung gezeigt — die eine Zeile, die sagt, ob die
  Reihenfolge überhaupt etwas bedeutet, kostete einen Klick pro Zeile. Sie steht jetzt unter der
  Zahl, und eine Akzentkante markiert jede Zeile, die von Platz 1 statistisch nicht zu trennen ist.
- **Die Liste ist eine Liste, keine Kartensammlung.** Acht gerahmte Kästen ziehen acht Rahmen um
  genau die Dinge, die man vergleichen will. Jetzt trennt eine Haarlinie, der Zeiger hebt die Zeile
  hervor, und die Chips haben ihre gefüllten Pillen verloren: fast jeder Chip spricht *für* seine
  Zeile, grün färbt also die Regel und lässt nichts für die Ausnahme. Helligkeit trägt jetzt die
  Unterscheidung, Rot bleibt als einzige Farbe übrig — und wird deshalb gesehen, etwa bei den
  offenen Countern im Blind-Pick.
- Dazu aufgeräumt: die Zug-Karte ist eine Zeile statt eines 80 Pixel hohen Kastens um zwei Wörter,
  Sitzplatz-Nummern stehen nur noch dort, wo kein Champion sie schon benennt, die Lane-Auswahl
  liest sich als Text mit Pfeil statt als Formularfeld, leere Sitzplätze zeichnen keine grauen
  Kacheln mehr, und „Daten aktualisieren" ist ein ruhiger Knopf statt des lautesten Elements im
  Fenster.
- **Das Ban-Urteil war unerreichbar geworden.** Die Schwellen 4,5 und 2,5 Punkte stammen aus der
  Zeit, als OP.GGs Tier noch in den Ban-Wert einging. Gemessen über die ersten acht Bans aus fünf
  Drafts (40 Zeilen): Maximum 4,4 — „wichtiger Ban" konnte gar nicht mehr vorkommen, und die
  halbe Liste trug „optional". Jetzt liegt die Schwelle beim obersten Zehntel (3,5) und beim
  Median (2,5); darunter steht gar nichts, statt achtmal dasselbe Wort.
- Ohne Lane — Custom Games, Blind Pick ohne Zuweisung — nahm die Grundstärke bisher die **beste**
  der fünf Lane-Zeilen. Ein Maximum über fünf verrauschte Schätzungen wählt aber die glücklichste
  Stichprobe, nicht die beste Lane, und der Chip konnte eine Lane nennen, auf der der Champion
  3 % seiner Games hat. Jetzt zählt die Lane, auf der er tatsächlich gespielt wird. Damit
  beantworten nicht mehr drei Stellen dieselbe Frage auf drei Arten.

## 1.1.0 — 2026-09-19

- **OP.GGs Tier zählt nicht mehr in die Prozentzahl.** Es steht weiter neben jeder Zeile, jetzt als
  grauer Hinweis statt als Argument. Gemessen an den 273 Lane-Zeilen des Gold-Snapshots erklärt das
  Tier 46,8 % der Streuung genau der Winrate, zu der es addiert wurde — und 45,2 % der Streuung
  der *Pickrate*. Es war zur Hälfte eine zweite Portion Winrate und zur Hälfte eine
  Beliebtheitsstimme, und zwar in voller Höhe: über die Leiter hinweg 0,16 Logit gegen 0,156 Logit
  Winrate-Spanne. Sichtbar wird das dort, wo bisher „S-Tier auf Top" die einzige Begründung war:
  Mordekaiser und Teemo verlassen die ersten acht, Camille (53 % gegen Darius) und Heimerdinger
  (53,2 % WR) kommen hinein. Die Ban-Punkte halbieren sich, weil das Tier dort doppelt hing.
- **Dünne Matchups behaupten nichts mehr.** Eine Matchup-Quote wird nicht mehr auf 50 % gezogen,
  sondern auf das, was die beiden Lane-Winrates ohnehin sagen — plus den Versatz, den OP.GGs
  Auswahl mitbringt (sie listet die Gegner, die auffallen, nicht alle). Das ist kein Detail: das
  mittlere gespeicherte Matchup hat 197 Games gegen ein Prior-Gewicht von 150, der Prior trägt also
  43 % dessen, was der Score liest, bei 60 Games 71 %. In der Kreuzvalidierung über alle 1.482
  Kanten (`Tools -- matchupfit`) schlägt die neue Grundannahme die alte um 0,58 % LogLoss und
  halbiert den quadratischen Fehler beinahe (Brier 0,00236 gegen 0,00438); ein pauschaler
  Mittelwert gewann 0,03 %. Zusammen mit derselben Zentrierung im Matchup-Term heißt „wir wissen es
  kaum" jetzt auch genau das — vorher war es für einen starken Champion ein Abzug.
- Die Duo-Basislinie wurde an sich selbst gemessen: sie mittelte Quoten, die vorher auf 50 %
  gezogen worden waren. Roh gemessen liegt sie bei 0,0743 statt 0,0563 Logit — 0,45 Punkte, die
  jedem Duo fehlten. Wirksam mit dem nächsten Datenabruf; `Tools -- inspect` zeigt jetzt
  gespeicherte und nachgerechnete Basislinien nebeneinander.
- Auch die Ban-Liste zählt die allgemeine Stärke nicht mehr doppelt: „schlägt unseren X" misst
  jetzt, wie viel mehr als üblich.
- **Frühe Picks sehen ihr Counter-Risiko.** Solange auf deiner Lane niemand aufgedeckt ist, trägt
  jede Zeile „N offene Counter": noch freie Champions, die gegen diesen Pick besser abschneiden als
  seine Gegner üblicherweise. Im Blind-Draft liegen Singed und Nasus bei drei, Malphite bei sieben
  — bei fünf statistisch gleichwertigen Zeilen ist das der Unterschied, nach dem man sucht. Zählt
  nicht in die Prozentzahl hinein: ob der Gegner sie nimmt, sagen die Daten nicht.
- **Die Zahlen können jetzt deine Liga beschreiben.** `Tools -- settings tier gold` (oder
  `platinum`, `platinum_plus`, …) stellt das Rang-Bracket ein; Lane-Zahlen, Matchups und Tier kommen
  dann von dort. Vorher mischte ein einziger Score zwei Populationen: Lane-Stärke aus OP.GGs
  Standard-Bracket (Emerald+), Matchups aus allen Rängen. Wirksam mit dem nächsten Datenabruf, die
  Fußzeile nennt das Bracket.
- **Der Build zeigt, was es sonst noch gibt.** Unter Start/Boots und unter dem Core steht „auch
  gespielt" mit Winrate und Anzahl Games jeder Alternative. Die Daten lagen längst im Cache und
  wurden weggeworfen: im letzten Abruf standen Stahlkappen mit 46,5 % oben, während Merkurstiefel
  (49,1 %) und Stiefel der Schnelligkeit (52,2 %) in derselben Datei lagen. Nichts wird vorgezogen.
- **ARAM bekommt einen ARAM-Build** statt eines Summoner's-Rift-Builds gegen einen erfundenen Gegner — und
  keine Lane-Empfehlungen, keine Lane-Beschriftungen, keine Matchup-Prozente mehr. Der
  Comp-Vergleich bleibt.
- **OP-Tier wurde falsch gelesen** — OP.GGs beste Stufe (0) galt als „unbewertet", was Jinx auf Botlane
  und Thresh auf Support je drei Punkte kostete. Erledigt sich durch den Punkt ganz oben: das Tier
  zählt gar nicht mehr in den Score. Der Chip zeigt jetzt für beide korrekt OP statt gar nichts.
- **Ein Update räumt keinen laufenden Draft mehr aus.** Wer in der Lobby aktualisiert und dann in
  einen Champ Select kommt, verlor bisher mitten im Draft alle geholten Zahlen — still.
- **Der Patch wird geprüft.** Läuft das Spiel auf einem neueren Patch als die Daten, sagt die
  Fußzeile das, statt nur das Dateialter zu nennen.
- Die Farbe einer Empfehlungszeile misst den Abstand zu Platz 1 statt den zu 50 % — vorher trugen
  auf einer starken Lane alle acht Zeilen dieselbe grüne Pille.
- Ein Duo zählt nur noch, soweit es besser ist als die Duos, die OP.GG überhaupt auflistet (deren
  Mittel liegt bei 51,4 %). Vorher war allein die Existenz einer Duo-Zeile 0,8 Punkte wert.
- Prozente im Build folgen ihrer Stichprobe: unter 50 Games steht „dünne Datenlage · N Games".
- Der Kauf-Hinweis sagt jetzt „67 % der Gegner-Champions sind physisch" statt „Gegner macht 67 %
  physischen Schaden" — gezählt werden Champions, nicht Schaden. Und er verschwindet nicht mehr,
  wenn kein Build geladen werden konnte.
- Draft-Abrufe haben zehn Sekunden statt dreißig, Fehlversuche kosten kein Kontingent mehr, und
  wenn nichts mehr geholt wird, sagt die Statuszeile das statt „versuche es weiter".
- **Ein Aussetzer der Verbindung beendet keinen Draft mehr.** Bricht der Event-Socket kurz weg,
  galt das als „Champ Select vorbei": Build weg, alle geholten Counter-Kanten weg, Abruf-Kontingent
  auf null. Der Grund war, dass „der Client sagt, es läuft keins" und „die Anfrage kam nicht durch"
  denselben Wert hatten. Jetzt schließt nur eine Antwort das Panel, kein Schweigen.
- **Ein Spiel ohne Build zeigt nicht mehr den Startbildschirm.** „Wartet auf das nächste Champ
  Select" stand die ganze Partie lang da, während die fertige Lane-Übersicht ungenutzt daneben lag.
  Die Spielansicht hängt jetzt am laufenden Spiel; ohne Build bleiben Runen und Kaufreihenfolge
  weg und eine Zeile sagt, dass keiner vorliegt.
- Der Runen-Knopf versprach „funktioniert bis zum Ladebildschirm" und sperrte genau dort. Jetzt
  sagt er, was er tut: klickbar bis zum Spielstart.
- **Die Fußzeile sagt, wofür Bracket und Warteschlange überhaupt gelten.** Gemessen an OP.GGs
  Schemas nimmt nur die Champion-Analyse beide Parameter an — Tierlist, Duo-Werkzeug und
  Matchup-Guide keinen von beiden. Ein Gold-Snapshot ist in den Lane-Zahlen und Countern Gold, in
  den Duos nicht. Steht die Einstellung auf etwas anderem als die Datei, steht auch das da.
## 1.0.3 — 2026-09-04

- Um die Zug-Karte („Du pickst") läuft kein Verlaufsrahmen mehr. Sie hat jetzt denselben ruhigen
  Rand wie jede andere Karte; dass du am Zug bist, sagt die blaue Überschrift.
- Dein eigenes Matchup bleibt während Pick und Ban stehen. Über der Vorschlagsliste sitzt eine
  feste Zeile „DEIN MATCHUP" mit beiden Champions, Lane, Anzahl Games und Winrate — die Liste
  darunter folgt weiter der Uhr, aber dein Matchup springt nicht mehr weg. Klickst du einen
  Teammate an, siehst du wie bisher dessen Matchup in der großen Karte.
- Ist das Spiel vorbei, zeigt das Fenster wieder den Startbildschirm. Vorher blieb die Build-Karte
  des beendeten Spiels bis zum nächsten Draft stehen — mit Runen zum Übertragen und Items zum
  Kaufen für ein Match, das längst gelaufen war.
- In der Lane-Übersicht steht jede Winrate neben dem Champion, für den sie gilt: links dein
  Team, rechts der Gegner. Der Balken schlägt von der Mitte zur führenden Seite aus — nach links,
  wenn dein Champion vorn liegt, nach rechts, wenn der Gegner führt. Die halbe Breite sind zehn
  Punkte Abstand zu einem ausgeglichenen Matchup, damit der Unterschied überhaupt sichtbar wird.
- Die Spielansicht zeigt unter den Skills alle fünf Lanes des fertigen Drafts: wer gegen wen
  steht, die Winrate deiner Seite in jedem Matchup und darunter den Draft als eine Zahl. Fehlt
  eine Matchup-Statistik, bleibt die Zahl weg statt 50 % zu behaupten; eine Lane, auf der nur eine
  Seite aufgedeckt wurde, nennt trotzdem den eigenen Champion.

## 1.0.2 — 2026-09-02

- Item-Icons, die für das aktuelle Matchup neu geladen werden, erscheinen sofort. Vorher blieben
  genau diese Kacheln als Text stehen, bis irgendein anderes Ereignis das Panel neu zeichnete;
  Icons aus früheren Drafts waren immer da. Betrifft auch Runen- und Summoner-Spell-Icons bei
  jemandem, der noch kein großes Daten-Update gelaufen hat.
- Die Build-Karte erscheint nicht mehr ohne Build. Ein Klick auf einen Teammate zeigte sie
  auch dann, wenn man selbst noch nicht gepickt hatte — mit leerem Inhalt und der Kopfzeile des
  vorherigen Drafts („DEIN BUILD · Darius · Top").
- Klickt man einen Teammate an, ist der Text auch für ihn geschrieben: „Matchup von
  Teammate 2" statt „Dein Matchup", und das Matchup läuft für ihn, nicht für dich.
- Die Ban-Liste nennt keine Lane mehr in der Kopfzeile. Sie stand auf der eigenen Lane, während
  die Vorschläge nach den Lanes ausgewählt werden, die der Gegner noch füllen kann — „Bans für
  dich · Top" über einer Liste aus Supports.
- Solange kein gegnerischer Pick aufgedeckt ist (Blind Pick), zeigen die Team-Spalten einen
  Strich statt zweimal „50,0 % WR". Die Zahl entsteht aus dem Unterschied beider Teams; ohne
  Gegner war sie ein Ergebnis, das nichts gemessen hat.
- Fehlt die Matchup-Statistik, heißt es jetzt „Für dieses Matchup hat OP.GG keine Statistik" statt
  „OP.GG kennt dieses Matchup nicht" — direkt darunter stand ein Build für genau dieses Matchup.

## 1.0.1 — 2026-09-02

- Der Startbildschirm meldet nach der Update-Prüfung, dass die installierte Version die neueste ist
  („Version 1.0.1 · auf dem neuesten Stand"). Ohne diese Zeile war eine aktuelle Installation nicht
  von einer zu unterscheiden, deren Prüfung nie lief.

## 1.0.0 — 2026-09-02

- Erste installierbare Version: Installer mit eingebauter .NET-Runtime, Selbst-Update über GitHub
  Releases (Prüfung beim Start, Installation nur per Klick).
