# zones

Robi `impl/zone_data.impl.sowa` z bazy stref IANA. Uruchom go, gdy na https://www.iana.org/time-zones jest nowe wydanie.

1. Pobierz stamtąd `tzdb-WYDANIE.tar.lz` albo oba archiwa, `tzdata` i `tzcode`, i rozpakuj je razem do osobnego katalogu.
2. W tym katalogu zrób pliki stref:

   ```sh
   make zic tzdata.zi
   ./zic -b slim -d KATALOG_BIBLIOTEKI/tools/zones/tzdb tzdata.zi
   cp tzdata.zi KATALOG_BIBLIOTEKI/tools/zones/tzdb/
   ```

3. W `tools/zones` uruchom `sowa run`, a potem w katalogu biblioteki `sowa test`.
4. Popraw numer wydania w README biblioteki.
