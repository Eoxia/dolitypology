# DoliTypology for [Dolibarr ERP CRM](https://www.dolibarr.org)

> [!WARNING]
> **Projet abandonné / Deprecated project**
>
> Le module **DoliTypology** est désormais **abandonné** et n'est plus maintenu dans ce dépôt, afin d'être repris et maintenu collectivement par la communauté autour de l'intégration native des schémas dans Dolibarr.
>
> *This repository is **deprecated and no longer maintained**. Its concepts have moved into Dolibarr core and the community-maintained schemas ecosystem below.*

## Où aller maintenant ? / Where to go next

- **Intégration dans le cœur de Dolibarr** : [PR Dolibarr #38736 — `NEW: data model for schemas`](https://github.com/Dolibarr/dolibarr/pull/38736) (fusionnée — introduit le modèle de données `llx_schemas` et `llx_schemas_field` pour importer et appliquer des schémas JSON sur les objets Dolibarr).
- **Communauté & maintenance** : [Dolibarr Partner Community](https://dolibarr-partner-community.org/)
- **Dépôt Git communautaire des schémas** : [github.com/dolibarr-partner-community/schemas](https://github.com/dolibarr-partner-community/schemas)
- **Catalogue de schémas CAP-REL** : [schemas.cap-rel.fr](https://schemas.cap-rel.fr/) (catalogue de modèles JSON prêts à l'emploi / preuve de concept).

---

## Contexte & objectif initial (historique)

Permettre de définir des typologies d'objets standards pour tous les utilisateurs et développeurs de Dolibarr :

- **Produits** :
  - Carte grise pour les véhicules
  - Bien immobilier
  - Etc.
- **Services** :
  - Location
  - Facture
  - Factur-X, Chorus
- **RH** :
  - Accident du travail
  - Etc.

Référence de normalisation : [schema.org](https://schema.org/)

<!--
![Screenshot dolitypology](img/screenshot_dolitypology.png?raw=true "DoliTypology"){imgmd}
-->

Other external modules are available on [Dolistore.com](https://www.dolistore.com).

## Translations

Translations can be completed manually by editing files into directories *langs*.

<!--
This module contains also a sample configuration for Transifex, under the hidden directory [.tx](.tx), so it is possible to manage translation using this service.

For more informations, see the [translator's documentation](https://wiki.dolibarr.org/index.php/Translator_documentation).

There is a [Transifex project](https://transifex.com/projects/p/dolibarr-module-template) for this module.
-->

<!--

## Installation

### From the ZIP file and GUI interface

- If you get the module in a zip file (like when downloading it from the market place [Dolistore](https://www.dolistore.com)), go into
menu ```Home - Setup - Modules - Deploy external module``` and upload the zip file.

Note: If this screen tell you there is no custom directory, check your setup is correct:

- In your Dolibarr installation directory, edit the ```htdocs/conf/conf.php``` file and check that following lines are not commented:

    ```php
    //$dolibarr_main_url_root_alt ...
    //$dolibarr_main_document_root_alt ...
    ```

- Uncomment them if necessary (delete the leading ```//```) and assign a sensible value according to your Dolibarr installation

    For example :

    - UNIX:
        ```php
        $dolibarr_main_url_root_alt = '/custom';
        $dolibarr_main_document_root_alt = '/var/www/Dolibarr/htdocs/custom';
        ```

    - Windows:
        ```php
        $dolibarr_main_url_root_alt = '/custom';
        $dolibarr_main_document_root_alt = 'C:/My Web Sites/Dolibarr/htdocs/custom';
        ```

### From a GIT repository

- Clone the repository in ```$dolibarr_main_document_root_alt/dolitypology```

```sh
cd ....../custom
git clone git@github.com:gitlogin/dolitypology.git dolitypology
```

### <a name="final_steps"></a>Final steps

From your browser:

  - Log into Dolibarr as a super-administrator
  - Go to "Setup" -> "Modules"
  - You should now be able to find and enable the module

-->

## Licenses

### Main code

GPLv3 or (at your option) any later version. See file COPYING for more information.

### Documentation

All texts and readmes are licensed under GFDL.
