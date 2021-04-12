Connecter sur la BD, rouler le script suivant en paramétrant la date:

`db.users.aggregate([
    {$unwind: "$formations"},
    {$match: {
        "formations.dateConfirme": {$gte: "2020-09-01"}
    }},
    {$project: {nom:1, prenom:1, courriel:1, formations:1, "details.addresse":1}}
]);`

L'exporter en CSV, devrait seulement être envoyé au sécrétariat ou le commissaire à la formation.