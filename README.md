# eolo-media

Repositorio público de Eólo con los videos que se publican en Instagram.

Buffer solo recibe videos por un link público, y el repositorio de trabajo (`eolo-reels`) es privado. El workflow de publicación de `eolo-reels` copia acá el video final de cada reel aprobado (`videos/<slug>.mp4`), Buffer lo baja desde GitHub Pages y lo publica. En `publicados/<slug>.json` queda el registro de cada publicación, para no publicar nunca dos veces el mismo reel.

No editar a mano.
