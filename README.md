# 📚 StudyGo

### Focus. Achieve. Unlock. · App de estudio con Flutter

[![StudyGo](https://angeltarcaya.vercel.app/assets/img/projects/studygo.webp)](https://github.com/angeltarcayadev/Study-Go-Focus-Time-Gamificacion)

![Flutter](https://img.shields.io/badge/Flutter-3.22%2B-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.4-0175C2?style=flat-square&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?style=flat-square&logo=firebase&logoColor=white)
[![Stars](https://img.shields.io/github/stars/angeltarcayadev/Study-Go-Focus-Time-Gamificacion?label=estrellas&style=flat-square)](https://github.com/angeltarcayadev/Study-Go-Focus-Time-Gamificacion)
[![Licencia](https://img.shields.io/github/license/angeltarcayadev/Study-Go-Focus-Time-Gamificacion?label=licencia&style=flat-square)](https://github.com/angeltarcayadev/Study-Go-Focus-Time-Gamificacion/blob/main/LICENSE)

Aplicación de productividad para estudiantes: temporizador de foco, **gamificación progresiva**, planificador de exámenes y estadísticas para estudiar con un plan y mantener la motivación.

> ⏱️ Pomodoro, Sprint, Deep Work o modo libre, con rachas y estadísticas que se actualizan solas.

> 🏆 El cubo evoluciona de Cobre a Diamante a medida que estudiás.

## Mirala

[![Portafolio](https://img.shields.io/badge/Ver_en-mi_portafolio-E02D2D?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=101010)](https://angeltarcaya.vercel.app/proyectos/studygo/)
[![Cómo ejecutarla](https://img.shields.io/badge/C%C3%B3mo-ejecutarla-02569B?style=for-the-badge&logo=flutter&logoColor=white&labelColor=101010)](#cómo-ejecutarlo)

<!-- Capturas: subí inicio.png, estadisticas.png y logros.png a la carpeta docs/ y borrá estas dos líneas de comentario para mostrarlas.
## 📸 Capturas

<p align="center">
  <img src="docs/inicio.png" alt="Pantalla de inicio con el temporizador de foco" width="30%">
  <img src="docs/estadisticas.png" alt="Estadísticas y mapa de calor de estudio" width="30%">
  <img src="docs/logros.png" alt="Camino de logros con la evolución del cubo" width="30%">
</p>
-->

## 🚀 Características Principales

### ⏱️ Sistema de Enfoque Inteligente (Focus Time)

- **Modos de Temporizador:**
  - Pomodoro (25 min)
  - Sprint (50 min)
  - Deep Work (90 min)
  - Modo Libre para sesiones personalizadas
- **Bloqueo de Distracciones (simulado):** muestra un aviso para no salir de la sesión; todavía no bloquea otras apps del teléfono.
- **Registro Automático:** Cada sesión completada se sincroniza para actualizar estadísticas, rachas y recompensas.

---

### 🎮 Gamificación — Camino de Logros

- **Evolución del Cubo:** Sistema de progreso visual basado en niveles:
  - Cobre
  - Plata
  - Oro
  - Diamante
- **Progreso Visual:** Línea de tiempo interactiva que muestra los logros alcanzados y el camino hacia el siguiente nivel.

---

### 📅 Planificador de Exámenes e IA

- **Gestión de Evaluaciones:** Registro de exámenes por materia, fecha y nivel de dificultad.
- **Planes de Estudio:** Generación de planes básicos de preparación.
- **Cube IA (Premium):** Planificación inteligente y adaptativa con detección de temas débiles y optimización del tiempo de estudio.

---

### 📊 Análisis y Estadísticas Avanzadas

- **Gráfico de Contribución:** Mapa de calor de productividad diaria estilo GitHub.
- **Métricas Detalladas:**
  - Tiempo total de estudio
  - Rachas diarias
  - Desglose de horas por materia

---

### 🏆 Perfil y Funciones Sociales

- **Epic Study Card:** Tarjeta holográfica 3D interactiva que muestra estadísticas, nivel y progreso del usuario.
- **Clasificación Global:** Leaderboard que compara rendimiento según rachas y tiempo total de estudio.

---

### 🧘 Bienestar y Relajación

- **Ejercicios de Respiración:** Sesiones guiadas con animaciones fluidas para reducir el estrés y mejorar la concentración antes o después de estudiar.

---

## 🛠️ Estructura del Proyecto

```plaintext
lib/
├── components/   # Widgets reutilizables (botones, campos, temporizador, panel lateral)
├── controllers/  # Lógica del asistente de estudio (ai_controller)
├── images/       # Logo e íconos de inicio de sesión
├── pages/        # Pantallas: inicio, estadísticas, exámenes, plan, logros, perfil, ranking
├── screens/      # Pantalla de carga y minijuegos
├── services/     # Autenticación con Firebase
├── theme/        # Colores e identidad visual
└── main.dart     # Punto de entrada
```

---

## Cómo ejecutarlo

Necesitás [Flutter](https://docs.flutter.dev/get-started/install) 3.22 o superior (Dart 3.4) y un proyecto de [Firebase](https://console.firebase.google.com) con **Authentication** activado.

```bash
git clone https://github.com/angeltarcayadev/Study-Go-Focus-Time-Gamificacion.git
cd Study-Go-Focus-Time-Gamificacion
flutter pub get
flutter run
```

Para usar tu propio Firebase, reemplazá `android/app/google-services.json` por el de tu proyecto (o corré `flutterfire configure`).


## Autor

**Angel Eduardo Tarcaya** · Desarrollador web · Datos e IA · Jujuy, Argentina

[![Portafolio](https://img.shields.io/badge/Portafolio-angeltarcaya.vercel.app-E02D2D?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=101010)](https://angeltarcaya.vercel.app/proyectos/studygo/)
[![GitHub](https://img.shields.io/badge/GitHub-angeltarcayadev-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=101010)](https://github.com/angeltarcayadev)
[![Email](https://img.shields.io/badge/Email-angeltarcaya.dev@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=101010)](mailto:angeltarcaya.dev@gmail.com)

Licencia [MIT](LICENSE).
