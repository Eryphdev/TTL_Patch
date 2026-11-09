# \# To Tomorrow’s Life - Prototip RPG per Torns (TFG)

# 

# !\[Unreal Engine](https://img.shields.io/badge/Unreal\_Engine-5.x-blue?logo=unrealengine)

# !\[Estat](https://img.shields.io/badge/Estat-En\_Desenvolupament\_(PAC\_2)-orange)

# !\[Llicència](https://img.shields.io/badge/Llicència-Tots\_els\_drets\_reservats-red)

# 

# Aquest repositori conté el codi font (Blueprints) i els actius d'integració d'Unreal Engine 5 per al projecte \*\*"To Tomorrow’s Life"\*\*. Aquest desenvolupament és el prototip jugable (\*vertical slice\*) presentat com a Treball Final de Grau (TFG) del Grau en Tècniques d'Interacció Digital i Multimèdia a la Universitat Oberta de Catalunya (UOC).

# 

# \## 📝 Descripció del Projecte

# 

# "To Tomorrow's Life" és un videojoc de rol per torns en 3D que combina una narrativa ambiental continguda amb un sistema de combat tàctic contemporani. El projecte se centra en el \*core gameplay loop\* i l'optimització mitjançant un renderitzat no fotorealista (NPR).

# 

# \*\*Característiques principals:\*\*

# \* \*\*Combat ATB (Active Time Battle):\*\* Línia temporal visible i rotació en temps real entre 3 arquetips de combat.

# \* \*\*Gestió Externa de Dades (SQL):\*\* Estadístiques, arquetips i equipament gestionats externament via SQLite i DBeaver.

# \* \*\*Espacialitat Clàssica:\*\* Hub urbà navegat a través d'enquadraments de càmera fixa per optimitzar el modelatge 3D i millorar la composició (Cull d'entorns).

# \* \*\*Estètica NPR:\*\* \*Shaders\* personalitzats i cel-shading estil anime.

# 

# \---

# 

# \## 🚀 Instruccions per al Tutor / Avaluador (UOC)

# 

# D'acord amb els requeriments del TFG, tota l'avaluació es pot realitzar des d'aquest repositori.

# 

# \### 1. Descarregar i Jugar (Versió Executable / Release)

# Per provar la demo jugable sense necessitat d'obrir el motor gràfic, dirigiu-vos a la pestanya \*\*\[Releases](../../releases)\*\* a la dreta d'aquest repositori. 

# Allí hi trobareu el fitxer ZIP amb l'executable (`.exe`) corresponent a cada lliurament (PAC). 

# \* Només cal descomprimir el fitxer i executar l'arxiu `ToTomorrowsLife.exe`.

# 

# \### 2. Obrir el projecte a Unreal Engine 5

# Si desitgeu inspeccionar la lògica dels \*Blueprints\*, les interfícies UMG o els paràmetres dels \*Shaders\*:

# 1\. Assegureu-vos de tenir instal·lat \*\*Unreal Engine 5\*\* (versió recomanada: 5.x).

# 2\. Cloneu o descarregueu aquest repositori al vostre ordinador.

# 3\. Obriu l'arxiu `ToTomorrowsLife.uproject` fent-hi doble clic. El projecte s'hauria d'obrir directament, ja que està desenvolupat íntegrament en Blueprints i no requereix compilació prèvia a Visual Studio.

# 

# \---

# 

# \## 📂 Arquitectura del Repositori i Control de Versions

# 

# Aquest repositori a GitHub actua com a centre de codi (Engine i Blueprints). Per garantir el rendiment i complir amb les bones pràctiques de la indústria, l'arquitectura del projecte es divideix de la següent manera:

# 

# \* \*\*Repositori de Codi (GitHub / Gitea Local):\*\* Conté l'estructura d'Unreal Engine, Blueprints, UMG (interfícies), shaders implementats i la base de dades SQLite local. Disposa d'un fitxer `.gitignore` específic d'UE5 per evitar la sincronització de carpetes temporals i derivades (`/Saved`, `/Intermediate`, `/DerivedDataCache`, etc.).

# \* \*\*Repositori d'Art (Extern):\*\* Els fitxers font i binaris pesats de disseny (`.blend` de Blender, riggings de Maya `.mb`, projectes de texturat de Substance Painter, àudios de Logic Pro) s'allotgen de forma separada en un servidor NAS local exclusiu de l'estudi. Únicament s'importen a aquest repositori les exportacions finals optimitzades (ex. `.FBX`, `.USD`, `.WAV`).

# 

# \---

# 

# \## 🛠️ Stack Tecnològic

# 

# \* \*\*Motor Gràfic:\*\* Unreal Engine 5 (Lògica 100% Blueprints).

# \* \*\*Gestió de Base de Dades:\*\* DBeaver / SQLite.

# \* \*\*Art 3D i Animació:\*\* Blender (Modelatge NPR), Autodesk Maya i Mocopi Pro (Animació inercial i Retargeting).

# \* \*\*Art 2D i Textures:\*\* Adobe Photoshop, Procreate i Substance 3D Painter.

# \* \*\*Disseny Sonor:\*\* Logic Pro.

# 

# \---

# 

# \## ⚖️ Drets d'Autor i Llicència

# 

# \*\*© 2026 Ethan Martí Sotelo. Tots els drets reservats.\*\*

# 

# Queda prohibida la reproducció, distribució, comunicació pública o transformació total o parcial d'aquesta obra i dels actius que la componen (codi font, disseny 3D, música i contingut audiovisual) per qualsevol mitjà o procediment, inclòs el tractament informàtic, sense l'autorització expressa i escrita de l'autor o fora dels límits permesos per la Llei de Propietat Intel·lectual.

# 

# \*Nota per a l'avaluació (UOC): L'equip docent de la universitat té autorització expressa per a l'accés, descàrrega, execució i avaluació d'aquest repositori als únics efectes de qualificació acadèmica.\*

