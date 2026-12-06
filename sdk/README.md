# sdk/

Konfiguracija Active test SDK-a, koju telefon čita pre svakog testa. Ova adresa je rezervna; glavna je kontrolni server na Hetzneru.

Adresa za aplikaciju:
`https://raw.githubusercontent.com/gradsignal/gradsignal-data/main/sdk/active-test-config.json`

Menja se samo `active-test-config.json`, i uz svaku promenu se podiže `config_version`. GitHub može nekoliko minuta da služi staru verziju.
Kad SDK izađe van Lab-a, ovde stoji samo potpisan fajl (`payload` + `signature`); nepotpisan SDK ne prihvata.
