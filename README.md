# Análisis Pokémon con la PokeAPI

## Requisitos
- Python 3.8 o superior (https://www.python.org/downloads/)
- Conexión a internet

## Cómo ejecutarlo
Se abre un menú: escribe el número de la pregunta y presiona Enter.
(`python pokemon_analisis.py` muestra todas las respuestas de una vez.)

1. Descomprime el ZIP.
2. **Windows:** doble clic en `ejecutar_windows.bat`.
   **Mac/Linux:** abre una terminal en la carpeta y ejecuta `bash ejecutar_mac_linux.sh`.

Manualmente:

    python -m pip install -r requirements.txt
    python menu.py

Para otro inicial: `python pokemon_analisis.py --inicial squirtle`

La primera ejecución tarda varios minutos. Las siguientes usan la carpeta `cache`.
Para obtener datos nuevos, borra esa carpeta. Los resultados quedan en
`resultados.txt` y `resultados.json`.

## Criterios usados
- Kanto y Johto: especies introducidas en la generación I y II.
- Se usa la forma principal de cada especie (sin megas ni variantes regionales),
  salvo en el peso mínimo y en el dato extra de velocidad.
- La altura de la API está en decímetros y el peso en hectogramos.
- "No legendario" usa el campo `is_legendary`; los singulares (míticos) tienen
  un campo aparte (`is_mythical`).
- "Sin evoluciones": no evoluciona ni proviene de otro Pokémon.
- El hábitat solo está registrado para parte de los Pokémon (primeras generaciones).
- Un peso 0 o nulo se considera dato faltante.
