#  Contournement de l'SSL Pinning sur Android

Ce laboratoire détaille les méthodes pour intercepter et déchiffrer le trafic HTTPS d'une application Android en neutralisant les mécanismes de sécurité "SSL Pinning". Nous utilisons Frida pour injecter des scripts de bypass (Java et natif) et Burp Suite pour analyser le flux de données.

## 1. Préparation de l'environnement de test

La première étape consiste à établir une connexion avec l'appareil Android et à déployer le serveur de communication Frida.

*   **Initialisation de Frida :** Nous vérifions la connectivité via ADB et lançons le `frida-server` sur l'appareil avec les privilèges root.
*   **Commandes exécutées :**
    ```bash
    adb shell
    su
    setenforce 1
    /data/local/tmp/frida-server -l 0.0.0.0
    ```
![Démarrage du frida-server](./lab15/1.png)

## 2. Configuration de l'interception du trafic (Burp Suite)

Pour capturer les requêtes, nous configurons un proxy sur le PC hôte capable d'écouter sur toutes les interfaces réseau.

*   **Réglage du Proxy :** Burp Suite est configuré pour écouter sur le port `8080` sur toutes les interfaces (`*`), permettant ainsi à l'appareil Android de s'y connecter.
*   **Installation du certificat :** Le certificat de l'autorité de certification (CA) de Burp/Mitmproxy est importé dans le magasin de certificats "Utilisateur" du téléphone.

| Configuration du Listener | Importation du certificat CA |
| :---: | :---: |
| ![Proxy Burp Suite](./lab15/2.png) | ![Certificats de confiance](file:///c:/Users/pc/OneDrive/Desktop/lab15/5.png) |
| ![Détails du Binding](./lab15/4.png) | |

## 3. Paramétrage réseau de l'appareil Android

Le trafic de l'appareil doit être redirigé vers l'adresse IP du PC exécutant le proxy. Selon l'environnement (émulateur ou réel), l'adresse IP cible varie (ex: `192.168.100.60` ou `10.0.2.2`).

| Configuration WiFi (Réel) | Configuration WiFi (Émulateur) |
| :---: | :---: |
| ![Proxy 192.168.100.60](./lab15/3.png) | ![Proxy 10.0.2.2](./lab15/13.png) |

## 4. Implémentation du Bypass SSL Pinning

### 4.1 Script de contournement universel (Java)
Nous utilisons un script Frida polyvalent pour neutraliser plusieurs bibliothèques courantes (OkHttp3, TrustManager, WebView, Conscrypt). Ce script force l'application à accepter n'importe quel certificat, même s'il est auto-signé par notre proxy.

![Logique du script universel](./lab15/6.png)

### 4.2 Script de contournement Natif (BoringSSL / OpenSSL)
Pour les applications utilisant des bibliothèques natives plus résistantes, nous appliquons un hook sur les fonctions de bas niveau comme `SSL_get_verify_result` pour forcer un résultat de validation positif (`X509_V_OK`).

```javascript
// sslpin_bypass_native.js
function hook(name, lib){
  const addr = Module.findExportByName(lib || null, name);
  if (!addr) return console.log('[*] no ' + name);
  
  Interceptor.attach(addr, {
    onLeave(rv){
      if (name === 'SSL_get_verify_result'){
        console.log('[+] SSL_get_verify_result -> X509_V_OK (Forcé)');
        rv.replace(ptr(0)); // 0 = X509_V_OK
      }
    }
  });
  console.log('[+] Hooked ' + name);
}

hook('SSL_get_verify_result', 'libssl.so');
hook('SSL_get_verify_result', 'libboringssl.so');
```
![Script de bypass natif](./lab15/12.png)

## 5. Validation et Analyse des résultats

Une fois les scripts injectés, nous utilisons l'application "SSL Pinning Demo" pour tester les différents vecteurs de protection.

*   **État initial :** L'application bloque les requêtes non sécurisées.
*   **Après Bypass :** Toutes les méthodes de Pinning (Config, Context, OkHttp, Volley, Trustkit, Flutter, etc.) sont marquées comme contournées (témoins verts).

| Succès du Bypass (Partie 1) | Succès du Bypass (Partie 2) |
| :---: | :---: |
| ![Checkmarks Part 1](./lab15/8.png) | ![Checkmarks Part 2](./lab15/10.png) |

**Preuve de capture dans Burp Suite :**
Les requêtes HTTPS vers des domaines comme `badssl.com` et `httptoolkit.tech` apparaissent désormais en clair dans l'historique HTTP de Burp, confirmant l'efficacité du déchiffrement.

| Flux déchiffré (1) | Flux déchiffré (2) |
| :---: | :---: |
| ![Historique Burp 1](./lab15/9.png) | ![Historique Burp 2](./lab15/11.png) |

## Conclusion
Le laboratoire démontre qu'une combinaison de hooks Java universels et de hooks natifs permet de briser la chaîne de confiance SSL sur Android, rendant ainsi possible l'audit de sécurité du trafic réseau des applications modernes.
