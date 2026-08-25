# Configuration et Utilisation de Gemini Nano dans Google Chrome

Ce guide explique comment activer, installer et interagir avec le modèle d'IA local **Gemini Nano** directement depuis les outils de développement de Google Chrome.

---

## 📋 Prérequis

* **Navigateur :** Google Chrome (version 138 ou supérieure).
* **Espace disque :** Environ 2 à 4 Go libres pour le modèle.
* **Environnement de test :** L'API requiert un contexte sécurisé. Ouvrez un site en `https://` (ex: `https://google.com`) avant d'ouvrir la console.

---

## ⚙️ Étape 1 : Activation des Flags

1. Ouvrez un onglet et accédez à `chrome://flags`.
2. Recherchez et configurez les deux options suivantes :
   * **Enables optimization guide on device model** ➡️ Positionner sur **Enabled BypassPerfRequirement** *(indispensable pour forcer l'activation peu importe les performances détectées du PC)*.
   * **Prompt API for Gemini Nano** ➡️ Positionner sur **Enabled**.
3. Cliquez sur le bouton **Relaunch** en bas à droite pour redémarrer le navigateur.

---

## 📥 Étape 2 : Téléchargement du Modèle

1. Ouvrez un site sécurisé (ex: `https://google.com`).
2. Ouvrez la console de développement (`F12` ou `Clic droit -> Inspecter -> Onglet Console`).
3. Pour initialiser le téléchargement, entrez la commande suivante :
   ```javascript
   const session = await LanguageModel.create();
   ```
4. Dans un nouvel onglet, rendez-vous sur `chrome://components`.
5. Repérez le composant **Optimization Guide On Device Model** et cliquez sur **Vérifier les mises à jour** (*Check for update*).
6. Patientez pendant que le statut affiche *Downloading*. Le processus est terminé lorsque le statut passe à **Mis à jour** (*Up-to-date*).

---

## 🔍 Étape 3 : Vérification du Statut

Pour confirmer que le modèle est opérationnel, tapez ceci dans votre console :
```javascript
await LanguageModel.availability();
```
*Désormais, la console doit vous renvoyer la valeur :* `'available'`.

---

## 🚀 Étape 4 : Exécution et Commandes de base

### Poser une question au modèle (Prompt)
Utilisez le bloc de code suivant pour générer une réponse textuelle en tâche de fond :

```javascript
// 1. Création de la session locale
const session = await LanguageModel.create();

// 2. Envoi de la requête au modèle Gemini Nano
const response = await session.prompt("Donne-moi 3 idées de recettes de cuisine rapides à faire ce soir.");

// 3. Affichage du résultat
console.log(response);
```

### Nettoyage de la mémoire
Une fois vos tests terminés, pensez à libérer la mémoire vive (RAM) allouée au modèle en détruisant la session active :
```javascript
session.destroy();
```
