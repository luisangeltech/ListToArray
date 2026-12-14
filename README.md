# Extractor de listas Intelisis

Extrae listas y campos de configuración de componentes Intelisis.

## Requisitos

- Node.js 18 o posterior.
- npm.

## Instalación y uso

```bash
git clone https://github.com/luisangeltech/ListToArray.git
cd ListToArray
npm install
npm start
```

También puedes ejecutar el comando con su nombre descriptivo:

`npm run extraer:listas`

Los archivos de entrada se encuentran en `src/AnalizadorDependencias/Testing/`. Los resultados se escriben en `src/ExtractorListasIntelisis/output/`; las entradas no se sobrescriben.

## Pruebas

```bash
npm test
```

Las pruebas usan archivos temporales y verifican que los ejemplos de entrada permanezcan intactos.

## Historia

Este repositorio conserva la historia original de **ListToArray** y ahora incluye una versión ejecutable autónoma. Esta herramienta también forma parte de la [colección HerramientasIntelisis](https://github.com/luisangeltech/HerramientasIntelisis/tree/master/ExtractorListasIntelisis).
