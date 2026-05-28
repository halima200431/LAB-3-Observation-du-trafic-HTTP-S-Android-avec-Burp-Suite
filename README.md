# Rapport de lab — Observation du trafic Android avec Burp Suite

## 1. Vue d’ensemble

Ce lab consiste à mettre en place un proxy d’observation entre un **Android Emulator** et une cible autorisée afin d’analyser le trafic HTTP généré par le navigateur Android.

L’outil utilisé est **Burp Suite Community**. Le proxy permet d’observer les requêtes envoyées par l’émulateur, leurs méthodes, leurs URL, leurs en-têtes, leurs paramètres et éventuellement leurs cookies.

L’objectif du lab n’est pas de modifier ou d’attaquer les requêtes, mais de comprendre le rôle d’un proxy dans une analyse de trafic mobile et de produire une trace d’audit propre.

---

## 2. Objectifs pédagogiques

À la fin de ce lab, les objectifs suivants ont été validés :

- vérifier que le navigateur Android envoie son trafic via Burp Suite ;
- identifier les éléments essentiels d’une requête HTTP ;
- distinguer le mode passif `HTTP history` du mode actif `Intercept` ;
- comprendre la différence entre HTTP et HTTPS ;
- comprendre le rôle d’un certificat CA dans un environnement de laboratoire ;
- produire une preuve d’audit simple avec contexte, captures et analyse.

---

## 3. Règles de sécurité appliquées

Le lab a été réalisé dans un environnement contrôlé.

Règles respectées :

- trafic intercepté uniquement pour une cible autorisée ;
- aucune utilisation de compte personnel ;
- aucune donnée sensible saisie dans le navigateur ;
- interception utilisée uniquement à des fins pédagogiques ;
- proxy désactivé après la séance ;
- certificat CA de laboratoire à retirer si installé.

---

## 4. Environnement de test

| Élément | Valeur |
|---|---|
| Machine hôte | Windows |
| Outil proxy | Burp Suite Community |
| Équipement mobile | Android Emulator |
| Navigateur utilisé | Chrome Android |
| Cible de test HTTP | `http://neverssl.com` |
| Proxy Burp | `127.0.0.1:8080` |
| Adresse utilisée par l’émulateur | `10.0.2.2:8080` |
| Mode d’interception initial | `Intercept is off` |

---

## 5. Étape 1 — Préparation de Burp Suite

Burp Suite a été lancé avec un projet temporaire de laboratoire.  
L’onglet `Proxy` a été utilisé pour observer le trafic réseau.

L’interception a été laissée désactivée au début afin d’éviter de bloquer la navigation.

État attendu :

```text
Proxy > Intercept > Intercept is off
```

Cette configuration permet d’observer les requêtes dans `HTTP history` sans interrompre le trafic.

---

## 6. Étape 2 — Vérification du Proxy Listener

Dans Burp Suite, le listener proxy est activé sur l’interface locale et le port `8080`.

Configuration observée :

```text
Interface : 127.0.0.1:8080
Running   : activé
Certificate : Per-host
TLS Protocols : Default
Support HTTP/2 : activé
```

Capture :
<img width="980" height="414" alt="Capture d&#39;écran 2026-05-28 214602" src="https://github.com/user-attachments/assets/70cc9522-8be7-4251-ba56-5e6ca239f2ca" />


Analyse :

Le listener actif sur `127.0.0.1:8080` permet à Burp de recevoir les requêtes HTTP envoyées par un client configuré pour utiliser ce proxy.  
Dans le cas de l’Android Emulator, l’adresse spéciale `10.0.2.2` est utilisée côté Android pour joindre la machine hôte.

---

## 7. Étape 3 — Configuration du proxy Android Emulator

Le proxy a été configuré côté Android Emulator avec les paramètres suivants :

```text
Proxy hostname : 10.0.2.2
Proxy port     : 8080
```

La configuration peut être réalisée depuis les paramètres Wi-Fi Android ou avec ADB.

Commande utilisée avec ADB :

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" shell settings put global http_proxy 10.0.2.2:8080
```

Commande de vérification :

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" shell settings get global http_proxy
```

Résultat attendu :

```text
10.0.2.2:8080
```

Analyse :

Sans cette configuration, le navigateur Android envoie son trafic directement vers Internet et Burp ne peut pas l’observer.  
Avec cette configuration, le trafic du navigateur passe d’abord par Burp Suite.

---

## 8. Étape 4 — Validation de la capture HTTP

Après configuration du proxy, le navigateur Android a été utilisé pour visiter une cible HTTP autorisée :

```text
http://neverssl.com
```

Dans Burp Suite, les requêtes apparaissent dans :

```text
Proxy > HTTP history
```

Capture :
<img width="1916" height="345" alt="Capture d&#39;écran 2026-05-28 215447" src="https://github.com/user-attachments/assets/c141e034-b29e-4f7e-a462-c9432cc02f85" />


Requête principale observée :

```text
Host        : http://neverssl.com
Method      : GET
URL         : /
Status code : 200
MIME type   : HTML
Listener    : 8080
```
<img width="763" height="431" alt="Capture d&#39;écran 2026-05-28 215607" src="https://github.com/user-attachments/assets/6ce3588b-d5ba-48ba-a791-bb3994d8fd0a" />

Analyse :

La présence d’une requête `GET` vers `http://neverssl.com/` avec un code de réponse `200` confirme que le trafic du navigateur Android passe correctement par Burp Suite.

Le port `8080` visible dans la colonne du listener confirme que la requête a bien été capturée par le proxy configuré.

---

## 9. Étape 5 — Lecture d’une requête HTTP comme un analyste

Une requête a été sélectionnée dans l’historique HTTP afin d’observer son contenu.

Éléments importants à identifier :

- méthode HTTP ;
- hôte ;
- chemin ;
- headers ;
- paramètres de requête ;
- cookies éventuels ;
- code de réponse.

Exemple de requête HTTP observée :

```http
GET / HTTP/1.1
Host: neverssl.com
User-Agent: Mozilla/5.0 ...
Accept: text/html,...
Connection: keep-alive
```

Analyse :

La méthode `GET` indique que le navigateur demande une ressource au serveur.  
L’en-tête `Host` indique le domaine contacté.  
L’en-tête `User-Agent` donne des informations sur le navigateur et l’environnement Android.  
Les en-têtes `Accept` indiquent les types de contenus acceptés par le client.

---

## 10. Étape 6 — Interception contrôlée

L’interception a ensuite été activée temporairement dans Burp Suite.

État utilisé :

```text
Proxy > Intercept > Intercept is on
```

Après rafraîchissement de la page dans le navigateur Android, une requête HTTP a été bloquée par Burp avant d’être envoyée au serveur.

Capture :
<img width="1912" height="793" alt="Capture d&#39;écran 2026-05-28 215725" src="https://github.com/user-attachments/assets/fed92140-49ce-4c12-b167-b112580b031e" />


Requête interceptée :

```http
GET /online HTTP/1.1
Host: sublimeuniquelushplan.neverssl.com
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/145.0.0.0 Mobile Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Referer: http://neverssl.com/
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
```

Analyse :

Cette étape montre que Burp peut fonctionner en deux modes :

| Mode | Description |
|---|---|
| HTTP history | Observation passive des requêtes |
| Intercept | Blocage temporaire d’une requête avant son envoi |

Dans ce lab, l’interception a été utilisée uniquement pour comprendre le principe du proxy comme point de passage.  
Aucune modification de requête n’a été réalisée.

Après observation, la requête a été envoyée avec le bouton `Forward`, puis l’interception a été désactivée.

État final :

```text
Proxy > Intercept > Intercept is off
```

---

## 11. Étape 7 — Analyse des headers observés

Les en-têtes observés dans la requête interceptée donnent plusieurs informations utiles.

| Header | Rôle |
|---|---|
| `Host` | Domaine ciblé par la requête |
| `User-Agent` | Informations sur le navigateur et l’environnement Android |
| `Accept` | Types de contenus acceptés par le navigateur |
| `Referer` | Page précédente ayant déclenché la requête |
| `Accept-Encoding` | Méthodes de compression acceptées |
| `Accept-Language` | Langue préférée du navigateur |
| `Connection` | Gestion de la connexion HTTP |

Observation importante :

Le header `User-Agent` indique que la requête provient d’un navigateur mobile Android :

```text
Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 ... Mobile Safari/537.36
```

Cela permet à un analyste d’identifier le type de client qui génère le trafic.

---

## 12. Étape 8 — HTTPS et certificat CA

Le lab aborde ensuite le principe du HTTPS.

Contrairement à HTTP, HTTPS chiffre les échanges avec TLS.  
Par défaut, Burp ne peut pas lire correctement le contenu HTTPS si le navigateur Android ne fait pas confiance au certificat présenté par Burp.

Pour observer du HTTPS dans un environnement de laboratoire, il faut installer le certificat CA de Burp dans l’émulateur Android.

Chemin observé dans Android :

```text
Settings > Security & privacy
```

Capture :

<img width="464" height="798" alt="Capture d&#39;écran 2026-05-28 221056" src="https://github.com/user-attachments/assets/1e7735f6-8cf2-44ca-9c03-6e3cb8e39bc3" />


Chemin à suivre ensuite :

```text
Security & privacy > More security & privacy > Encryption & credentials > Install a certificate > CA certificate
```

Types de certificats généralement proposés :

```text
CA certificate
VPN & app user certificate
Wi-Fi certificate
```

Analyse :

Un certificat CA de laboratoire permet à l’émulateur de faire confiance au proxy Burp pour les tests HTTPS.  
Cela réduit temporairement la sécurité de l’environnement, car Burp devient capable d’observer les échanges HTTPS de test.

Ce certificat doit donc être :

- installé uniquement sur l’émulateur de labo ;
- utilisé uniquement avec des cibles autorisées ;
- supprimé après la séance ;
- jamais installé sur un téléphone personnel.

---

## 13. Différence entre HTTP et HTTPS

| Critère | HTTP | HTTPS |
|---|---|---|
| Chiffrement | Non | Oui |
| Lisibilité dans Burp | Directement visible | Requiert un certificat CA de labo |
| Sécurité | Faible | Plus élevée |
| Risque si données sensibles | Très élevé | Réduit si correctement configuré |
| Exemple utilisé | `http://neverssl.com` | Sites HTTPS de test uniquement |

Observation :

Dans ce lab, HTTP a permis de valider facilement la chaîne de capture.  
HTTPS nécessite une étape supplémentaire liée à la confiance du certificat CA.

---

## 14. Résultats obtenus

Les résultats suivants ont été validés :

- Burp Suite écoute correctement sur `127.0.0.1:8080` ;
- l’Android Emulator utilise le proxy `10.0.2.2:8080` ;
- le navigateur Android envoie bien ses requêtes via Burp ;
- une requête HTTP vers `neverssl.com` apparaît dans `HTTP history` ;
- une requête HTTP peut être interceptée temporairement ;
- les headers HTTP sont visibles et analysables ;
- le rôle du certificat CA pour HTTPS est compris.

---

## 15. Risques observés

Les observations réalisées permettent d’identifier plusieurs risques généraux.

### 15.1 Paramètres visibles en HTTP

En HTTP, les URL, paramètres et headers sont visibles par un proxy placé sur le chemin réseau.

Risque :

- exposition d’identifiants ;
- exposition de tokens ;
- exposition de paramètres applicatifs ;
- fuite d’informations sur l’environnement client.

### 15.2 Headers révélateurs

Le header `User-Agent` peut révéler :

- le type de système ;
- la version Android ;
- le navigateur utilisé ;
- le contexte mobile.

### 15.3 Cookies et sessions

Si des cookies sont transmis en HTTP, ils peuvent être observés par un proxy.

Risque :

- vol de session ;
- usurpation d’identité ;
- accès non autorisé à une application.

Dans ce lab, aucune donnée sensible ni compte réel n’a été utilisé.

---

## 16. Recommandations défensives

Les recommandations suivantes sont proposées :

- utiliser HTTPS pour toutes les communications sensibles ;
- éviter de transmettre des secrets dans l’URL ;
- ne pas envoyer de tokens dans les paramètres GET ;
- protéger les cookies avec les attributs `Secure`, `HttpOnly` et `SameSite` ;
- minimiser les données envoyées par l’application mobile ;
- journaliser uniquement les informations nécessaires ;
- retirer les certificats de laboratoire après les tests ;
- séparer clairement l’environnement de test et l’environnement personnel.

---

## 17. Nettoyage de fin de lab

À la fin de la séance, le proxy Android doit être supprimé.

Commande ADB :

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" shell settings put global http_proxy :0
```

Vérification :

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" shell settings get global http_proxy
```

Résultat attendu :

```text
:0
```

Si un certificat CA Burp a été installé, il doit être supprimé depuis Android :

```text
Settings > Security & privacy > More security & privacy > Encryption & credentials > Trusted credentials > User
```

Puis supprimer le certificat nommé par exemple :

```text
Burp CA Lab
```

---

## 18. Checkpoints de validation

| Checkpoint | État |
|---|---|
| Burp capture au moins une requête dans HTTP history | Validé |
| Proxy listener actif et documenté | Validé |
| Proxy Android configuré en mode manuel | Validé |
| Trafic HTTP visible dans Burp | Validé |
| Requête analysée dans Raw/Pretty | Validé |
| Interception utilisée brièvement | Validé |
| Interception désactivée après observation | Validé |
| Principe du certificat CA expliqué | Validé |
| Nettoyage prévu | Validé |

---

## 19. Conclusion

Ce lab a permis de mettre en place un proxy d’observation entre un Android Emulator et une cible HTTP autorisée.  
Burp Suite a correctement capturé le trafic du navigateur Android grâce à la configuration du proxy `10.0.2.2:8080`.

L’analyse de l’historique HTTP a permis d’identifier les informations essentielles d’une requête : méthode, hôte, URL, headers et code de réponse.  
L’interception contrôlée a montré que Burp peut aussi agir comme point de passage actif, en bloquant temporairement une requête avant son envoi.

Enfin, l’étude du HTTPS a permis de comprendre le rôle du certificat CA dans un environnement de laboratoire.  
L’utilisation d’un certificat CA doit rester temporaire, documentée et limitée à un émulateur ou un environnement autorisé.
