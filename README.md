# kraken-notebook-onbuild

Même job que [`kraken-sample-notebook`](https://github.com/efrei-m2-kraken-bill-carel-hatim/kraken-sample-notebook), mais construit
à partir de l'**image de base** Kraken : le `Dockerfile` ne contient qu'une ligne,

```dockerfile
FROM ghcr.io/efrei-m2-kraken-bill-carel-hatim/kraken-notebook
```

Les instructions `ONBUILD` de l'image de base (`kraken/images/notebook/Dockerfile.base`) font le
reste : dépendances, copie du code, nettoyage, utilisateur non-root.

Il démontre l'exigence du sujet (p.6) : « un dépôt de job dont le Dockerfile ne contient que
`FROM ghcr.io/<groupe>/kraken-<type>` doit se construire et s'exécuter correctement ».
La CI (`kraken / build-push`) vérifie que ce `FROM` correspond au type détecté.

Pas de `kraken.yml` : le job est testé, construit et publié sur GHCR, mais pas planifié
dans Airflow. Pour l'exécuter :

```bash
docker run --rm ghcr.io/efrei-m2-kraken-bill-carel-hatim/kraken-notebook-onbuild:<sha>
```
