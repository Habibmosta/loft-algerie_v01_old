# Guide pour Cloner l'Environnement

Ce guide explique comment cloner votre environnement de production vers un environnement de test ou de développement en utilisant le script `intelligent-clone.ts`.

## Prérequis

1.  **Installer les dépendances :** Assurez-vous que toutes les dépendances du projet sont installées.
    ```bash
    npm install
    ```

2.  **Configurer les fichiers d'environnement :** Le script de clonage a besoin de fichiers `.env` pour chaque environnement (`prod`, `test`, `dev`). Vous devrez créer les fichiers suivants s'ils n'existent pas :
    *   `.env.production`
    *   `.env.test`
    *   `.env.development`

    Chaque fichier doit contenir les clés Supabase pour l'environnement correspondant, comme ceci :

    ```
    NEXT_PUBLIC_SUPABASE_URL=VOTRE_URL_SUPABASE
    SUPABASE_SERVICE_ROLE_KEY=VOTRE_CLE_SERVICE_ROLE_SUPABASE
    ```

    **NOTE :** Le script utilise `.env.development` pour l'environnement `dev`.

## Comment Cloner

Le script `intelligent-clone.ts` prend deux arguments : l'environnement **source** et l'environnement **cible**.

*   **Environnements disponibles :** `prod`, `test`, `dev`
*   **Sécurité :** Le script vous empêchera de cloner *vers* l'environnement `prod` pour des raisons de sécurité.

### Exemples de Commandes

*   **Cloner la production vers le test :**
    ```bash
    npm run tsx scripts/intelligent-clone.ts prod test
    ```

*   **Cloner la production vers le développement :**
    ```bash
    npm run tsx scripts/intelligent-clone.ts prod dev
    ```

*   **Cloner le test vers le développement :**
    ```bash
    npm run tsx scripts/intelligent-clone.ts test dev
    ```

## Après le Clonage

Une fois le script terminé, un rapport détaillé sera généré (par exemple, `clone_report_prod_to_test_xxxxxxxx.json`). Ce rapport contient un résumé complet du processus de clonage, y compris les tables qui ont été copiées, le nombre d'enregistrements et les adaptations de schéma qui ont été effectuées.

Consultez ce rapport pour vous assurer que tout s'est déroulé comme prévu.

---

Ceci conclut le guide de clonage. En suivant ces étapes, vous pourrez reproduire votre environnement de manière fiable et sécurisée.