# Sistema de inspecciones y aprobaciones (Power Apps y Power Automate)

[![Power Apps](https://img.shields.io/badge/Power%20Apps-Canvas%20App-742774.svg?logo=powerapps)](https://powerapps.microsoft.com/)
[![Power Automate](https://img.shields.io/badge/Power%20Automate-Cloud%20Flow-0066FF.svg?logo=powerautomate)](https://flow.microsoft.com/)
[![Dataverse](https://img.shields.io/badge/Database-Microsoft%20Dataverse-002050.svg)](#esquema-en-dataverse)
[![PowerFx](https://img.shields.io/badge/Language-PowerFx-black.svg)](#lógica-en-powerfx)
[![Tests](https://img.shields.io/badge/Tests-4%2F4%20Pytest%20Passed-brightgreen.svg)](#pruebas-automatizadas)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Diseño técnico sobre Microsoft Power Platform para digitalizar inspecciones de campo de equipos industriales y drones UAV (pensado para controles previos al vuelo y mantenimiento), con esquema de tablas en Dataverse, fórmulas PowerFx, definición JSON de flujo en Power Automate y un simulador web en HTML5/JS para probar la interfaz sin requerir licencia de Microsoft 365.

## Componentes implementados

```text
powerapps-inspection-workflow/
├── schemas/
│   └── dataverse_tables.json         # Tablas y relaciones en Dataverse
├── powerfx/
│   └── formulas.fx                   # Fórmulas PowerFx para pantalla e inserción
├── flows/
│   └── approval_workflow.json        # Definición de Cloud Flow en Power Automate
├── interactive-app/
│   └── index.html                    # Simulador Canvas App en el navegador
└── tests/
    └── test_powerapps_solution.py    # Validación automática de esquemas, flujo y simulador
```

La aplicación se divide en tres vistas: un resumen con conteo de inspecciones y fallas, un formulario de campo (captura GPS `Location.Latitude` / `Location.Longitude`, selección del equipo, checklist con severidades y firma en `PenInput`) y una bandeja de aprobación para supervisores. Al enviarse una inspección, el flujo en Power Automate revisa si hubo alguna falla marcada como crítica para mandar alerta inmediata por Teams y correo; en paralelo envía la solicitud de aprobación y actualiza el estado en Dataverse.

## Esquema en Dataverse

El archivo [`schemas/dataverse_tables.json`](schemas/dataverse_tables.json) define tres entidades relacionadas:

1. `iar_asset`: código de equipo (`iar_tag`), nombre, categoría (turbina, generador, dron UAV), ubicación y estado operativo.
2. `iar_inspection`: código `INSP-YYYYMMDD-XXXX`, referencia al activo, correo del inspector, fecha, coordenadas GPS, resultado calculado y firma codificada en Base64.
3. `iar_checklist_item`: ítems verificados con estado (`Pass`, `Warning`, `Fail`), severidad y observaciones.

## Lógica en PowerFx

Extracto de [`powerfx/formulas.fx`](powerfx/formulas.fx) para calcular el resultado global, guardar el registro en Dataverse y disparar el Cloud Flow:

```powerfx
With(
    {
        FailCount: CountIf(colActiveChecklist, Status = "Fail"),
        CriticalCount: CountIf(colActiveChecklist, Status = "Fail" && Severity = "Crítica")
    },
    UpdateContext({
        varComputedResult: If(
            CriticalCount > 0, "Falla Crítica",
            FailCount > 0, "Observaciones Leves",
            "Aprobado Conforme"
        )
    })
);

With(
    {
        NewInspection: Patch(
            'iar_inspection',
            Defaults('iar_inspection'),
            {
                iar_inspection_code: "INSP-" & Text(Now(), "yyyyMMdd-hhmmss"),
                iar_asset_id: cmbSelectAsset.Selected,
                iar_inspector_email: User().Email,
                iar_date: Now(),
                iar_gps_latitude: Location.Latitude,
                iar_gps_longitude: Location.Longitude,
                iar_overall_result: varComputedResult,
                iar_approval_status: "Pendiente de Aprobación",
                iar_signature_base64: JSON(penSignature.Image, JSONFormat.IncludeBinaryData)
            }
        )
    },
    'FlujoAprobacionInspeccion'.Run(
        NewInspection.iar_inspectionid,
        NewInspection.iar_inspection_code,
        cmbSelectAsset.Selected.iar_name,
        varComputedResult,
        User().FullName,
        User().Email
    )
);
```

## Probar el simulador web

Para revisar la interacción sin entorno de Power Apps Studio, abre [`interactive-app/index.html`](interactive-app/index.html) en Chrome, Edge o Firefox. Desde ahí puedes cargar una nueva inspección, simular coordenadas GPS, marcar fallas en el checklist, dibujar la firma en el canvas y revisar cómo cambia el estado en la vista del supervisor.

## Pruebas automatizadas

`tests/test_powerapps_solution.py` valida la estructura JSON de Dataverse, los disparadores y ramas del flujo en Power Automate, la presencia de funciones PowerFx clave y los elementos del simulador HTML5:

```bash
pytest tests/
```

```text
tests\test_powerapps_solution.py ....                                    [100%]
============================== 4 passed in 0.03s ==============================
```

## Autor

Gustavo Bryan López Cosme - Ingeniería de Sistemas, 9.º ciclo (FIIS UNI, Lima). Integrante de LabIAR UNI.

* Correo: [glopezc@uni.pe](mailto:glopezc@uni.pe)
* GitHub: [@Gus7Ghost](https://github.com/Gus7Ghost)
