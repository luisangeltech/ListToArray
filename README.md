# Extractor de listas Intelisis

Extrae listas y campos de configuración de componentes Intelisis.

## Tecnologías relevantes

- **Node.js `>=18`** (CommonJS, `node:fs`, `node:path`) y runner nativo **`node --test`**
- **JavaScript**
- **Ramda `^0.26.1`**
- **iconv-lite `^0.5.2`** y **chardet `^0.8.0`** (detección y decodificación de archivos)
- **Expresiones regulares** para parseo de listas y campos de configuración Intelisis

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
