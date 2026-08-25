1. Le Super-Lecteur : Résumer l'article actuel en 3 pucesCe script ignore les menus du site pour extraire le texte principal et vous en offre une synthèse rapide. Pratique pour les longs articles de blog ou d'actualité.javascript(async () => {
  const texte = document.querySelector('article')?.innerText || document.body.innerText;
  const session = await LanguageModel.create();
  console.log("%c🤖 Gemini Nano analyse la page...", "color: #1a73e8; font-weight: bold;");
  const reponse = await session.prompt(`Résume le texte suivant en 3 puces claires et percutantes : "${texte.substring(0, 4000)}"`);
  console.log("%c📋 Résumé de la page :", "color: #34a853; font-weight: bold;\n", reponse);
  session.destroy();
})();


2. Le Détecteur de mensonges : Extraire et vérifier les arguments d'une pageCe script demande à l'IA d'isoler les affirmations majeures de la page web et de lister les biais logiques potentiels ou les points à vérifier avec un esprit critique.javascript(async () => {
  const texte = document.body.innerText;
  const session = await LanguageModel.create();
  console.log("%c🤖 Analyse critique en cours...", "color: #1a73e8; font-weight: bold;");
  const reponse = await session.prompt(`Analyse le texte suivant. Extrais les 3 affirmations principales et indique pour chacune si elle te semble objective ou s'il y a un biais argumentatif : "${texte.substring(0, 4000)}"`);
  console.log("%c🔍 Analyse critique :", "color: #ea4335; font-weight: bold;\n", reponse);
  session.destroy();
})();


3. L'Assistant Rédaction : Répondre automatiquement à un e-mail ou un commentaireSélectionnez d'abord du texte sur la page (par exemple le message d'un client ou un e-mail sur un webmail), puis lancez ce script. Il rédigera une réponse polie et professionnelle adaptée.javascript(async () => {
  const selection = window.getSelection().toString();
  if (!selection) return console.error("Veuillez d'abord sélectionner le texte auquel vous voulez répondre !");
  
  const session = await LanguageModel.create();
  console.log("%c🤖 Rédaction de la réponse...", "color: #1a73e8; font-weight: bold;");
  const reponse = await session.prompt(`Rédige une réponse professionnelle, polie et constructive au message suivant : "${selection}"`);
  console.log("%c✍️ Proposition de réponse :", "color: #fbbc05; font-weight: bold;\n", reponse);
  session.destroy();
})();


4. Le Traducteur Intelligent : Expliquer des expressions idiomatiquesSélectionnez une phrase dans une langue étrangère que vous ne comprenez pas. Plutôt qu'une traduction mot à mot (façon Google Traduction), Gemini Nano vous explique le sens profond et le contexte de l'expression.javascript(async () => {
  const selection = window.getSelection().toString();
  if (!selection) return console.error("Veuillez sélectionner une phrase ou une expression étrangère !");
  
  const session = await LanguageModel.create();
  const reponse = await session.prompt(`Traduis en français et explique le contexte ou le sens culturel de cette expression : "${selection}"`);
  console.log(`%c🌍 Explication de "${selection}" :`, "color: #1a73e8; font-weight: bold;\n", reponse);
  session.destroy();
})();


5. Le Générateur de Code : Créer un script à partir d'un tableau HTMLSi vous êtes sur une page contenant un tableau de données (prix, liste d'utilisateurs, statistiques), ce script analyse la structure de la page et génère pour vous le code JavaScript précis pour exporter ces données en format JSON propre.javascript(async () => {
  const htmlExemple = document.querySelector('table')?.outerHTML || "Pas de tableau trouvé, analyse du premier bloc de texte.";
  const session = await LanguageModel.create();
  console.log("%c🤖 Génération du script d'extraction...", "color: #1a73e8; font-weight: bold;");
  const reponse = await session.prompt(`En analysant ce code HTML, écris-moi uniquement un script JavaScript moderne (sans explications) permettant d'extraire ses données dans un tableau d'objets JSON : "${htmlExemple.substring(0, 2000)}"`);
  console.log("%c💻 Script d'extraction généré :", "color: #9c27b0; font-weight: bold;\n", reponse);
  session.destroy();
})();