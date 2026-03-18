# Projet complet : Voiture suiveuse de ligne avec ESP32

## Objectif
Créer une voiture autonome capable de suivre une ligne au sol (noire sur fond blanc) en utilisant un ESP32.

---

# 1. Principe de fonctionnement

La voiture utilise des capteurs infrarouges (IR) pour détecter la ligne au sol.

## Comment fonctionne un capteurs IR ?

Le capteurs IR émet une lumière infrarouge vers le sol et mesure la quantité réfléchie :

- **Surface blanche** : réfléchit beaucoup de lumière → signal HAUT (1)
- **Surface noire** : absorbe la lumière → signal BAS (0)

## Configuration avec 2 capteurs

Avec 2 capteurs (gauche et droite), on a 4 cas possibles :

| Capteur Gauche | Capteur Droite | Action | Explication |
|---------------|----------------|--------|-------------|
| Blanc (1) | Blanc (1) | Avancer | La ligne est au centre, les deux capteurs voient le blanc |
| Noir (0) | Blanc (1) | Tourner à GAUCHE | Le capteur gauche détecte la ligne (noir), la voiture doit revenir à droite |
| Blanc (1) | Noir (0) | Tourner à DROITE | Le capteur droit détecte la ligne (noir), la voiture doit revenir à gauche |
| Noir (0) | Noir (0) | Stop | Les deux capteurs voient la ligne, la voiture est arrêtée |

## Configuration avec 3 capteurs (recommandé)

Avec 3 capteurs (gauche, centre, droite), la détection est plus précise :

| G | C | D | Action |
|---|---|---|--------|
| 1 | 1 | 1 | Avancer |
| 0 | 1 | 1 | Tourner fort à gauche |
| 1 | 0 | 1 | Avancer (ligne au centre) |
| 1 | 1 | 0 | Tourner fort à droite |
| 0 | 0 | 1 | Tourner fort à gauche |
| 1 | 0 | 0 | Tourner fort à droite |

Le microcontrôleur (ESP32) lit ces signaux et ajuste les moteurs en temps réel.

---

# 2. Matériel nécessaire

## Composants

- ESP32 <img width="80" src="https://joy-it.net/files/files/Produkte/SBC-NodeMCU-ESP32-C/SBC-NodeMCU-ESP32-C_01.png">
- Module L298N (driver moteur) <img width="80" src="https://marocproduits.com/mp_content/uploads/2019/08/1-38.jpg">
- 2 moteurs DC <img width="80" src="https://upload.wikimedia.org/wikipedia/commons/f/f4/DC_Motor.jpg">
- 1 châssis voiture 
- Capteurs IR (2) <img width="80" src="https://marocproduits.com/mp_content/uploads/2019/08/2-60.jpg">
- Batterie Lipo (7.4V ou power bank) <img width="80" src="https://thepihut.com/cdn/shop/products/1200mah-3-7v-lipo-battery-the-pi-hut-105188-39650305376451_1000x.jpg?v=1664378078">
- Fils (jumper) <img width="80" src="https://www.arobose.com/shop/162/kit-de-20-fils-connecteurs-male-femelle-special-arduino.jpg">
- Roues + roue folle

---

# 3. Schéma de connexion

## L298N → ESP32

- IN1 → GPIO 14
- IN2 → GPIO 27
- IN3 → GPIO 26
- IN4 → GPIO 25

## Capteurs IR

- Gauche → GPIO 34
- Droite → GPIO 35

## Alimentation

- Batterie → L298N (12V / GND)
- ESP32 via USB ou régulateur

---

# 4. Logique de contrôle

| Capteur gauche | Capteur droit | Action |
|---------------|--------------|--------|
| Blanc         | Blanc        | Avancer |
| Noir          | Blanc        | Tourner gauche |
| Blanc         | Noir         | Tourner droite |
| Noir          | Noir         | Stop |

---

# 5. Code ESP32 (Arduino IDE)

```cpp
#define IN1 14
#define IN2 27
#define IN3 26
#define IN4 25

#define SENSOR_LEFT 34
#define SENSOR_RIGHT 35

void setup() {
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  pinMode(SENSOR_LEFT, INPUT);
  pinMode(SENSOR_RIGHT, INPUT);

  Serial.begin(115200);
}

void forward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void left() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

void right() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
}

void stopMotors() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}

void loop() {
  int leftSensor = digitalRead(SENSOR_LEFT);
  int rightSensor = digitalRead(SENSOR_RIGHT);

  if (leftSensor == 1 && rightSensor == 1) {
    forward();
  } else if (leftSensor == 0 && rightSensor == 1) {
    left();
  } else if (leftSensor == 1 && rightSensor == 0) {
    right();
  } else {
    stopMotors();
  }
}
```

---

# 6. Protocole de communication temps réel (Web)

## Objectif
Afficher les données de la voiture en temps réel sur une page web.

## Protocole recommandé : WebSocket

WebSocket permet une communication bidirectionnelle continue entre l'ESP32 et le navigateur web.

### Pourquoi WebSocket ?
- Connexion persistante (pas besoin de recharger la page)
- Latence faible pour les données temps réel
- bidirectional (envoyer ET recevoir des commandes)

### Données à envoyer (ESP32 → Web)
```json
{
  "capteur_gauche": 1,
  "capteur_droit": 1,
  "action": "avancer",
  "vitesse": 150,
  "batterie": 75
}
```

### Format des commandes (Web → ESP32)
```json
{
  "commande": "stop",
  "vitesse": 200
}
```

### Architecture

```
[Capteurs IR] → [ESP32] → [WebSocket Server] → [Navigateur Web  via flask]
                     ↑                              ↓
               [Commandes] ←──────────────────── [Interface UI]
```

### Bibliothèque recommandée
- **WebServer.h** (inclus avec ESP32) - pour le serveur web
- **WebSockets.h** - pour la communication WebSocket

---

# 7. Fonctionnement global

1. Les capteurs lisent la surface
2. ESP32 traite les données
3. L298N pilote les moteurs
4. La voiture ajuste sa direction

---

# 8. Améliorations possibles


- Ajouter PID (contrôle avancé)
- Ajouter Bluetooth (contrôle mobile)
- Ajouter vitesse PWM

---

# 9. Fonctionnalités supplémentaires (si le temps le permet)

## Programmation par blocs (Blockly)

Intégrer une interface de programmation visuelle pour permettre aux débutants de programmer la voiture sans écrire de code.

### Outil recommandé : Google Blockly

- Interface drag-and-drop
- Génère du code Arduino automatiquement
- Accessible aux débutants

### Blocs à implémenter :

| Catégorie | Blocs disponibles |
|-----------|-------------------|
| Moteurs | Avancer, Reculer, Tourner gauche, Tourner droite, Stop |
| Capteurs | Lire capteur gauche, Lire capteur droit, Est sur ligne |
| Logique | Si...alors, Si...alors...sinon, Comparaisons |
| Boucles | Répéter X fois, Tant que |
| Variables | Définir variable, Modifier variable |

### Architecture Blockly

```
[Interface Blockly] → [Générateur code] → [ESP32]
                           ↓
                    [Code Arduino]
```

