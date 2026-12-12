# Koch Iskola – felhőmentés

A weboldal közös, online tesztadattárat használ a Supabase projekten keresztül.

## Működés

- A tanári és vezetői felületen rögzített tesztadatok automatikusan mentődnek a közös adattárba.
- Az adatok ugyanazzal a weboldallal másik eszközön is betöltődnek.
- A böngészők 15 másodpercenként ellenőrzik, érkezett-e új adat.
- A helyi mentés továbbra is működik, a felhőszinkron ezt egészíti ki.

## Szinkronizált adatok

- órarend és órarend-verzió
- tananyagok és helyettesítések
- jelenléti adatok és hiányzáskérelmek
- házi feladatok és feljegyzések
- bemutató jegyek és jegytörlési kérelmek
- tanóranapló

## Adatbázis

- Supabase-tábla: `public.demo_app_state`
- A tábla Row Level Security (RLS) védelme aktív.
- A publikus teszt-hozzáférés olvasást, létrehozást, módosítást és törlést engedélyez. Ez kizárólag bemutató/tesztadatokhoz való; valódi tanulói vagy személyes adatot nem szabad ide feltölteni.

## Fontos

A böngészőben csak a Supabase publikus (publishable) kulcsa szerepel. Titkos vagy service-role kulcs nem kerülhet a kliensoldali kódba.

A felhőszinkron a `index.html` fájlban található. A dokumentum a beállításokat és a működést írja le.
