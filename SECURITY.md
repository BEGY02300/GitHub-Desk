# Politique de sécurité

## Versions couvertes

GitHub Desk est distribué sous forme de versions ponctuelles. Seule la
dernière version publiée dans les [releases](https://github.com/BEGY02300/GitHub-Desk/releases)
reçoit des correctifs de sécurité. Les versions antérieures ne sont pas
maintenues : mettez à jour avant de signaler un problème.

## Signaler une vulnérabilité

**N'ouvrez pas d'issue publique** pour une vulnérabilité : une issue est
visible immédiatement par tout le monde et peut exposer les utilisateurs avant
qu'un correctif soit disponible.

Utilisez le signalement privé de GitHub :

1. Ouvrez l'onglet [Security](https://github.com/BEGY02300/GitHub-Desk/security)
   du dépôt.
2. Cliquez sur **Report a vulnerability**.
3. Décrivez le problème dans le formulaire privé.

Le rapport reste visible uniquement par vous et le mainteneur. Aucune adresse
e-mail de sécurité n'est publiée pour l'instant ; ce formulaire est le canal
officiel.

## Ce qu'un bon rapport contient

- La version de GitHub Desk concernée et le système d'exploitation.
- Les étapes pour reproduire le problème, avec le résultat attendu et obtenu.
- L'impact estimé (lecture de données, exécution de code, fuite de jeton...).
- Une preuve de concept minimale ou un extrait de journal, si possible.
- Une suggestion de correction, si vous en avez une.

## Ce qu'il ne faut jamais joindre

- Un jeton GitHub, un mot de passe ou une clé API réelle.
- Des données personnelles ou des captures montrant un compte réel.
- Le contenu de `%LOCALAPPDATA%\GitHubDesk` ou de votre configuration `gh`.

Remplacez les valeurs sensibles par des exemples factices.

## Bonnes pratiques

- Les identifiants GitHub sont gérés par GitHub CLI et ne sont pas stockés
  dans le cache de l'application.
- Ne connectez que des serveurs MCP externes en lesquels vous avez confiance :
  ils démarrent volontairement et peuvent recevoir les données que vous leur
  envoyez.
- Vérifiez les sommes SHA-256 des archives téléchargées quand elles sont
  publiées avec la release.

## Périmètre

Sont concernés : le code de l'application, le serveur MCP intégré, les
scripts de build et de publication, ainsi que le site de présentation.
Les problèmes liés à GitHub CLI, à GitHub lui-même ou aux dépendances
tierces doivent être signalés à leurs mainteneurs respectifs, mais vous
pouvez aussi nous en informer si GitHub Desk les aggrave.

## Historique

Les avis de sécurité publiés sont visibles dans l'onglet
[Security advisories](https://github.com/BEGY02300/GitHub-Desk/security/advisories)
du dépôt.
