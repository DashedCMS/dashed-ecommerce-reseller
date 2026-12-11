# Changelog

## v4.9.0 - 2026-12-11

### Changed
- De catalogus gebruikt prijs, voorraad en zichtbaarheid van de site van het assortiment.

## v4.8.0 - 2026-11-25

### Changed
- Het zoeken naar klanten voor een afnemer gebruikt de scope `customers()` en de catalogus volgt een wijziging van `is_superadmin` in plaats van de oude kolom `role` (vereist dashed-core ^4.124).

## v4.7.0 - 2026-11-16

### Added
- Het taakcentrum (het tabje Bezig) toont nu de nachtelijke afstemming van de catalogus en het klaarzetten van de feeds (één dagregel per afnemer, een handmatige start als eigen taak).

### Fixed
- De migratie `add_feed_delivery_columns_to_reseller_profiles_table` (4 november) stond niet in de lijst van het pakket en draaide daardoor nooit. Draai `php artisan migrate`.

## v4.6.1 - 2026-11-06

### Changed
- Geplande taken starten op een vast eigen tijdstip per site (`ScheduleSpread`), met de oude tijd op een oudere core.

## v4.6.0 - 2026-11-04

### Fixed
- **Een verwijderd product werd bij elke ophaling opnieuw op concept gezet.** `FeedCatalog::removed()` nam elk product dat uit het assortiment viel 30 dagen lang (`retention.removed_items_days`) in elke feed mee, en de Shopify-feed schrijft daar `UPDATE, Status = draft` voor. Matrixify haalt de feed elk uur op, dus een afnemer die zo'n product zelf weer actief zette, zag het een uur later weer op concept staan (lovora, Dytah, 4 november 2026). Nu gaat de melding mee totdat de afnemer een feed heeft opgehaald waar ze in stond: `ResellerProfile` onthoudt wanneer de catalogus is opgebouwd en wanneer de bestanden klaarstonden (`feed_catalog_at`, `feed_written_at`), en bij de volgende generatie schuift `removed_cutoff_at` op naar het opbouwmoment zodra de ophaallog een geslaagde ophaling van na dat moment kent. Geldt voor alle formaten; de bewaartermijn van 30 dagen blijft de buitengrens.

## v4.2.1 - 2026-09-24

### Fixed
- **Feeds kwamen bij een grote catalogus nooit af.** `GenerateResellerFeedsJob` bouwde de catalogus per formaat opnieuw op, vier keer, en liep met de trage kenmerken uit ec-core over zijn timeout van 600 seconden, waarna er geen bestand kwam en elke ophaling een 503 bleef geven. `ResellerFeedWriter::write()` bouwt de catalogus nu één keer en `FeedCatalog::entries()` onthoudt hem. Bij lovora van ruim vijf minuten naar anderhalve minuut (met ec-core v4.139.2).

### Added
- Knop **Feeds vernieuwen** op de afnemer: zet direct een generatie in de wachtrij.

## v4.2.0 - 2026-09-23

### Added
- **Een open JSON- en XML-feed naast de twee importfeeds.** `products.json` en `products.xml` op dezelfde route en met dezelfde sleutel, met dezelfde velden als de CSV's maar zonder de vorm van een platform, voor een afnemer die zijn koppeling zelf bouwt en geen API-sleutel wil beheren. `GenericFeed` bouwt beide uit dezelfde `FeedCatalog`, dus een afnemer die later overstapt op Matrixify krijgt geen andere gegevens. De XML gaat door `XMLWriter`, zodat HTML in een omschrijving het document niet breekt.
- De bestandsnaam per formaat staat nu op één plek (`ResellerProfile::FEED_FILES`); de route laat alleen nog de vorm door en de controller zoekt het formaat bij de naam. De twee bestaande CSV-links zijn ongewijzigd.

### Fixed
- **De knop "Installatiemail sturen" liep in een gateway timeout.** Hij maakte ontbrekende feeds zelf aan, in het verzoek: hetzelfde werk waar de wachtrij-job tien minuten voor krijgt. Nu zet hij er een generatie voor klaar en gaat de mail meteen de deur uit; haalt de afnemer zijn link te vroeg op, dan krijgt hij de 503 met `Retry-After` die de feedroute daar al voor had.

## v4.1.0 - 2026-09-22

### Added
- Feeds voor Shopify (Matrixify) en WooCommerce (WP All Import): per afnemer een versleuteld feedtoken (plus hash om op te zoeken) en twee vooraf gegenereerde CSV-bestanden op `/reseller-feed/{token}/{shopify|woocommerce}.csv`. Prijzen, voorraad en inhoud komen uit dezelfde bron als de API.
- `GenerateResellerFeedsJob` schrijft beide bestanden atomisch, uniek per profiel en vertraagd, na elke synchronisatie die iets veranderde en na `reseller:reconcile`.
- Installatiemail `ResellerSetupMail` met stappen per platform in gewone taal (`SetupInstructions`), als mailsjabloon aanpasbaar, `ContainsSecrets` zodat de body niet in het logboek komt, en opgebouwd in de taal van de site van de afnemer.
- Knoppen "Installatiemail sturen" en "Nieuwe feedsleutel" op de afnemerpagina, plus een sectie met de feedlinks, wanneer ze bijgewerkt en opgehaald zijn, en dezelfde stappen als in de mail.
- Publieke documentatiepagina `/reseller-api/docs`; de afnemersdocumentatie verhuisde naar `resources/docs/reseller-api.md` zodat klantprojecten hem meekrijgen.

### Fixed
- `ContextScope` zette `dashed-core.dashed_site_id` bij het herstellen op `null` in plaats van de sleutel weg te laten, waardoor `Sites::getActive()` na één afnemersjob de rest van het leven van een queue-worker niets meer teruggaf.

### Security
- De feedroute genereert nooit in het verzoek zelf: een fout daar zou de URL met het rauwe token naar de foutrapportage sturen. Ontbreekt het bestand, dan volgt een 503 met `Retry-After` en gaat het genereren naar de wachtrij (en op een `sync`-wachtrij helemaal niet).
- Het token staat nooit in het logboek (`/reseller-feed/***/...`), in het activiteitenlog of in een queue-payload; de CSV draagt `Cache-Control: private, no-store`; `/reseller-feed/` staat in robots.txt; onbekend, uitgezet en onbekend formaat geven alle drie een 404.
- Feedbestanden worden verwijderd zodra het afnemersprofiel verdwijnt.

### Vereist na uitrol
- `php artisan migrate` (feedtoken op bestaande afnemers) en een draaiende queue-worker die dezelfde schijf ziet als de webserver.

## v4.0.0 - 2026-09-21

### Added
- Afnemers-API: assortimenten, afnemersprofielen, sleutels, REST-endpoints, gematerialiseerde catalogus en webhooks bij wijzigingen.
- Vereist `dashed/dashed-core` ^4.71 (sleutelsoorten, verzoeklimieten en webhooktabellen) en `dashed/dashed-ecommerce-core` 4.136.0 of nieuwer (de PriceGroup-events), en conflicteert met `dashed/dashed-mobile-api` < 4.14.0 (oudere versies laten een afnemerssleutel bij de mobiele zoekfunctie).
- De ec-core-ondergrens staat onder `conflict` en niet onder `require`: in de monorepo komt ec-core als `dev-master` uit een path-repository zonder branch-alias, en daar matcht geen `^4.136` op.
- Vereist na uitrol: `php artisan migrate` en de scheduler (`reseller:reconcile` om 03:00).
