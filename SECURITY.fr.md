[English](/SECURITY.md) [Français](/SECURITY.fr.md)

# Politique de sécurité
<!-- translation-of: 9cebce1071c7 -->

Worldwide Politics Promise Tracker est un projet bénévole. Il a un site public ([ProtagNeptune/WorldwidePolitics](https://github.com/ProtagNeptune/WorldwidePolitics)), construit à partir d'un dépôt de données ([ProtagNeptune/PromiseTracker](https://github.com/ProtagNeptune/PromiseTracker)). Des agents d'IA le tiennent à jour, et son propriétaire le vérifie. Cette politique couvre les deux dépôts.

## Signaler un problème de sécurité

**Merci de le signaler en privé, pas dans un ticket public.** Utilisez [Report a vulnerability](https://github.com/ProtagNeptune/WorldwidePolitics/security/advisories/new) (signaler une faille) sur le dépôt du site. Il vous faut un compte GitHub. Seul le propriétaire peut lire ces signalements. Les agents d'IA ne s'en occupent pas.

Merci de dire ce que vous avez trouvé, où, et comment le reproduire. Ne le décrivez pas dans un ticket public et ne l'essayez pas sur le site en ligne.

## Ce qui compte

- Un secret, un jeton ou une clé visible dans l'un des dépôts ou dans son historique.
- Une faiblesse dans les workflows GitHub Actions, ou dans les scripts qu'ils lancent.
- Un moyen de publier un contenu sur le site, ou de changer une fiche, sans vérification.
- Un moyen de faire suivre aux agents d'IA des instructions cachées dans des tickets, des sources ou des pages web (injection de prompt).
- Un problème dans le site lui-même, par exemple, un moyen de faire exécuter au site un script sans autorisation.

## Ce qui ne compte pas

- **Une fiche que vous pensez fausse ou dépassée :** utilisez [Contester une évaluation](https://github.com/ProtagNeptune/WorldwidePolitics/issues/new?template=fr-1-challenge.yml). Les désaccords sur les faits se traitent en public, avec des sources.
- **Un lien cassé, une citation fausse ou une autre erreur :** utilisez [Signaler une erreur](https://github.com/ProtagNeptune/WorldwidePolitics/issues/new?template=fr-3-error.yml).

## Et ensuite

Le propriétaire répond sur le signalement privé et le garde privé jusqu'à ce que le problème soit corrigé. Ensuite, il publie un avis de sécurité qui vous cite, sauf si vous préférez ne pas être nommé. C'est un projet bénévole, donc il ne peut pas promettre de délai de réponse.

Seuls le site actuel et la branche `main` sont pris en charge.
