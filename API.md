# API

Le tableau suivant détaille l'API accessible par HTTP.

| Route | Méthode | Description | Implémentation |
|---|---|---|---|
| `api/token` | GET | Récupération d'un jeton d'accès à l'API. | `OxSirene.AzFunc/RequestAPIAccessToken.cs` |
| `location/{ip?}` | GET | Géo-localisation à partir d'une adresse IP. | `OxSirene.AzFunc/GuessIPLocation.cs` |
| `location` | POST | Géo-localisation à partir de coordonnées (adresse ou adresse IP). | `OxSirene.AzFunc/GuessIPLocation.cs` |
| `product/checker` | POST | Récupération d'un script de vérification de la conformité d'une page produit. | `OxSirene.AzFunc/GetEligibilityChecker.cs` |
| `product/scrap` | POST | Extraction des revendeurs d'une page produit. | `OxSirene.AzFunc/ScrapProduct.cs` |
| `seller/scrap/{marketplace}/{seller}` | GET | Extraction des informations d'un revendeur sur une place de marché. | `OxSirene.AzFunc/ScrapSeller.cs` |
| `seller/scrap` | POST | Extraction des informations d'un revendeur sur une place de marché. | `OxSirene.AzFunc/ScrapSeller.cs` |
| `sirene/{siren}` | GET | Récupération d'informations concernant un revendeur. | `OxSirene.AzFunc/QuerySirene.cs` |
| `sirene` | POST | Récupération d'informations concernant un revendeur. | `OxSirene.AzFunc/QuerySirene.cs` |
| `ban/{lon}/{lat}` | GET | Récupération d'une adresse correspondant à des coordonnées géographiques. | `OxSirene.AzFunc/QueryBAN.cs` |
| `ban` | POST | Récupération d'une adresse à partir d'une localisation. | `OxSirene.AzFunc/QueryBAN.cs` |
| `delivery/estimate/{from_lon}/{from_lat}/{to_lon}/{to_lat}` | GET | Calcul de l'estimation de la livraison. | `OxSirene.AzFunc/EstimateDelivery.cs` |
| `delivery/estimate` | POST | Calcul de l'estimation de la livraison. | `OxSirene.AzFunc/EstimateDelivery.cs` |

La définition complète de l'API au format [OpenAPI](https://www.openapis.org/) est consultable [ici](https://github.com/michelcaradec/oxsirene-server/assets/openapi.yaml).
