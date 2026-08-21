# Gesprek opnemen

Conversatieopname legt een discussie met meerdere mensen vast, transcribeert spraak en wijst bijdragen toe aan gedetecteerde sprekers. De functie maakt gebruik van afzonderlijke sprekerherkenningsmodellen naast het normale transcriptiemodel.

## Bereid de functie voor

1. Open **Instellingen → Gesprek opnemen**.
2. Selecteer een model voor luidsprekerherkenning.
3. Gebruik **Modellen beheren** om de vereiste bestanden te downloaden.
4. Keer terug naar het tabblad Gesprek opnemen en schakel de opname in.

De beschikbare modelfamilies hebben verschillende licentie- en kwaliteitskenmerken:

- **Standaard** maakt gebruik van Pyannote Segmentation 3.0 met CAM++-insluitingen. Het is compact en maakt gebruik van tolerante MIT/Apache 2.0-licenties die geschikt zijn voor commercieel gebruik.
- **Hoge kwaliteit** maakt gebruik van Reverb Diarization met NVIDIA TitaNet-Large-inbedding voor een sterkere luidsprekerscheiding. De modellicentie staat alleen niet-commercieel gebruik toe.

Controleer de modellicentie voordat u deze kiest voor professionele of commerciële opnames.

## Tijdens een gesprek

- **Pauze in seconden voor een nieuw gedeelte** bepaalt wanneer een pauze een nieuw gespreksgedeelte start.
- **Verwachte sprekers** kunnen op Automatisch blijven staan ​​of indien nodig op een bekend nummer worden ingesteld.
- Live en voltooide secties tonen hun huidige status.
- Gedetecteerde luidsprekers krijgen algemene namen, zoals Luidspreker 1, totdat u ze een andere naam geeft.
- U kunt secties hernoemen, sprekers hernoemen en een passage opnieuw toewijzen aan een andere spreker.

Algemene snelkoppelingen voor dicteren en spraakopdrachten zijn uitgeschakeld terwijl de gespreksopname actief is.

## Gevoeligheidsinstellingen

**De gevoeligheid van de luidsprekerscheiding** verandert hoe gemakkelijk gelijksoortige stemmen worden gesplitst:

- Een lagere gevoeligheid heeft de neiging soortgelijke stemmen samen te voegen.
- Een hogere gevoeligheid onderscheidt soortgelijke stemmen agressiever, maar kan extra luidsprekers creëren.

**Spraakdetectiegevoeligheid** regelt de volumedrempel voor het behandelen van een gedetecteerd blok als spraak. Hogere waarden wijzen klikken en achtergrondgeluiden sterker af; lagere waarden detecteren zachtere spraak.

## Werken met het resultaat

- Kopieer een individuele bijdrage.
- Verwijder een passage of een hele sectie.
- Open het volledige gesprek en voeg eventueel tijdstempels toe.
- Wis de volledige gespreksgeschiedenis wanneer u deze niet langer nodig heeft.

## Optionele feitencontrole

Schakel feitencontrole in om het geconfigureerde lokale kunstmatige intelligentie (AI) Enhancement-model controleerbare claims te laten identificeren en deze te vergelijken met Wikipedia-bewijsmateriaal. Uitspraken kunnen accuraat, gedeeltelijk accuraat, onnauwkeurig of niet-verifieerbaar zijn en een betrouwbaarheidswaarde en bronlinks bevatten.

Privacygrens: de gesprekstekst wordt verwerkt door de geconfigureerde AI-runtime. Bij een inbouwmodel blijft dit lokaal. Alleen korte encyclopedische zoektermen (niet het gesprek zelf) worden naar Wikipedia gestuurd. Voor het controleren van feiten moet AI Enhancement worden geconfigureerd.

Sprekerherkenning is probabilistisch. Behandel sprekersopdrachten en factcheck-uitspraken als hulp, niet als gezaghebbende documenten.


