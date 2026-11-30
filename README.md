Examen Bases de données NoSQL (MongoDB)

Projet réalisé dans le cadre du module Bases de données NoSQL (MongoDB) de la formation Data Engineer (DataScientest).

L'objectif est d'interroger une collection de livres sur la programmation et la data science, à l'aide de pymongo, du MQL et du framework d'agrégation de MongoDB.

Contraintes de l'évaluation
Chaque question doit être réalisée en une seule requête pymongo.
Les boucles Python sont autorisées uniquement pour afficher le résultat, jamais pour le calculer.
La base de données est sample, la collection est books.


Livrables

Un dossier exam_mongodb_MASSALLA contenant deux fichiers :
exam.py	Les requêtes, chacune précédée de la question correspondante
res.txt	Les réponses obtenues en exécutant exam.py



Mise en place de l'environnement
Se connecter à la machine virtuelle par SSH.
Télécharger le jeu de données books.json dans un dossier sample_training.
Lancer un conteneur Docker MongoDB avec un utilisateur authentifié sur la base admin.
Importer la collection books dans la base sample avec mongoimport.



Partie 1 : Connexion à la base
Question	Énoncé
(a)	Se connecter à MongoDB via pymongo en ajoutant l'authentification à MongoClient
(b)	Afficher la liste des bases de données disponibles
(c)	Afficher la liste des collections de la base
(d)	Afficher un document de la collection (avec pprint)
(e)	Afficher le nombre de documents de la collection


Partie 2 : Exploration de la base

Attributs utilisés : pageCount, status, shortDescription, longDescription, categories, publishedDate, authors.


(a)	Nombre de livres de plus de 400 pages, puis de plus de 400 pages et publiés (status = PUBLISH)	count_documents

(b)	Nombre de livres contenant le mot-clé Android dans leur description (brève ou longue)	$or, $regex

(c)	Regrouper tous les documents en un seul et créer deux sets de catégories selon l'index 0 et l'index 1	$group, $addToSet, $arrayElemAt

(d)	Nombre de livres dont la description longue mentionne Python, Java, C++ ou Scala	expressions régulières, $or

(e)	Nombre maximal, minimal et moyen de pages par catégorie	$unwind, $group, $max, $min, $avg

(f)	Extraire année, mois et jour de publishedDate, filtrer les livres publiés après 2009 et afficher les 20 premiers (en tolérant l'absence de date)	$project, $year, $month, $dayOfMonth, $limit

(g)	Créer les attributs author_1, author_2, ..., author_n à partir de la liste des auteurs, afficher les 20 premiers par ordre chronologique et observer le comportement de $arrayElemAt	$project, $arrayElemAt, $sort

(h)	Créer une colonne « premier auteur », compter les livres par premier auteur et afficher les 10 plus prolifiques	$group, $sort, $limit

(i) (optionnel)	Distribution du nombre d'auteurs par livre	$size, $group, $sum

(j) (optionnel)	Occurrence de chaque auteur selon son index dans authors, sans les auteurs vides, par ordre décroissant, limité à 20	$unwind, $project, $group, $sort

