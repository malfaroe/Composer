# Estructura del Proyecto Composer

## 📁 Organización de Archivos

```
/home/user/Composer/
├── README.md                    # Documentación principal del proyecto
├── STRUCTURE.md                 # Este archivo - Documentación de la estructura
│
├── 🐍 Scripts Python (Raíz)
│   ├── train.py                # Script de entrenamiento del modelo
│   ├── live_edit.py            # Editor interactivo con GUI (Pygame)
│   ├── load_songs.py           # Carga y preprocesa archivos MIDI
│   ├── midi.py                 # Utilidades para manejo de MIDI
│   └── util.py                 # Funciones de utilidad general
│
├── ⚙️  config/                  # Archivos de configuración
│   ├── cpu.theanorc            # Configuración de Theano para CPU
│   └── gpu.theanorc            # Configuración de Theano para GPU
│
└── 📦 data/                     # Datos y modelos
    └── NeuralComposer.zip      # Dataset/modelos pre-entrenados (85MB)
```

## 📝 Descripción de Scripts

### train.py
- **Propósito**: Entrenamiento del modelo de red neuronal
- **Características**:
  - Carga dataset de samples.npy y lengths.npy
  - Entrena autoencoder para generar música
  - Guarda modelos en carpeta History/
  - Genera archivos MIDI de prueba

### live_edit.py
- **Propósito**: Editor interactivo en tiempo real
- **Características**:
  - GUI con Pygame para edición visual
  - Reproducción de audio en tiempo real
  - Controles de sliders para parámetros
  - Exporta a MIDI y WAV
  - Teclas: R (random), E (explore), O (load example), G (generate), SPACE (pause)

### load_songs.py
- **Propósito**: Preprocesamiento de datos
- **Características**:
  - Carga archivos MIDI de múltiples carpetas
  - Convierte MIDI a formato de samples numpy
  - Genera samples.npy y lengths.npy para entrenamiento

### midi.py
- **Propósito**: Utilidades para conversión MIDI
- **Funciones**: Conversión entre formatos MIDI y representación interna

### util.py
- **Propósito**: Funciones auxiliares
- **Funciones**: Procesamiento de imágenes, transposición, etc.

## 🔧 Configuración

Los archivos `.theanorc` controlan la configuración de Theano (backend de deep learning):
- **cpu.theanorc**: Para entrenamiento/inferencia en CPU
- **gpu.theanorc**: Para entrenamiento/inferencia en GPU (más rápido)

Los scripts seleccionan automáticamente la configuración apropiada.

## 📊 Datos Generados

Durante el uso del proyecto se generarán:
- **samples.npy** - Muestras de entrenamiento
- **lengths.npy** - Longitudes de las canciones
- **History/** - Carpeta con modelos y resultados de entrenamiento
- **config.txt** - Configuración del último entrenamiento
- **model.h5** - Modelo entrenado más reciente
- ***.mid** - Archivos MIDI generados
- ***.wav** - Archivos de audio generados

## 🚀 Uso

1. **Preparar datos**: `python load_songs.py`
2. **Entrenar modelo**: `python train.py`
3. **Editor interactivo**: `python live_edit.py`

---
**Nota**: Los scripts están diseñados para ejecutarse desde el directorio raíz del proyecto.
