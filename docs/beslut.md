# Beslut och kända begränsningar

Bestående lärdomar från avslutade uppgifter. Detaljer finns i respektive dokument.

## Kända begränsningar i SDP (från uppgift 01, `sdp-api-rapport.md`)

- SDP On-Premise saknar inbyggd ärendeintegration mellan organisationer. Allt byggs som egen logik.
- Custom Triggers reagerar inte på anteckningar, konversationer eller bilagor.
- Webhooks har inga dokumenterade omförsök eller köer.
- SDP har ingen inkommande webhook. Inkommande går via REST API v3 med teknikerbunden authtoken utan scopes.
- UDF-fält heter `udf_sline_NNN` och skiljer mellan miljöer.
- Den publika on-prem-dokumentationen är ofullständig. Instansens inbyggda API-dokumentation är auktoritativ. Listan i rapportens avsnitt 7.2 är inte verifierad än.

## Två alternativa skisser på integrationslagret

Det finns två skisser med olika premisser. Ingen av dem är vald eller förankrad hos Organisation A. Jämförelsen finns i `integrationslager-skiss-tunn.md`, avsnitt 13.

- **Asynkron** (uppgift 02, `integrationslager-skiss.md`): köer, kanonisk modell, register. Integrationslagret ansvarar för att meddelanden kommer fram.
- **Tunn och synkron** (uppgift 03, `integrationslager-skiss-tunn.md`): ingen kö, ingen kanonisk modell, ingen lagring. Användaren får felmeddelande och gör om. Exempel: leverantörens ServiceNow on-prem.

Gemensamt för båda: SDP är master, leverantörer anropar aldrig SDP utan APIM, en gemensam integrationstekniker i SDP räcker, och ärenden stängs aldrig automatiskt i SDP när leverantören löst sin del.

## Arkitekturbeslut i den asynkrona skissen (förslag, från uppgift 02)

Besluten är skissens förslag och är inte förankrade hos Organisation A.

- **SDP är master.** Leverantörens ärende speglas som en uppgift per leverantörsärende.
- **Integrationslagret är en integration i en delad AIS-plattform** och återanvänder plattformens APIM, Service Bus, nätverk och övervakning.
- **Minimal logik i SDP.** SDP skickar tunna händelser (ärende-ID + händelsetyp) till APIM. Integrationslagret hämtar ärendet via API.
- **Kanonisk ärendemodell och publicera/prenumerera** på Service Bus, med en SDP-adapter och en adapter per leverantör.
- **Korsreferensregistret i integrationslagret** är källan för kopplingen SDP-ärende ↔ leverantörsärende. UDF i SDP är en kopia för teknikerna.
- **Integrationslagret pollar SDP** efter anteckningar och bilagor och stämmer av mot förlorade webhookar. Custom Schedules i SDP används inte.
- **Leverantörer anropar aldrig SDP.** De anropar APIM. En gemensam integrationstekniker i SDP räcker.
- **E-post mot leverantörer utan API** hanteras av integrationslagret via en delad brevlåda per leverantör, inte av SDP:s e-posthantering.
- **Ärenden stängs aldrig automatiskt i SDP** när leverantören löst sin del. IT verifierar.
- **Ekoskydd krävs**, eftersom integrationens egna skrivningar till SDP utlöser SDP:s triggers.

## Arkitekturbeslut i den tunna, synkrona skissen (förslag, från uppgift 03)

Besluten utgår från givna premisser (tunt lager, ingen kanonisk modell, ingen lagring, synkront) och ersätter inte besluten ovan.

- **Teknikern startar varje överföring med en Custom Menu-knapp i SDP**, inte med Custom Triggers. Bara så får den som tryckte svaret. Det löser också bristen att SDP inte kan trigga på anteckningar och bilagor.
- **Integrationslagret är APIM plus en tillståndslös mappningsfunktion per leverantör** (Azure Functions). Plattformens Service Bus används inte.
- **Direkt mappning per leverantör.** Det gemensamma är operationerna, kvittot och felformatet, inte ärendets innehåll.
- **Korsreferensen bor i ärendesystemen**: `correlation_id` i ServiceNow, UDF i SDP. Det räcker till ett leverantörsärende per SDP-ärende.
- **Varje operation ska tåla att göras om**, eftersom omförsöket är användarens. Lagret kontrollerar mot målsystemet före skapande och gör icke upprepningsbara anrop sist. Lagret gör inga egna omförsök på skrivande anrop.
- **Leverantören skickar uppdateringar synkront; SDP kan dessutom hämta läget.** Hämtningen är enda sättet att reparera en utebliven uppdatering.
- **En kort tidsbudget för hela kedjan** (förslag 20 s). Den snävaste klienten styr.
- **Meddelanden till leverantören skrivs i ett eget fält**, inte som vanliga anteckningar. Bara det teknikern valt lämnar huset.

## Lärdomar om synkron integration (från uppgift 03)

- Utan kö kopplas tillgängligheten ihop: en åtgärd lyckas bara om alla led är uppe samtidigt, och leverantörens servicefönster blir stopp för teknikern.
- Synkront betyder inte enklare för motparten. Det synkrona utskicket med felvisning från leverantörens ServiceNow går emot ServiceNows rekommendationer och är skissens osäkraste del.
- Svårast att skydda vid omförsök är kommentarer. Ärenden och bilagor kan kontrolleras mot målsystemet.
- Ekoskydd behövs inte i SDP när inga triggers används.
- Dokumentationssajterna för SDP, ServiceNow och Microsoft gick inte att nå från arbetsmiljön i uppgift 03, bara via webbsökning. Detaljpåståenden i den skissen är därför svagare belagda än i rapporten.

## Antaganden som bär den tunna skissen (ej bekräftade)

- SDP on-prem visar Deluge-funktionens meddelande för teknikern när en Custom Menu-åtgärd körts.
- Leverantören kan och vill bygga ett synkront utskick från ServiceNow där handläggaren ser fel.
- Tidsgränserna i SDP (Deluge) och ServiceNow räcker för hela anropskedjan.
- Leverantören gör sitt on-prem-ServiceNow nåbart från AIS-plattformen.

## Antaganden som bär den asynkrona skissen (ej bekräftade)

- Ärendedata får passera och tillfälligt lagras i Azure (EU-region).
- AIS-plattformen har privat förbindelse till on-prem-nätet där SDP står.
- Plattformen följer en typisk AIS-uppsättning (se skissens avsnitt 2).
