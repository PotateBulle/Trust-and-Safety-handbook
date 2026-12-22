[Accueil](../README.md) · [Sommaire](README.md) · [Situations](../00_Methodologie_Generale/SITUATIONS.md)

# Vérifier l’intégrité d’une copie

**MEMO-040** · Méthode · Analyse forensique · 1.1.0 · 22 décembre 2026

Une empreinte SHA-256 est calculée sur une suite d’octets.

**Cas limite** · Une copie d’un journal fictif porte la même empreinte que la référence conservée à la réception. Conclure à la concordance des octets avec la référence fiable. La date déclarée dans le journal doit encore être recoupée. Si les deux empreintes proviennent du même tiers, préciser cette dépendance.

## Consulter également

- [CRS-040 · Vérifier l’intégrité d’une copie](../07_Digital_Forensics/CRS-040.md)
- [SCN-080 · L’empreinte du journal concorde](../13_Cas_fictifs_resolus/SCN-080.md)
