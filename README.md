-- ==========================================

-- LAB 5 – Rapport mensuel d'emprunts (2025)

-- ==========================================



WITH emprunts\_2025 AS (

&nbsp;   SELECT

&nbsp;       YEAR(date\_debut) AS annee,

&nbsp;       MONTH(date\_debut) AS mois,

&nbsp;       ouvrage\_id,

&nbsp;       abonne\_id

&nbsp;   FROM emprunt

&nbsp;   WHERE YEAR(date\_debut) = 2025

),



stats\_mensuelles AS (

&nbsp;   SELECT

&nbsp;       annee,

&nbsp;       mois,

&nbsp;       COUNT(\*) AS total\_emprunts,

&nbsp;       COUNT(DISTINCT abonne\_id) AS abonnes\_actifs,

&nbsp;       ROUND(

&nbsp;           COUNT(\*) / NULLIF(COUNT(DISTINCT abonne\_id), 0), 2

&nbsp;       ) AS moyenne\_par\_abonne

&nbsp;   FROM emprunts\_2025

&nbsp;   GROUP BY annee, mois

),



top\_ouvrages AS (

&nbsp;   SELECT

&nbsp;       annee,

&nbsp;       mois,

&nbsp;       ouvrage\_id,

&nbsp;       COUNT(\*) AS nb\_emprunts,

&nbsp;       ROW\_NUMBER() OVER (

&nbsp;           PARTITION BY annee, mois

&nbsp;           ORDER BY COUNT(\*) DESC

&nbsp;       ) AS rang

&nbsp;   FROM emprunts\_2025

&nbsp;   GROUP BY annee, mois, ouvrage\_id

)



SELECT

&nbsp;   s.annee,

&nbsp;   s.mois,

&nbsp;   s.total\_emprunts,

&nbsp;   s.abonnes\_actifs,

&nbsp;   s.moyenne\_par\_abonne,

&nbsp;   GROUP\_CONCAT(o.titre ORDER BY t.rang SEPARATOR ', ') AS top\_3\_ouvrages

FROM stats\_mensuelles s

LEFT JOIN top\_ouvrages t

&nbsp;   ON t.annee = s.annee

&nbsp;  AND t.mois = s.mois

&nbsp;  AND t.rang <= 3

LEFT JOIN ouvrage o ON o.id = t.ouvrage\_id

GROUP BY s.annee, s.mois;



