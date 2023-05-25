For å fikse opp i failed events med retries kan du gjøre følgende:

1. Koble deg til prod-databasen og kjør spørringen under:

```sql
select arena_table, arena_id, retries, processing_status, message
from arena_events
where processing_status = 'Failed';
```

2. Sorter på retries og velg de som har retries >= 10
3. Kopier arena_id og åpne opp [Maam i prod](https://mulighetsrommet-arena-adapter-manager.intern.nav.no/)
4. Lim inn arena_id i feltet `Arena id` under Replay Event (se skjermbilde under) og gjenspill eventet. 
5. Forhåpentligvis går gjennomføringen gjennom etter en liten stund.

![image](https://github.com/navikt/mulighetsrommet/assets/9053627/59511ec7-eb15-4b90-a6f7-da6cf0dc87a8)
