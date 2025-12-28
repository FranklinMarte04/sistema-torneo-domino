# 🏆 Sistema de Gestión de Torneos de Dominó - Método Suizo

Un sistema web completo para organizar y gestionar torneos de dominó utilizando el método suizo, desarrollado con tecnologías web modernas y diseño responsive.

## 📋 Tabla de Contenidos

- [Características Principales](#-características-principales)
- [Instalación](#-instalación)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Guía de Uso](#-guía-de-uso)
- [Componentes del Sistema](#-componentes-del-sistema)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Método Suizo](#-método-suizo)
- [Capturas de Pantalla](#-capturas-de-pantalla)
- [Contribución](#-contribución)

## 🎯 Características Principales

### 🎮 Gestión de Torneo
- **Registro de jugadores** con validación y edición en tiempo real
- **Configuración personalizable** del torneo (nombre, fecha, tipo)
- **Método suizo** para emparejamientos inteligentes
- **Sistema de puntuación** completo con ranking automático
- **Generación automática de rondas** evitando repetir enfrentamientos
- **Persistencia de datos** usando LocalStorage

### 📊 Seguimiento y Análisis
- **Clasificación en tiempo real** ordenada por puntos, victorias y diferencia
- **Historial completo** de todas las rondas jugadas
- **Estadísticas detalladas** por jugador y equipo
- **Exportación a Excel** para análisis posterior
- **Generación de hojas de puntuación** imprimibles

### 🎨 Interfaz de Usuario
- **Diseño responsive** que funciona en móviles, tablets y escritorio
- **Interfaz intuitiva** con navegación clara
- **Efectos visuales** para mejorar la experiencia
- **Tema moderno** con colores corporativos
- **Accesibilidad** optimizada para todos los usuarios

## 🚀 Instalación

### Requisitos Previos
- Servidor web local (XAMPP, WAMP, MAMP, o cualquier servidor HTTP)
- Navegador web moderno (Chrome, Firefox, Safari, Edge)

### Instalación Local

1. **Clona o descarga** el proyecto en tu directorio del servidor web:
   ```bash
   # Si usas XAMPP en Windows
   C:\xampp\htdocs\TorneoDomino2\
   
   # Si usas MAMP en macOS
   /Applications/MAMP/htdocs/TorneoDomino2/
   
   # Si usas LAMP en Linux
   /var/www/html/TorneoDomino2/
   ```

2. **Inicia tu servidor web** local

3. **Accede al sistema** desde tu navegador:
   ```
   http://localhost/TorneoDomino2/TorneoDominoSuizo5%20(1).html
   ```

### Instalación Alternativa (Sin Servidor)
También puedes abrir directamente los archivos HTML en tu navegador, aunque algunas funcionalidades pueden estar limitadas.

## 📁 Estructura del Proyecto

```
TorneoDomino2/
├── TorneoDominoSuizo5 (1).html   # Sistema principal de gestión
├── cronometro.html               # Cronómetro para partidas
├── resultados-ronda.html         # Visualización de resultados
├── logo.jpg                      # Logo del torneo
└── README.md                     # Este archivo
```

### Descripción de Archivos

| Archivo | Descripción | Tamaño | Líneas |
|---------|-------------|---------|---------|
| `TorneoDominoSuizo5 (1).html` | Sistema principal con gestión completa del torneo | 40KB | 1,239 |
| `cronometro.html` | Cronómetro visual para controlar tiempo de partidas | 23KB | 904 |
| `resultados-ronda.html` | Sistema de presentación de resultados con efectos | 29KB | 986 |
| `logo.jpg` | Logo oficial del torneo | 35KB | - |

## 📖 Guía de Uso

### 1. Configuración Inicial
1. Abre el sistema principal
2. Completa la **configuración del torneo**:
   - Nombre del torneo
   - Fecha del evento
   - Tipo de torneo (parejas fijas o dinámicas)
3. **Guarda la configuración**

### 2. Registro de Jugadores
1. Ingresa el nombre de cada jugador
2. Haz clic en "Agregar Jugador"
3. Repite hasta completar todos los participantes
4. Puedes **editar o eliminar** jugadores antes de iniciar

### 3. Inicio del Torneo
1. Una vez registrados todos los jugadores, haz clic en **"Iniciar Torneo"**
2. El sistema generará automáticamente la primera ronda
3. Se mostrarán los emparejamientos en la tabla

### 4. Gestión de Rondas
1. **Ingresa los resultados** de cada mesa en los campos correspondientes
2. Haz clic en **"Enviar Resultados y Generar Siguiente Ronda"**
3. El sistema:
   - Actualiza automáticamente el ranking
   - Genera los nuevos emparejamientos
   - Evita repetir enfrentamientos

### 5. Funciones Adicionales
- **Hojas de puntuación**: Genera e imprime hojas para cada mesa
- **Exportar a Excel**: Descarga todos los datos del torneo
- **Cronómetro**: Usa la herramienta de tiempo para las partidas
- **Resultados**: Visualiza resultados con efectos especiales

## 🔧 Componentes del Sistema

### 🎯 Sistema Principal (`TorneoDominoSuizo5 (1).html`)

#### Funcionalidades Clave:
- **Gestión de jugadores**: CRUD completo (crear, leer, actualizar, eliminar)
- **Algoritmo suizo**: Emparejamiento inteligente que evita repeticiones
- **Sistema de puntuación**: Seguimiento de puntos, victorias y diferencias
- **Clasificación dinámica**: Ranking actualizado automáticamente
- **Persistencia**: Datos guardados en LocalStorage del navegador

#### Funciones JavaScript Principales:
```javascript
addPlayer()           // Agregar nuevo jugador
generateNextRound()   // Crear siguiente ronda con método suizo
submitResults()       // Procesar resultados de la ronda
updateRanking()       // Actualizar clasificación
exportDataToExcel()   // Exportar datos a Excel
generateScoreSheets() // Crear hojas de puntuación
```

### ⏱️ Cronómetro (`cronometro.html`)

#### Características:
- **Interfaz visual** clara y grande
- **Controles intuitivos**: play, pause, reset
- **Diseño responsive** para uso en diferentes dispositivos
- **Efectos sonoros** opcionales
- **Tiempo personalizable** según las reglas del torneo

### 📊 Resultados (`resultados-ronda.html`)

#### Funcionalidades:
- **Presentación visual** de resultados por ronda
- **Efectos especiales**: confetti y animaciones
- **Navegación** entre diferentes mesas/rondas
- **Modo presentación** automático cíclico
- **Integración** con datos del sistema principal

## 💻 Tecnologías Utilizadas

### Frontend
- **HTML5**: Estructura semántica y accesible
- **CSS3**: 
  - Variables CSS personalizadas
  - Flexbox y Grid Layout
  - Responsive Design
  - Gradientes y sombras modernas
  - Animaciones y transiciones
- **JavaScript ES6+**:
  - Vanilla JavaScript (sin frameworks)
  - Programación orientada a objetos
  - LocalStorage API
  - Manipulación del DOM

### Librerías Externas
- **Canvas Confetti**: Efectos de celebración
- **Animate.css**: Animaciones CSS
- **SheetJS**: Exportación a Excel

### Compatibilidad
- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 11+
- ✅ Edge 79+
- ✅ Móviles iOS y Android

## 🎲 Método Suizo

### ¿Qué es el Método Suizo?

El método suizo es un sistema de emparejamiento utilizado en torneos que permite que todos los jugadores/equipos jueguen un número fijo de rondas sin ser eliminados. Es especialmente útil cuando se tiene un gran número de participantes.

### Características del Algoritmo:

1. **Emparejamiento por ranking**: Los jugadores se emparejan basándose en su puntuación actual
2. **Evitar repeticiones**: El sistema evita que los mismos jugadores se enfrenten múltiples veces
3. **Balanceo automático**: Distribuye equitativamente los enfrentamientos
4. **Adaptabilidad**: Funciona con cualquier número de jugadores (par o impar)

### Implementación en el Sistema:

```javascript
function generateNextRound() {
  // 1. Ordenar jugadores por ranking actual
  ranking.sort((a, b) => {
    if (b.points !== a.points) return b.points - a.points;
    if (b.wins !== a.wins) return b.wins - a.wins;
    const diffA = a.scoredPoints - a.concededPoints;
    const diffB = b.scoredPoints - b.concededPoints;
    return diffB - diffA;
  });

  // 2. Crear parejas evitando repeticiones
  // 3. Asignar enfrentamientos entre parejas
  // 4. Generar tabla de la siguiente ronda
}
```

## 🎨 Capturas de Pantalla

### Pantalla Principal
- Configuración del torneo
- Lista de jugadores registrados
- Tabla de la ronda actual
- Clasificación en tiempo real

### Cronómetro
- Interfaz limpia y minimalista
- Controles grandes y accesibles
- Tiempo claramente visible

### Resultados
- Presentación visual atractiva
- Efectos de celebración
- Navegación entre rondas

## 🤝 Contribución

### Cómo Contribuir
1. **Fork** el proyecto
2. Crea una **rama** para tu feature (`git checkout -b feature/nueva-funcionalidad`)
3. **Commit** tus cambios (`git commit -m 'Agrega nueva funcionalidad'`)
4. **Push** a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un **Pull Request**

### Áreas de Mejora
- [ ] Soporte para torneos de eliminación directa
- [ ] Integración con bases de datos
- [ ] Sistema de usuarios y autenticación
- [ ] Estadísticas avanzadas y gráficos
- [ ] Soporte para múltiples idiomas
- [ ] PWA (Progressive Web App)
- [ ] Notificaciones push
- [ ] Integración con redes sociales

### Reportar Problemas
Si encuentras algún bug o tienes una sugerencia, por favor:
1. Verifica que no exista ya un issue similar
2. Crea un nuevo issue con descripción detallada
3. Incluye pasos para reproducir el problema
4. Adjunta capturas de pantalla si es relevante

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo `LICENSE` para más detalles.

## 👥 Créditos

- **Desarrollo**: Sistema desarrollado para la gestión profesional de torneos de dominó
- **Método Suizo**: Implementación del algoritmo clásico de emparejamiento
- **UI/UX**: Diseño moderno y responsive para una experiencia óptima

## 📞 Soporte

Para soporte técnico o consultas:
- Abre un issue en el repositorio
- Revisa la documentación antes de preguntar
- Proporciona información detallada sobre tu problema

---

**Versión**: 1.1  
**Última actualización**: 2024  
**Estado**: Estable y listo para producción

*¡Disfruta organizando tus torneos de dominó con este sistema profesional!* 🎯 # sistema-torneo-domino
