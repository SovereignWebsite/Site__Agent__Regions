# Source check, songs 06 to 10 (Portugal by region)

Checked on 16 December 2026. Only the sections "The story" and "The music, and why" were checked. Quotes are short and in the original language. "Opened OK" means the page text was read. PDFs were read by WebFetch where it could, and otherwise saved and read as text with pdftotext (the same file, same URL).

Verdict key: S = supported, P = partly, N = not found in opened sources, C = contradicted.

Failed URLs across all five songs (see each song):
- https://www.infopedia.pt/$ines-de-castro,1 (HTTP 403)
- https://www.infopedia.pt/dicionarios/lingua-portuguesa/corridinho (HTTP 403)
- https://www.sulinformacao.pt/en/2023/06/homenagens-concertos-e-inauguracoes-marcam-o-feriado-municipal-de-olhao/ (HTTP 403)
- https://core.ac.uk/download/362260754.pdf (HTTP 403)
- https://estudogeral.uc.pt/bitstream/10316/107124/1/The-historical-reconstruction-of-the-1755-earthquake-and-tsunami-in-downtown-Lisbon-PortugalJournal-of-Marine-Science-and-Engineering.pdf (too many redirects)
- https://www.visitportugal.com/pt-pt/content/a-experiencia-da-vindima-em-portugal (returned an Anubis anti-bot page, no content)

I did not work round the 403s (a browser-style user agent was tried once and blocked by the permission system, so it was not used).

---

## 06 Coimbra, A Fonte das Lágrimas

### Sources
| URL | Result |
|---|---|
| impactum-journals.uc.pt/.../6588/5273 (Bule, RHSC 17) | WebFetch could not read the binary PDF; saved the same file and read it with pdftotext. Opened OK. |
| infopedia.pt/$ines-de-castro,1 | FAILED, HTTP 403 |
| en.wikipedia.org/wiki/Inês_de_Castro | Opened OK |
| en.wikipedia.org/wiki/Quinta_das_Lágrimas | Opened OK |
| timeout.pt (Quinta das Lágrimas) | Opened OK |
| redalyc.org (Costa and Nossa) | Opened OK |
| en.wikipedia.org/wiki/Coimbra_fado | Opened OK |
| en.wikipedia.org/wiki/Portuguese_guitar | Opened OK |

### Claims
1. 1326: Queen Isabel had an aqueduct built from two springs on a Santa Cruz monks' estate to supply Santa Clara. **S.** Bule: "D. Isabel de Aragão, que, em 1326, ordena a construção de um aqueduto, aproveitando duas nascentes da quinta"; the quinta "pertencia à comunidade monástica de Santa Cruz".
2. About thirty years later the fountain was called Fonte dos Amores. **S.** Bule quoting Vasconcelos: "decorridos cêrca de trinta anos [...] designada pelo nome de fonte dos Amores".
3. Inês de Castro killed in Coimbra on 7 January 1355 on the orders of Afonso IV. **S.** Wikipedia: "decapitated her [...] on 7 January 1355"; "ordered Inês's assassination" (Afonso IV); at Santa Clara-a-Velha, Coimbra. (Infopedia failed.)
4. Camões told her death in Os Lusíadas, Canto III. **S.** Wikipedia cites "canto iii, stanzas 118-135". Thin, but correct.
5. A reading of his verse gave the second spring, the Fonte Nova, its name Fonte das Lágrimas, by the early 18th century. **S.** Bule: "Uma leitura equívoca da estrofe 135 [...] estará na origem da atribuição do nome à segunda fonte, dita das Lágrimas"; the Fonte Nova known "desde princípios do século XVIII, como fonte das Lágrimas".
6. People say the red marks in its stone bed are Inês's blood. **S.** Wikipedia: "supposedly her blood still stains its stone bottom". Time Out: the fountain "ainda tem manchas avermelhadas do sangue de D. Inês" (presented as legend).
7. In 1831 a writer recorded a popular cult of the fountain; when owners walled it off, the walls were found knocked down next day. **S.** Bule on Corte-Real 1831: "culto da fonte"; "Levantão-se muros; mas no dia seguinte aparecem derribados".
8. Coimbra fado is sung at night by students and former students in academic dress, in streets and on the Old Cathedral steps. **S.** Redalyc: "groups of students and former students"; black robes and cape; "the Monumental Serenade at the Old Cathedral staircase"; usually at night.
9. Traditionally for a woman being courted. **S.** Redalyc: "a suitor sings at the door of a potential lover".
10. Listeners stay silent. **P.** Redalyc only says the Sociedade Académica has rules that "prohibit applause following a performance". Silence itself is not stated.
11. (Header) male voice, Coimbra guitar and classical guitar. **S.** Wikipedia Coimbra fado: "male voices", "Guitarra de Coimbra", "classic acoustic guitar".
12. (Header) Coimbra guitar longer, tuned a tone lower than the Lisbon guitar, teardrop ornament on its head. **S.** Wikipedia Portuguese guitar: "a major second apart"; 470 mm against 445 mm; "Coimbra's teardrop-shaped (lágrima) motif".

### Other notes
- Queen Isabel is called "the Rainha Santa" in the lyric section; the sources open call her D. Isabel de Aragão (the title is not tested here, outside the checked sections).
- The statement that the Quinta is "below the Santa Clara convent" (header) was not tested: Bule only says the quinta bordered the convent enclosure to the north-east.
- No living private person named. Nothing reads as invented.

**Counts: S 11, P 1, N 0, C 0.** Failed URL: Infopédia (403).

---

## 07 Machico, Machim e Ana

### Sources
| URL | Result |
|---|---|
| gutenberg.org/ebooks/31576 (Bettencourt, Memoria, 1875) | Opened OK (WebFetch gave the catalogue page; the text file was then read in full from the Gutenberg .txt link) |
| museuarqueologicodocarmo.pt ... Artigo16_ArqPort_2017.pdf | Read with pdftotext after the PDF was saved. Opened OK |
| folkways-media.si.edu ... UNES08323.pdf | Read with pdftotext. Opened OK |
| visitmadeira.com Miracles Chapel | Opened OK |
| dnoticias.pt 8 Oct 2024 | Opened OK |
| visit.funchal.pt traditional-instruments | Opened OK (names only, little detail) |

### Claims
1. In the reign of Edward III, Robert Machim loved Ana d'Arfet, a lady above his rank; the family married her to a nobleman. **S.** Bettencourt (quoting the version of "o snr. Major"): "No reinado de Duarte III, um mancebo [...] Roberto Machin"; her parents had "bens e jerarchia muito superiores"; planned to unite her "a um fidalgo". Note: "Duarte III" is Edward III, and this is one version of the legend, as the file says.
2. Machim carried her off from Bristol and sailed for France. **S.** Bettencourt: "Anna, que era em Bristol"; "A sua intenção era navegar para França".
3. A storm drove them for thirteen days to an empty, wooded island. **S.** "depois de andarem treze dias á mercê de um temporal [...] uma ilha [...] despovoada, mas bem provida de madeira e agua".
4. Their ship was blown away; Ana died within days and was buried; Machim was found dead on her grave days later. **P.** Gouveia and Sousa (n. 3) agrees: ship carried off, Ana died, Machim died, buried side by side. Bettencourt's version has the storm carry the party to Africa, Ana dying after about three days and buried "ao pé do altar", Machim found "no quinto dia" dead "sobre a sepultura". "Within days" holds; the order and detail differ between versions.
5. The Portuguese came in 1419 (sources give 1418 or 1419). **S.** Gouveia: "os descobridores portugueses ali chegaram em 1419"; Bettencourt's title "descoberta das ilhas de Porto Santo e Madeira 1418-1419"; Visit Madeira: first mass "in 1419".
6. They raised a chapel over the grave, the Capela dos Milagres. **S.** Gouveia n. 3: "teriam encontrado os túmulos e sobre eles erigido uma capela, a dos Milagres" (as legend, "teriam").
7. The town is said to take its name from Machim. **S.** Bettencourt discusses the legend "de Machico" with the name placed on the locality; all versions agree "no nome e local de Machico".
8. Historians since 1875 have called it a legend, perhaps invented to explain the name; versions disagree. **P.** Bettencourt (1875): "a lenda fôra inventada ad hoc, depois de ter sido posto áquella localidade o nome de Machico"; he lists several versions. This is one author in 1875; "historians since 1875" generalises beyond what was opened.
9. Machico shows a "cruz de Machim" in its museum. **S.** Gouveia: "objetos históricos como uma cruz de Machim" in the museum exhibition; caption "Cruz de Machim".
10. Every 8 October the chapel's crucifix is carried by torchlight to the main church. **P.** DNoticias (8 Oct 2024): "a imagem do Senhor dos Milagres é levada num andor, dentro de uma barca, para a igreja matriz", fishermen with "archotes". It does not say "crucifix" or "every year"; Visit Madeira says the chapel holds "an image of crucified Christ" and a yearly procession (no date). Wording should be "image of the Senhor dos Milagres", and "every" rests on one 2024 report plus Visit Madeira.
11. Bailinho is Madeira's most widespread dance, strophic, danced in a circle. **S.** Folkways: "Bailinho is the most widespread dance genre in Madeira. In duple meter, it is usually performed to a song in strophic form [...] a circle dance".
12. Island's small guitars: viola de arame, five-string rajão found only in Madeira, four-string braguinha that became the ukulele; brinquinho is castanets on a stick. **S.** Folkways: "the five-stringed rajão [...] unique to Madeira"; braguinha "has four metal strings"; Nunes took it to Hawai'i "where it was adopted and named ukulele"; "castanets attached to a long rod (brinquinho)". Visit Funchal only lists the four names.
13. Old ballads (romances) of the island were sung stories. **S.** Folkways: "sung ballads and stories"; "The ballad (romance) is one of the oldest genres of Portuguese sung narrative poetry".

### Other notes
- The lyric "Mil quatrocentos e tal" is vague on purpose; fine.
- No living private person named. Nothing reads as invented. The file's own "legend" framing is appropriate.

**Counts: S 10, P 3, N 0, C 0.** No failed URLs.

---

## 08 Olhão, O Bom Sucesso

### Sources
| URL | Result |
|---|---|
| olhaocubista.pt/Textos/DocumentoEsquecido.pdf (Iria) | Read with pdftotext. Opened OK |
| postal.pt (1808 and the replica) | Opened OK |
| sulinformacao.pt (2023 holiday) | FAILED, HTTP 403 |
| infopedia.pt corridinho | FAILED, HTTP 403 |
| folclore.pt corridinho | Opened OK |
| barlavento.pt Grupo Folclórico de Faro | Opened OK (little relevant) |

Extra pages opened to cover gaps: https://postal.pt/cultura/olhao-celebra-dia-da-cidade-com-varias-iniciativas-para-comemorar-expulsao-das-tropas-napoleonicas/ and https://en.wikipedia.org/wiki/Olh%C3%A3o.

### Claims
1. June 1808, during the feast of Santo António, the people of Olhão rose against Junot's troops. **S.** Postal: during the Santo António celebrations, then a Junot edict "dated 11 June"; revolt of fishermen and residents. Iria (primary account): the rising at "n'aquelle Lugar e no dia 16 de Junho".
2. José Lopes de Sousa tore down a French decree at the main church. **P.** Iria: "arrancando elle mesmo o Edital" (José Lopes de Sousa); Postal: he "reportedly tore it down" (the arms reappeared at the Igreja Matriz). The "main church" location of the tearing is not stated in either.
3. 18 June fighting at the Ponte de Quelfes. **S.** Postal: "On 18 June 1808, a battle near the bridge [Quelfes] [...] French withdrawing".
4. The town keeps 16 June as its holiday. **S.** Postal (Dia da Cidade page): "16 June [...] municipal holiday"; ceremony "homenagem aos heróis da Restauração de 1808". Iria and Wikipedia date the rising to 16 June. (Sul Informação failed.)
5. Mestre Manuel Martins Garrocho, "o Drago", fitted out his small fishing caíque Bom Sucesso, 15 to 20 m long. **S.** Iria: "Mestre Manuel Martins Garrocho aparelhou [...] um pequeno caíque de pesca, o Bom Sucesso que não teria mais de quinze a vinte metros"; "vulgarmente conhecido pela alcunha de Drago".
6. Left on 6 July 1808 with 17 men. **S.** Iria: "deixou o Bom Sucesso as costas do Algarve no dia 6 de Julho"; "num total de 17 homens".
7. Took on a second pilot at Funchal. **S.** Iria: "levando agora mais um jovem piloto, Francisco Domingos Machado".
8. Reached Rio on 22 September, the first sea post to the Court. **S.** Iria: "chegava ao Rio de Janeiro, em 22 de Setembro, o primeiro correio marítimo enviado à Corte".
9. The Prince rewarded the crew. **S.** Iria: receipt for the reward "aos Algarves [...] que vieram de Olhão", "hum conto e duzentos mil reis"; the Prince "premiou" the commander.
10. A charter of 15 November 1808 made the village the Vila de Olhão da Restauração. **S.** Iria: "Alvará Régio de 15 de Novembro de 1808"; Postal: "royal charter of 15 November 1808".
11. A replica of the caíque is moored by the town's markets. **S.** Postal: "A replica [...] moored near the Mercados Municipais"; Wikipedia: "moored at Olhão's waterfront".
12. Sources say the crew sailed without maps or instruments; Iria's two pilots do not support it, so the song omits it. **S.** Postal does say "sem mapas nem aparelhos modernos de orientação"; Iria names two pilots. The file's reading is fair.
13. Corridinho is the Algarve's best-known dance. **P.** Folclore.pt does not say this. Barlavento says "o Corridinho era já considerado a expressão máxima das danças populares algarvias" for the group's early period, which is close but not the same.
14. Couples in a circle, travelling sideways, stamping harder as the music quickens, then turning in place. **S.** Folclore.pt: "formando uma roda"; "os pares evoluem, portanto, de lado"; "os pés batem no chão com mais vigor"; "quando a música repica"; "girando no mesmo lugar".
15. Led by the accordion, which reached the Algarve in the late 19th century. **S.** Folclore.pt: "Instrumento fundamental do Corridinho é o acordeão"; the instrument "chegou à região algarvia nos finais do século XIX". (Barlavento page does not carry this; Folclore.pt does.)

### Other notes
- "The running circle is the small boat at sea" is the author's own image, not a claim of fact. Keep it clearly as interpretation.
- No living private person named (Garrocho, Lopes de Sousa, Oliveira Nobre are historical). Nothing reads as invented.

**Counts: S 13, P 2, N 0, C 0** (P: claim 2, and claim 13 where Barlavento only gives "expressão máxima das danças populares algarvias"). Failed URLs: Sul Informação (403), Infopédia corridinho (403).

---

## 09 Lisboa, Alfama de Pedra

### Sources
| URL | Result |
|---|---|
| en.wikipedia.org/wiki/1755_Lisbon_earthquake | Opened OK (first 100,000 characters, the rest had no article text) |
| en.wikipedia.org/wiki/Alfama | Opened OK |
| lisbontourism.org/1755-lisbon-earthquake/ | Opened OK |
| estudogeral.uc.pt ... JMSE 2019 PDF | FAILED, too many redirects (curl got HTTP 302 with no file) |
| ich.unesco.org fado | Opened OK |

Extra pages opened: https://www.scientificamerican.com/blog/history-of-geology/november-1-1755-the-earthquake-of-lisbon-wraith-of-god-or-natural-disaster/ (fire length, destruction) and https://www.lisbontourism.org/?p=373 (bedrock; see claim 5).

### Claims
1. 1 November 1755, All Saints' Day, about 9:40. **S.** Wikipedia: "1 November 1755, All Saints' Day, at about 09:40 local time"; Lisbon tourism: "Around 9:40 AM".
2. Three distinct shocks. **S.** Lisbon tourism: "Three main shocks". (Wikipedia, as read, does not mention three shocks.)
3. Churches full and lit with candles; the candles fell and started fires. **P.** Lisbon tourism: shaking "had knocked over lit All Saints' Day candles in homes and churches"; Wikipedia: "Candles knocked over in homes and churches started a fire". "Churches were full" is not stated.
4. Fires burned for about five days. **S** (via the one allowed extra source). Scientific American: "raging for five days it destroyed what earth and water had left over". Not in Wikipedia or Lisbon tourism as read (Wikipedia: "burned for hours"; sources elsewhere say four to six days).
5. About forty minutes after the shaking a tsunami came up the Tagus over the quays of the lower town. **S.** Wikipedia: tsunami "about 40 minutes later [...] engulfed the harbor and downtown area" and rushed up the Tagus. "Quays" is an interpretation of "harbor".
6. Most of Lisbon destroyed. **S.** Scientific American: "three quarters of the city lay in ruins".
7. Alfama, on a hill of solid rock below the castle, stayed largely standing; the ground shook less and the water did not reach it. **P.** Standing: Wikipedia "did not destroy the district"; Lisbon tourism "mostly survived, its medieval street network intact". Position: Wikipedia "between São Jorge Castle and the Tagus". The reason (solid rock, less shaking, water did not reach) is **N** in every page opened. A web search snippet attributed "solid stone bedrock that shook less [...] high enough to avoid the tsunami" to lisbontourism.org, but the two Lisbon Tourism pages as fetched did not contain it, so it is unconfirmed. Wikipedia says "doesn't explain why it survived". A university search result also gave a different cause for the oldest house (small size, sturdy pillars). This causal claim needs a source or softer wording.
8. Its medieval maze of alleys and stairs is still there. **S.** Lisbon tourism: "medieval street network intact"; Wikipedia: "labyrinth of narrow streets and small squares". "Stairs" not stated.
9. Fado listed on UNESCO's intangible heritage since 2011. **S.** UNESCO: inscribed "2011 (6.COM) on the Representative List of the Intangible Cultural Heritage of Humanity".
10. Header: one voice, Portuguese guitar, classical guitar (viola de fado) and a bass. **P.** UNESCO: solo singer, "wire-strung acoustic guitar and the Portuguese guitarra"; recent decades added "a bass guitar". The term "viola de fado" does not appear on the page.
11. Fado grew up in Alfama and Mouraria, sung in small taverns at night, softly, with saudade. **N / P.** UNESCO: "small 'Fado houses'" and associations "in older Lisbon neighbourhoods". Alfama, Mouraria, taverns, saudade are not on the page. Wikipedia Alfama: "Fado bars and restaurants are a major feature". Needs a further source for Mouraria and the origin story.
12. Alfama's name is usually traced to the Arabic for springs or baths. **S.** Wikipedia: "likely comes from the Arabic al-ḥamma, meaning hot springs [...] hammam".
13. Its old public fountains still stand. **N.** Wikipedia Alfama mentions only a caption about the Chafariz d'El-Rei "from about 1570", not whether fountains survive.
14. Alfama is the oldest quarter of Lisbon, on the hill below the São Jorge castle. **S.** Wikipedia: "the oldest neighborhood of Lisbon".

### Other notes
- The JMSE 2019 paper could not be opened, so no check against it.
- No living private person named. Claim 7 (rock) and claim 11 (Mouraria, taverns) are the ones that read as unsupported.

**Counts: S 9, P 4, N 1, C 0.** S = claims 1, 2, 4, 5, 6, 8, 9, 12, 14; P = 3, 7, 10, 11; N = 13. Failed URL: JMSE 2019 PDF (redirects).

---

## 10 Douro, Os Marcos do Douro

### Sources
| URL | Result |
|---|---|
| artsandculture.google.com/story/YgWxKj6EyE2jhw | Opened OK |
| artsandculture.google.com/asset/landmark-unknown/egHgZPOvkM-LYA | Opened OK |
| wineanorak.com Feitoria | Opened OK |
| core.ac.uk/download/362260754.pdf | FAILED, HTTP 403 |
| ivdp.pt boletim out 2023 PDF | Read with pdftotext. Opened OK |
| visitportugal.com vindima | FAILED (Anubis anti-bot page, no content) |

### Claims
1. Royal charter of 10 September 1756; Pombal founded the Companhia Geral da Agricultura das Vinhas do Alto Douro to control the wine trade. **S.** Google Arts story: "On 10 September 1756, a royal charter created the Douro Wine Company [...] power over the production, transport, and sale of Port wine"; Wine Anorak: "Marquis de Pombal revised the limits of Port production in 1756". The page links the map to "Sebastião José de Carvalho e Melo, Marquis of Pombal".
2. The vineyards allowed to make the best wine were marked out on the ground; widely called the first demarcated and regulated wine region in the world. **S.** Google Arts story: "the world's first demarcated and regulated wine region"; Wine Anorak: "officially the world's first demarcated wine region". "Best wine" is a paraphrase of the shipping-wine region.
3. Boundary marked with granite posts carved "Feitoria". **S.** Wine Anorak: a granite stone with the inscription "Feitoria 1758"; these stones marked the limits. The Google Arts pages say "granite landmarks" but do not use the word Feitoria.
4. 201 set in 1758, 134 more in 1761, 335 in all. **S.** Google Arts: "In 1758, 201 granite landmarks [...] In 1761, [...] 134 more, for a total of 335"; Wine Anorak: "335 Feitoria stones".
5. About a hundred are said to stand still. **S.** Wine Anorak: "About 103 still stand". (A 2010 blog post; the figure is "said", which fits.)
6. The harvest is the Douro's great season of song; the singing of the rogas, gangs of women, men and children, to accordions, bombos and ferrinhos. **S.** IVDP: "grupos de homens, mulheres e crianças, acompanhados ao som de acordeões, bombos e ferrinhos, as famosas rogas, cujos cantares continuavam durante o tempo da colheita".
7. Singing at night while the grapes were trodden in stone lagares. **P.** IVDP: treading of grapes with "cantares à desgarrada", "festejos pela noite dentro". "Stone" lagares is not said in the opened text. The Visit Portugal source named for this could not be read.
8. The music section's picture (woman's voice on verses, group on the refrain, bass drum at walking pace) is a description of the song's design, not a historical claim. The IVDP page supports bombos with rogas but not that arrangement; the file does not present it as fact.

### Other notes
- The file already flags "basket on the head" as an image not from the sources; agreed, nothing in the opened pages mentions how baskets were carried.
- The file records that an earlier draft said 335 posts still stand; the current text (about 100) is right.
- The core.ac.uk paper could not be opened, so the 1757 to 1761 dates were not cross-checked there.
- No living private person named. Nothing reads as invented.

**Counts: S 6, P 1, N 0, C 0** (claim 8 not a factual claim, not counted). Failed URLs: core.ac.uk (403), Visit Portugal (anti-bot page).

---

## Summary table

| Song | Supported | Partly | Not found | Contradicted | Failed URLs |
|---|---|---|---|---|---|
| 06 Coimbra | 11 | 1 | 0 | 0 | Infopedia Inês de Castro (403) |
| 07 Machico | 10 | 3 | 0 | 0 | none |
| 08 Olhão | 13 | 2 | 0 | 0 | Sul Informação (403), Infopedia corridinho (403) |
| 09 Lisboa | 9 | 4 | 1 | 0 | JMSE 2019 PDF (redirects) |
| 10 Douro | 6 | 1 | 0 | 0 | core.ac.uk (403), Visit Portugal (anti-bot) |

Items to fix or soften before quoting publicly:
- 09: "solid rock ... water did not reach it" is unsupported by opened pages; "taverns, Mouraria, saudade" and "old public fountains still stand" are not on the cited pages; "viola de fado" not on the UNESCO page; "churches were full" not stated.
- 07: say "the image of the Senhor dos Milagres", not "crucifix"; "every 8 October" rests on one 2024 article; "historians since 1875" rests on Bettencourt.
- 06: "listeners stay silent" is not in the source (only that applause is prohibited).
- 08: "tore down the decree at the main church" place not stated in the sources opened.
- 10: "stone" lagares not confirmed.
