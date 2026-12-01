---
name:             traducir
description:      Instruccion para traducir textos de idiomas a otros idiomas.
---

#Como traducir un texto de un idioma a otro

Las traducciones las vas a realizar con **Amazon Translate**. 
NO TRADUZCAS DE MEMORIA!

##Comando que debes ejecutar:

1. Guardar en mensaje que quieres traducir eb ek fichero:  `/tmp/mensaje.txt`
2. Identifica claramente el idioma de destino, por su codigo.
   Ejemplo: `es` para español, `en` para inglés, `fr` para francés, `de` para alemán, etc.
   Este idioma es el que usuará el comando de del paso siguiente.
3. Ejecuta el siguiente comando para traducir el texto:

```bash
aws translate translate-text --region eu-west-1 --source-language-code auto --target-language-code DESTINO --text file:////tmp/mensaje.txt --query '[SourceLanguageCode,TranslatedText]' --output text
```
## Salida del comando de traducción

Ese comando te informará de 2 cosas:
- El codigo ISO del idioma de en el texto de origenal.
- El tecto traducido al idioma de destio especificado.

## Caso que se produzca un error al realizar la traducción

Si el comando te devuelve un error:
- NO TRADUZCAS POR TU CUENTA
- Usa el texto original tal como está en `/tmp/mensaje.txt`
- Guarda en tu memoria que hemos tenido un error al intentar traducir el mensaje, para luego generar un informe.
