# Stapsgewijze inleiding tot het webframework [Django]

**De cursus is hier online beschikbaar: [https://stahe.github.io/nl-django-sept-2026/](https://stahe.github.io/nl-django-sept-2026/)**

## Overzicht

Deze cursus is een stapsgewijze handleiding voor het bouwen van een MVC-webapplicatie met het framework **Django 6.1** en de taal **Python 3.13**. De HTML-pagina's worden door de server gegenereerd met **Django-templates** (de taal DTL), zonder JavaScript-framework in de browser. De gegevenstoegang verloopt via de **Django ORM**.

Hij is een bewerking van de cursus [Stapsgewijze inleiding tot het webframework [Symfony](https://stahe.github.io/nl-symfony-sept-2026/)], die zelf is gebaseerd op de cursussen [Laravel](https://stahe.github.io/nl-laravel-sept-2026/), [Flask](https://stahe.github.io/nl-flask-sept-2026/), [Spring MVC](https://stahe.github.io/nl-springmvc-sept-2026/), [ASP.NET Core MVC](https://stahe.github.io/nl-aspnetcoremvc-sept-2026/) en [NestJS](https://stahe.github.io/nl-nestjs-html-sept-2026/). De voorbeelden hebben dezelfde nummers en behandelen dezelfde onderwerpen, zodat u de frameworks voorbeeld voor voorbeeld kunt vergelijken.

## Inhoud

| Hoofdstuk | Onderwerpen | Voorbeelden |
|---|---|---|
| Views, routing, responses | routes (`urls.py`, `path`, `include`), views, responses, redirects, middleware, gedeelde services | 01–06 |
| Het viewmodel | aanvraagparameters, dataklassen, formulieren als validators, decorators, POST-verzoeken en JSON | 07–12 |
| Templates en formulieren | DTL, bovenliggende templates, benoemde fragmenten, context processors, tags en filters, Django-formulieren, Post/Redirect/Get, berichten, CSRF-bescherming | 13–21 |
| Internationalisering | Een applicatie in het Frans en Engels (gettext: `.po`- en `.mo`-bestanden, meervouden) | 22 |
| Gegevensbereiken | aanvraag, sessie, cache, ondertekende cookies | 23 |
| De levenscyclus van een aanvraag | middleware, signalen, foutpagina's | 24 |
| Authenticatie en autorisatie | JWT-token in een cookie, rollen, CAPTCHA, rate limiting | 25–27 |
| Gelaagde architectuur | Web / bedrijfslogica / DAO met de ORM van Django en MySQL, transacties, optimistische vergrendeling | 28 |
| Casus | **RdvMedecins**, een applicatie voor het plannen van medische afspraken, bestand voor bestand toegelicht | - |

De casus `rdvmedecins2-django` beheert drie rollen (beheerder, artsen, patiënten): agenda's, reserveringen, beheer van artsen en cliënten, het aanmaken van accounts met CAPTCHA-beveiliging en een Franse/Engelse interface. Hij gebruikt dezelfde database `dbrdvmedecins2` als de andere versies van de applicatie.

## Vereisten

- Python 3.12 of nieuwer (getest met 3.13), met `pip` en `venv`;
- MySQL 8.4 of nieuwer, of MariaDB 10.11 of nieuwer (Laragon onder Windows);
- Visual Studio Code met de extensies Python, Pylance en Django;
- curl.

De code kunt u downloaden via de website van de cursus. De virtuele omgevingen (de mappen `.venv`) zijn daar niet bijgevoegd: voer `python -m venv .venv` uit, gevolgd door `pip install -r requirements.txt`, om ze aan te maken – één in de map `examples` en één in de map `rdvmedecins2-django`.

## Auteur

De cursus en al zijn code zijn geschreven door **Claude**, de AI van Anthropic en **enige auteur**, in opdracht van Serge Tahé (september 2026).
