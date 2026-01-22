# Azure-Lab-07-AccessReviews
🧪 LAB 07: Revisiones de Acceso (Access Reviews)
# Lab 07: Auditoría Automática con Access Reviews

## 🎯 Objetivo
Mantener accesos solo mientras sean necesarios (cumplimiento/auditoría), automatizando la **recertificación** de miembros y aplicando **auto-remediation** si no hay respuesta.

---

## 🛠️ Tareas realizadas
1. Creación del grupo objetivo: **GRP_Consultores_Externos** (miembros invitados).
2. Creación de una **Access Review** recurrente para ese grupo.
3. Configuración de **auto-remediation**:
   - Aplicar resultados automáticamente.
   - Si los revisores no responden → **Remove access**.
4. Validación de la review en estado **Activo** y con resultados **pendientes**.

---

## 📸 Evidencias

### 01) Configuración de la review (revisores + periodicidad)
[<img src="images/01-review-config.png" width="800">](images/01-review-config.png)

### 02) Review creada y en estado Activo (overview / información general)
[<img src="images/02-review-active.png" width="800">](images/02-review-active.png)

### 03) Resultados de la review (miembro pendiente “Sin revisar”)
[<img src="images/03-review-results-pending.png" width="800">](images/03-review-results-pending.png)

---

## ✅ Checklist de verificación
- [x] Review creada para **GRP_Consultores_Externos**
- [x] Revisores definidos (usuario/grupo responsable)
- [x] Revisión recurrente configurada (mensual)
- [x] **Auto-remediation** habilitada: *Apply results automatically*
- [x] Acción por no respuesta: **Remove access**
- [x] Resultados visibles (miembro **Sin revisar**)

---

## 🧠 Aprendizaje clave
- Las **Access Reviews** reducen acumulación de permisos (“permission creep”) y soportan auditorías.
- La **auto-remediation** permite limpieza automática si nadie valida el acceso.

---

## 🗣️ Qué le diría al cliente / entrevista
“Implementé Access Reviews para recertificar accesos de externos de forma recurrente. Si no hay respuesta, el sistema revoca automáticamente el acceso, mejorando cumplimiento y reduciendo riesgo por permisos sobrantes.”
________________________________________
