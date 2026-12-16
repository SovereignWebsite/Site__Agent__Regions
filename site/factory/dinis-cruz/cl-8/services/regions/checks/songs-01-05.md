# Source check: songs 01 to 05 (Portugal by region)

Scope: the sections "The story" and "The music, and why" of the five .md files. Lyrics and Suno prompts ignored.
Method: each source URL opened with WebFetch. Where WebFetch failed or returned only binary PDF data, I retried with curl (browser user-agent) and pdftotext on the saved PDF, and say so. Quotes are short, in the original language.
Verdicts: SUPPORTED, PARTLY, NOT FOUND (in opened sources), CONTRADICTED.

## Summary

| Song | Supported | Partly | Not found | Contradicted |
|---|---|---|---|---|
| 01 Miranda do Douro | 6 | 2 | 2 | 0 |
| 02 Mertola | 3 | 3 | 4 | 0 |
| 03 Ponte de Lima | 7 | 2 | 0 | 0 |
| 04 Monsanto | 9 | 1 | 1 | 0 |
| 05 Lajes do Pico | 8 | 4 | 1 | 0 |

Failed or unusable URLs (details per song):
- Song 01: infopedia.pt Miranda do Douro (403); infopedia.pt Pauliteiros de Miranda (403); 360teste.patrimoniocultural.gov.pt (403); cetapsrepository.letras.up.pt (bot-check page, no content). The clicksememorias blog failed in WebFetch (redirect to a Google captcha) but opened with curl.
- Song 02: infopedia.pt Igreja Matriz de Mertola (403, also with curl and the alternative URL form); roteirosarqueologicosdoalentejo.uevora.pt (serves unrelated online-gambling spam instead of the page, in WebFetch and curl: unusable, and not safe to link).
- Song 03: folkways.si.edu (403).
- Song 04: none failed. The ISCTE thesis and the Aldeias Historicas brochure needed pdftotext (WebFetch returned binary or a size error).
- Song 05: visitportugal.com node 525953 (bot-check page, no content); proa.ua.pt (too many redirects). The Azores crafts PDF needed pdftotext.

Living private persons named in the five stories: none. (The ISCTE thesis names two living people, which the story does not use. Do not quote them.) Decimus Junius Brutus is historical.

Important caveat for song 01: the key Infopedia page could not be opened by me. Its wording below comes only from the excerpt shown in a web search result, so treat it as "seen in search excerpt, page not opened".

---

## 01 Miranda do Douro, O Menino da Cartolinha

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| 1 | The Sé keeps a small statue of the Christ Child dressed as a gentleman with a top hat (Menino Jesus da Cartolinha) | SUPPORTED | Blog (curl): "O Menino Jesus da Cartolinha, venerado na Sé de Miranda do Douro ... vestida com cartola e traje de gala" |
| 2 | Legend: in a battle between Miranda and the Spanish the defenders were exhausted and hungry; a boy in a top hat gave them courage and they won | PARTLY | Infopedia (search excerpt only): "no meio de uma batalha entre o povo de Miranda e os Espanhóis, os Portugueses se sentiram muito cansados e com fome". Blog: "um jovem fidalgo cavaleiro, surgido nas muralhas, terá inspirado a resistência e consequente expulsão dos invasores". So hunger and Spanish are backed, but the blog's figure is a young nobleman on the walls, not a child; "gave courage" and "won" rest on the blog's "inspirou a resistência". |
| 3 | They looked for him, he was gone, and they cried "milagre foi o Menino Jesus!" | SUPPORTED (search excerpt only) | Infopedia excerpt: "o menino desapareceu e o povo gritou 'milagre foi o menino Jesus!'" |
| 4 | They carved a statuette of a boy with a top hat | SUPPORTED (search excerpt only) | Infopedia excerpt: "Daí terem esculpido uma estatueta de um menino com uma cartola enfiada na cabeça" |
| 5 | On the Day of Kings (6 January) the statue takes part in the procession | SUPPORTED | Blog: "Anualmente, no Dia de Reis, o Menino Jesus da Cartolinha participa na procissão". (The date 6 January is the calendar date of Epiphany, not in the source.) |
| 6 | Dating: Infopedia says mid-17th century; a local blog ties it to the War of the Spanish Succession | SUPPORTED | Infopedia excerpt: "em meados do século XVII". Blog tags and text: "Guerra de Sucessão Espanhola". Note: the blog dates the statue itself to the 18th century ("singular imagem do século XVIII"), which is not mentioned in the story and could be added as a third datum. |
| 7 | "Miranda was retaken from a Spanish garrison in 1711" | NOT FOUND | Not in the blog text or in the opened Wikipedia page. Wikipedia (Castle of Miranda do Douro) says only that the castle "fell into the hands of the Castilians" in 1710 and does not mention 1711. Remove or source it. |
| 8 | Terra de Miranda has its own bagpipe, the gaita de foles mirandesa, played with caixa de guerra and bombo for the Pauliteiros de Miranda | PARTLY | TRANS 2015 (pdftotext, Spanish): "conjunto instrumental de gaita, caja y bombo" for the Pauliteiros of Miranda do Douro. The exact terms "mirandesa" and "caixa de guerra" were not found in opened sources (the Infopedia page that should carry them returned 403). |
| 9 | The Pauliteiros are men who dance hitting wooden sticks, in a binary rhythm | SUPPORTED | TRANS: "danzas ejecutadas por hombres, que hacen uso de pequeños palos"; "La música ... por lo general en ritmo binario". (2/4 itself is not stated; the story's "2/4" is the song's description.) |
| 10 | "The story is a Christmas and Epiphany story" | NOT FOUND | Epiphany is backed (claim 5). Christmas is not mentioned in any opened source. Suggest "an Epiphany story". |

Reads as invented or unsafe: the 1711 detail; "Christmas". The Castle of Miranda page, listed "for a later song", is not used in the story.

---

## 02 Mertola, Pedra sobre pedra

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| 1 | On the hill of Mertola stands a small white church, the Igreja Matriz | NOT FOUND | Church confirmed by en.wikipedia (Church of Nossa Senhora da Anunciacao, "likely built at the end of the 12th century as a mosque"). Location "on the hill" and "small white" not stated in opened sources. |
| 2 | Built as a mosque, an Almohad mosque of the 12th and 13th centuries | PARTLY | en.wikipedia: "likely built at the end of the 12th century as a mosque" (no Almohad, no range). pt.wikipedia (extra source I opened): "segunda metade do século XII", mihrab "associated with the Almohad period", and it says a Christian building was converted into a mosque. A search excerpt of Infopedia gives "12th to 13th century" but the page was not opened. |
| 3 | One of the very few in Portugal whose mosque can still be read in the walls | NOT FOUND | No opened source says this. |
| 4 | Horseshoe arches and the mihrab survive inside | PARTLY | pt.wikipedia: original doors had "arco em ferradura" with alfiz, rediscovered in the 1950s works; the mihrab is covered with plaster where the high altar stands. en.wikipedia: "niche-shaped mihrab framed by polylobal stucco blind arches". So the arches are doorways, and the mihrab is partly hidden/plastered. |
| 5 | In the 16th century the mihrab and some old doorways were closed up, and stone vaults raised over the original columns | PARTLY | pt.wikipedia: 1532 remodelling replaced the roof with "abobadas nervuradas" and altered the main door. en.wikipedia: ogive vaults on cylindrical columns. Closing the mihrab and doorways in the 16th century is not stated (pt.wikipedia says the mihrab was plastered after the church conversion). |
| 6 | A piece of Roman marble carved with leaves in the 2nd century AD is set into a wall | NOT FOUND | pt.wikipedia only says the forecourt was paved with marble from ancient Roman buildings ("extrahidos de antigos edificios romanos"). No leaves, no wall, no 2nd century. The University of Evora page (the intended source) is unusable. This claim came from a search summary and should be dropped or sourced elsewhere. |
| 7 | Classified a National Monument in 1910 | SUPPORTED | pt.wikipedia: classified by decree of 16 June 1910. (en.wikipedia lists it only under National monuments, no date.) |
| 8 | Cante alentejano is sung without instruments by groups of singers | SUPPORTED | UNESCO: "performed without instrumentation" |
| 9 | A low solo voice (ponto) opens; a high voice (alto) enters a third or a tenth above; then the group joins in parallel thirds | SUPPORTED | UNESCO: "The ponto, in the lower range, starts the singing"; "the alto ... duplicates the melody a third or a tenth above"; "The entire choral group then takes over"; "singing the remaining stanzas in parallel thirds". "Leads" for the alto is a slight embellishment. |
| 10 | It is sung in its villages and churches, slow and solemn | NOT FOUND | Not stated in the opened UNESCO text I read. "Slow and solemn" is the writer's characterisation. |

Reads as invented or unsafe: the Roman marble detail; "one of the very few in Portugal"; "small white church". The stories say the search summary reported the marble and 1910 and told the publisher to check; 1910 checks out, the marble does not.

---

## 03 Ponte de Lima, O rio do esquecimento

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| 1 | A Roman army under Decimus Junius Brutus reached the river Lima | SUPPORTED | en.wikipedia (Lima river): Brutus "the first Roman to cross the river". Lethe article: Decimus Junius Brutus Callaicus, 138 BCE. |
| 2 | The soldiers would not cross, believing it the Lethe, river of forgetfulness; whoever crossed would forget home, family and name | SUPPORTED | Paco de Lanheses: soldiers "terrified" and would not cross, believing it was the Lethe. Xataka: "os militares se recusavam a atravessa-lo". Lima wiki: "The Romans identified the Lima ... with the mythical Lethe". (Forgetting "home, family and name" is the standard sense of the legend, only memory loss is stated in the sources.) |
| 3 | The general crossed alone | PARTLY | Paco de Lanheses: "he crossed first", helped by a sandbar at low tide; it does not say alone. Xataka: he crossed "holding his flag". "Alone" is an inference. |
| 4 | From the far bank he called the soldiers by name, one by one; hearing their names, they crossed | SUPPORTED | Lethe wiki: "personally crossed the Lima, and then called his soldiers from the other side, one by one, by name"; they then crossed "without fear". |
| 5 | Sources give about 138 BC (others 136 or 135) | SUPPORTED | Wikipedia Lethe and Xataka: 138 BC; Paco de Lanheses: 136 BC; Clube Travel (statue page, extra source): "135 B.C." |
| 6 | "More than two thousand years ago" | SUPPORTED | Arithmetic from the dates above. |
| 7 | By the bridge in Ponte de Lima a statue of the general on horseback stands on one bank and statues of his soldiers on the other | PARTLY | Clube Travel (extra source): statue of Decius Brutus unveiled 2009, iron and granite, over two metres, commemorating the 135 BC crossing; the page does not mention soldier statues or a horse. A search result excerpt (not an opened page) said soldier statues stand on the opposite side. The soldiers' statues are therefore not confirmed by a page I opened. |
| 8 | The Minho has the concertina, cavaquinho, viola braguesa, ferrinhos and bombo, for the vira and the chula | SUPPORTED | Municipio de Vila Verde: "concertinas, guitar, viola braguesa, ferrinhos, cavaquinhos, reco-reco, bass drum, and castanets"; dances "viras, malhoes, and chulas". (The page is about the Moure folklore group in the Lower Minho and says "bass drum", not "bombo".) |
| 9 | Concertina and sung contests at the Feiras Novas of Ponte de Lima | SUPPORTED | UTAD thesis (pdftotext), abstract: "Encontros de Concertinas e Cantares ao Desafio, nas Feiras Novas de Ponte de Lima". |

Smithsonian Folkways page: 403, not used. Nothing in the story reads as invented; the legend is told as a legend.

---

## 04 Monsanto, O cerco de Monsanto

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| 1 | Monsanto tells of a siege of its castle | SUPPORTED | Lifecooler: "num dos muitos cercos, dizem uns que dos romanos, outros dos mouros". CM Idanha: "cerco castelhano". |
| 2 | Defenders fed their last wheat to a calf and threw it from the walls (or rolled it down the slope) | SUPPORTED | ISCTE thesis (pdftotext), note 50: "foi lancada do castelo uma bezerra alimentada com o pouco trigo e aveia que sobrava". CM Idanha: "uma vitela recheada de trigo" rolled down the slope. Lifecooler: calf thrown to the enemy. |
| 3 | The besiegers, seeing a well-fed animal, thought there was plenty and gave up | SUPPORTED | ISCTE note 50: "para enganar o exercito romano, que, desmoralizado, acabou por abandonar a aldeia". CM: the attackers thought the town had plenty of food and lifted the siege. |
| 4 | Besiegers disputed: Romans in one account, Moors or Romans in another, Castilians on the municipal tourism page; no source gives a year | SUPPORTED | ISCTE: "cerco do exercito romano". Lifecooler: Romans or Moors. CM Idanha tourism page: "cerco castelhano". No year in any of them. |
| 5 | Festa das Cruzes on 3 May: women carry pots of flowers on their heads up to the castle with adufes and songs, and throw the pots from the top, a sign of plenty in memory of the siege | SUPPORTED | ISCTE: "as mulheres da aldeia preparam potes com flores que levam a cabeca ate ao topo do castelo, em cortejo ... ao som dos adufes e de cantigas tradicionais. Do cimo do castelo, esses potes, que simbolizam a abundancia, sao lancados em memoria da vitoria da aldeia a um cerco". Lifecooler: held every year on 3 May. |
| 6 | The marafonas, cloth dolls made at festival time, are believed to protect houses from thunderstorms | SUPPORTED | Aldeias Historicas de Portugal Monsanto brochure (not in the story's source list; opened via curl and pdftotext): "These ragdolls, without eyes or mouths, were traditionally made for the Festa das Cruzes ... protecting houses from thunderstorms." None of the seven listed sources carries this, so add the brochure to Sources. |
| 7 | In 1938 Monsanto won a national contest as "the most Portuguese village in Portugal" | SUPPORTED | Wikipedia: awarded "the most Portuguese village of Portugal" in 1938. ISCTE: contest "organizado pelo Secretariado de Propaganda Nacional em 1938". |
| 8 | Its prize, a silver cockerel, stands in replica on the clock tower | SUPPORTED | CM Idanha: "replica do galo de prata" at the top of the Torre do Relogio. Wikipedia: the Silver Rooster was the trophy and is atop the clock tower (it does not say replica). |
| 9 | The adufe is played by women in the Beira Baixa; group singing, passed from grandmothers to granddaughters, for pilgrimages, feasts and work | SUPPORTED | Wikipedia (Adufe): "Traditionally, it was only played by women"; Beira region of Castelo Branco. ISCTE: "as avos ensinavam as filhas e as netas o cancioneiro e o toque do adufe"; group practices linked to "romarias e festividades religiosas", profane ceremonies and "a jornada de trabalho". |
| 10 | Slower and more repetitive than adufe songs elsewhere | PARTLY | ISCTE note 22: in the Alentejo, Tras-os-Montes and border areas the adufe gives "ritmos mais rapidos e menos repetitivos" than "na Beira Baixa". The comparison is backed; "slower" is the reverse of "faster" and is fair. Only the general contrast, not each regional claim, is sourced. |
| 11 | Its rhythm never exists apart from the song | NOT FOUND | Not stated. ISCTE speaks of "o toque e o cancioneiro" together, but not this strong claim. Soften. |

CM Idanha 2014 festival news: opened, mentions the pot ritual and "lenda do cerco do castelo" but no women or adufes. The 2015 UNESCO Creative City page: opened (Idanha-a-Nova named a Creative City of Music; the adufe is "simbolo maior da riqueza e da tradicao musical do concelho"), not used in the story text. No private persons in the story (the thesis names living adufe players; not used).

---

## 05 Lajes do Pico, Os baleeiros

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| 1 | For two centuries the men of Pico hunted sperm whales from open boats with hand-thrown harpoons | PARTLY | National Geographic (Azores in general; Pico appears only in captions): "hand-thrown harpoons", under sail or oars. Visit Azores: whaling prospered on Pico "from the nineteenth century up until the 1980s". "Two centuries" is a round figure (19th century to 1987 is nearer 1.5 to 2 centuries). |
| 2 | Islanders were joining New England whaling ships in the 1700s | SUPPORTED | National Geographic: "U.S. whaling boats from New England in the 1700s". Azores Getaways: New England ships "recruited island men from the 18th century". |
| 3 | Whaling flourished on Pico from the nineteenth century | SUPPORTED | Visit Azores: "from the nineteenth century up until the 1980s". |
| 4 | Lookouts (vigias) watched the sea above each village and fired a rocket when a whale was seen; crews ran to the boats | SUPPORTED | Azores Getaways: "he fired a rocket and the crews ran to the boats"; "a vigia, a small lookout". National Geographic does not mention it (the story already says this detail comes from a tourism source). |
| 5 | The last factory closed in 1984 | SUPPORTED | Azores Getaways: "the Sao Roque factory closed in 1984". National Geographic: "The last Azorean factory closed in 1984". |
| 6 | The last whales were taken in 1987 | SUPPORTED | Azores Getaways: "The last sperm whale was taken off Pico in 1987". National Geographic: a few whales taken until 1987. |
| 7 | Sources give different ban dates (1982 to 1986, or 1984) | PARTLY | National Geographic: ban adopted in 1982 but "not fully implemented until 1986". Azores Getaways: "mid-1980s", no exact date. 1984 is the factory closure, not found as a ban date. |
| 8 | In 1988 the Museu dos Baleeiros opened in three 19th-century boat sheds in Lajes | PARTLY | Visit Azores: opened 1988, in "the old warehouses of the whaling boats", Lajes do Pico; it gives no number or century. Lajes municipal page: "a group of three whaler sheds", "opened in August 28th 1988". "19th-century" was seen only in a search excerpt of another page, not in an opened source. |
| 9 | The old whaleboats now race in regattas | NOT FOUND | Not in any opened page (RTP and the museum pages do not mention regattas). Needs a source. |
| 10 | Every August the Semana dos Baleeiros remembers them | SUPPORTED | RTP Acores: "A Semana do Baleeiros 2024 realiza-se de 19 a 25 de agosto, nas Lajes do Pico", 38th edition. (Visit Portugal's page returned only a bot-check, so "every August" rests on one edition plus 38 editions.) |
| 11 | The viola da terra plays for the chamarrita and other island dances | SUPPORTED | Azores crafts PDF (pdftotext): the viola "canta o fado, a saudade, a sapateia, o pezinho, a bela-aurora, a chama-rita e outras". |
| 12 | Popular tradition reads its two hearts as saudade: "the heart that leaves, that emigrates abroad, and the heart that stays" | SUPPORTED | Same PDF: "Segundo explicacao popular, os dois coracoes ... representam o amor entre duas pessoas que se separaram ... a 'saudade', que simboliza o coracao que parte, que emigra para o estrangeiro e o coracao que fica." (Note the PDF is a general Azores source, with the example of the Micaelense viola; it is not specific to Pico.) |
| 13 | Men rowed out or sailed away to New England while families waited ashore | PARTLY | New England recruitment is backed (claim 2); "families waited ashore" is interpretation, not sourced. RTP viola article (opened) gives "o som da nossa saudade" but nothing about two hearts or Pico. |

University of Aveiro (chamarrita on Pico): not opened (too many redirects), nothing in the story depends on it.

Reads as invented or unsafe: regattas; "two centuries"; "19th-century" sheds; the family-waiting link is an editorial reading and the story presents it as such.

---

## Suggested fixes before quoting

1. Song 01: drop the 1711 retaking (or source it); change "Christmas and Epiphany" to "Epiphany"; open Infopedia in a browser to confirm the wording currently quoted from a search excerpt; the child versus young-nobleman difference between Infopedia and the blog is worth a clause.
2. Song 02: drop or replace the 2nd-century Roman marble with leaves and "one of the very few in Portugal"; say "second half of the 12th century" rather than "12th and 13th"; say the horseshoe arches are in the old doorways. Keep the 1910 classification (supported by pt.wikipedia) and the cante description (UNESCO). The University of Evora link is compromised: do not link it.
3. Song 03: say the general "crossed first" rather than "alone"; confirm the soldiers' statues on a page that mentions them before quoting that.
4. Song 04: add the Aldeias Historicas brochure to Sources (it is the only support for the marafona protection claim); soften "never exists apart from the song".
5. Song 05: source or drop the regattas; check "19th-century" for the sheds; ban date "1984" is the factory closure, not the ban.
