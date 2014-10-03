# Outils utilisés
* [Symfony](http://symfony.com): framework pour les projets php. Accent mis sur la réutilisabilité, la séparation des taches.



# Symfony
Voir le tour rapide ([Quicktour](http://symfony.com/doc/current/quick_tour/the_big_picture.html)). Quelques infos extraites du Quicktour sont détaillées ici. L'idée de base: séparer les taches. Les appels aux données, les pages HTML, la logique derrière les appels sont gérés séparément. Petit lexique: [lexique Symfony](http://symfony.com/doc/current/glossary.html). Architecture du code: [ici](http://symfony.com/doc/current/quick_tour/the_architecture.html)

### Routing
Utilise des fichiers [YAML](http://www.yaml.org/) pour décrire où se trouvent les fichiers qui concernent une URL donnée. Ça se passe dans `app/config/routing_dev.yml`

### Bundles
Groupe organisé de fichiers (HTML, JS, PHP, CSS, ...) qui constituent un tout (site, blog, plugin, Symfony). Ils sont stockés dans `vendor` s'il s'agit de modules tiers, et dans `src` s'ils contiennent le code de l'application courante. Leur nom fini avec le mot clé `Bundle`. Pour chaque Bundle, une classe Les bundles utilisés sont enregistrés dans `app/AppKernel.php`.

### Template
[TWIG](http://twig.sensiolabs.org/doc/templates.html): gère l'organisation du HTML. Est ensuite compilé pour générer le fichier php classique. Les templates sont dans `src/NomDuProjet/NomDuBundleBundle/Resources/views/NomDuBundle`, et finissent en `.html.twig`.

### Controllers
* Controller: gère le HTTP, avec des objets Request et Response. 
* On crée des classes MyController, qui héritent de Controller, et qui vont gérer, pour une opération souhaitée, la logique correspondante. En particulier, la méthode render(), qui s'occupe de l'évaluation d'un template dans le contexte courant (remplace donc les variables du template par le contenu souhaité). 
* Le controlleur à utiliser pour chaque page est défini dans le fichier de routing. 
* Les controlleurs sont normalement dans `src/NomDuProjet/NomDuBundleBundle/Controller`. 
* Ils implémentent des méthodes "Action". En plus du controle via le fichier de routing, il est possible de controller quelle action est déclenchée en fonction de l'URL grace aux annotations, idem pour les templates à utiliser. Par exemple:
```
/**
 * @Route("/hello/{name}", name="_demo_hello")
 * @Template()
 */
```
* un template 

