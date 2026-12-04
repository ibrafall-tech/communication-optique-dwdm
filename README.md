# Communication optique — système DWDM 80 Gbit/s

Conception et simulation sous OptiSystem d'un système de transmission DWDM à 8 canaux, avec comparaison des modulations NRZ et RZ, sans puis avec amplification optique.

## Contexte
Projet Communication optique, Master 1 SRT (ESP/UCAD), 2024-2025. Encadrant : Dr Mangone Fall.

## Spécifications
| Paramètre | Valeur |
|---|---|
| Débit total | 80 Gbit/s |
| Canaux | 8 × 10 Gbit/s |
| Espacement | 100 GHz (≈ 0,8 nm) |
| Longueurs d'onde | 1550 à 1557 nm |
| Fibre | monomode (SMF), 50 km |
| Amplification | EDFA (seconde configuration) |
| Compensation de dispersion | aucune |

## Ce qui a été fait
- Rappels théoriques : multiplexage en longueur d'onde dense, architecture d'un système DWDM, paramètres clés, modulations NRZ et RZ.
- Montage OptiSystem : émetteurs, multiplexeur, fibre, démultiplexeur, récepteurs et analyseurs.
- Simulations en NRZ puis en RZ, sans puis avec EDFA.
- Comparaison par le taux d'erreur binaire (BER), le facteur Q, les diagrammes de l'œil et les spectres.

## Résultats
- Sur 50 km sans compensation, **RZ donne de meilleures performances que NRZ**, surtout sur les canaux centraux.
- L'EDFA améliore nettement le signal reçu dans les deux cas, mais l'avantage reste au format RZ.
- NRZ garde l'intérêt de sa compacité spectrale.

## Contenu
- `docs/` : rapport de projet (21 pages).

## Licence
Contenu rédactionnel — tous droits réservés.
