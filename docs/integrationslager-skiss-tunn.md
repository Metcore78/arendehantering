# Integrationslager SDP ↔ ServiceNow – tunn, synkron variant på AIS

**Organisation:** Organisation A – IT-avdelningens service desk
**Datum:** 2026-12-02
**Status:** Skiss för diskussion (inte färdig lösningsdesign)
**Bygger på:** [`sdp-api-rapport.md`](sdp-api-rapport.md) (användningsfall UC1–UC12, brister B1–B14)
**Alternativ till:** [`integrationslager-skiss.md`](integrationslager-skiss.md) (uppgift 02, nedan kallad *den asynkrona skissen*). Jämförelsen finns i avsnitt 13.

---

## 1. Sammanfattning

Den här skissen gör om integrationslagret utifrån nya premisser: **tunt lager, ingen kanonisk modell, ingen lagring av meddelanden, synkron kommunikation**. Går något fel får användaren ett felmeddelande och gör om. Integrationslagret tar aldrig över ansvaret för att ett meddelande kommer fram.

Exemplet är en konkret integration: leverantören av infrastruktur och IT-utrustning kör **ServiceNow on-prem**. Lagret ska kunna ta upp till tre leverantörer som integreras på samma sätt, det vill säga direkt mot ett strukturerat API.

Huvuddragen:

1. **Teknikern startar varje överföring med en knapp i SDP** (*Custom Menu*). En Deluge-funktion anropar integrationslagret och väntar på svaret. Teknikern får kvitto eller felmeddelande direkt.
2. **Integrationslagret är API Management plus en tillståndslös mappningsfunktion per leverantör.** Den översätter SDP:s format direkt till ServiceNows och tillbaka. Inga köer, ämnen, register eller bilagelager.
3. **Korsreferensen ligger i de två ärendesystemen.** ServiceNow-ärendets `correlation_id` bär SDP:s ärende-ID. SDP-ärendets egna fält (UDF) bär ServiceNows `sys_id` och ärendenummer.
4. **Leverantören skickar sina uppdateringar synkront** från ServiceNow till integrationslagret, som skriver till SDP i samma anrop. Misslyckas det ser leverantörens handläggare felet. Knappen **Hämta läget** i SDP hämtar samma information på teknikerns initiativ och fångar det som missats.
5. **Varje operation ska tåla att göras om**, eftersom omförsöket är användarens. Det löses med kontroller mot målsystemet, inte med lagrat tillstånd.

Upplägget är klart enklare att bygga och drifta än den asynkrona skissen, men flyttar ansvar till användarna, kräver mer av SDP och av leverantören, och tappar några förmågor (avsnitt 13). Tre antaganden bär skissen och är inte bekräftade: att SDP visar funktionens meddelande för teknikern, att leverantören kan anropa oss synkront från ServiceNow, och att hela anropskedjan hinner svara inom tidsgränserna (avsnitt 14).

---

## 2. Premisser och avgränsning

**Nya premisser (från uppgiften):**

| Premiss | Innebörd i skissen |
|---|---|
| Tunnare integrationslager | Så få komponenter som möjligt. Ingen orkestrering, ingen affärslogik utöver mappning. |
| Ingen kanonisk modell | Direkt mappning SDP ↔ leverantörens format, en mappning per leverantör. |
| Ingen persistering | Inga köer, inget register, ingen mellanlagring av bilagor. Data finns bara i minnet under anropet. |
| Synkront där det går | Anroparen väntar på svaret genom hela kedjan. |
| Användaren gör om vid fel | Inga omförsök, ingen dead letter-kö, ingen avstämning i bakgrunden. |
| Konkret leverantör: ServiceNow on-prem | Exemplet i avsnitt 7–8. |
| Upp till tre leverantörer, alla med strukturerat API | E-postleverantörer ingår inte. |

**Vad som ligger kvar från tidigare arbete:**

- Den **antagna AIS-plattformen** (den asynkrona skissens avsnitt 2): hub-and-spoke med privat förbindelse till Organisation A:s nät, delat API Management bakom Application Gateway/WAF, Key Vault, Log Analytics/Application Insights, infrastruktur som kod. Det är förutsättningar, inte designbeslut. Plattformens Service Bus används inte här.
- **SDP:s förmågor och brister** enligt rapporten.

**Vad som inte ligger kvar:** designbesluten från uppgift 02 (tunna händelser, kö överallt, kanonisk modell, register, pollning, ekoskydd). De har prövats på nytt i avsnitt 3.

**Om källorna.** Dokumentationssajterna gick inte att läsa direkt i den här uppgiften, bara via webbsökning. Påståenden om SDP:s och ServiceNows detaljbeteende bygger därför på sökträffar och allmän produktkännedom, och det som bär designen är markerat *verifiera* och samlat i avsnitt 14.

---

## 3. Designbeslut

| # | Beslut | Motiv |
|---|---|---|
| D1 | **Synkron begäran–svar hela vägen.** Anroparen (SDP eller ServiceNow) håller förbindelsen öppen tills målsystemet har svarat. | Premiss. Ger användaren ett svar som stämmer med vad som faktiskt hände. |
| D2 | **Teknikern startar överföringen från SDP med Custom Menu**, inte med Custom Triggers. | En trigger kör efter att ärendet sparats och visar resultatet bara i historiken. Knappen ger svar till den som tryckte. Löser dessutom B2 (ingen trigger på anteckningar och bilagor) utan pollning. |
| D3 | **API Management + en tillståndslös mappningsfunktion per leverantör** (Azure Functions). | APIM ger autentisering, routing, strypning och loggning. Mappning med värdetabeller, flera anrop i följd och strömmande filer blir svårtestad i APIM-policyer men enkel i kod. |
| D4 | **Ingen kanonisk modell.** In mot lagret gäller avsändarens eget format: SDP:s ärende-JSON från SDP, ServiceNows fältnamn från leverantören. | Premiss. Med högst tre leverantörer blir det högst tre mappningar. |
| D5 | **Korsreferensen bor i ärendesystemen**, inte i integrationslagret: `correlation_id` i ServiceNow, UDF i SDP. | Premiss (ingen lagring). ServiceNows fält `correlation_id` och `correlation_display` finns för just detta. |
| D6 | **Varje operation ska gå att göra om utan skada.** Lagret kontrollerar mot målsystemet innan det skapar något. Icke upprepningsbara anrop görs sist. | Omförsöket är användarens. Utan detta ger ett tappat svar dubbla leverantörsärenden. |
| D7 | **Inga automatiska omförsök i lagret** för skrivande anrop. | Annars kan lagret och användaren göra om samma sak samtidigt. Felet ska fram till användaren snabbt. |
| D8 | **Leverantören trycker ut sina uppdateringar synkront; SDP kan dessutom hämta.** | Tryck ger snabb återkoppling. Hämtning är teknikerns sätt att reparera när ett tryck uteblivit, eftersom ingen bakgrundsavstämning finns. |
| D9 | **En kort, gemensam tidsbudget** (förslag 20 s) för hela kedjan. | Den snävaste klienten styr. ServiceNows synkrona utgående anrop har normalt ett tak på 30 s. |
| D10 | **En leverantör är en avgränsad skiva**: eget API i APIM, egen mappningsmodul, egna hemligheter, egen konfiguration. | Ny leverantör läggs till utan att befintliga rörs. Ersätter den kanoniska modellens roll som utbyggnadspunkt. |
| D11 | **SDP är master och stängs aldrig automatiskt.** Leverantörens ärende speglas i UDF-fält på SDP-ärendet. | Oförändrat från rapporten. Utan register räcker fälten till **ett** leverantörsärende per SDP-ärende (se 9.1). |

Alternativ som valts bort:

- **Bara APIM, ingen funktion.** Tunnast möjliga. Fungerar för ren vidarebefordran men inte för värdemappning, HTML-till-text, kontroll före skapande och filöverföring utan att policyerna blir svåra att testa och läsa.
- **Logic Apps Standard, tillståndslösa arbetsflöden.** Ligger nära plattformens förmodade standardval. Tillståndslösa arbetsflöden kör i minnet, sparar ingen körhistorik som standard och har en körtidsgräns på fem minuter ([Limits and configuration](https://learn.microsoft.com/azure/logic-apps/logic-apps-limits-and-config)). Fullt möjligt om plattformsteamet kräver lågkod. Valdes bort som förstaval eftersom huvudskälet till Logic Apps (körhistorik, färdiga anslutningar för köer och e-post) faller bort här, och mappning i kod går att enhetstesta.
- **SDP anropar ServiceNow direkt** utan integrationslager. Strider mot uppgiften och lägger leverantörens hemligheter och mappning i Deluge på SDP-servern.

---

## 4. Översikt

```mermaid
flowchart LR
  subgraph ONPREM["Organisation A on-prem"]
    T["Tekniker"]
    SDP["ServiceDesk Plus<br/>Custom Menu + Deluge-funktion"]
  end

  subgraph AZ["AIS-plattform (Azure)"]
    subgraph SHARED["Delat i plattformen"]
      AGW["App Gateway + WAF"]
      APIM["API Management"]
      MON["Log Analytics / App Insights"]
    end
    subgraph INT["Integration: ärendehantering"]
      FN["Mappningsfunktioner<br/>en modul per leverantör<br/>tillståndslösa"]
      KV["Key Vault"]
    end
  end

  subgraph VEND["Leverantörens nät"]
    H["Handläggare"]
    SN["ServiceNow on-prem"]
  end

  T --> SDP
  SDP -- "(1) synkront anrop, privat" --> APIM
  APIM --> FN
  FN -- "(2) Table API / Attachment API" --> SN
  H --> SN
  SN -- "(3) synkront anrop" --> AGW
  AGW --> APIM
  FN -- "(4) REST API v3, privat" --> SDP
  FN --- KV
  APIM --- MON
```

Pilarna 1–2 är flödet från Organisation A till leverantören, 3–4 flödet åt andra hållet. Båda går genom samma APIM och samma mappningsmodul, och båda är ett enda sammanhängande anrop.

---

## 5. Komponenter

### 5.1 Delade plattformskomponenter som används

| Komponent | Användning |
|---|---|
| **APIM** | Ett internt API för SDP och ett publikt API per leverantör (avsnitt 6). Policyer: autentisering, strypning, korrelations-ID, routing till rätt mappningsmodul, tidsgräns, enhetligt felformat. Ingen mappning. |
| **App Gateway/WAF** | Publik ingång för leverantörens anrop. TLS, WAF-regler, IP-filter per leverantör. |
| **Log Analytics/App Insights** | Loggar och larm (avsnitt 11). |
| **Hubbnätet** | Privat väg till SDP on-prem, fast utgående IP mot leverantören. |

Plattformens **Service Bus används inte.**

### 5.2 Integrationens egna komponenter

I resursgruppen `rg-int-arendehantering-<miljö>`:

| Komponent | Tjänst | Ansvar |
|---|---|---|
| **Mappningsfunktioner** | Azure Functions (HTTP-utlösta, VNet-integrerade, plan med alltid varma instanser) | En modul per leverantör, t.ex. `servicenow-<leverantör>`. Per operation: validera, mappa, kontrollera mot målsystemet, anropa, mappa svaret. Inget tillstånd mellan anrop. |
| **SDP-klient** | Delad kod i funktionsappen | Det tekniska mot SDP som alla leverantörsmoduler behöver: `authtoken`, formkodad `input_data`, UDF-namn per miljö. Ren teknik, ingen gemensam datamodell. |
| **Key Vault** | Key Vault | SDP:s authtoken, leverantörens klientuppgifter eller certifikat. Hämtas med hanterad identitet. |
| **Konfiguration** | Appinställningar | Per miljö: SDP:s bas-URL, UDF-namn (`udf_sline_NNN`), statusnamn. Per leverantör: bas-URL, värdetabeller (prioritet, status), fasta fältvärden (t.ex. kund, tilldelningsgrupp), storleksgräns för bilagor. |

En funktionsapp med en modul per leverantör räcker till att börja med. Behövs hårdare isolering (egen driftsättning, egna behörigheter) delas den till en app per leverantör utan att något annat ändras.

Funktionerna ska ligga på en plan utan kallstart. I en synkron kedja med 20 s budget är en kallstart på flera sekunder en märkbar del.

### 5.3 Det som inte finns

Jämfört med den asynkrona skissen saknas medvetet: köer och ämnen, kanonisk modell, korsreferens- och synkregister, bilagelager (Blob), SDP-pollare, avstämning mot förlorade händelser, dead letter-hantering, e-postadapter och ekoskydd i tre lager.

### 5.4 Konfiguration i SDP

SDP får mer att göra än i den asynkrona skissen.

**Egna fält (UDF) på ärendet:**

| Fält | Innehåll | Sätts av |
|---|---|---|
| Leverantör | Vald leverantör (lista) | Tekniker |
| Leverantörens ärendenummer | T.ex. `INC0012345`, för människor | Integrationen |
| Leverantörens ärende-ID | ServiceNows `sys_id`, för integrationen | Integrationen |
| Leverantörsstatus | Leverantörens status översatt (8.2) | Integrationen |
| Leverantör uppdaterad | Tidpunkt för senaste mottagna uppdatering. Fungerar som vattenstämpel för *Hämta läget*. | Integrationen |
| Meddelande till leverantör | Flerradstext som teknikern fyller i och skickar | Tekniker, töms av integrationen |

**Custom Menu-åtgärder** (under *Åtgärder* på ärendet):

| Åtgärd | Gör | Användningsfall |
|---|---|---|
| Skapa leverantörsärende | Skapar ärendet i ServiceNow, fyller i UDF, sätter status *Väntar på leverantör* | UC1, UC2 |
| Skicka uppdatering till leverantör | Skickar *Meddelande till leverantör* som kommentar, och aktuell prioritet | UC3 |
| Skicka bilagor till leverantör | Skickar de bilagor som inte redan finns hos leverantören | UC5 |
| Hämta läget från leverantör | Hämtar status, nya kommentarer och nya bilagor | UC4, UC5 |
| Avsluta leverantörsärende | Bekräftar lösning eller avbryter hos leverantören | UC9 |

Varje åtgärd kör **samma Deluge-funktion** med olika operation. Funktionen är ett tunt skal:

```
// Illustrativ skiss, inte testad mot instansen
response = invokeurl
[
    url: integrationsUrl + "/leverantorer/" + leverantor + "/arenden"
    type: POST
    parameters: requestObj.toString()
    headers: {"Ocp-Apim-Subscription-Key": nyckel, "Content-Type": "application/json"}
];
// Integrationslagret svarar med vad som ska visas och skrivas
return {"result": response.get("resultat"),
        "message": response.get("meddelande"),
        "operation": response.get("sdpOperationer")};
```

Funktionen får hela ärendet som `requestObj` och returnerar ett resultat, ett meddelande och en lista med operationer (uppdatera fält, lägg till anteckning) som SDP utför ([Request Custom Functions](https://www.manageengine.com/products/service-desk-msp/help/adminguide/deluge/request-custom-functions.html), [Output JSON format for Custom Scripts](https://help.servicedeskplus.com/configurations/helpdesk/OutputFormat_JSONScript.html)). Integrationslagret bygger alltså även det som ska skrivas tillbaka, så att UDF-namn och mappning hålls på ett ställe. Två saker måste **verifieras** i instansen (V1, V2 i avsnitt 14): att meddelandet visas för teknikern och inte bara hamnar i historiken, och att returformatet med operationer gäller för Custom Menu on-prem. Håller inte V2 skriver integrationslagret tillbaka via SDP:s REST-API innan det svarar.

**Övrigt i SDP:** statusen *Väntar på leverantör* (stoppad timer), en integrationstekniker med authtoken för lagrets anrop, och en regel (Request Life Cycle eller Business Rule) som hindrar stängning medan *Leverantörsstatus* är öppen.

### 5.5 Krav på leverantörens ServiceNow

Leverantören behöver:

1. **Ett API-konto åt oss** med rätt att skapa, läsa och uppdatera våra ärenden, läsa kommentarer och hantera bilagor, och inget annat.
2. **Ett utgående synkront anrop till vårt API** när handläggaren gör något vi ska se: kundsynlig kommentar, statusbyte, lösning. Handläggaren ska se felmeddelandet om anropet misslyckas, och ändringen ska inte räknas som skickad.
3. **Inget utskick för ändringar som vårt API-konto gjort**, annars studsar våra egna uppdateringar tillbaka.
4. **Nåbarhet åt båda håll**: deras API nåbart från vår fasta IP, och utgående trafik tillåten till vår publika API-yta.

Punkt 2 är den osäkraste. ServiceNow avråder generellt från synkrona utgående anrop eftersom formuläret står still tills svaret kommit, och i avgränsade applikationer (*scoped apps*) tillåts de inte från synkrona affärsregler ([Outbound integrations – performance best practices](https://www.servicenow.com/community/developer-articles/outbound-integrations-using-soap-rest-performance-best-practices/ta-p/2301503), [forumtråd](https://www.servicenow.com/community/app-publisher-forum/unable-to-make-async-rest-request-from-a-before-business-rule/td-p/205710/page/5)). En knapp (*UI Action*) som handläggaren trycker på, *Skicka till kund*, passar premissen bäst och speglar hur det fungerar i SDP. Hur leverantören bygger det är deras val, se V3.

---

## 6. Gränssnitt

### 6.1 API mot SDP (internt)

`arende-sdp`, nås bara från Organisation A:s nät. Samma API oavsett leverantör. Leverantören är en del av sökvägen och styr vilken mappningsmodul APIM skickar till.

| Operation | Anrop | Innehåll in |
|---|---|---|
| Skapa leverantörsärende | `POST /leverantorer/{leverantor}/arenden` | SDP:s ärende-JSON |
| Skicka uppdatering | `POST /leverantorer/{leverantor}/arenden/{sdpId}/uppdateringar` | SDP:s ärende-JSON |
| Skicka bilagor | `POST /leverantorer/{leverantor}/arenden/{sdpId}/bilagor` | SDP:s ärende-JSON (bilagelistan) |
| Hämta läget | `GET /leverantorer/{leverantor}/arenden/{sdpId}/lage` | – |
| Avsluta | `POST /leverantorer/{leverantor}/arenden/{sdpId}/avslut` | SDP:s ärende-JSON |
| Hälsokontroll | `GET /leverantorer/{leverantor}/halsa` | – |

Svaret är ett **kvitto i SDP:s termer**, inte en ärendemodell:

```json
{
  "resultat": "success",
  "meddelande": "Ärende INC0012345 skapat hos leverantören.",
  "korrelationsId": "7f3c…",
  "sdpOperationer": [
    { "OPERATIONNAME": "UPDATE",
      "INPUT_DATA": [ { "request": { "udf_fields": {
        "udf_sline_301": "INC0012345",
        "udf_sline_302": "9d385017c611228701d22104cc95c371",
        "udf_sline_303": "Registrerat" } } } ] }
  ]
}
```

Det gemensamma mellan leverantörerna är alltså operationerna och kvittot. Ärendets innehåll har ingen gemensam form.

### 6.2 API mot leverantören (publikt, ett per leverantör)

`arende-lev-<leverantör>`, exponerat via App Gateway. Kontraktet använder **leverantörens fältnamn och värden**, så att leverantören kan skicka sitt ärende i stort sett som det är.

`POST /incidents/{sys_id}/updates`

```json
{
  "number": "INC0012345",
  "sys_id": "9d385017c611228701d22104cc95c371",
  "correlation_id": "4711",
  "state": "3",
  "hold_reason": "1",
  "comments": "Vi behöver serienumret på nätdelen.",
  "close_code": null,
  "close_notes": null,
  "sys_updated_on": "2026-12-02 09:14:03"
}
```

Svar `200` med kort kvitto, eller fel enligt 6.3.

### 6.3 Felformat

Samma åt båda håll. Meddelandet ska gå att visa för användaren som det är.

```json
{
  "resultat": "failure",
  "kod": "LEVERANTOR_SVARAR_INTE",
  "meddelande": "Leverantörens system svarade inte. Inget har skickats. Försök igen om en stund.",
  "kanGorasOm": true,
  "korrelationsId": "7f3c…"
}
```

| Kod | HTTP | Vad användaren ska göra |
|---|---|---|
| `VALIDERING` | 400 | Rätta uppgiften (t.ex. tomt meddelande, leverantör inte vald) och gör om |
| `OKANT_ARENDE` | 404 | Kontrollera att ärendet har ett leverantörsärende. Kontakta annars förvaltningen. |
| `REFERENS_STAMMER_INTE` | 409 | Ärendet pekar på ett annat leverantörsärende. Kontakta förvaltningen. |
| `FOR_STOR_BILAGA` | 413 | Skicka filen på annat sätt |
| `MALSYSTEM_AVVISADE` | 502 | Läs målsystemets feltext i meddelandet. Rätta och gör om, eller kontakta förvaltningen. |
| `LEVERANTOR_SVARAR_INTE` / `SDP_SVARAR_INTE` | 503/504 | Gör om senare. Använd reservrutin om det är bråttom. |
| `BEHORIGHET` | 502 | Går inte att lösa själv. Larm har gått till driften. |

---

## 7. Flöden

### 7.1 Skapa leverantörsärende (UC1, UC2)

```mermaid
sequenceDiagram
  autonumber
  participant T as Tekniker
  participant S as SDP
  participant A as APIM
  participant F as Mappningsfunktion
  participant N as ServiceNow

  T->>S: Väljer leverantör och trycker Skapa leverantörsärende
  S->>A: POST arenden med SDP-ärendet
  A->>F: Vidare efter autentisering
  F->>N: GET incident där correlation_id är SDP-ärendets ID
  N-->>F: Ingen träff
  F->>N: POST incident med mappade fält
  N-->>F: 201 med number och sys_id
  F-->>A: Kvitto med fält att skriva i SDP
  A-->>S: 200
  S->>S: Sätter UDF, status Väntar på leverantör, anteckning
  S-->>T: Ärende INC0012345 skapat hos leverantören
```

- **Steg 4–5 gör åtgärden omgörbar.** Om svaret i steg 7–9 tappas och teknikern trycker igen hittar funktionen det redan skapade ärendet och returnerar samma kvitto i stället för att skapa ett till.
- Funktionen avvisar anropet om SDP-ärendet redan har ett *Leverantörens ärende-ID*.
- Går steg 6 fel får teknikern ServiceNows feltext, t.ex. att ett obligatoriskt fält saknas.

### 7.2 Skicka uppdatering till leverantören (UC3)

Teknikern skriver i fältet *Meddelande till leverantör*, sparar och trycker **Skicka uppdatering till leverantör**. Funktionen kontrollerar att `sys_id` i SDP stämmer med ett ärende hos leverantören vars `correlation_id` är SDP-ärendets ID, och gör sedan en `PATCH` på ärendet med `comments` (kundsynlig kommentar) och aktuell påverkan och brådska. Vid lyckat svar tömmer SDP fältet och lägger en anteckning: *Skickat till leverantör: …*. Vid fel står texten kvar och teknikern kan trycka igen.

Fältet löser två saker som den asynkrona skissen behövde pollning och en textkonvention för: SDP kan inte trigga på anteckningar (B2), och SDP skiljer inte interna anteckningar från sådana som ska till leverantören. Bara det som skrivs i fältet lämnar huset.

### 7.3 Bilagor till leverantören (UC5)

Teknikern trycker **Skicka bilagor till leverantör**. Funktionen:

1. läser bilagelistan i SDP-ärendet
2. hämtar listan över bilagor som redan finns på ServiceNow-ärendet
3. hämtar varje saknad fil från SDP och **strömmar den direkt** till ServiceNows Attachment API (`POST /api/now/attachment/file`), en fil per anrop ([Attachment API](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_AttachmentAPI.html))
4. svarar med vilka filer som skickades och vilka som hoppades över.

Ingen fil mellanlagras. Jämförelsen i steg 2 (filnamn och storlek) gör åtgärden omgörbar. Filer över en storleksgräns avvisas med tydligt besked, eftersom allt ska hinnas inom tidsbudgeten. Gränsen sätts efter prov, förslagsvis 10–20 MB.

### 7.4 Leverantören uppdaterar (UC4, UC9)

```mermaid
sequenceDiagram
  autonumber
  participant H as Handläggare
  participant N as ServiceNow
  participant G as App Gateway och APIM
  participant F as Mappningsfunktion
  participant S as SDP

  H->>N: Skriver kundsynlig kommentar eller byter status
  N->>G: POST updates med ärendets fält
  G->>F: Vidare efter autentisering
  F->>S: GET ärende med correlation_id som ID
  S-->>F: Ärendet med UDF
  F->>F: Kontrollerar att sys_id stämmer med UDF
  F->>S: PUT ärende med Leverantörsstatus, tidpunkt, ev. status
  F->>S: POST anteckning med leverantörens kommentar
  S-->>F: OK
  F-->>G: 200
  G-->>N: 200
  N-->>H: Skickat till kund
```

- **Steg 6 ersätter registrets omvända uppslagning.** Ett anrop med fel `correlation_id` eller för ett ärende som inte är kopplat avvisas och skrivs inte till SDP.
- **Steg 7 före steg 8.** Fältuppdateringen går att upprepa utan skada. Anteckningen gör det inte och läggs därför sist. Misslyckas steg 8 och handläggaren skickar om blir fälten skrivna två gånger med samma värde och anteckningen en gång.
- Vad som skrivs i SDP per händelse framgår av 8.2. Ett ärende som leverantören löst **stängs inte** i SDP. Statusen går tillbaka till *Pågående* så att IT verifierar.
- Ändringar som inte har en handläggare vid skärmen, t.ex. automatisk stängning efter ett antal dagar, har ingen som ser ett fel. De fångas av *Hämta läget*.

### 7.5 Hämta läget från leverantören (UC4, UC5)

Teknikern trycker **Hämta läget från leverantör**. Funktionen läser ärendet i ServiceNow (`GET /api/now/table/incident/{sys_id}`), kundsynliga kommentarer nyare än *Leverantör uppdaterad* och bilagor som saknas i SDP, och svarar med fält, anteckningar och filer att lägga in. Teknikern får en sammanfattning: *Status: Väntar på oss. 2 nya kommentarer, 1 ny bilaga.*

Både 7.4 och 7.5 flyttar fram *Leverantör uppdaterad*. Det hindrar att samma kommentar läggs in två gånger när båda vägarna används.

Hämtningen har tre roller: den reparerar när ett tryck från leverantören uteblivit, den är vägen in för leverantörens bilagor, och den är reservlösning om leverantören inte kan bygga tryckflödet alls (V3). I det sista fallet blir integrationen helt styrd från SDP, och leverantörens vanliga e-postavisering får tala om att det finns något att hämta.

### 7.6 Avslut (UC9)

- **IT bekräftar lösningen:** *Avsluta leverantörsärende* skickar en kommentar och, om leverantörens process tillåter det, sätter ärendet som stängt. Kunden får ofta inte stänga själv utan bara bekräfta, vilket avgörs med leverantören.
- **IT behöver inte längre hjälp:** samma åtgärd med avbrytande.
- **Lösningen höll inte:** *Skicka uppdatering* med meddelande. ServiceNow återöppnar normalt ett löst ärende när kunden kommenterar, vilket också avgörs med leverantören.
- SDP-ärendet kan inte stängas medan *Leverantörsstatus* är öppen (regel i SDP, 5.4).

---

## 8. Mappning SDP ↔ ServiceNow

Tabellerna visar standardvärden i en oförändrad ServiceNow-instans och tabellen `incident`. Leverantörens instans kan vara anpassad, och en tjänsteleverantör kan i stället hantera kundärenden som *case* i Customer Service Management. Mappningen ligger i leverantörens modul och i konfiguration, så sådana skillnader stannar där (F2).

### 8.1 Skapa: SDP → ServiceNow

| ServiceNow (`incident`) | Källa i SDP | Kommentar |
|---|---|---|
| `short_description` | `subject` | |
| `description` | `description` | HTML görs om till text. Kompletteras med kontaktperson och tillgång. |
| `impact`, `urgency` | `priority` (och `impact`, `urgency` om de används) | ServiceNow räknar normalt fram `priority` ur påverkan och brådska, så prioriteten sätts inte direkt. Värdetabell i konfigurationen. |
| `caller_id` | Fast värde per leverantör | Organisation A som kund hos leverantören |
| `correlation_id` | `id` | SDP:s ärende-ID. Bär korsreferensen. |
| `correlation_display` | Fast värde, t.ex. `OrgA-SDP` | Visar varifrån ärendet kommer |
| `category`, `assignment_group` | Fasta värden eller tabell per leverantör | Avgörs med leverantören |
| `cmdb_ci` eller text | `assets` (serienummer, modell) | Om leverantören har utrustningen i sin CMDB kan serienumret slås upp. Annars i beskrivningen. (UC10) |
| `contact_type` | Fast värde, t.ex. `integration` | Om leverantören vill kunna skilja ut ärendena |

Exempel på det funktionen skickar:

```json
{
  "short_description": "Server SRV-042 startar inte",
  "description": "Servern startar inte efter strömavbrott i natt. …\n\nKontakt: Service desk, 010-…\nUtrustning: SRV-042, serienummer ABC123, modell …",
  "impact": "2",
  "urgency": "1",
  "caller_id": "orga.integration",
  "correlation_id": "4711",
  "correlation_display": "OrgA-SDP"
}
```

Dataminimering sker i mappningen: bara de fält leverantören behöver skickas. Kontaktuppgifter till slutanvändare skickas inte om inte leverantören ska kontakta användaren direkt.

### 8.2 Status: ServiceNow → SDP

| ServiceNow `state` | `hold_reason` | *Leverantörsstatus* i SDP | Övrigt i SDP |
|---|---|---|---|
| 1 New | | Registrerat | |
| 2 In Progress | | Pågår | |
| 3 On Hold | Awaiting Caller | Väntar på oss | Ärendestatus till *Pågående*, så att SLA-klockan går och teknikern ser att bollen är hos IT |
| 3 On Hold | Övriga | Vilande hos leverantören | |
| 6 Resolved | | Löst | Anteckning med `close_notes`. Ärendestatus till *Pågående*. Stängs inte. |
| 7 Closed | | Stängt | |
| 8 Canceled | | Avbrutet | Anteckning. Ärendestatus till *Pågående*. |

### 8.3 Kommentarer

| Riktning | Från | Till |
|---|---|---|
| SDP → ServiceNow | Fältet *Meddelande till leverantör* | `comments` (kundsynlig kommentar) |
| ServiceNow → SDP | `comments` | Anteckning märkt med leverantör och ärendenummer, `show_to_requester = false` |
| – | `work_notes` (leverantörens interna anteckningar) | Skickas aldrig |

---

## 9. Tillstånd, omgörbarhet och tid

### 9.1 Korsreferens utan register

| Vad | Var |
|---|---|
| SDP-ärende → leverantörsärende | UDF *Leverantörens ärende-ID* (`sys_id`) och *Leverantörens ärendenummer* |
| Leverantörsärende → SDP-ärende | `correlation_id` på ServiceNow-ärendet |
| Vad som redan hämtats | UDF *Leverantör uppdaterad* |
| Vilka bilagor som redan skickats | Framgår av bilagelistan i målsystemet |

Följder:

- **Ett leverantörsärende per SDP-ärende.** UDF-fälten rymmer en referens (B7). Flera samtidiga leverantörsärenden på samma SDP-ärende (UC7, UC8) stöds inte. Vägen dit, om behovet finns, är en uppgift per leverantörsärende med `correlation_id` = ärende-ID och uppgifts-ID, vilket gör både SDP-funktionerna och mappningen större.
- **Ingen unikhetskontroll i SDP** på UDF. Skyddet är kontrollen i 7.4 steg 6 och i 7.1 steg 4.
- **Storstörning:** huvudärendet bär leverantörsärendet. Spridning till länkade ärenden görs i SDP.

### 9.2 Omgörbarhet per operation

| Operation | Vad händer om användaren gör om | Skydd |
|---|---|---|
| Skapa | Befintligt ärende hittas och returneras | Sökning på `correlation_id` före skapande |
| Skicka uppdatering | Kommentaren kan bli dubbel om det första anropet gick fram men svaret tappades | Inget. Accepteras: en dubbel kommentar är ofarlig, och meddelandet säger när utfallet är okänt. |
| Skicka bilagor | Redan skickade filer hoppas över | Jämförelse mot målsystemets bilagelista |
| Leverantörens uppdatering | Fälten skrivs om med samma värde. Anteckningen kan bli dubbel. | Ordningen i 7.4: upprepningsbart först, anteckningen sist |
| Hämta läget | Inget nytt hämtas | Vattenstämpeln *Leverantör uppdaterad* |

Den kvarvarande risken är alltså dubbla kommentarer, inte dubbla ärenden eller filer.

### 9.3 Tidsbudget

Alla led väntar på varandra, så den snävaste gränsen styr.

| Led | Gräns | Kommentar |
|---|---|---|
| ServiceNows synkrona utgående anrop | Normalt högst 30 s (`glide.http.outbound.max_timeout`) | [Forumtråd](https://www.servicenow.com/community/developer-forum/maximum-timeout-of-rest-request-when-using-sethttptimeout/m-p/2997373). Leverantören kan ha ändrat värdet. |
| Deluge `invokeurl` i SDP | Okänd för on-prem. Zohos plattform anger 40 s. | **Verifiera** (V4). [invokeUrl](https://www.zoho.com/deluge/help/webhook/invokeurl-api-task.html) |
| App Gateway mot APIM | Inställbar, standardvärdet är lågt (20 s) | Kontrollera plattformens inställning |
| APIM mot funktionen | Inställbar per API (`forward-request`), standard 300 s | [forward-request](https://learn.microsoft.com/azure/api-management/forward-request-policy) |

Förslag: **20 s för hela kedjan**, satt i APIM. Funktionen ger varje anrop mot målsystemet högst 8 s. Bilageöverföring får en egen, längre gräns om V4 tillåter det, annars styr storleksgränsen.

När tiden går ut efter att funktionen börjat skriva är utfallet okänt för användaren. Meddelandet säger då det: *Oklart om uppdateringen gick fram. Tryck Hämta läget innan du skickar igen.*

---

## 10. Nätverk och säkerhet

| Förbindelse | Väg | Autentisering |
|---|---|---|
| SDP → APIM | Privat, via ExpressRoute/VPN till APIM:s interna adress | APIM-prenumerationsnyckel i header. Nyckeln ligger i Deluge-funktionen eller i en *Connection* om on-prem har det (rapporten 7.2). |
| Funktion → ServiceNow | Utgående via hubbens brandvägg med fast IP till leverantörens publicerade API-adress. Alternativt site-to-site-VPN mellan hubben och leverantören. | OAuth 2.0 klientuppgifter om leverantörens version stöder det för inkommande anrop (från Washington DC, måste slås på: [Client credentials grant](https://www.servicenow.com/docs/r/zurich/platform-security/authentication/client-credential-grant.html)). Annars Basic över TLS med ömsesidigt certifikat. Dedikerat konto med minsta möjliga roll. |
| ServiceNow → APIM | Internet → App Gateway/WAF → APIM. IP-filter på leverantörens utgående adress. | OAuth 2.0 klientuppgifter mot Entra ID, validerat i APIM. Alternativt klientcertifikat. |
| Funktion → SDP | Privat, VNet-integration → hubb → on-prem | SDP:s `authtoken` från Key Vault. En integrationstekniker med minsta möjliga roll (B5). |
| Mellan Azure-resurser | Privata slutpunkter | Hanterad identitet |

Övrigt:

- **ServiceNow on-prem är inte nåbart utifrån av sig självt.** Leverantören måste publicera API:t (omvänd proxy/WAF med IP-filter) eller sätta upp VPN. Det är deras beslut och ledtid och bör tas upp tidigt (F1).
- **Båda riktningarna kräver öppningar hos leverantören**: in till deras API och ut från deras ServiceNow till oss.
- **Ärendedata lagras inte i Azure.** Den passerar i minnet under anropet. Loggar innehåller ID:n, operation, svarskod och tid, inte ärendetext. APIM:s loggning sätts så att meddelandekroppar inte loggas. Det gör frågan om var data får finnas (den asynkrona skissens F1) lättare, men data passerar fortfarande Azure.
- **Behörighetskontroll per leverantör** i APIM: en leverantör når bara sitt eget API, och funktionen godtar bara uppdateringar där `sys_id` stämmer med det SDP-ärendet pekar på.

---

## 11. Felhantering och övervakning

| Situation | Vad som händer |
|---|---|
| ServiceNow svarar inte | Teknikern får `LEVERANTOR_SVARAR_INTE` inom tidsbudgeten. Inget har skickats. Teknikern gör om senare eller använder reservrutin (telefon, leverantörens portal). |
| ServiceNow avvisar (ogiltigt fält, obligatoriskt fält saknas) | Teknikern får ServiceNows feltext. Rättar och gör om, eller kontaktar förvaltningen om felet är i mappningen. |
| SDP svarar inte när leverantören skickar | Handläggaren får fel i ServiceNow och gör om. Glöms det fångas uppdateringen av *Hämta läget*. |
| APIM, funktionen eller förbindelsen nere | Anroparen får ett tekniskt fel eller tidsgräns. Inget är skickat om inte anropet hunnit fram. |
| Svaret tappas efter att målsystemet skrivit | Användaren får fel fast det gick fram. Omgörbarheten (9.2) tar hand om det. |
| Behörighet eller certifikat har gått ut | Alla anrop mot det systemet misslyckas. Larm till driften. Användaren kan inte lösa det själv. |
| Leverantörens ändring utan handläggare (automatisk stängning) | Ingen ser ett eventuellt fel. Fångas av *Hämta läget*. |

Det finns **ingen kö att köra om från och ingen körhistorik**. Felsökning sker med korrelations-ID:t som användaren ser i felmeddelandet.

Övervakning:

- **Korrelations-ID** sätts i APIM och följer med till funktionen, till målsystemet (som header) och tillbaka i svaret.
- **Loggas per anrop:** korrelations-ID, leverantör, operation, SDP-ärende-ID, leverantörens ärendenummer, svarskod från varje led, tid per led. Inga meddelandekroppar.
- **Larm:** felandel över tröskel per leverantör, svarstider nära tidsbudgeten, behörighetsfel, hemligheter och certifikat nära utgång.
- **Hälsokontroll:** `GET …/halsa` gör ett läsande anrop mot både SDP och ServiceNow. Körs schemalagt av plattformens övervakning, så att driften vet att kedjan är bruten innan en tekniker märker det.

---

## 12. Fler leverantörer

En ny leverantör med strukturerat API läggs till som en ny skiva (D10):

1. ny mappningsmodul i funktionsappen, med samma operationer som i 6.1
2. nytt publikt API i APIM för leverantörens uppdateringar, med leverantörens fältnamn
3. hemligheter i Key Vault, konfiguration (värdetabeller, fasta fält)
4. nätverksöppningar åt båda håll
5. nytt värde i SDP-fältet *Leverantör*.

Inget ändras i SDP:s funktion eller menyer, eftersom leverantören är en parameter i sökvägen. Inget ändras i befintliga leverantörers moduler.

Det som återanvänds mellan leverantörer är SDP-klienten, felformatet, APIM-policyerna och operationernas form. Mappningen skrivs om från början varje gång. Två leverantörer som båda kör ServiceNow kan dela kod, men deras instanser är sällan lika konfigurerade, så räkna med egna värdetabeller och fasta fält.

Leverantörer som saknar API (e-post) ryms inte i det här upplägget.

---

## 13. Jämförelse med skissen i uppgift 02

### 13.1 Skillnader

| Område | Asynkron skiss (uppgift 02) | Tunn, synkron skiss (den här) |
|---|---|---|
| Kommunikation | Asynkron, köbuffrad överallt | Synkron begäran–svar |
| Vem ansvarar för att det kommer fram | Integrationslagret (omförsök, dead letter, avstämning) | Användaren som tryckte |
| Datamodell | Kanonisk ärendemodell, adapter per system | Direkt mappning per leverantör |
| Tillstånd i lagret | Korsreferens- och synkregister, vattenstämplar, köer, Blob | Inget |
| Komponenter | APIM, Service Bus (köer, ämnen), Logic Apps (intag, skrivare, pollare, adaptrar), Functions, Table Storage, Blob, Key Vault | APIM, Functions, Key Vault |
| Start av flöde i SDP | Automatiskt: trigger skickar tunn händelse, pollare hittar anteckningar och bilagor | Manuellt: teknikern trycker på en knapp |
| Logik i SDP | Minimal (ett webhook-anrop) | Mer: UDF-fält, fem menyåtgärder, Deluge-funktion |
| Återkoppling till teknikern | I efterhand, som fält och anteckning i ärendet | Direkt, som kvitto eller felmeddelande |
| Anteckningar till leverantören | Pollning + textkonvention (`@leverantör`), minuters fördröjning | Eget fält + knapp, omedelbart |
| Leverantör nere | Märks inte av teknikern. Levereras när leverantören är tillbaka. | Teknikern får fel och måste komma ihåg att göra om |
| SDP nere när leverantören skickar | Köas och skrivs senare | Leverantörens handläggare får fel och måste göra om |
| Ekoskydd | Tre lager, eftersom lagrets skrivningar utlöser SDP:s triggers | Behövs inte i SDP (inga triggers). Leverantören undantar vårt API-konto. |
| Flera leverantörsärenden per SDP-ärende | Ja, en uppgift och registerpost per leverantörsärende | Nej, ett per ärende |
| Leverantörer utan API (e-post) | Ja, egen adapter | Nej |
| Ny leverantör | Ny adapter mot den kanoniska modellen, ny prenumeration | Ny mappning mot SDP:s format, nytt API |
| Uppföljning (UC6, UC12) | Tidsstämplar i registret | Bara det som går att utläsa ur UDF och SDP:s historik |
| Felsökning | Körhistorik, dead letter-kö, omkörning | Loggrader med korrelations-ID. Ingen omkörning. |
| Ärendedata i Azure | Lagras tillfälligt (köer, Blob, körhistorik) | Passerar bara |
| Krav på leverantören | Ta emot API-anrop, skicka webhook eller låta sig pollas | Ta emot API-anrop och bygga ett synkront utskick med felvisning |

### 13.2 Fördelar med det tunna upplägget

- **Mycket mindre att bygga, testa och drifta.** Tre komponenttyper i stället för sju, inga köer att övervaka, inga register att hålla konsistenta, ingen pollare.
- **Teknikern vet direkt hur det gick.** Felet kommer till den som kan göra något åt det, i det system de arbetar i, i stället för som en anteckning minuter senare.
- **Inga tysta fel i en kö.** Det finns ingen dead letter-kö som någon måste bevaka och ingen risk att ett meddelande ligger och väntar utan att någon vet om det.
- **Ingen fördröjning.** Anteckningar och bilagor går fram när teknikern trycker, inte vid nästa pollning.
- **Bara det teknikern valt skickas.** Risken att en intern anteckning hamnar hos leverantören är lägre än med pollning och textkonvention.
- **Enklare dataskyddsbild.** Ingen ärendedata lagras i Azure.
- **Ekoproblemet försvinner** på SDP-sidan.
- **Ingen kanonisk modell att förvalta.** Ingen versionshantering, inga kompromisser mellan systemens begrepp. Rimligt när antalet leverantörer är högst tre.
- **Lägre kostnad**, både i Azure-resurser och i utvecklingstid till första fungerande flöde.

### 13.3 Nackdelar med det tunna upplägget

- **Tillgängligheten kopplas ihop.** En åtgärd lyckas bara om SDP, nätet, APIM, funktionen, leverantörens nät och ServiceNow är uppe samtidigt. Leverantörens servicefönster blir stopp för teknikern.
- **Ingen leveransgaranti.** Det som inte går fram och inte görs om är borta. Det gäller särskilt leverantörens uppdateringar, där den som måste göra om sitter hos leverantören och har mindre anledning att bry sig.
- **Manuellt arbete.** Teknikern måste trycka för varje överföring. En höjd prioritet eller en ny bilaga når inte leverantören av sig själv. Den asynkrona skissen gör det automatiskt.
- **Mer i SDP.** Fler fält, menyer och en Deluge-funktion som måste förvaltas och testas vid uppgradering (B13). Det går emot den asynkrona skissens princip om minimal logik i SDP.
- **Hårdare krav på leverantören.** Synkrona utskick med felvisning är ovanligt och går emot ServiceNows rekommendationer. Risken att leverantören säger nej är verklig (V3).
- **Snäv tidsbudget.** Stora bilagor och långsamma svar blir fel i stället för att ta längre tid.
- **Okänt utfall kan uppstå.** När tiden går ut mitt i en skrivning vet användaren inte om det gick fram. Omgörbarheten hanterar ärenden och bilagor men inte kommentarer.
- **Ett leverantörsärende per SDP-ärende.** UC7 och UC8 med flera leverantörer stöds inte.
- **Inga e-postleverantörer.** Rapportens leverantörskategorier (system, telefoni) kan innehålla sådana.
- **Sämre spårbarhet och uppföljning.** Ingen körhistorik, ingen omkörning, inga tidsstämplar för leverantörens ledtider utöver det som hamnar i SDP.
- **Mappningen delas inte.** Varje ny leverantör mappas från grunden mot SDP:s format. Om SDP:s format ändras (B13) berörs alla leverantörsmoduler, inte en SDP-adapter.
- **Sämre grund för fler konsumenter.** Vill någon annan (t.ex. uppföljning eller ett datalager) ta del av ärendehändelserna finns inget ämne att prenumerera på.

### 13.4 Täckning av användningsfall

| Användningsfall | Asynkron skiss | Tunn skiss |
|---|---|---|
| UC1 Eskalera | Automatiskt vid fältändring | Knapp, direkt kvitto |
| UC2 Extern referens | Register + UDF + uppgift | UDF + `correlation_id` |
| UC3 Uppdatera leverantören | Automatiskt (fält), pollning (anteckningar) | Knapp |
| UC4 Ta emot uppdateringar | Webhook, pollning eller e-post, köat | Synkront tryck + hämtning |
| UC5 Bilagor | Via Blob, åt båda håll, automatiskt | Strömmat, knapp, storleksgräns |
| UC6 Vänta på leverantör | Status + tidsstämplar i registret | Status. Inga tidsstämplar utöver UDF. |
| UC7 Flera delar/leverantörer | Ja | Nej |
| UC8 Storstörning | Ja, via huvudärende | Via huvudärende, en leverantör |
| UC9 Avslut | Automatiskt åt båda håll | Knapp. Regel i SDP hindrar för tidig stängning. |
| UC10 Hårdvara, tillgång | Berikning i SDP-intag | Serienummer i mappningen |
| UC12 Uppföljning | Underlag i registret | SDP:s egna rapporter |

### 13.5 När passar vilket

Det tunna upplägget passar när leverantörerna är få och har API, volymen är låg till måttlig, teknikerna accepterar att trycka och att göra om, och leverantören går med på det synkrona utskicket. Det passar också som **första steg**: det ger en fungerande koppling med liten insats och visar vilka av den asynkrona skissens förmågor som faktiskt saknas i vardagen.

Den asynkrona skissen passar när leveransen måste vara garanterad, när leverantörer har olika förmågor (webhook, ingen webhook, e-post), när ett ärende kan ha flera leverantörer, eller när flödet ska gå utan att teknikern gör något.

En väg mellan dem finns: behåll det synkrona flödet från SDP, där användaren finns och kan göra om, men ta emot leverantörens uppdateringar via en kö. Det är leverantörsriktningen som har störst risk för tappade uppdateringar och hårdast krav på motparten. Det bryter mot premissen om ingen lagring och ligger utanför den här skissen, men är den naturliga utbyggnaden om V3 faller.

---

## 14. Att verifiera och öppna frågor

**Bärande antaganden som måste verifieras:**

| # | Antagande | Om det inte håller |
|---|---|---|
| V1 | SDP on-prem visar Deluge-funktionens meddelande för teknikern när en Custom Menu-åtgärd körts (inte bara i historiken). Dokumentationen beskriver meddelandet i historiken. En tredjepartskälla visar en dialogruta för skript ([Custom Triggers FAQ](https://help.servicedeskplus.com/configurations/helpdesk/CustomTriggers_FAQs.html), [Set3 Solutions](https://set3solutions.co.uk/blog/are-you-api-about-servicedesk-plus-part-4/)). | Premissen "användaren får felmeddelande" uppfylls bara svagt i SDP: felet syns i historiken och i ett statusfält. |
| V2 | Custom Menu on-prem kan köra en Deluge-funktion, och funktionens returvärde kan uppdatera fält och lägga till anteckning. | Integrationslagret skriver tillbaka via REST-API:t innan det svarar. Något fler anrop, samma princip. |
| V3 | Leverantören kan och vill bygga ett synkront utskick från ServiceNow där handläggaren ser fel. | Leverantörsriktningen blir enbart *Hämta läget* från SDP, eller tas emot via kö (13.5). |
| V4 | Tidsgränsen för `invokeurl` i SDP on-prem och för funktionens körning räcker för budgeten, även för bilagor. | Lägre storleksgräns för bilagor, eller bilagor utanför integrationen. |
| V5 | Leverantörens API-konto får läsa enskilda kundsynliga kommentarer (journalposter) och bilagor. | *Hämta läget* visar bara status, inte kommentarer. |

**Öppna frågor:**

| # | Fråga | Påverkar |
|---|---|---|
| F1 | Hur gör leverantören sitt on-prem-ServiceNow nåbart för oss: publicerat API bakom proxy, eller VPN? Vilken version kör de (styr OAuth-stöd)? | Avsnitt 10, ledtid |
| F2 | Vilket API och vilken tabell vill leverantören att vi använder: Table API mot `incident`, en importtabell med transformering (Import Set API), ett eget skriptat API, eller *case* i Customer Service Management? Leverantörer föredrar ofta något av de tre senare för att behålla kontrollen över sina regler ([Import Set API](https://www.servicenow.com/docs/r/api-reference/rest-apis/c_ImportSetAPI.html)). | Avsnitt 8. Stannar i leverantörens modul. |
| F3 | Får kunden stänga och återöppna ärenden hos leverantören, eller bara kommentera? | 7.6 |
| F4 | Accepterar service desk det manuella arbetssättet (trycka, göra om)? Bör provas med tekniker tidigt. | Hela upplägget |
| F5 | Vilken reservrutin gäller när leverantören inte går att nå (telefon, portal)? Hur förs ett sådant ärende in i efterhand? | Avsnitt 11 |
| F6 | Räcker ett leverantörsärende per SDP-ärende? | 9.1 |
| F7 | Vilken storleksgräns för bilagor är acceptabel? | 7.3 |
| F8 | Kräver plattformsteamet Logic Apps i stället för Functions för ny integrationslogik? | D3 |

Den asynkrona skissens F2 (privat förbindelse mellan AIS och on-prem-nätet) gäller även här. Punkterna i rapportens avsnitt 7.2 gäller fortsatt, främst bilageuppladdning till SDP.

---

## 15. Hur skissen möter rapportens brister

| Brist | Hantering i det tunna upplägget |
|---|---|
| B1 Ingen e-bonding | Direkt mappning per leverantör, korsreferens i båda systemen |
| B2 Ingen trigger på anteckningar och bilagor | Behövs inte. Teknikern trycker. |
| B3 Webhook utan omförsök | Webhook används inte. Custom Menu ger svar till användaren, som gör om. |
| B4 Ingen inkommande webhook i SDP | Leverantören anropar APIM. Bara integrationslagret anropar SDP. |
| B5 Teknikerbunden authtoken | En integrationstekniker med minimal roll, nyckel i Key Vault |
| B6 Ingen leverantörs-SLA | Inte löst. Sämre underlag än i den asynkrona skissen. |
| B7 Ingen struktur för externa referenser | UDF för ett leverantörsärende. Flera stöds inte. |
| B8 Bilagor utan koppling till anteckning | Bilagor skickas och hämtas för sig. Anteckning anger filnamn. Uppladdning till SDP måste verifieras. |
| B9 Länkning via API oklar | Berörs inte. Länkning görs i SDP. |
| B10 Ofullständig dokumentation | Gäller även Custom Menu och Deluge (V1, V2, V4) |
| B11 Inget leverantörsregister kopplat till ärenden | Teknikern väljer leverantör. Fasta värden per leverantör i konfigurationen. |
| B12 Bräcklig e-post | E-post används inte |
| B13 Formatändringar mellan byggen | Större yta än tidigare: SDP:s ärende-JSON läses av varje leverantörsmodul, och Deluge-funktionen berörs. Regressionstest före uppgradering. |
| B14 Execute Script på SDP-servern | Används inte. Deluge-funktionen kör i SDP utan filer på servern. |
