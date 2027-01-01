# Guía de Mezcla: Colaboración de 2 Voces (FL Studio Nativos)
**Proyecto:** FL Mixing Logic — Jaddy INC  
**Fuente de referencia:** CrivasOficial — *"Cómo mezclé las voces de Maisak y Jay Wheeler en 'Casi Algo'"*  
**Enfoque:** Plugins nativos de FL Studio (sin depender de cadenas de terceros ni interfaz externa).

## Regla de oro
1. **Voz de referencia:** Mezcla primero la voz del artista principal.
2. **Emparejamiento sin borrar identidad:** Acerca la segunda voz al mismo espacio y balance tonal, conservando el timbre propio de cada cantante.
3. **Qué se mantiene vs. qué cambia:**
   - **Fijos (mismo criterio/preset en ambas):** Compresión principal, autonivelación multibanda, de-esser y control de resonancias (~8 kHz).
   - **A emparejar (según toma/micrófono):** Balance tonal inicial (cuerpo/brillo), EQ correctivo (nasal/fundamental) y aire/brillo armónico.

## Cadena traducida a FL Studio (Nativos)

| Paso | Proceso | Equivalente nativo en FL Studio | ¿Varía entre voces? |
| :--- | :--- | :--- | :--- |
| 1 | Color y balance tonal inicial | Fruity Parametric EQ 2 + saturación sutil (Waveshaper / Blood Overdrive) | Sí |
| 2 | Compresión principal | Fruity Compressor / Fruity Limiter (Comp) ajustando ganancia previa | No |
| 3 | EQ correctivo / quirúrgico | Fruity Parametric EQ 2 (Q estrecha en zona nasal / fundamental) | Sí |
| 4 | Autonivelación multibanda | Maximus (medias-graves y medias-altas) | No |
| 5 | Aire / Brillo armónico | Fruity Parametric EQ 2 (High Shelf 8–10 kHz) o Patcher | Sí |
| 6 | De-Esser | Maximus (banda aguda) | No |
| 7 | Control de resonancias (~8 kHz) | Maximus (ataque/release lento) | No |

## Nota de rendimiento (PC de bajo recurso / 4GB RAM)
- Consolida o exporta en WAV (*Bounce/Freeze*) la Voz 1 una vez definida su referencia antes de cargar cadenas pesadas en la Voz 2.

## Bloque JSON para `FL Mixing Logic`
```json
{
  "id": "colaboracion_dos_voces",
  "nombre": "Emparejamiento de 2 voces (FL Studio Nativos)",
  "regla_oro": "Mezcla primero la voz principal como referencia. Mantén fija la dinámica en ambas y empareja solo el balance tonal.",
  "cadena": [
    { "paso": 1, "proceso": "Balance tonal inicial", "plugin_fl": "Fruity Parametric EQ 2 + saturación sutil", "fijo_entre_voces": false },
    { "paso": 2, "proceso": "Compresión principal", "plugin_fl": "Fruity Compressor / Fruity Limiter", "fijo_entre_voces": true },
    { "paso": 3, "proceso": "EQ correctivo", "plugin_fl": "Fruity Parametric EQ 2", "fijo_entre_voces": false },
    { "paso": 4, "proceso": "Autonivelación multibanda", "plugin_fl": "Maximus", "fijo_entre_voces": true },
    { "paso": 5, "proceso": "Aire / Brillo armónico", "plugin_fl": "Fruity Parametric EQ 2 (High Shelf 8-10 kHz)", "fijo_entre_voces": false },
    { "paso": 6, "proceso": "De-Esser", "plugin_fl": "Maximus", "fijo_entre_voces": true },
    { "paso": 7, "proceso": "Control de resonancias (~8 kHz)", "plugin_fl": "Maximus", "fijo_entre_voces": true }
  ]
}<FollowUp label="¿Quieres que agreguemos un botón para exportar este JSON desde tu app?" query="Agrégale a mi código HTML de FL Mixing Logic un botón para exportar o copiar el JSON de mezcla de 2 voces."/>
