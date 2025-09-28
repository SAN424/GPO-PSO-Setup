
## 🛠️ Prérequis

- Active Directory installé et fonctionnel
- Droits d’administration sur le domaine
- PowerShell (version 5+ recommandée)

## 📜 Étapes principales

1. Configurer la stratégie de mot de passe globale via GPO
2. Créer un utilisateur de test (`test user`)
3. Créer un groupe de sécurité `7Jours`
4. Créer un PSO avec une durée de validité de mot de passe de 7 jours
5. Associer le PSO au groupe `7Jours`
6. Vérifier l’expiration du mot de passe via PowerShell

## 🔍 Vérification

```powershell
Get-ADUserResultantPasswordPolicy -Identity "test user"
