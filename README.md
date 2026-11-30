# To Tomorrow’s Life - Prototip RPG per Torns (TFG)

![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-5.8-blue?logo=unrealengine)
![Versió](https://img.shields.io/badge/Versió-v0.1.0--alpha-brightgreen)
![Estat](https://img.shields.io/badge/Estat-Alpha_Jugable_(PAC_3)-yellow)
![Llicència](https://img.shields.io/badge/Llicència-Tots_els_drets_reservats-red)

Aquest repositori conté el codi font (*Blueprints*) i els actius d'integració d'Unreal Engine 5 per al projecte **"To Tomorrow’s Life"**. Aquest desenvolupament és el prototip jugable (*vertical slice*) presentat com a Treball Final de Grau (TFG) del Grau en Tècniques d'Interacció Digital i Multimèdia a la Universitat Oberta de Catalunya (UOC).

---

## Descripció del Projecte

*To Tomorrow's Life* és un videojoc de rol per torns en 3D que combina mecàniques clàssiques de mestratge d'armes amb un flux tàctic contemporani. El projecte prioritza la solidesa del *core gameplay loop*, el desacoblament de dades i l'optimització mitjançant un renderitzat no fotorealista (NPR) sense dependència de *Lumen*.

**Característiques implementades a la versió *alpha* (`v0.1.0-alpha`):**
- **Combat ATB (Active Time Battle):** Gestió de torns per velocitat, càlcul d'iniciatives, resolució d'accions, rotació entre 3 arquetips amb temps de reutilització (*cooldowns*) i barra reactiva de *Revenge*.
- **Bucle de Torre de 10 pisos (*Roguelike*):** Inici amb en Kael al Pis 1, escalat progressiu d'enemics per pis i fase de recompenses amb reclutament d'aliats (Lyra, Vane, Soren) mitjançant cartes aleatòries i sistema de *rerolls*.
- **Gestió Externa de Dades (SQLite):** Estadístiques, arquetips, formacions, armes (incloent-hi l'escalat de combat desarmat *Brawler*), enemics i textos de localització gestionats externament via SQLite i DBeaver.
- **Interfície Modular (UMG) i Persistència:** Menú principal, *party cards*, HUD de combat i selector de cartes amb baixa dependència de PNG, juntament amb un sistema de desament/càrrega en **3 ranures independents** (`SaveGame`).
- **Espacialitat Clàssica i Estètica NPR:** Escenes gestionades amb càmera fixa (`Camera Actor`) i material mestre de *cel-shading* amb *rim light*.

---

## Instruccions per al Tutor / Avaluador (UOC)

D'acord amb els requeriments del TFG, tota l'avaluació es pot realitzar directament des d'aquest repositori.

### 1. Descarregar i Jugar (Versió *Alpha* Executable)
Per provar la versió jugable de la PAC 3 sense necessitat d'obrir el motor gràfic:
1. Dirigiu-vos a la pestanya **[Releases](../../releases)** a la dreta d'aquest repositori i seleccioneu **`TTL 1st Release v0.1.0-alpha`**.
2. Descarregueu i descomprimiu el fitxer `.rar` adjunt a la secció *Assets*.
3. Executeu l'arxiu `Kiara_Patch.exe` situat a l'arrel de la carpeta descomprimida.

> **Nota de seguretat (Windows SmartScreen):** En tractar-se d'un executable acadèmic sense signatura digital comercial, Windows pot mostrar un avís preventiu. Feu clic a **Més informació** → **Executa de totes maneres**.

### 2. Obrir el projecte a Unreal Engine 5
Si desitgeu inspeccionar la lògica dels *Blueprints*, les estructures de dades, les interfícies UMG o els *shaders*:
1. Assegureu-vos de tenir instal·lat **Unreal Engine 5** (versió recomanada: 5.x).
2. Cloneu o descarregueu aquest repositori al vostre ordinador.
3. Obriu l'arxiu `.uproject` fent-hi doble clic. El projecte s'hauria d'obrir directament, ja que està desenvolupat íntegrament en *Blueprints* i no requereix compilació prèvia a Visual Studio.

---

## Estat actual (*Alpha* - PAC 3)

Aquesta versió prioritza la validació funcional completa del bucle de combat, la UI i la persistència de dades. Els entorns es presenten en format *greybox* i els personatges utilitzen el maniquí base d'Unreal Engine 5 com a *placeholder* funcional. El modelatge definitiu, les animacions finals i el disseny sonor (Logic Pro) corresponen a la fase de tancament (PAC 4).

---

## Arquitectura del Repositori i Control de Versions

Per garantir el rendiment i seguir les bones pràctiques de la indústria, l'arquitectura del projecte es divideix en dos entorns:

- **Repositori de Codi (GitHub / Gitea Local al TrueNAS):** Conté l'estructura d'Unreal Engine, *Blueprints*, interfícies UMG, *shaders* implementats i la base de dades SQLite. Disposa d'un fitxer `.gitignore` específic d'UE5 per evitar la sincronització de carpetes temporals i derivades (`/Saved`, `/Intermediate`, `/DerivedDataCache`, `/Binaries`).
- **Repositori d'Art (Extern al TrueNAS):** Els fitxers font i binaris pesats de disseny (`.blend` de Blender, riggings de Maya `.mb`, projectes de Substance Painter, àudios de Logic Pro) s'allotgen de forma separada en un servidor NAS local. Únicament s'importen a aquest repositori les exportacions finals optimitzades (`.FBX`, `.USD`, `.WAV`).

---

## Stack Tecnològic

- **Motor Gràfic:** Unreal Engine 5 (Lògica 100% *Blueprints*, UI modular en UMG).
- **Gestió de Base de Dades:** SQLite / DBeaver.
- **Art 3D i Animació:** Blender (Modelatge NPR), Autodesk Maya i Mocopi Pro.
- **Art 2D i Textures:** Adobe Photoshop, Procreate i Substance 3D Painter.
- **Disseny Sonor:** Logic Pro.

---

## Drets d'Autor i Llicència

**© 2026 Ethan Martí Sotelo. Tots els drets reservats.**

Queda prohibida la reproducció, distribució, comunicació pública o transformació total o parcial d'aquesta obra i dels actius que la componen (codi font, disseny 3D, música i contingut audiovisual) per qualsevol mitjà o procediment, inclòs el tractament informàtic, sense l'autorització expressa i escrita de l'autor o fora dels límits permesos per la Llei de Propietat Intel·lectual.

*Nota per a l'avaluació (UOC): L'equip docent de la universitat té autorització expressa per a l'accés, descàrrega, execució i avaluació d'aquest repositori als únics efectes de qualificació acadèmica.*
