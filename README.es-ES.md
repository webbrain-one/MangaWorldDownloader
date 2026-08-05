

# MangaWorld Downloader 
Un descargador para mangaworld.mx,
un proyecto con fines educativos que no está afiliado a mangaworld.mx, no me hago responsable del uso ni de las imágenes alojadas en mangaworld.mx

[Traducción al italiano](README_IT.md)
[Traducción al alemán](README_DE.md)

# Características
- Descarga de mangas completos o capítulos individuales
- Descarga multihilo para descargar páginas a máxima velocidad
- Vista previa de descarga

# En caso de captcha de CloudFlare
Para superar el bloqueo, el programa necesita la cookie cf_clearance y el useragent del navegador que usaste para resolver el captcha

- Token: Resuelve el captcha en www.mangaworld.mx y en la Consola de Desarrollador obtén el valor de la cookie cf_clearance
  ![Token](https://i.imgur.com/HYUu0M0.png)

- UserAgent: En www.whatsmyua.info puedes ver tu useragent
  ![Useragent](https://i.imgur.com/nZZfCt1.png)

el programa te pedirá automáticamente estos dos parámetros si los necesita, luego los guardará automáticamente en un archivo JSON para que puedas usarlos
incluso después de que el programa haya sido cerrado.

Manualmente: puedes ingresar los valores manualmente en un archivo llamado `cred.json` con esta estructura en la misma carpeta que el ejecutable

```
{
"useragent" : "useragent value here"
"cf_clearance" : "cf_clearance value here"
}
```
