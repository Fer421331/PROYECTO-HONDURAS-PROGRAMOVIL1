# Honduras App 🇭🇳

### Aplicación móvil informativa sobre Honduras

Honduras App es una aplicación móvil desarrollada en **Kotlin utilizando Android Studio**, creada con el objetivo de presentar de manera sencilla e interactiva información relacionada con la cultura, historia y diferentes aspectos representativos de Honduras.

La aplicación permite al usuario navegar entre diferentes categorías, consultar contenido acompañado de imágenes y realizar sus propios aportes de información, los cuales pueden ser almacenados en una base de datos.

---

## 📱 Descripción

La aplicación presenta una interfaz sencilla mediante la cual el usuario puede seleccionar diferentes temáticas relacionadas con Honduras.

Desde el menú principal es posible acceder a distintas secciones utilizando botones de navegación, permitiendo explorar información organizada por categorías.

Las principales áreas disponibles son:

### 🍽️ Gastronomía

Presenta información e imágenes relacionadas con la gastronomía hondureña y algunos de los elementos representativos de la cultura culinaria del país.

### ⚽ Deportes

Permite consultar contenido relacionado con el ámbito deportivo de Honduras.

### 📜 Historia

Contiene información, fotografías y datos relacionados con acontecimientos y aspectos históricos del país.

---

## 💡 Aportes de los usuarios

Además de consultar la información disponible, la aplicación permite que los usuarios agreguen nuevos datos.

El usuario puede ingresar información mediante un campo destinado para realizar aportes.

Estos datos pueden ser:

1. Ingresados desde la aplicación.
2. Guardados en la base de datos.
3. Recuperados posteriormente.
4. Mostrados como aportes realizados por los usuarios.

Esta funcionalidad permite que la aplicación no se limite únicamente a mostrar contenido estático, sino que también pueda almacenar información proporcionada por quienes la utilizan.

---

## ⚙️ Funcionalidades

- Navegación entre diferentes pantallas.
- Menú de categorías.
- Sección de gastronomía.
- Sección de deportes.
- Sección de historia.
- Visualización de información e imágenes.
- Formularios para ingresar información.
- Registro de aportes realizados por usuarios.
- Almacenamiento de información en base de datos.
- Recuperación y visualización de los datos almacenados.

---

## 🛠️ Tecnologías utilizadas

### Desarrollo móvil

- Kotlin
- Android Studio
- Android SDK

### Otros conceptos implementados

- Navegación entre Activities/Pantallas
- Interfaces gráficas para Android
- Manejo de eventos mediante botones
- Formularios
- Manejo de imágenes
- Persistencia de datos
- Conexión y almacenamiento de información en base de datos

---

## 🏗️ Flujo general

```text
                HONDURAS APP
                     │
                     ▼
                Menú principal
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
    Gastronomía   Deportes   Historia
          │          │          │
          └──────────┼──────────┘
                     │
                     ▼
          Información e imágenes
                     │
                     ▼
             Aporte del usuario
                     │
                     ▼
               Base de datos
                     │
                     ▼
          Visualización de aportes
