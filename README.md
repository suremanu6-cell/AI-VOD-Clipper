# AI VOD Clipper — servidor web

Este proyecto requiere un servidor Docker con espacio para el VOD completo, FFmpeg, conexión y una clave de API de OpenAI con saldo. No es una página ya alojada. El navegador del celular solo necesita la URL HTTPS del servidor. No compartas tu clave API.

## Publicación
1. Sube estos archivos a un repositorio privado de GitHub (sin claves ni archivos .env).
2. Crea un servicio web Docker en un proveedor como Render o Railway desde ese repositorio. Selecciona el Dockerfile de la raíz. Consulta las tarifas y límites del proveedor antes de contratar.
3. Configura variables de entorno en el panel del proveedor: OPENAI_API_KEY (tu clave), APP_PASSWORD (contraseña privada de al menos 12 caracteres). El proveedor suele establecer PORT; si no, usa 3000. No pongas claves en el código.
4. Despliega y abre la URL HTTPS que te dé el proveedor. El navegador pedirá usuario `clipper` y la contraseña APP_PASSWORD.
5. Pega un enlace público de un VOD de Kick, elige duración y pulsa Analizar. Espera la descarga y el análisis; luego previsualiza y descarga los clips.

## Limitaciones
Prototipo para uso privado, un análisis a la vez. Descarga el VOD completo, por lo que puede consumir mucho disco, tiempo, transferencia y dinero. La API transcribe el audio y selecciona momentos a partir del texto, no analiza la imagen. Puede fallar si Kick bloquea la descarga o cambia su formato; yt-dlp puede necesitar actualización. Los resultados y archivos son temporales y se pierden al reiniciar. El servidor no borra automáticamente los archivos: elimina la carpeta work o reinicia el contenedor para liberar espacio. Usa solo VODs que tengas permiso de procesar. No se ha probado con un VOD real ni desplegado. No expongas el servicio sin HTTPS ni sin contraseña. Para uso público se requieren controles adicionales, cuotas y limpieza automática.
