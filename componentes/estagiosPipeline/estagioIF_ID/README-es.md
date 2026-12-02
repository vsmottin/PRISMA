[Português](README.md) | Español | [English](README-en.md)

# Registro de Etapa IF/ID

El **estagioIF_ID** es el registro situado entre la etapa de búsqueda de instrucciones (IF - _Instruction Fetch_) y la etapa de decodificación (ID - _Instruction Decode_).

**Función principal:**
Durante un ciclo, recibe la instrucción sin procesar de `memInstrucoes` y su dirección correspondiente (`PC`). En el flanco descendente del _clock_, almacena estos datos y los proporciona a la etapa ID, garantizando que el decodificador evalúe de forma estable la instrucción buscada mientras el `PC` avanza a la siguiente.
