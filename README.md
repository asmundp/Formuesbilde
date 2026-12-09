# Formuesbilde

Formuesbilde viser formue, pensjon og utbetalinger fra en JSON-fil med din egen fremskrivning, år for år til alder 100. Siden er én HTML-fil og fungerer på mobil og PC.

**Åpne siden:** <https://asmundp.github.io/formuesbilde/formuesbilde_1des26.html>

Versjon: 9. desember 2026.

## Personvern

- JSON-filen leses bare i nettleseren på enheten din. Ingenting lastes opp, lagres eller sendes videre.
- Siden henter ingen skrifter, biblioteker eller statistikkverktøy fra andre tjenester.
- Lukker du siden, er dataene borte. Hendelser du legger inn under «Arv og kjøp», lagres heller ikke.
- Siden ligger på GitHub Pages og er offentlig. Selve filen inneholder bare oppdiktede eksempeltall.

## Slik bruker du den

1. Åpne lenken over. Siden starter med oppdiktede eksempeltall, merket «Eksempeldata».
2. Trykk **Velg JSON-fil** og velg filen din, eller dra filen inn på siden.
3. Kontroller tre innstillinger øverst:
   - **Alder**: din alder i dag. Standard er første år i filen.
   - **Fødselsår**: anslås som inneværende år minus første alder i filen. Rett det hvis første rad ikke er din alder i dag. Fødselsåret styrer levealderen (L-verdien) i Pensjon og Konvertering.
   - **Uttaksalder**: året utbetalingene starter. Standard er 67.

## Fanene

| Fane | Viser |
|---|---|
| **Oversikt** | En sylinder med balansen ved valgt alder, nedenfra: gjeld (under null), bolig, bundet sparing, fri sparing. Under sylinderen vises P-andel og A-andel. |
| **Utvikling** | I dag sammenlignet med året før uttak (standard 66), i samme skala, med en tabell over endringen per kategori. |
| **Tidslinje** | Én sylinder per år fra i dag til 100. Sylindrene bygges opp én og én når fanen åpnes. Trykk på en sylinder for tall. |
| **Utbetalinger** | Én sylinder per år fra uttaksalder til 100 med årlige utbetalinger fra filen, delt i bundet og fri sparing. Den stiplede linjen er lønnen før uttak. |
| **Pensjon** | Utbetalingene i første uttaksår som andel av høyeste lønn de to årene før uttak (dekningsgrad). |
| **Konvertering** | All sparing ved valgt alder regnet om til årlige utbetalinger, vist som kapital (venstre) og årlig utbetaling (høyre). |
| **Arv og kjøp** | Simulering av en arv eller et stort kjøp ved en valgt alder. Effekten vises i alle faner. |

## Filformat

Filen er en liste med ett objekt per alder. Hvert objekt har:

- `alderNaa`: alder (heltall)
- `inngående`: inngående balanse (IB) per kategori, i kroner
- `utbetaling`: utbetalinger det året, i kroner
- `loenn`: lønn det året, i kroner

Felt i `inngående`:
`boligIB`, `friSparingAnnetIB`, `friRenterIB`, `friAksjerIB`, `bundetAksjerIB`, `bundetIkkeGarantertAnnetIB`, `bundetIkkeGarantertTidlJobbPrivIB`, `bundetIkkeGarantertNaaJobbPrivIB`, `bundetRenterIB`, `bundetGarantertAnnetIB`, `bundetGarantertTidlJobbPrivIB`, `bundetNyOffentligTjenestepensjonIB`, `bundetNyOffentligTjenestepensjon2IB`, `bundetGammelOffentligTjenestepensjonIB`, `afpIB`, `bundetSparingFolketrygdIB`, `gjeldIB`

Felt i `utbetaling`:
`friAksjerUtbetaling`, `bundetAksjerUtbetaling`, `friRenterUtbetaling`, `friSparingAnnetUtbetaling`, `bundetIkkeGarantertAnnetUtbetaling`, `bundetIkkeGarantertTidlJobbPrivUtbetaling`, `bundetIkkeGarantertNaaJobbPrivUtbetaling`, `bundetGarantertAnnetUtbetaling`, `bundetGarantertTidlJobbPrivUtbetaling`, `bundetNyOffentligTjenestepensjonUtbetaling`, `bundetNyOffentligTjenestepensjon2Utbetaling`, `bundetGammelOffentligTjenestepensjonUtbetaling`, `afpUtbetaling`, `bundetSparingFolketrygdUtbetaling`

Feltet `utgående` kan være med i filen, men brukes ikke.

Gjeld kan lagres som positivt eller negativt tall; siden bruker tallverdien. Mangler et felt, settes det til 0, og siden viser hvilke felt som manglet. Forekommer en alder flere ganger, brukes den første.

## Slik regnes det

**Grupper**
- *Fri sparing* = fri sparing annet + renter + aksjer.
- *Bundet sparing* = all bundet sparing, inkludert tjenestepensjon, AFP og folketrygd.

**P-andel og A-andel** (Oversikt og Utvikling)
- P-andel: pensjonsbeholdninger delt på finansiell sparing (uten bolig).
- A-andel: aksjeeksponerte beholdninger delt på samme grunnlag.
- Ikke-garanterte pensjonsmidler telles i begge, så P + A kan bli over 100 %.

**Pensjon**
- Utbetalingene i uttaksåret, slik de står i filen, delt på høyeste lønn de to årene før uttak.
- Bolig er ikke med som standard. Huker du av for bolig, tas netto boligverdi i uttaksåret delt på L-verdien med.

**Konvertering**
- Livsvarige poster (fri sparing, offentlig tjenestepensjon, AFP, folketrygd) fordeles likt over L − alder år.
- Bundet privat sparing fordeles over årene til 77, men minst 10 år.
- Ingen avkastning og ingen diskontering. IB for folketrygd og AFP behandles som nåverdi.
- Bolig er ikke med som standard. Huker du av for bolig, fordeles netto boligverdi over L − alder år.
- Dekningsgraden er sum årlig utbetaling delt på høyeste lønn i valgt alder og de to årene før.

**L-verdi**
Hentes fra en tabell per fødselsår (1956–2040). Er fødselsåret utenfor tabellen, brukes 85 i Konvertering, og boligdelen i Pensjon blir 0.

**Arv og kjøp**
- Trykk i diagrammet for å legge inn et beløp ved en alder. Over null er arv, under null er kjøp. Beløp og alder kan justeres i listen.
- Arv legges inn halvt i fri sparing renter og halvt i fri sparing aksjer. Netto formue øker med hele beløpet.
- Kjøp trekkes halvt fra renter og halvt fra aksjer. Er den ene tom, tas resten fra den andre. Er begge tomme, føres resten som gjeld, og siden varsler.
- Et kjøp er forbruk som standard. Du kan velge at det i stedet blir en eiendel i fri sparing (for eksempel bil) eller i bolig.
- Beløpet gjelder fra valgt alder og alle år etter.
- Bryteren «Bruk i alle grafer» slår simuleringen av og på.

## Begrensninger

- **Arv og kjøp regner uten avkastning.** En arv på 3 millioner ved 60 vises som 3 millioner også ved 100, og et kjøp koster bare kjøpesummen, uten tapt avkastning. Effekten blir derfor for liten i begge retninger. Eiendeler taper heller ikke verdi.
- **Pensjon og Konvertering gir ulik dekningsgrad.** Pensjon bruker utbetalingene i filen. Konvertering fordeler beholdningene selv, uten avkastning. Tallene skal ikke sammenlignes direkte.
- **Bolig regnes ulikt i Pensjon og Konvertering** når den er tatt med: delt på L i Pensjon og på L − alder i Konvertering. Ingen av metodene tilsvarer det et seniorlån eller et boligbytte faktisk gir.
- **L-verdien ser ut til å være forventet levealder ved fødsel**, ikke gjenstående levetid ved uttak. Gjenstående levetid ved 67 er høyere enn L − 67, så årlige beløp i Konvertering blir trolig for høye. Kilden til tabellen bør sjekkes.
- **Utbetalinger senere i livet.** Lønnslinjen i Utbetalinger er lønnen før uttak, i kroner det året. Justeres utbetalingene i filen årlig, ser dekningen bedre ut jo eldre du blir, uten at den reelt er bedre. Dekningsgraden i første uttaksår er det beste sammenligningstallet.
- Hendelser under «Arv og kjøp» endrer ikke utbetalingene i Pensjon og Utbetalinger.

Forenklet modell til eget bruk. Ikke finansiell rådgivning.
