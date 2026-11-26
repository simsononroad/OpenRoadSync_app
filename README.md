# OpenRoadSync

Nem hivatalos RoadSync-helyettesítő Androidra Honda motorokhoz: navigáció OsmAnd-dal, zene,
értesítések, hívások, időjárás, 0-100 gyorsulásmérés és saját csempék a motor TFT kijelzőjén, a kormány bal
oldali gombjaival.

## Letöltés

A legújabb verzió az [`updates`](updates) mappában van (`OpenRoadSync-<verzió>.apk`).
Telepítéskor az Android megkérdezi, engedélyezed-e a telepítést ebből a forrásból.

## Frissítés

Az app naponta megnézi az [`updates/latest.json`](updates/latest.json) fájlt. Ha új verzió van,
a főképernyőn megjelenik egy kártya az újdonságokkal (és értesítést is küld); a **Frissítés** gomb
letölti az APK-t, ellenőrzi a méretét, az SHA-256 ellenőrzőösszegét és hogy ugyanazzal a kulccsal
van-e aláírva, majd elindítja a rendszer telepítőjét. A korábbi verziók újdonságai:
Beállítások → Névjegy és frissítés.

Az OpenRoadSync a Hondától független hobbiprojekt.
