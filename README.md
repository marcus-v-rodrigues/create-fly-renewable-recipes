# Create Fly: Renewable Recipes

Mod Fabric **somente de dados** (sem código Java) que adiciona receitas balanceadas e renováveis de automação para o **Create Fly**.

## O que o mod faz

Adiciona receitas no namespace `renewable_recipes` (`data/renewable_recipes/recipe/`) para tornar renováveis e automatizáveis recursos úteis no jogo utilizando as máquinas do Create Fly (`compacting`, `mixing`, `crushing`, `milling`, `filling`) e fornalha potente (`blasting`).

## Requisitos

- **Minecraft**: `26.4.1` (`~26.4.1`)
- **Fabric Loader**: `>=0.20.1`
- **Fabric API**: `0.170.1+26.4.1` (ou compatível com `26.4.1`) — necessária para carregar os dados (`data/`) de mods Fabric somente-recursos
- **Java**: `>=25`
- **Create Fly**: `modid: create`, versão `>=6.0.9-` (ex.: `6.0.9-3`)

> **Nota sobre compatibilidade**: até o momento, ainda não há release oficial do Create Fly para Minecraft `26.4.1` publicada no Modrinth ou no CurseForge (as releases oficiais mais recentes miram `26.3`). Durante o desenvolvimento, o mod é testado contra o build local da branch `port/26.4.1` do repositório `Create-Fly`.

## Instalação

1. Instale o **Fabric Loader** (`>=0.20.1`) para Minecraft `26.4.1` (cliente e/ou servidor).
2. Coloque os jars da **Fabric API** e do **Create Fly** compatíveis na pasta `mods/`.
3. Coloque o jar deste mod (`create-fly-renewable-recipes-26.4.1-<versão>.jar`) na pasta `mods/`.
4. Inicie o jogo ou servidor.

Por ser um mod de receitas com `"environment": "*"`, ele funciona tanto em **singleplayer** quanto em **servidor dedicado**.

## Como compilar localmente

Requisitos: JDK 25.

```bash
./gradlew build
```

O arquivo `.jar` compilado será gerado em `build/libs/`.

## Licença

Distribuído sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
