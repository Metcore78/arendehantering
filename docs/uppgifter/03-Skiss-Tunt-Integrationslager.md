# 03 – Skiss på tunt, synkront integrationslager (ServiceNow)

## Uppgiften

Gör en ny skiss på integrationslagret och utgå som tidigare från en antagen AIS arkitektur, men ignorera designbesluten som togs i Uppgift 02. Ta istället nya designbeslut utifrån de nya premisserna: Gör ett tunnare integrationlager denna gång, där vi inte har kanonisk modell. Vi antar också att vi inte behöver persistera meddelanden i integrationslagret utan all kommunikation (där så är möjligt) sker synkront. Går något fel i något av användningsfallen så får användaren felmeddelande och får göra om, det sker alltså ingen överlämning till integrationslagret som sedan tar ansvar för att meddelandet kommer fram. I det här fallet utgår vi från en konkret integration där infrastruktur- och IT-utrustningsleverantören använder en on-prem installation av ServiceNow, och det är dessa vi ska integrera mot. Skissa på hur den integrationen och integrationslagret skulle se ut. Integrationslagret ska kunna hantera att fler leverantörer kan integrera på samma sätt, dvs direkta integrationer mot strukturerade API:er. Det kommer i så fall handla om upptill 3 leverantörer, men det räcker till att börja med att exemplifiera med denna integration med ServiceNow. Dokumentera skillnader (fördelar/nackdelar) med detta upplägg kontra den tidigare skissen i uppgift 02.

## Hur uppgiften utfördes

- Utgick från `docs/sdp-api-rapport.md` (UC1–UC12, B1–B14) och från den antagna AIS-plattformen i `docs/integrationslager-skiss.md`, avsnitt 2. Plattformsantagandena behölls som förutsättning. Designbesluten från uppgift 02 prövades på nytt mot de nya premisserna.
- Sökte efter hur SDP kan ge användaren ett svar direkt (Custom Menu och Deluge-funktioner), hur ServiceNows API:er för ärenden, bilagor och autentisering fungerar, hur ServiceNow hanterar synkrona utgående anrop, och vilka tidsgränser som gäller i kedjan.
- **Begränsning:** dokumentationssajterna (help.servicedeskplus.com, manageengine.com, servicenow.com, learn.microsoft.com) var spärrade av arbetsmiljöns nätverkspolicy och kunde inte läsas direkt. Underlaget är sammanfattningar från webbsökning samt allmän produktkännedom. Ingenting är provat mot SDP eller ServiceNow. Det som bär designen är markerat som att verifiera i skissens avsnitt 14.
- Diagrammen (Mermaid) är granskade för hand men inte renderade, eftersom renderingsverktyget inte fick köras i arbetsmiljön.

## Resultat

Skissen finns i `docs/integrationslager-skiss-tunn.md`. Den innehåller premisser, designbeslut D1–D11 med bortvalda alternativ, översiktsbild, komponenter, konfiguration i SDP, krav på leverantörens ServiceNow, gränssnitt och felformat, flöden per användningsfall, fältmappning SDP ↔ ServiceNow, hantering av korsreferens och omförsök utan lagring, tidsbudget, nätverk och säkerhet, felhantering och övervakning, utbyggnad till fler leverantörer, samt hur bristerna B1–B14 hanteras.

Jämförelsen med skissen från uppgift 02 finns i avsnitt 13: skillnader område för område, fördelar, nackdelar, täckning av användningsfall och när respektive upplägg passar.

Huvuddragen:

- Teknikern startar varje överföring med en Custom Menu-knapp i SDP och får kvitto eller felmeddelande direkt.
- Integrationslagret är APIM plus en tillståndslös mappningsfunktion per leverantör. Inga köer, register eller bilagelager.
- Korsreferensen ligger i ServiceNows `correlation_id` och i SDP:s UDF-fält.
- Leverantören skickar uppdateringar synkront. Knappen *Hämta läget* i SDP fångar det som missats.
- Varje operation är byggd för att tåla att användaren gör om den.

Tre antaganden bär skissen och är inte bekräftade: att SDP visar funktionens meddelande för teknikern, att leverantören kan bygga ett synkront utskick från ServiceNow, och att kedjan hinner svara inom tidsgränserna.

## Ändringar i tidigare arbete

- `docs/integrationslager-skiss.md`:
  - En rad i dokumenthuvudet hänvisar till den nya skissen och jämförelsen.
  - Etiketterna i översiktsdiagrammet är ändrade från `1. …` till `(1) …`. En etikett som börjar med siffra och punkt kan av nyare Mermaid-versioner tolkas som en lista och visas som ett felmeddelande. Ändringen är en försiktighetsåtgärd, felet är inte bekräftat i er visningsmiljö.
  - Innehållet i övrigt är oförändrat. Skissen gäller fortsatt som alternativ.
- `docs/sdp-api-rapport.md`:
  - Avsnitt 7.1: ett tillägg som hänvisar till det tunna upplägget och säger var det avviker från rekommendationen.
  - Avsnitt 7.2: fyra nya punkter att verifiera. Tre gäller Custom Menu och Deluge (meddelande till teknikern, returformat, tidsgräns). Den fjärde gäller en möjlig endpoint för ärendets historik (`_history`), som i så fall mildrar en brist i UC12. Den uppgiften kommer från en sökträff och är inte läst i primärkällan, så rapportens text i UC12 är inte ändrad.
- `docs/beslut.md`: omstrukturerad så att de två skisserna står som alternativ, med egna avsnitt för beslut och antaganden.

## Lärdomar

Överförda till `docs/beslut.md`.
