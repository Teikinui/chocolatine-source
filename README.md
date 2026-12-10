# Haha - Projet mirroir

## Point important

Ne jamais mettre de mot de passe ni de credential dans les fichiers.



## Idée du workflow

![](orca-paste-1796899785738-2e783887-9ae4-418b-90a6-b11a9d3e0abd.png)

## Création de base d'un workflow

```yaml
name: Mirroir vers epitech # nommage du workflow
on: # la liste des triggers
  push: # push est un trigger du workflow
jobs: # commencement des jobs
  test-gui: # premier 
    runs-on: ubuntu-latest # OS de la vm de test
    defaults:
      run:
        working-directory: infinite-calc/gui # ou les commande run vont etre exécuté
    steps: # tache a faire
      - name: Récupérer le code # nom de la tache
        uses: actions/checkout@v4 # permet de copier les fichiers
        with:
          fetch-depth: 0 # copie toute l'historique branchs et tags
      - name: verification de la version dispo de node
        run : |
          node --version
          npm --version
      - name: Installer les dépendances
        run: npm ci
      - name: Type-check and build the site into dist/
        run: npm run build
      - name: Run the unit tests
        run: npm test
      - name: Run the unit tests and print the coverage report
        run: npm run coverage
      - name: Check the code quality with ESLint
        run: npm run lint

```