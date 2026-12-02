# 3D modely

Jednoduché modely domu se sedlovou střechou vytvořené v Blenderu pomocí AI asistentů.
Každý model je k dispozici jako projekt `.blend` a jako export `.stl`.

| Soubor | Autor |
|---|---|
| `dum_sedlova_strecha_copilot.blend` / `.stl` | GitHub Copilot CLI |
| `dum-sedlova-strecha-claude.blend` / `.stl` | Claude |
| `dum-sedlova-strecha-codex.blend` / `.stl` | Codex |

## Jak vznikl model Copilot

Model vytvořil GitHub Copilot CLI přes Blender MCP server skriptem v Pythonu (`bpy`) spuštěným v živém Blenderu.
Zadání: *„Vytvoř mi v Blenderu jednoduchý 3D model domu se sedlovou střechou“*.

1. **Příprava scény** – smazání výchozích objektů (kostka, kamera, světlo).
2. **Stěny** – jeden mesh vytvořený z vrcholů a ploch (`from_pydata`): půdorys 6 × 8 m, výška 3 m, včetně dvou trojúhelníkových štítů pod střechou.
3. **Střecha** – dvě šikmé plochy s hřebenem ve výšce 5 m a přesahem 0,5 m, ztloušťka modifikátorem *Solidify* (0,15 m).
4. **Dveře a okna** – ploché čtyřúhelníky těsně před stěnou: dveře 1 × 2,1 m uprostřed průčelí, dvě okna vpředu a dvě na každé boční straně.
5. **Materiály** – jednoduché barvy (béžová stěna, červenohnědá střecha, hnědé dveře, světle modrá okna, zelená tráva).
6. **Okolí** – plocha země 30 × 30 m, slunce a kamera pro náhled.
7. **Kontrola** – vizuální kontrola v náhledech z více úhlů.
8. **Uložení** – projekt uložen jako `.blend`.
9. **STL export** – exportují se jen objekty domu (bez země, kamery a světla) a s aplikovanými modifikátory.

Skript není součástí repozitáře. Model lze upravit přímo v souboru `.blend`.
