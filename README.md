# 🎮 Quiz Party — Application de Quiz Multijoueur en Temps Réel

Application web interactive permettant à plusieurs joueurs de créer ou rejoindre des salons de quiz privés et de s'affronter en temps réel grâce aux WebSockets.

## ✨ Fonctionnalités
- **Salons multijoueurs instantanés :** Création d'une partie avec génération d'un code d'accès unique et salle d'attente dynamique.
- **Communication bidirectionnelle :** Synchronisation en temps réel des connexions, des joueurs et des événements de partie via **Socket.io**.
- **Interface ludique et responsive :** Design coloré et adaptatif conçu en HTML5 / CSS3 pur (animations CSS, grille de réponses interactive).
- **Persistance des données :** Architecture préparée pour le stockage des questions et scores avec **SQLite3**.

## 🛠️ Stack Technique
- **Backend :** Node.js, Express 5, Socket.io 4
- **Base de données :** SQLite3
- **Frontend :** HTML5, CSS3 (Quicksand Google Fonts), JavaScript Vanilla (client Socket.io)

## 📂 Structure du projet
```text
quiz-realtime/
├── client/
│   ├── index.html      # Structure des écrans (Accueil, Création, Salon)
│   ├── style.css       # Charte graphique et animations
│   └── script.js       # Logique client et événements Socket.io
├── server/
│   └── server.js       # Serveur Express et gestion des WebSockets
├── package.json        # Dépendances et scripts de démarrage
└── README.md