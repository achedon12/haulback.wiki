# Building from Source

You need JDK 21.

```bash
git clone https://github.com/achedon12/haulback
cd haulback
./gradlew build
```

The jar ends up in `build/libs/`.

## In-game tests

```bash
./gradlew runClientGameTest
```

This launches a real Minecraft client with the Fabric client game test API, creates a flat world and runs end-to-end scenarios:

- crafting every tool from an empty inventory, then mining stone;
- gathering with stock deduction across two chests;
- building a schematic from chest stock;
- the automatic workshop (smelting glass, crafting planks and stairs, then building);
- the iron pickaxe chain (iron ore, coal, smelting, crafting) to mine diamond;
- fighting a zombie and a skeleton at night.

Screenshots are saved to `build/run/clientGameTest/screenshots/`.

## Running with Baritone in dev

`./gradlew runClient` loads Baritone from `libs/`. Baritone ships a nested `nether-pathfinder` jar; extract it once for the dev environment:

```bash
unzip -j libs/baritone-api-fabric-1.17.0.jar META-INF/jars/nether-pathfinder-1.6.jar -d libs
```
