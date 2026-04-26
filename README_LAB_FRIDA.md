# LAB — Hooking Android avec Frida : FireStorm Challenge

## Objectif

Nous avons analysé une application Android (FireStorm) contenant une méthode de génération de mot de passe jamais appelée dans le flux normal. L'objectif était de forcer son exécution via Frida pour obtenir le mot de passe Firebase, puis de récupérer le flag depuis la base de données.

**Niveau :** Medium  
**Techniques :** Reverse Android (JADX), hooking Java (Frida), authentification Firebase

---

## Outils utilisés

- `adb` — installation de l'APK
- **JADX** — analyse statique du code Java
- **Frida** — hooking dynamique de méthode
- **Python + pyrebase** — authentification Firebase et récupération du flag

---

## Ce que nous avons fait

### 1. Installation et vérification

Nous avons installé l'APK sur l'émulateur et vérifié que Frida Server était opérationnel :

```bash
adb install FireStorm.apk
frida-ps -U
```

### 2. Analyse statique avec JADX

Nous avons ouvert l'APK dans JADX et analysé le package `com.pwnsec.firestorm`. Dans `MainActivity`, nous avons identifié la méthode `Password()` qui construit un mot de passe en combinant des chaînes statiques (issues de `strings.xml`) et une partie dynamique générée par la fonction native `generateRandomStrings()` dans `libfirestorm.so`.

**Point clé :** cette méthode existe dans le code mais n'est appelée nulle part dans le flux normal de l'application.

Dans `strings.xml`, nous avons également récupéré :
- L'email Firebase : `TK757567@pwnsec.xyz`
- La clé API et l'URL de la base de données Firebase

### 3. Hooking avec Frida

Nous avons écrit un script Frida qui recherche les instances vivantes de `MainActivity` en mémoire et appelle directement `Password()` :

```javascript
Java.perform(function() {
    function getPassword() {
        Java.choose('com.pwnsec.firestorm.MainActivity', {
            onMatch: function(instance) {
                var pass = instance.Password();
                console.log("[+] Mot de passe Firebase : " + pass);
            },
            onComplete: function() {
                console.log("[*] Recherche terminée.");
            }
        });
    }
    setTimeout(getPassword, 3000); // attente du chargement de libfirestorm.so
});
```

Nous avons lancé le script avec :

```bash
frida -U -f com.pwnsec.firestorm -l frida_firestorm.js --no-pause
```

Le mot de passe a été affiché dans la console. Il change à chaque lancement car la partie native est dynamique.

### 4. Authentification Firebase et récupération du flag

Avec le mot de passe obtenu, nous avons écrit un script Python pour nous authentifier sur Firebase et lire la base de données :

```python
import pyrebase

config = {
    "apiKey": "AIzaSyAXsK0qsx4RuLSA9C8IPSWd0eQ67HVHuJY",
    "authDomain": "firestorm-9d3db.firebaseapp.com",
    "databaseURL": "https://firestorm-9d3db-default-rtdb.firebaseio.com",
    "storageBucket": "firestorm-9d3db.appspot.com"
}

firebase = pyrebase.initialize_app(config)
auth = firebase.auth()
user = auth.sign_in_with_email_and_password("TK757567@pwnsec.xyz", "<MOT_DE_PASSE_FRIDA>")

db = firebase.database()
flag_data = db.get(user['idToken'])
print(flag_data.val())
```

```bash
python get_flag.py
```

---

## Résultat

Nous avons récupéré le flag avec succès :

```
PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}
```

---

## Conclusion

Ce challenge nous a permis de comprendre comment une logique sensible peut être présente dans le code Android sans jamais être déclenchée normalement. En combinant l'analyse statique avec JADX pour localiser la méthode cible, et le hooking dynamique avec Frida pour forcer son exécution, nous avons pu extraire un mot de passe généré partiellement par du code natif, puis accéder à la base Firebase pour récupérer le flag.
