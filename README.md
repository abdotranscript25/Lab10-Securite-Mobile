# LAB 10 : Guide d'installation de Frida

## 📌 Objectif du lab

Installer et configurer Frida (outil d'instrumentation dynamique) sur Mobexler et sur un émulateur Android, pour pouvoir injecter du code JavaScript dans des applications en cours d'exécution.

---

## 🎯 Ce que nous avons appris

| Concept | Définition |
|---------|-------------|
| **Frida** | Outil d'injection de code dynamique (hooking) |
| **frida-server** | Agent qui tourne sur l'appareil Android |
| **frida-tools** | Ensemble de commandes CLI (frida, frida-ps, etc.) |
| **Hook** | Interception/modification du comportement d'une fonction |
| **Java.perform()** | Fonction pour accéder à l'environnement Java |
| **Interceptor.attach()** | Fonction pour hooker du code natif |

---

## 🛠️ Architecture Frida

| Composant | Rôle | Localisation |
|-----------|------|--------------|
| **FRIDA CLIENT** | • Commandes `frida`, `frida-ps`<br>• Scripts JavaScript<br>• Envoie les instructions | Mobexler (PC) |
| **ADB** | • Pont de communication<br>• Transfère les données | Connexion USB/WiFi |
| **FRIDA-SERVER** | • Agent sur l'appareil<br>• Reçoit les commandes<br>• Injecte les scripts | Émulateur/Téléphone |
| **APPLICATION CIBLE** | • Code modifié en temps réel<br>• Exécute les hooks | Émulateur/Téléphone |

### Flux de communication

| Étape | De | Vers | Support |
|-------|----|----|---------|
| 1 | FRIDA CLIENT (Mobexler) | ADB | Envoi des scripts |
| 2 | ADB | FRIDA-SERVER (émulateur) | Transmission |
| 3 | FRIDA-SERVER | APPLICATION CIBLE | Injection |


### Rôle de chaque composant

| Composant | Fonction |
|-----------|----------|
| **Client** | Envoie les scripts JavaScript à injecter |
| **ADB** | Sert de tunnel de communication |
| **Server** | Reçoit et exécute les scripts dans le processus cible |
| **Application** | Son comportement est modifié par les scripts |


---

## 🔧 Installation du client Frida

```bash
# Installation
python3 -m pip install --user --upgrade frida frida-tools

# Vérification
frida --version
python3 -c "import frida; print(frida.__version__)"
```

## 📱 Installation de frida-server sur l'émulateur

### 1. Vérifier l'architecture

```bash
adb shell getprop ro.product.cpu.abi
```

### 2. Téléchargement et déploiement

```bash
# Télécharger la version correspondante (exemple pour x86)
cd /home/mobexler/Downloads
wget https://github.com/frida/frida/releases/download/16.7.19/frida-server-16.7.19-android-x86.xz

# Décompresser
unxz frida-server-16.7.19-android-x86.xz

# Copier vers l'émulateur
adb push frida-server-16.7.19-android-x86 /data/local/tmp/frida-server

# Rendre exécutable
adb shell chmod 755 /data/local/tmp/frida-server

# Lancer frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0 &"

# Redirection des ports
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043

# Vérifier la connexion
frida-ps -U
```

### 3. Vérification

```bash
frida --version
frida-ps -U
python3 -c "import frida; print(frida.__version__)"
```

## 📝 Scripts Frida créés

### 1. hello.js (test injection Java)

```bash
Java.perform(function () {
  console.log("[+] Frida Java.perform OK");
});
```

### 2. hello_native.js (test injection native)

```bash
console.log("[+] Script chargé");
Interceptor.attach(Module.getExportByName(null, "recv"), {
  onEnter(args) { console.log("[+] recv appelée"); }
});
```
### 3. hook_connect.js (surveillance connexions réseau)

```bash
const connectPtr = Module.getExportByName(null, "connect");
Interceptor.attach(connectPtr, {
  onEnter(args) { console.log("[+] connect appelée"); }
});
```

### 4. hook_prefs.js (surveillance SharedPreferences)

```bash
Java.perform(function () {
  var Impl = Java.use("android.app.SharedPreferencesImpl");
  Impl.getString.overload("java.lang.String", "java.lang.String").implementation = function (key, defValue) {
    var result = this.getString(key, defValue);
    console.log("[SharedPreferences][getString] key=" + key + " => " + result);
    return result;
  };
});
```

## 📊 Commandes Frida essentielles

| Commande | Utilité |
|----------|---------|
| `frida --version` | Vérifier la version du client Frida |
| `frida-ps -U` | Lister les processus Android |
| `frida-ps -Uai` | Lister les applications avec icônes |
| `frida -U -n "nom" -l script.js` | Attacher à un processus existant |
| `frida -U -f "package" -l script.js` | Lancer une application + injecter un script |
| `frida -U -n "nom"` | Mode interactif (console) |

## 🔧 Diagnostic d'erreur (simulation)

### Erreur simulée

Arrêt de `frida-server` sur l'émulateur.

### Symptôme

```bash
frida-ps -U

Résultat :
Failed to get process list: unable to connect to remote frida-server: closed

```

### Diagnostic

```bash

# Vérifier que l'émulateur est connecté
adb devices

# Vérifier si frida-server tourne
adb shell ps | grep frida

# Vérifier les redirections de ports
adb forward --list

```

### Cause identifiée

frida-server n'est pas en cours d'exécution sur l'émulateur.


### Correction

```bash

# Relancer frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0 &"

# Vérifier que la connexion est rétablie
frida-ps -U

```

### Résultat attendu après correction

La liste des processus Android s'affiche normalement.


## 🧹 Nettoyage

```bash

# Arrêter frida-server
adb shell pkill -f frida-server

# Supprimer le binaire
adb shell rm /data/local/tmp/frida-server

```

## 📸 Screenshots

| # | Description |
|---|-------------|
| <img width="892" height="454" alt="Etap1" src="https://github.com/user-attachments/assets/97b24e0e-8197-464c-97ab-be98fb756820" />| Installation du client Frida |
| <img width="883" height="515" alt="Etap3" src="https://github.com/user-attachments/assets/e11b43f7-9fcd-43bd-a4f6-57c120f3962b" />| Téléchargement de frida-server / Déploiement sur l'émulateur|
| <img width="889" height="752" alt="Etap4" src="https://github.com/user-attachments/assets/78219915-e8c3-47b6-b0b5-abb184446201" />| `frida-ps -U` listant les processus |
| <img width="888" height="686" alt="Etap5" src="https://github.com/user-attachments/assets/c1b2dd70-f80d-464d-a3d5-1d25228ba836" />| Test d'injection `hello.js` |
### Hook sur `connect`
 <img width="663" height="346" alt="Etap7" src="https://github.com/user-attachments/assets/79e6a300-43eb-4697-a65c-5c78a87b4158" />
 <img width="1573" height="877" alt="Etap7_2" src="https://github.com/user-attachments/assets/a3ad5bcb-1fad-4dd4-be6c-0ef7fc36d994" /> 

### Hook sur Fichiers

 <img width="1017" height="494" alt="Etap7_4" src="https://github.com/user-attachments/assets/dfbcd40e-01a5-41e4-9492-69049c5e079e" />
 <img width="1011" height="735" alt="Etap7_4_1" src="https://github.com/user-attachments/assets/97e950a2-2868-4c41-a3ff-cda693e5dd60" /> 



## 👤 Auteur

**El Hachimi Abdelhamid**  
Date : 2026-04-22  
Cours : Sécurité des applications mobiles

