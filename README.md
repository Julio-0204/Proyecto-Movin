# Proyecto-Movin
### Algoritmo de Simulación de Movimiento

El sistema implementa una simulación de movimiento vehicular con las siguientes características:

1. **Estructura de Ruta**: Lista de RoutePoint con tipos:
   - departure: Punto de salida
   - stop: Parada de pasajeros (10 segundos)
   - traffic: Semáforo (60 segundos)
   - waypoint: Punto de ruta sin parada

2. **Ciclo de Actualización**:
   - Timer periódico cada 2 segundos
   - Interpolación lineal entre puntos
   - Cálculo de heading basado en atan2
   - Velocidad simulada: 50 km/h

3. **Estados del Vehículo**:
   - isWaiting: Vehículo detenido en parada o semáforo
   - progressToNextPoint: Progreso entre punto actual y siguiente (0.0 a 1.0)
   - Ciclo infinito mediante operador módulo (%)

### Cálculo de Distancias

Implementación del algoritmo de Haversine mediante la librería latlong2:

```dart
const distance = Distance();
final meters = distance.as(
  LengthUnit.Meter,
  point1,
  point2,
);
```

Radio de búsqueda para sitios cercanos: 1000 metros

### Sistema de Persistencia

Uso de SharedPreferences para almacenar:
- Ciudad seleccionada y coordenadas
- Paquetes turísticos comprados
- Estado de lugares visitados (Map<String, String>)
- Configuración de usuario

Formato de almacenamiento:
- Strings: ciudad, departamento
- Doubles: latitude, longitude
- List<String>: purchasedPackages
- JSON: placeStatus (codificado/decodificado)

## Configuración del Entorno

### Requisitos Previos
- Flutter SDK 3.0 o superior
- Dart SDK 2.17 o superior
- Android Studio / VS Code
- Dispositivo Android o emulador

### Dependencias principales

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_map: ^8.2.2
  latlong2: ^0.9.1
  geolocator: ^10.1.0
  provider: ^6.1.1
  shared_preferences: ^2.5.4
```

### Instalación

1. Clonar el repositorio
2. Ejecutar: `flutter pub get`
3. Conectar dispositivo o iniciar emulador
4. Ejecutar: `flutter run`

### Generación de APK

```bash
# APK de liberación
flutter build apk --release

# APK dividido por arquitectura (recomendado)
flutter build apk --split-per-abi --release
```

Ubicación del APK: `build/app/outputs/flutter-apk/`

## Datos de Ruta P1

### Puntos de Ruta (19 puntos totales)

1. UPB - Universidad Pontificia Bolivariana (8.803964, -75.849700)
2. Universidad de Córdoba (8.789254, -75.857244)
3. Distrikia - Frente IMAT (8.782132, -75.861345)
4. C.C. Buenavista (8.779995, -75.862662)
5. El Recreo Montería (8.778304, -75.863581)
6. CIN Clínica (8.771596, -75.867570)
7. Carrera 6ta (8.768733, -75.869662)
8. Parada Carrera 4 (8.765392, -75.876178)
9. Pipes Audio (8.764492, -75.878192)
10. Centro Comercial Alamedas (8.763409, -75.873408)
11. Parque Ronda del Sinú (8.755038, -75.889343)
12. Retorno a UPB (cierra el ciclo)

### Tiempos de Espera
- Paradas de pasajeros: 10 segundos
- Semáforos: 60 segundos
- Waypoints: 0 segundos (paso directo)

## Modelo de Datos

### Vehicle
```dart
class Vehicle {
  final String id;
  final String plate;
  final String routeNumber;
  final String routeName;
  final double latitude;
  final double longitude;
  final double speed;
  final double heading;
  final DateTime lastUpdate;
  final VehicleStatus status;
  final String driverName;
  final double farePrice;
  final int capacity;
  final int currentPassengers;
}
```

### RoutePoint
```dart
class RoutePoint {
  final String name;
  final double latitude;
  final double longitude;
  final RoutePointType type;
  final int waitTimeSeconds;
}
```

## Consideraciones de Rendimiento

### Optimizaciones Implementadas
1. Timer de actualización: 2 segundos (balance entre fluidez y rendimiento)
2. Cálculo de distancia simplificado para movimiento (evita uso excesivo de Distance library)
3. Interpolación lineal en lugar de cálculo de rutas complejas
4. Limitación de resultados de búsqueda a 10 elementos
5. Uso de waypoints para reducir marcadores visibles en el mapa

### Limitaciones Conocidas
1. Simulación de un solo vehículo por ruta
2. Datos de tráfico no reflejan condiciones reales
3. Rutas predefinidas (no dinámicas)
4. Sin integración con API de transporte real

## Futuras Mejoras

1. Integración con API real de Metrosinú
2. Múltiples vehículos por ruta
3. Notificaciones push para llegada de buses
4. Historial de viajes
5. Sistema de calificación de rutas
6. Modo offline completo
7. Soporte para más ciudades
8. Integración de pagos reales

## Información del Proyecto

- **Plataforma Objetivo**: Android
- **Ciudad Base**: Montería, Córdoba, Colombia
- **Versión**: 1.0.0
- **Licencia**: Pendiente de definir

## Contacto y Contribuciones

Para reportar problemas o sugerir mejoras, utilizar el sistema de issues de GitHub.
