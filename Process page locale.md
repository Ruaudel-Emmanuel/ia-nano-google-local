L'API d'IA locale de Chrome exige de tourner dans un environnement sécurisé.
Si vous double-cliquez simplement sur le fichier .html depuis votre explorateur de fichiers, l'adresse commencera par file:/// et Chrome bloquera l'IA.Pour que cela fonctionne, vous devez le servir via un serveur local.

Voici la méthode la plus rapide :Ouvrez votre terminal (ou invite de commande) dans le dossier où se trouve votre fichier chat-local.html.Lancez un micro-serveur avec Python en tapant :bashpython -m http.server 8000

Utilisez le code avec précaution.Ouvrez votre navigateur Chrome et allez à l'adresse : http://localhost:8000/chat-local.html