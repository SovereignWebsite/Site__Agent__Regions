# Source check: songs 11 to 14 (Portugal by region)

Checked 16 December 2026. Files: `/tmp/claude-0/s/484597901855/scratchpad/suno/site/factory/dinis-cruz/cl-8/suno/portugal-by-region/11-`, `12-`, `13-`, `14-*.md`. Only "The story" and "The music, and why" are checked, plus the header facts (place, tradition, UNESCO year) where they restate facts.

Method notes
- WebFetch could not decode PDFs (it returned raw streams). I saved the PDF bytes it returned and read them with `pdftotext`. Where a page returned 403 or a bot-check page I did not work round it; those sources count as failed.
- Quotes are in the original language, 25 words or fewer.
- "Search only" means a fact appeared in a web search result summary but the page itself could not be opened.

## Failed or unusable URLs (all four songs)

| URL | Song | Result |
|---|---|---|
| https://www.infopedia.pt/$tapetes-de-arraiolos | 11 | HTTP 403 |
| https://www.infopedia.pt/$capela-dos-ossos | 13 | HTTP 403 |
| https://www.infopedia.pt/$lenda-dos-corvos-de-s.-vicente | 14 | HTTP 403 |
| https://www.visitportugal.com/en/node/457669 | 12 | Returned only an Anubis bot-check page, no content |
| https://www.visitportugal.com/pt-pt/content/igreja-de-sao-francisco-evora | 13 | Anubis bot-check page, no content |
| https://www.worldhistory.org/image/11863/capela-dos-ossos-evora-portugal/ | 13 | HTTP 403 |
| https://core.ac.uk/download/157639855.pdf | 14 | HTTP 403 (only seen through a search summary) |
| https://dspace.uevora.pt/rdpc/bitstream/10174/33687/1/FSilva.pdf | 11 | Opened, but it is the wrong source: an essay "Made in Arraiolos: da memória ao futuro" by Filipe Rocha da Silva (Arrayollos, no. 3, 2021). It does not contain the Machado de Castro study, hemp or wool. |

Extra pages I tried and could not open: rr.pt (403), 24noticias.sapo.pt (403), atlasobscura.com (403).
PDFs that WebFetch could not read but I read locally: Rita Marques thesis (song 11), UNESCO nomination file 39821 (song 12), São Francisco leaflet (song 13).

---

## Song 11: O Ponto de Arraiolos

Sources opened OK: Marques thesis PDF (via pdftotext), Wikipedia Arraiolos rug, RTP candidacy, UNESCO cante alentejano. Failed: Infopédia; FSilva.pdf is the wrong document.

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| A1 | Arraiolos gives its name to a rug of wool in oblique cross stitch (ponto de Arraiolos) on a woven base | SUPPORTED | Marques thesis: "bordada com fios de lã merina de várias cores através do ponto cruzado oblíquo ... conhecido hoje ... como ponto de Arraiolos". Wikipedia: "diagonal cross-stitch technique known as ponto de Arraiolos". |
| A2 | A document of 1598 already shows rugs made in Arraiolos | SUPPORTED | Thesis: "Um documento de 1598, no Inventário de Catarina Rodrigues ... 'hum tapete da tera novo avalliado em dous mil reis'". (The thesis itself says "referência documental", an inventory entry for a rug "da terra".) Wikipedia only says late 16th century, no year. |
| A3 | Oldest surviving rugs are given to the 17th century | SUPPORTED | Thesis: "Os exemplares mais antigos são datados do primeiro terço do século XVII." |
| A4 | A study of two mid-17th-century rugs in the Museu Nacional Machado de Castro found a hemp base embroidered in wool | PARTLY | Thesis confirms such a study exists (fibre analysis of two MNMC rugs, T-763 and T-764, master's thesis, Universidade Nova de Lisboa 2007, by Rita Marques) but gives no result. The linked FSilva.pdf does not contain it. Search only (page not opened): abstract says "middle of the 17th century" and hemp in warp and weft; wool not confirmed; the dissertation annexes date T-763 to the second half of the 17th century. The source link in the file is wrong and "University of Évora" is not the institution of that 2007 study per the thesis footnote. |
| A5 | In the first half of the 18th century Arraiolos was supplying other regions and was the main centre of this embroidery | NOT FOUND | Thesis says the 18th century was the "período áureo da produção doméstica" and the most productive, with a decline from its end (not the first half specifically, nor "supplying other regions"). Infopédia (the likely source) could not be opened. |
| A6 | The town has put the rugs forward for UNESCO's list of intangible heritage | SUPPORTED | RTP: the municipality delivered the candidacy file "Processo de Confeção do Tapete de Arraiolos" to the national UNESCO commission. Note: this is a submission to the Portuguese national commission, not an inscription. |
| A7 | Where the technique came from is not certain; a similar stitch is known in Iberia from the 12th century | SUPPORTED | Thesis: "ponto de cruz, existente na Península Ibérica desde pelo menos o século XII"; a 12th-century linen fragment at Astorga cathedral. "Not certain" is the file's own gloss. |
| A8 | The rugs are a slow craft, stitch by stitch, much of it women's work | PARTLY | RTP mayor quote: "uma candidatura da população do concelho de Arraiolos e das suas bordadeiras" (embroiderers, feminine). "Slow" and "much of it women's work" are not stated outright in opened sources. |
| A9 | Cante is slow too, sung standing, voice by voice | NOT FOUND | UNESCO page does not mention tempo, posture or gender of groups: groups "up to thirty singers". |
| H1 | Cante alentejano on UNESCO list since 2014 | SUPPORTED | UNESCO page: "added to the Representative List in 2014 (9.COM)" (inscribed 2014). |
| H2 | Unaccompanied; solo ponto starts; high alto; group answers in polyphony | SUPPORTED | "performed without instrumentation"; "The ponto, in the lower range, starts the singing, followed by the alto"; "The entire choral group then takes over". Note: the ponto is in the lower range, the alto above it, consistent with the file. |
| H3 | Arraiolos is a hill town in the Alto Alentejo north of Évora; women's group | NOT FOUND | Not in any opened source (the geography is correct as general knowledge, but not backed here). |

Counts (story and music only, A1 to A9): supported 5 (A1, A2, A3, A6, A7), partly 2 (A4, A8), not found 2 (A5, A9), contradicted 0.
Header facts H1 to H3: supported 2, not found 1.
Living private persons named: none in the file. (RTP names the town mayor; not used in the file.) Reads as unsupported or possibly invented: A5, A9, and the wrong source attribution in A4.
Suggested fix: cite Rita Marques's 2007 MNMC dissertation directly for A4, and drop or re-source A5.

---

## Song 12: Os Caretos de Podence

Sources opened OK: UNESCO page, UNESCO nomination PDF 39821 (via pdftotext), RTP, DN. Failed: Visit Portugal (bot-check page).

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| P1 | At Carnival (Entrudo) caretos wear tinplate or leather masks and suits of colourful wool fringes, with bells | SUPPORTED | UNESCO page: "The Caretos wear tinplate or leather masks, costumes covered with colourful wool fringes and small bells." Nomination: "máscara de lata pintada de vermelho" and leather masks ("máscaras em couro"). |
| P2 | In Podence above all cow bells (chocalhos) at the belt, which give the festival its name, the Entrudo Chocalheiro | SUPPORTED | Nomination: "um conjunto de 4 a 8 chocalhos que levam à cintura"; "Entrudo Chocalheiro" among its names. RTP: "Os de Podence distinguem-se dos restantes pelo chocalho". The nomination adds that the name "Entrudo Chocalheiro" derives from a recent association initiative (name is "relativamente nova"), so "give the festival its name" is true but the name itself is modern. |
| P3 | The tradition was close to dying out until a revival began in the 1980s | SUPPORTED | Nomination: Benjamim Pereira "tinha visto cair numa quase extinção nas décadas de 60 e 70"; "Na década de 80 surgiu ... um grupo de caretos de Podence". RTP: "responsável pela revitalização desta tradição na década de 1980". |
| P4 | On 12 December 2019, in Bogotá, UNESCO inscribed "Winter festivities, Carnival of Podence" on the Representative List | SUPPORTED | UNESCO page: "inscribed in 2019 (14.COM)". DN: declared "esta quinta-feira" (12 December 2019, Thursday), in Bogotá. RTP: "em Bogotá, na Colômbia". |
| P5 | That year about thirty thousand visitors came | NOT FOUND in listed sources | RTP says only "milhares de curiosos"; DN/nomination give no figure. Search only: a news report (24noticias.sapo.pt, 403 on opening) is said to state "Em 2019, contabilizaram cerca de 30 mil visitantes portugueses e estrangeiros". A 2018 Observador piece gives 10 to 12 thousand. Treat as unconfirmed until the page can be opened. |
| H1 | Podence is a village in Macedo de Cavaleiros, Trás-os-Montes | SUPPORTED | Nomination: "Concelho: Macedo de Cavaleiros ... Alto Trás-os-Montes". |
| H2 | Music note: the sources do not describe the music played at the carnival | CONTRADICTED (the note) | Nomination file: caretos dance "ao som das bandas ... cuja composição inclui normalmente tambores e gaitas de foles". So drums and bagpipes (gaitas de foles) at the festival are attested; "caixa" and bombo by name are not. Cow bells attested. The file's caveat can be updated. |

Counts (story): supported 4, partly 0, not found 1 (P5), contradicted 0.
Header: place supported; the music note is out of date (drums and gaitas de foles are in the nomination).
Living private persons named: none. Invented-looking: none; P5 needs a verifiable page.

---

## Song 13: A Capela dos Ossos

Sources opened OK: Wikipedia, São Francisco leaflet (via pdftotext), UNESCO cante. Failed: Infopédia, World History Encyclopedia, Visit Portugal.

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| E1 | Franciscan friars of São Francisco made it as a room for meditation on life and death | SUPPORTED | Wikipedia: chapel "completed by Franciscan friars". Leaflet: "com a intenção de provocar pela imagem a reflexão sobre a transitoriedade da vida humana". |
| E2 | Date: most sources late sixteenth century, the church's leaflet the seventeenth | PARTLY | Leaflet: "Foi construída no século XVII" (supported). The "late sixteenth century" source (World History Encyclopedia) could not be opened; Wikipedia gives no date. Search results show sources saying "16th and 17th centuries" or "17th century", and one "16th century", so "most give late sixteenth" is not confirmed. |
| E3 | Walls and columns lined with human bones and skulls from the city's old cemeteries, of ordinary people | PARTLY | Leaflet: "Tanto as paredes como os pilares estão revestidos de alguns milhares de ossos e crânios, provenientes dos espaços de enterramento ligados ao convento" (burial grounds tied to the convent, not "the city's"). Wikipedia: about 5,000 bodies from "medieval cemeteries" of Évora. "Ordinary people" is in search summaries of Wikipedia text, not in the opened fetch. |
| E4 | Over the door an inscription says the bones wait for yours; usually "Nós ossos que aqui estamos pelos vossos esperamos" | PARTLY | Wikipedia (entrance photo caption): "We bones that are here await yours" (English only); the only inscription it quotes is Latin, "Melior est dies mortis die nativitatis". The Portuguese wording appears only in search results, not on an opened page. The file already flags this; it should keep the caveat. |
| E5 | Cante is the Alentejo's own music, Évora's district at its heart; slow, grave, sung by men standing close together | NOT FOUND | UNESCO page: Alentejo, solo ponto, alto, choral group; no mention of slowness, gravity, men or standing. |
| H1 | Cante alentejano UNESCO 2014; unaccompanied, ponto then alto then group | SUPPORTED | UNESCO page (as for song 11). |
| H2 | Chapel beside the church of São Francisco, Évora | SUPPORTED | Wikipedia: "next to the entrance of the Church of St. Francis". |

Counts (story and music): supported 1, partly 3, not found 1, contradicted 0.
Living private persons named: none. Invented-looking: E5 (description of cante, not sourced). Also the file lists World History Encyclopedia as the "late sixteenth century, medieval cemeteries" source; it could not be opened.
Search only: one web search found sources giving "16th and 17th centuries", nothing from a heritage body for the late-16th date; the leaflet (the church's own) remains the best source for the 17th century.

---

## Song 14: Os Corvos de São Vicente

Sources opened OK: Visit Lisboa, Google Arts and Culture, DN, UNESCO fado, plus extra pages I found: dialnet article PDF https://dialnet.unirioja.es/descarga/articulo/4060260.pdf (via pdftotext; a scholarly article on the cult of Saint Vincent in Lisbon). Failed: Infopédia, core.ac.uk (403).

| # | Claim | Verdict | Evidence |
|---|---|---|---|
| L1 | It is a legend, told as one | SUPPORTED | Dialnet: "A tradição atribui ao primeiro rei de Portugal, D. Afonso Henriques, a vinda das relíquias". |
| L2 | Vincent, a deacon martyred in Valencia in the fourth century | PARTLY | Visit Lisboa: "foi capturado pelos romanos e levado a Valência, onde foi martirizado". Dialnet: "mártir valenciano". "Deacon" appears in a search summary of core.ac.uk (not opened). "Fourth century" is not in any opened source. |
| L3 | Said to have been carried in a boat that drifted to the cape that bears his name, where ravens guarded his body | PARTLY | DN: body came "dar à costa em Sagres" (Sagres, not named as the cape); dialnet: relics "de São Vicente de Sagres", brought "do Algarve". Ravens guarding the body on land is not in any opened source (the ravens are tied to the voyage). |
| L4 | Afonso Henriques promised to bring the relics to Lisbon if he took the city, which he did in 1147 | SUPPORTED (with a caveat) | DN: "D. Afonso Henriques prometeu trazer para Lisboa as relíquias do santo, caso conquistasse a cidade, o que veio a acontecer em 1147." Caveat: dialnet says the official 12th-century account has him attempt a raid before 1147 and intend to place the relics in Braga or Coimbra, and doubts the king started the 1173 transfer. The "promise" is a tradition reported by DN. |
| L5 | The promise was kept in 1173 | SUPPORTED | DN: "A promessa do rei foi cumprida em 1173." Visit Lisboa and dialnet also give 1173. |
| L6 | Two ravens are said to have watched over the ship all the way to Lisbon | SUPPORTED | Visit Lisboa: "corvos que acompanharam a barca que trouxe as relíquias". DN: "dois corvos protegeram a nau que trouxe as ossadas de São Vicente de Sagres para Lisboa". |
| L7 | The ship and two ravens have been on Lisbon's coat of arms and flag ever since | SUPPORTED | Visit Lisboa: "ilustra a bandeira de Lisboa e dos demais símbolos da Câmara Municipal". Google Arts: the boat with two crows is "the main feature of Lisbon's heraldic symbolism". Dialnet: seals of 1233 already show "a barca e os corvos". ("Ever since" is more than the sources say, but the 1233 seal supports "from the thirteenth century".) |
| L8 | Vincent was the city's patron saint until 1981, when Saint Anthony took his place | SUPPORTED (Visit Lisboa), vaguer in DN | Visit Lisboa: "São Vicente foi padroeiro de Lisboa até 1981, substituído por Santo António." DN says Santo António is principal patron "desde os anos 80" and was confirmed "nos anos 80", with no 1981 date. |
| L9 | The relics are in Lisbon Cathedral (the Sé) | SUPPORTED | Visit Lisboa: "as relíquias de São Vicente já haviam sido transferidas para a Sé de Lisboa, onde estão até hoje". Dialnet: deposited in the cathedral's high altar. |
| L10 | Medieval accounts disagree on where the relics came from: one chronicler names the cape, another Valencia | PARTLY | Not confirmed on an opened page: core.ac.uk returned 403. A search summary of it says Mestre Estêvão points to the Cape and another version (Fernando's) to Valencia. Dialnet confirms Mestre Estêvão wrote the Miracula (1173 to 1185) and that the Lisbon account has the relics coming from Sagres, but not the Valencia version. |
| H1 | Fado: UNESCO; Lisbon; sung by a man; Portuguese guitar answers; viola; bass | PARTLY | UNESCO fado page: inscribed 2011; "widely practised by various communities in Lisbon"; "performed by a solo singer, male or female"; steel-stringed acoustic guitar and the Portuguese guitarra (twelve strings). No bass or "viola de fado" by name. |
| M1 | "Fado is the music of the city where the relics came to rest" | not a factual claim | Interpretive; fado is tied to Lisbon by UNESCO, the relics are in Lisbon. |

Counts (story): supported 7 (L1, L4, L5, L6, L7, L8, L9), partly 3 (L2, L3, L10), not found 0, contradicted 0. Header fado line: partly 1.
Living private persons named: none. Invented-looking: none; "fourth century" and "ravens guarded his body" are not in opened sources and should be checked or removed.
One web search done: it surfaced rr.pt (relics reached Lisbon 15 September 1173, kept in the Sé, page 403 on opening), the dialnet article (opened) and the core.ac.uk summary (not opened).

---

## Summary table

| Song | Supported | Partly | Not found | Contradicted |
|---|---|---|---|---|
| 11 Arraiolos | 5 | 2 | 2 | 0 |
| 12 Podence | 4 | 0 | 1 | 0 (plus the music note is out of date) |
| 13 Évora | 1 | 3 | 1 | 0 |
| 14 São Vicente | 7 | 3 | 0 | 0 |
