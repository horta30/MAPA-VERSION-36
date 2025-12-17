# 🚵 Mapa Bosque Abierto MTB - Versión 33

## 🆕 NUEVA RUTA AGREGADA

**ASSEM - Meloza (Colbún)**
- Tipo: DH (Downhill)
- Dificultad: Negro (Difícil)
- Ubicación: Colbún, Región del Maule
- Distancia: 2.17 km

### Total de Rutas: **16 Circuitos MTB**
- **8 rutas XC** (Cross Country)
- **8 rutas DH** (Downhill)

---

## ✅ Características V33

### Todas las Mejoras de V32 (Mantenidas):
- ✅ Bug fixes para ruta-007 y ruta-014
- ✅ Sincronización correcta de datos del mapa
- ✅ UX móvil optimizada (V28)
- ✅ Estilos visuales mejorados (V27)

### Nuevo Contenido:
- 🆕 **ruta-016**: ASSEM Meloza en Colbún
- 📍 Nueva locación en Región del Maule

---

## 📊 Distribución por Región

### Regiones Cubiertas (actualizado):
- 🌲 **Biobío**: 6 rutas (Arauco, Lebu, Dichato, Penco, Coronel)
- 🌲 **Maule**: 5 rutas (Cauquenes, Curepto, Constitución, Colbún)
- 🌲 **La Araucanía**: 1 ruta (Gorbea)
- 🌲 **Los Ríos**: 2 rutas (Los Lagos, Mafil)
- 🌲 **Ñuble**: 1 ruta (Coelemu)

---

## 🎯 Rutas por Especialidad

### Cross Country (XC) - 8 rutas:
1. 2do Desafío Club Ciclismo Zona 7 (Cauquenes)
2. Potrerito Molino Pichilo 2 (Arauco)
3. LEFU XC (Lebu)
4. Desafío medio AMT 2025 (Gorbea)
5. Desafío XCM Ruta del Oro 2025 (Mafil)
6. LOS ALAMOS XC (Arauco)
7. XCM PUTÚ PEDALEA (Constitución)
8. *(Todas dificultad INTERMEDIO - Azul)*

### Downhill (DH) - 8 rutas:
1. Pista Dichato Clasica (Dichato)
2. Villa Esperanza (Los Lagos)
3. FUNDO MANCO (Coronel)
4. Dh antigua P1 2022 (Penco)
5. DH Series (Curepto)
6. PUMONES (Constitución)
7. RUKARACE (Coelemu)
8. 🆕 **Meloza (Colbún)** ← NUEVA
9. *(Todas dificultad DIFÍCIL - Negro)*

---

## 🚀 Cómo Usar

### Opción 1: Directo en Navegador
Simplemente abre `index.html` en tu navegador web.

### Opción 2: GitHub Pages (Recomendado)
1. Sube esta carpeta completa a tu repositorio GitHub
2. Activa GitHub Pages en Settings → Pages
3. Selecciona la rama y carpeta
4. Accede desde cualquier dispositivo con el link público

### Opción 3: Servidor Local
```bash
# Python (Mac/Linux)
python3 -m http.server 8000

# Abrir en navegador
http://localhost:8000
```

---

## 📂 Estructura del Proyecto

```
MAPA_VERSION_33/
├── index.html          ← Página principal
├── js/
│   └── app.js          ← Lógica del mapa (V33)
├── css/
│   └── styles.css      ← Estilos visuales
├── data/
│   └── trails.js       ← 16 rutas incluidas ← ACTUALIZADO
├── kmz/                ← 16 archivos KMZ ← ACTUALIZADO
├── gpx/                ← 16 archivos GPX ← ACTUALIZADO
└── README.md           ← Este archivo
```

---

## 🎮 Características del Mapa

### Visualización:
- ✨ Rutas con efecto glow según dificultad
- ✨ Puntos verdes marcando ubicaciones
- ✨ Trazas GPS brillantes y nítidas
- ✨ Colores distintivos: Verde (fácil), Azul (intermedio), Negro (difícil)

### Interacción:
- 📱 Panel lateral con lista completa de rutas
- 📱 Click en cualquier ruta para verla en detalle
- 📱 Zoom automático a la ruta seleccionada
- 📱 Botón "Ver solo esta ruta" para aislar
- 📱 Controles de navegación estándar

### Información Detallada:
Para cada ruta se muestra:
- 🏷️ Nombre del circuito
- 🏁 Club organizador
- 📍 Comuna y región
- 🎯 Especialidad (XC o DH)
- ⚡ Nivel de dificultad
- 📏 Distancia en kilómetros
- ⛰️ Desnivel positivo/negativo

---

## 🔧 Cambios Técnicos V33

### Archivos Modificados:
1. **`data/trails.js`**
   - Agregado: ruta-016 (ASSEM Meloza)
   - Total rutas: 15 → 16

2. **`js/app.js`**
   - Comentarios actualizados con info V33
   - Mantiene todas las correcciones de V32

3. **`index.html`**
   - Título actualizado: "16 Senderos"

4. **`kmz/`**
   - Agregado: `ASSEM_Maule_DH_Colbun_Meloza__NEGRO.kmz`

5. **`gpx/`**
   - Agregado: `assem-meloza-negro.gpx`

---

## 📱 Compatibilidad

Funciona perfectamente en:
- ✅ Escritorio (Chrome, Firefox, Safari, Edge)
- ✅ Móvil (iOS Safari, Chrome Android)
- ✅ Tablet (iPad, Android)

---

## 🐛 Solución de Problemas

Si encuentras algún error:
1. Verifica que estás usando **Versión 33**
2. Limpia la caché del navegador (Ctrl+F5 o Cmd+Shift+R)
3. Prueba en otro navegador actualizado
4. Verifica que todos los archivos se subieron correctamente

---

## 📝 Historial de Versiones

**V33** (Diciembre 2025)
- 🆕 Nueva ruta: ASSEM Meloza (Colbún)
- Total: 16 circuitos

**V32** (Diciembre 2025)
- 🔧 Correcciones bugs ruta-007 y ruta-014
- 🔧 Mejoras en sincronización de datos

**V28** (Noviembre 2025)
- 📱 UX móvil optimizada
- 📱 Vista inicial mejorada

**V27** (Noviembre 2025)
- ✨ Estilos visuales mejorados
- ✨ Efectos glow optimizados

---

**Versión**: 33  
**Fecha**: Diciembre 2025  
**Proyecto**: GuardianesXC - Mapa Interactivo MTB Chile  
**Estado**: ✅ Producción  
**Total Rutas**: 16 circuitos (8 XC + 8 DH)
