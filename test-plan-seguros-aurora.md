# Plan de Pruebas — API de Seguros Aurora v1.0.0

> **Proyecto:** API de Seguros Aurora  
> **Versión API:** 1.0.0  
> **Plataforma:** IBM App Connect Enterprise v13 (ACE v13)  
> **Base:** `seguros-api.openapi.yaml`  
> **Entorno de pruebas:** `https://api-test.seguros-aurora.example/v1`  
> **Fecha:** 2026-11-30  
> **Autores:** Equipo de Integración Aurora

---

## Tabla de Contenidos

1. [Alcance y objetivos](#1-alcance-y-objetivos)
2. [Convenciones y datos base](#2-convenciones-y-datos-base)
3. [Pruebas unitarias — Cotizaciones (`/quotes`)](#3-pruebas-unitarias--cotizaciones-quotes)
4. [Pruebas unitarias — Pólizas (`/policies`)](#4-pruebas-unitarias--pólizas-policies)
5. [Pruebas unitarias — Siniestros (`/claims`)](#5-pruebas-unitarias--siniestros-claims)
6. [Pruebas de seguridad transversales](#6-pruebas-de-seguridad-transversales)
7. [Pruebas de idempotencia y control de concurrencia](#7-pruebas-de-idempotencia-y-control-de-concurrencia)
8. [Pruebas de paginación y filtros](#8-pruebas-de-paginación-y-filtros)
9. [Plan de pruebas de carga](#9-plan-de-pruebas-de-carga)
10. [Criterios de aceptación y métricas](#10-criterios-de-aceptación-y-métricas)
11. [Herramientas y configuración ACE v13](#11-herramientas-y-configuración-ace-v13)

---

## 1. Alcance y objetivos

### 1.1 Alcance

| Área | Endpoints cubiertos |
|------|---------------------|
| Cotizaciones | `POST /quotes`, `GET /quotes/{quoteId}` |
| Pólizas | `POST /policies`, `GET /policies`, `GET /policies/{policyId}`, `PATCH /policies/{policyId}`, `POST /policies/{policyId}/cancellation`, `GET /policies/{policyId}/claims` |
| Siniestros | `POST /claims`, `GET /claims/{claimId}`, `POST /claims/{claimId}/documents`, `PUT /claims/{claimId}/status` |

### 1.2 Objetivos

- **Unitarias:** Verificar cada regla de negocio (RN-COT, RN-POL, RN-SIN) de forma aislada, respuestas HTTP, contratos de esquema JSON y comportamiento de errores RFC 7807.
- **Carga:** Garantizar que el servicio en ACE v13 sostenga el SLA de 100 req/min por cliente, con tiempos de respuesta P95 ≤ 800 ms bajo carga normal y sin degradación bajo carga de pico.

---

## 2. Convenciones y datos base

### 2.1 Tokens JWT de prueba

| Rol / Scope | Token alias |
|-------------|-------------|
| `quotes:read quotes:write` | `TOKEN_QUOTES_RW` |
| `policies:read policies:write` | `TOKEN_POLICIES_RW` |
| `claims:read claims:write` | `TOKEN_CLAIMS_RW` |
| `claims:adjust` + rol ADJUSTER | `TOKEN_ADJUSTER` |
| Token inválido / vencido | `TOKEN_INVALID` |
| Sin token | _(omitir header)_ |

### 2.2 Identificadores de referencia

```
QUOTE_VIGENTE     = Q-20261115-000001   (status=QUOTED, vigente)
QUOTE_VENCIDA     = Q-20260101-000002   (status=EXPIRED)
QUOTE_EMITIDA     = Q-20261101-000003   (status=ISSUED)
POL_ACTIVA        = POL-2026-000045     (status=ACTIVE, Auto, startDate=2026-11-01)
POL_ACTIVA_HOGAR  = POL-2026-000046     (status=ACTIVE, Home)
POL_CANCELADA     = POL-2026-000050     (status=CANCELLED)
POL_VENCIDA       = POL-2026-000051     (status=EXPIRED)
CLM_SUBMITTED     = CLM-2026-000010     (status=SUBMITTED, claimedAmount=3200)
CLM_UNDER_REVIEW  = CLM-2026-000011     (status=UNDER_REVIEW)
CLM_APPROVED      = CLM-2026-000012     (status=APPROVED)
```

### 2.3 Formato de caso de prueba

Cada caso incluye: **ID**, **Regla**, **Descripción**, **Entrada**, **Resultado esperado**.

---

## 3. Pruebas unitarias — Cotizaciones (`/quotes`)

### 3.1 `POST /quotes` — Crear cotización

#### Casos positivos

| ID | Regla | Descripción | Entrada clave | Resultado esperado |
|----|-------|-------------|---------------|--------------------|
| TC-COT-001 | RN-COT-05 | Cotización Auto básica, prima base 4% | `productType=AUTO`, `insuredValue=18000`, edad≥25, `claimsLast5Years=0`, `paymentFrequency=MONTHLY` | `201`, `basePremium=720.00`, `status=QUOTED`, header `Location` presente |
| TC-COT-002 | RN-COT-05 | Cotización Hogar básica, prima base 0.5% | `productType=HOME`, `insuredValue=120000`, `paymentFrequency=ANNUAL` | `201`, `basePremium=600.00` |
| TC-COT-003 | RN-COT-06 | Recargo 25% conductor < 25 años (Auto) | `birthDate` hace conductor de 23 años | `201`, `surcharges` incluye 25% de basePremium |
| TC-COT-004 | RN-COT-07 | Recargo 15% por `claimsLast5Years=2` | `claimsLast5Years=2` | `201`, recargo 15% aplicado |
| TC-COT-005 | RN-COT-08 | Descuento 10% pago ANNUAL | `paymentFrequency=ANNUAL` | `201`, `discounts > 0`, descuento = 10% de basePremium |
| TC-COT-006 | RN-COT-09 | Coberturas adicionales: THEFT+GLASS | `additionalCoverages=[THEFT,GLASS]` | `201`, `additionalCoveragesCost = basePremium * 0.04` |
| TC-COT-007 | RN-COT-09 | Las 3 coberturas adicionales: +6% | `additionalCoverages=[THEFT,GLASS,NATURAL_DISASTER]` | `201`, costo adicional = basePremium * 0.06 |
| TC-COT-008 | RN-COT-05/08 | Recargos y descuentos acumulados correctamente | conductor 23 años, `claimsLast5Years=2`, ANNUAL | `201`, `totalAnnualPremium` = basePremium + surcharges - discounts |
| TC-COT-009 | — | `installmentAmount` correcto para MONTHLY | `paymentFrequency=MONTHLY` | `installmentAmount = totalAnnualPremium / 12` |
| TC-COT-010 | — | `expiresAt` = `createdAt` + 15 días | cualquier cotización válida | `201`, diferencia entre `expiresAt` y `createdAt` = 15 días exactos |
| TC-COT-011 | — | Idempotencia: misma `Idempotency-Key` + mismo cuerpo | repetir POST con mismo UUID | `201`, respuesta idéntica (sin duplicar recurso) |

#### Casos negativos — Validación de esquema (400)

| ID | Descripción | Campo inválido | Resultado esperado |
|----|-------------|----------------|--------------------|
| TC-COT-020 | Falta `productType` | omitir `productType` | `400`, `errors[].field=productType` |
| TC-COT-021 | `birthDate` formato inválido | `birthDate=14-03-2002` | `400` |
| TC-COT-022 | `nationalId` formato incorrecto | `nationalId=12345678` | `400` |
| TC-COT-023 | `phone` sin prefijo E.164 | `phone=88887777` | `400` |
| TC-COT-024 | `plate` inválida | `plate=ab1` (menos de 5 chars) | `400` |
| TC-COT-025 | `postalCode` no numérico | `postalCode=ABCDE` | `400` |
| TC-COT-026 | `Content-Type` incorrecto | `Content-Type: text/plain` | `415` |
| TC-COT-027 | Cuerpo JSON mal formado | `{"productType":AUTO` (sin cerrar) | `400` |
| TC-COT-028 | `additionalCoverages` con duplicados | `[THEFT,THEFT]` | `400` (uniqueItems) |
| TC-COT-029 | `additionalCoverages` con 4 items | `[THEFT,GLASS,NATURAL_DISASTER,THEFT]` | `400` (maxItems=3) |

#### Casos negativos — Reglas de negocio (422)

| ID | Regla | Descripción | Entrada clave | Resultado esperado |
|----|-------|-------------|---------------|--------------------|
| TC-COT-030 | RN-COT-01 | Solicitante menor de 18 | `birthDate` hace 17 años | `422`, `code=RN-COT-01` |
| TC-COT-031 | RN-COT-01 | Solicitante mayor de 80 | `birthDate` hace 81 años | `422`, `code=RN-COT-01` |
| TC-COT-032 | RN-COT-02 | Vehículo > 20 años | `year=currentYear-21` | `422`, `code=RN-COT-02` |
| TC-COT-033 | RN-COT-03 | `insuredValue` Auto < 3,000 | `insuredValue=2999.99` | `422`, `code=RN-COT-03` |
| TC-COT-034 | RN-COT-03 | `insuredValue` Auto > 150,000 | `insuredValue=150000.01` | `422`, `code=RN-COT-03` |
| TC-COT-035 | RN-COT-04 | `insuredValue` Hogar < 20,000 | `insuredValue=19999.99` | `422`, `code=RN-COT-04` |
| TC-COT-036 | RN-COT-04 | `insuredValue` Hogar > 1,000,000 | `insuredValue=1000000.01` | `422`, `code=RN-COT-04` |
| TC-COT-037 | RN-COT-11 | `claimsLast5Years > 4` (riesgo no asegurable) | `claimsLast5Years=5` | `422`, `code=RN-COT-11` |
| TC-COT-038 | — | AUTO sin `vehicle` | `productType=AUTO`, omitir `vehicle` | `422` |
| TC-COT-039 | — | HOME sin `property` | `productType=HOME`, omitir `property` | `422` |
| TC-COT-040 | — | AUTO con `property` enviado | `productType=AUTO`, incluir `property` | `422` |
| TC-COT-041 | — | `acceptedTerms=false` en emisión (aplica en `/policies`) | — | _(ver TC-POL-021)_ |
| TC-COT-042 | — | `Idempotency-Key` reutilizada con cuerpo diferente | mismo UUID, `insuredValue` distinto | `409` |

---

### 3.2 `GET /quotes/{quoteId}` — Consultar cotización

| ID | Descripción | Entrada | Resultado esperado |
|----|-------------|---------|---------------------|
| TC-COT-050 | Cotización vigente encontrada | `quoteId=QUOTE_VIGENTE` | `200`, `status=QUOTED` |
| TC-COT-051 | Cotización vencida devuelve 200 con estado EXPIRED | `quoteId=QUOTE_VENCIDA` | `200`, `status=EXPIRED` |
| TC-COT-052 | Cotización ya emitida devuelve status ISSUED | `quoteId=QUOTE_EMITIDA` | `200`, `status=ISSUED` |
| TC-COT-053 | ID inexistente | `quoteId=Q-20000101-999999` | `404` |
| TC-COT-054 | Formato `quoteId` inválido (no cumple patrón) | `quoteId=Q-2026-1` | `400` |
| TC-COT-055 | Sin autenticación | omitir `Authorization` | `401` |
| TC-COT-056 | Scope insuficiente | `TOKEN_POLICIES_RW` | `403` |

---

## 4. Pruebas unitarias — Pólizas (`/policies`)

### 4.1 `POST /policies` — Emitir póliza

| ID | Regla | Descripción | Entrada clave | Resultado esperado |
|----|-------|-------------|---------------|--------------------|
| TC-POL-001 | RN-POL-01 | Emisión exitosa desde cotización vigente | `quoteId=QUOTE_VIGENTE`, `startDate=mañana`, `acceptedTerms=true` | `201`, `status=PENDING_PAYMENT`, header `Location` |
| TC-POL-002 | RN-POL-04 | `endDate` = `startDate` + 12 meses | emisión estándar | `201`, `endDate = startDate + 365 días` |
| TC-POL-003 | RN-POL-02 | Reemisión de cotización ya emitida | `quoteId=QUOTE_EMITIDA` | `409`, `code=RN-POL-02` |
| TC-POL-004 | RN-POL-01 | Emitir desde cotización EXPIRED | `quoteId=QUOTE_VENCIDA` | `422`, `code=RN-COT-10` |
| TC-POL-005 | RN-POL-03 | `startDate` anterior a hoy | `startDate=ayer` | `422`, `code=RN-POL-03` |
| TC-POL-006 | RN-POL-03 | `startDate` > 60 días desde hoy | `startDate=hoy+61 días` | `422`, `code=RN-POL-03` |
| TC-POL-007 | — | `acceptedTerms=false` | `acceptedTerms=false` | `422` |
| TC-POL-008 | — | `quoteId` inexistente | `quoteId=Q-20000101-000000` | `404` |
| TC-POL-009 | — | `paymentMethod=CREDIT_CARD` sin `tokenizedCard` | omitir `tokenizedCard` | `422` |
| TC-POL-010 | — | `paymentMethod=BANK_TRANSFER` sin `bankAccountIban` | omitir `bankAccountIban` | `422` |
| TC-POL-011 | — | Número de tarjeta en claro rechazado | `tokenizedCard=4111111111111111` | `422` |
| TC-POL-012 | — | Idempotencia: misma clave, mismo cuerpo | repetir POST | `201`, respuesta idéntica |
| TC-POL-013 | — | Idempotencia: misma clave, cuerpo diferente | mismo UUID, `startDate` distinto | `409` |

---

### 4.2 `GET /policies` — Listar pólizas

| ID | Descripción | Entrada | Resultado esperado |
|----|-------------|---------|---------------------|
| TC-POL-020 | Lista sin filtros, paginación por defecto | — | `200`, `pageSize=20`, `page=1` |
| TC-POL-021 | Filtro por `status=ACTIVE` | `?status=ACTIVE` | `200`, todos los items `status=ACTIVE` |
| TC-POL-022 | Filtro por `productType=HOME` | `?productType=HOME` | `200`, todos los items `productType=HOME` |
| TC-POL-023 | Filtro por `nationalId` exacto | `?nationalId=1-1234-5678` | `200`, coincidencia exacta |
| TC-POL-024 | Filtro rango de fechas `startDateFrom/To` | `?startDateFrom=2026-01-01&startDateTo=2026-12-31` | `200`, todas las pólizas en rango |
| TC-POL-025 | `page=2` con `pageSize=5` | `?page=2&pageSize=5` | `200`, `page=2`, máximo 5 items |
| TC-POL-026 | `pageSize=0` inválido | `?pageSize=0` | `400` |
| TC-POL-027 | `pageSize=101` supera máximo | `?pageSize=101` | `400` |
| TC-POL-028 | `status` valor no permitido | `?status=UNKNOWN` | `400` |
| TC-POL-029 | Lista vacía (sin resultados) | `?nationalId=0-0000-0000` | `200`, `items=[]`, `totalItems=0` |
| TC-POL-030 | Orden por `createdAt` descendente | lista general | `200`, primer item más reciente |

---

### 4.3 `GET /policies/{policyId}` — Consultar póliza

| ID | Descripción | Entrada | Resultado esperado |
|----|-------------|---------|---------------------|
| TC-POL-040 | Póliza ACTIVE encontrada | `policyId=POL_ACTIVA` | `200`, header `ETag` presente, `status=ACTIVE` |
| TC-POL-041 | Póliza CANCELLED de solo lectura | `policyId=POL_CANCELADA` | `200`, `status=CANCELLED` |
| TC-POL-042 | Póliza inexistente | `policyId=POL-2000-999999` | `404` |
| TC-POL-043 | Formato `policyId` inválido | `policyId=POLIZA-123` | `400` |

---

### 4.4 `PATCH /policies/{policyId}` — Modificar póliza

| ID | Regla | Descripción | Entrada clave | Resultado esperado |
|----|-------|-------------|---------------|--------------------|
| TC-POL-050 | RN-POL-06 | Actualizar email de contacto | `{"contact":{"email":"nuevo@example.com"}}`, `If-Match` correcto | `200`, email actualizado |
| TC-POL-051 | RN-POL-06 | Actualizar phone de contacto | `{"contact":{"phone":"+50688881111"}}` | `200` |
| TC-POL-052 | RN-POL-06 | Actualizar address | `{"contact":{"address":{...}}}` | `200` |
| TC-POL-053 | RN-COT-09 | Agregar cobertura adicional recalcula prima prorrateada | `{"additionalCoverages":["THEFT","GLASS"]}` | `200`, `premium` recalculada |
| TC-POL-054 | RN-POL-09 | No se modifica póliza CANCELLED | `policyId=POL_CANCELADA` | `422`, `code=RN-POL-09` |
| TC-POL-055 | RN-POL-09 | No se modifica póliza EXPIRED | `policyId=POL_VENCIDA` | `422`, `code=RN-POL-09` |
| TC-POL-056 | — | Falta header `If-Match` | omitir `If-Match` | `428` |
| TC-POL-057 | — | `If-Match` con ETag obsoleto | ETag incorrecto | `412` |
| TC-POL-058 | — | Cuerpo vacío (`{}` o `minProperties` no satisfecho) | `{}` | `400` |
| TC-POL-059 | — | `Content-Type: application/merge-patch+json` correcto | — | `200` (verificar que ACE acepta este media type) |
| TC-POL-060 | — | `Content-Type: application/json` rechazado | `Content-Type: application/json` | `415` |

---

### 4.5 `POST /policies/{policyId}/cancellation` — Cancelar póliza

| ID | Regla | Descripción | Entrada clave | Resultado esperado |
|----|-------|-------------|---------------|--------------------|
| TC-POL-070 | RN-POL-07 | Cancelación normal, reembolso con penalidad 10% | `policyId=POL_ACTIVA` (> 15 días activa), razón `CUSTOMER_REQUEST` | `200`, `refundAmount = unconsumedPremium * 0.90` |
| TC-POL-071 | RN-POL-07 | Cancelación dentro de primeros 15 días, sin penalidad | póliza con `startDate <= hoy-14` días | `200`, `penalty=0.00` |
| TC-POL-072 | RN-POL-07 | Reembolso prorrateado por días no consumidos | verificar `unconsumedPremium` proporcional | `200`, cálculo correcto de días restantes |
| TC-POL-073 | RN-POL-08 | No cancelar si hay siniestro UNDER_REVIEW | póliza con `CLM_UNDER_REVIEW` activo | `422`, `code=RN-POL-08` |
| TC-POL-074 | RN-POL-08 | No cancelar si hay siniestro APPROVED | póliza con siniestro en `APPROVED` | `422`, `code=RN-POL-08` |
| TC-POL-075 | — | `effectiveDate` anterior a hoy | `effectiveDate=ayer` | `422` |
| TC-POL-076 | — | `effectiveDate` posterior a `endDate` | `effectiveDate=endDate+1 día` | `422` |
| TC-POL-077 | — | Cancelar póliza ya CANCELLED | `policyId=POL_CANCELADA` | `409` |
| TC-POL-078 | — | Idempotencia en cancelación | mismo `Idempotency-Key` | `200`, respuesta idéntica |

---

### 4.6 `GET /policies/{policyId}/claims` — Listar siniestros de una póliza

| ID | Descripción | Entrada | Resultado esperado |
|----|-------------|---------|---------------------|
| TC-POL-080 | Lista de siniestros de póliza activa | `policyId=POL_ACTIVA` | `200`, array de `Claim` |
| TC-POL-081 | Filtro por `status=SUBMITTED` | `?status=SUBMITTED` | `200`, todos SUBMITTED |
| TC-POL-082 | Póliza sin siniestros | póliza sin claims | `200`, `items=[]` |
| TC-POL-083 | `policyId` inexistente | id inválido | `404` |

---

## 5. Pruebas unitarias — Siniestros (`/claims`)

### 5.1 `POST /claims` — Reportar siniestro

| ID | Regla | Descripción | Entrada clave | Resultado esperado |
|----|-------|-------------|---------------|--------------------|
| TC-SIN-001 | RN-SIN-01/02 | Siniestro válido sobre póliza ACTIVE, fecha dentro de vigencia | `policyId=POL_ACTIVA`, `incidentDate=2026-11-15`, dentro de vigencia | `201`, `status=SUBMITTED`, header `Location` |
| TC-SIN-002 | RN-SIN-01 | Siniestro sobre póliza CANCELLED | `policyId=POL_CANCELADA` | `422`, `code=RN-SIN-01` |
| TC-SIN-003 | RN-SIN-01 | Siniestro sobre póliza EXPIRED | `policyId=POL_VENCIDA` | `422`, `code=RN-SIN-01` |
| TC-SIN-004 | RN-SIN-02 | `incidentDate` futura | `incidentDate=mañana` | `422`, `code=RN-SIN-02` |
| TC-SIN-005 | RN-SIN-02 | `incidentDate` anterior al `startDate` de la póliza | `incidentDate=startDate-1 día` | `422`, `code=RN-SIN-02` |
| TC-SIN-006 | RN-SIN-02 | `incidentDate` posterior al `endDate` de la póliza | `incidentDate=endDate+1 día` | `422`, `code=RN-SIN-02` |
| TC-SIN-007 | RN-SIN-03 | Reporte fuera del plazo de 30 días | `incidentDate=hoy-31 días` | `422`, `code=RN-SIN-03` |
| TC-SIN-008 | RN-SIN-04 | `claimedAmount` supera `insuredValue` | `claimedAmount > insuredValue` | `422`, `code=RN-SIN-04` |
| TC-SIN-009 | RN-SIN-05 | Cobertura no contratada en la póliza | `coverageType` no está en `policy.coverages` | `422`, `code=RN-SIN-05` |
| TC-SIN-010 | RN-SIN-10 | 2.º siniestro abierto mismo tipo de cobertura | mismo `coverageType`, otro siniestro SUBMITTED | `422`, `code=RN-SIN-10` |
| TC-SIN-011 | — | `description` menor a 20 caracteres | `description=Choque` | `400` |
| TC-SIN-012 | — | `claimedAmount=0` | `claimedAmount=0.00` | `400` (minimum=0.01) |
| TC-SIN-013 | — | `policyId` inexistente | id inválido | `404` |
| TC-SIN-014 | — | Idempotencia: misma clave | repetir POST | `201`, respuesta idéntica |

---

### 5.2 `GET /claims/{claimId}` — Consultar siniestro

| ID | Descripción | Entrada | Resultado esperado |
|----|-------------|---------|---------------------|
| TC-SIN-020 | Siniestro SUBMITTED encontrado | `claimId=CLM_SUBMITTED` | `200`, `status=SUBMITTED` |
| TC-SIN-021 | Siniestro APPROVED con `approvedAmount` y `payoutAmount` | `claimId=CLM_APPROVED` | `200`, `payoutAmount = min(approvedAmount, insuredValue) - deductible` |
| TC-SIN-022 | Payout Auto: deducible 500 USD aplicado | Auto claim APPROVED, `approvedAmount=3200` | `200`, `payoutAmount=2700.00` |
| TC-SIN-023 | Payout Hogar: deducible 300 USD aplicado | Home claim APPROVED, `approvedAmount=5000` | `200`, `payoutAmount=4700.00` |
| TC-SIN-024 | `claimId` inexistente | `CLM-2000-999999` | `404` |
| TC-SIN-025 | Formato `claimId` inválido | `CLM-26-10` | `400` |

---

### 5.3 `POST /claims/{claimId}/documents` — Adjuntar documento

| ID | Regla | Descripción | Entrada clave | Resultado esperado |
|----|-------|-------------|---------------|--------------------|
| TC-SIN-030 | RN-SIN-08 | Adjuntar PDF válido (< 5 MB), siniestro SUBMITTED | `file=report.pdf`, `documentType=POLICE_REPORT` | `201`, `contentType=application/pdf` |
| TC-SIN-031 | — | Adjuntar imagen JPEG válida | `file=photo.jpg`, `documentType=PHOTO` | `201`, `contentType=image/jpeg` |
| TC-SIN-032 | — | Adjuntar imagen PNG válida | `file=evidence.png`, `documentType=PHOTO` | `201`, `contentType=image/png` |
| TC-SIN-033 | — | Archivo mayor a 5 MB rechazado | `file=grande.pdf` (5.1 MB) | `413` |
| TC-SIN-034 | — | Tipo MIME no permitido (ej. DOCX) | `file=informe.docx` | `415` |
| TC-SIN-035 | — | Siniestro en estado APPROVED (no permitido) | `claimId=CLM_APPROVED` | `422` |
| TC-SIN-036 | — | Siniestro en estado REJECTED (no permitido) | `claimId` con status REJECTED | `422` |
| TC-SIN-037 | — | Adjuntar 11.º documento (máximo 10) | 10 documentos previos existentes | `409` |
| TC-SIN-038 | RN-SIN-08 | Con ≥ 2 docs, siniestro > 10,000 puede pasar a UNDER_REVIEW | flujo completo con cambio de estado | `200` en cambio de estado |

---

### 5.4 `PUT /claims/{claimId}/status` — Cambiar estado siniestro

| ID | Regla | Descripción | Entrada clave | Resultado esperado |
|----|-------|-------------|---------------|--------------------|
| TC-SIN-040 | RN-SIN-07 | SUBMITTED → UNDER_REVIEW | `status=UNDER_REVIEW`, TOKEN_ADJUSTER | `200`, `status=UNDER_REVIEW` |
| TC-SIN-041 | RN-SIN-07 | UNDER_REVIEW → APPROVED | `status=APPROVED`, `approvedAmount=2900`, TOKEN_ADJUSTER | `200`, `payoutAmount` calculado |
| TC-SIN-042 | RN-SIN-07 | UNDER_REVIEW → REJECTED | `status=REJECTED`, `rejectionReason=NOT_COVERED`, TOKEN_ADJUSTER | `200`, `status=REJECTED` |
| TC-SIN-043 | RN-SIN-07 | APPROVED → PAID | `status=PAID`, TOKEN_ADJUSTER | `200`, `status=PAID` |
| TC-SIN-044 | RN-SIN-07 | Transición inválida: SUBMITTED → PAID | `status=PAID` desde SUBMITTED | `422` |
| TC-SIN-045 | RN-SIN-07 | Transición inválida: REJECTED → APPROVED | `status=APPROVED` desde REJECTED | `422` |
| TC-SIN-046 | RN-SIN-09 | Usuario sin rol ADJUSTER intenta cambiar estado | TOKEN_CLAIMS_RW (sin claims:adjust) | `403` |
| TC-SIN-047 | RN-SIN-08 | > 10,000 sin 2 documentos no pasa a UNDER_REVIEW | `claimedAmount=10001`, 1 documento | `422`, `code=RN-SIN-08` |
| TC-SIN-048 | RN-SIN-06 | `approvedAmount` supera `claimedAmount` | `approvedAmount > claimedAmount` | `422` |
| TC-SIN-049 | — | APPROVED sin `approvedAmount` | `status=APPROVED`, omitir `approvedAmount` | `422` |
| TC-SIN-050 | — | REJECTED sin `rejectionReason` | `status=REJECTED`, omitir `rejectionReason` | `422` |
| TC-SIN-051 | — | `claimId` inexistente | id inválido | `404` |

---

## 6. Pruebas de seguridad transversales

Aplicables a todos los endpoints:

| ID | Descripción | Resultado esperado |
|----|-------------|---------------------|
| TC-SEC-001 | Solicitud sin header `Authorization` | `401`, `code` en Problem |
| TC-SEC-002 | Token JWT vencido | `401` |
| TC-SEC-003 | Token JWT con firma inválida | `401` |
| TC-SEC-004 | Token con scope insuficiente (ej. `quotes:read` en `POST /quotes`) | `403` |
| TC-SEC-005 | Token con scope de otro módulo (ej. `claims:write` en `POST /policies`) | `403` |
| TC-SEC-006 | Acceso a recurso de otro cliente (póliza de otro `nationalId`) | `403` |
| TC-SEC-007 | Verificar que respuestas de error no expongan stack trace | cuerpo es RFC 7807, sin detalles internos |

---

## 7. Pruebas de idempotencia y control de concurrencia

| ID | Descripción | Resultado esperado |
|----|-------------|---------------------|
| TC-IMP-001 | `Idempotency-Key` válida: UUID v4 bien formado | acepta y procesa normalmente |
| TC-IMP-002 | `Idempotency-Key` inválida (no UUID) | `400` |
| TC-IMP-003 | Misma `Idempotency-Key` + mismo cuerpo en `POST /quotes` | `201`, respuesta cacheada (no duplica) |
| TC-IMP-004 | Misma `Idempotency-Key` + cuerpo diferente en `POST /quotes` | `409` |
| TC-IMP-005 | Misma `Idempotency-Key` + mismo cuerpo en `POST /policies` | `201`, respuesta idéntica |
| TC-IMP-006 | Misma `Idempotency-Key` + mismo cuerpo en `POST /claims` | `201`, respuesta idéntica |
| TC-IMP-007 | `PATCH /policies` con `If-Match` correcto | `200` |
| TC-IMP-008 | `PATCH /policies` con `If-Match` obsoleto (concurrencia) | `412` |
| TC-IMP-009 | `PATCH /policies` sin `If-Match` | `428` |
| TC-IMP-010 | Dos `PATCH` concurrentes sobre la misma póliza | segundo recibe `412` |

---

## 8. Pruebas de paginación y filtros

| ID | Descripción | Resultado esperado |
|----|-------------|---------------------|
| TC-PAG-001 | `page=1`, `pageSize=20` por defecto | `200`, `page=1`, `pageSize=20` |
| TC-PAG-002 | `pageSize=100` (máximo permitido) | `200` |
| TC-PAG-003 | `page` más allá del total de páginas | `200`, `items=[]` |
| TC-PAG-004 | `page=0` inválido | `400` (minimum=1) |
| TC-PAG-005 | `pageSize=0` inválido | `400` (minimum=1) |
| TC-PAG-006 | Respuesta incluye `totalItems`, `totalPages`, `page`, `pageSize` | `200`, todos los campos presentes |
| TC-PAG-007 | `totalPages = ceil(totalItems / pageSize)` | consistencia matemática |

---

## 9. Plan de pruebas de carga

### 9.1 Objetivos y SLAs

| Métrica | Objetivo |
|---------|----------|
| Throughput nominal | 100 req/min por cliente (límite de API) |
| Latencia P50 | ≤ 300 ms |
| Latencia P95 | ≤ 800 ms |
| Latencia P99 | ≤ 1,500 ms |
| Tasa de error bajo carga normal | < 0.1% |
| Tasa de error bajo pico | < 1% (excluyendo 429 esperados) |
| Verificación `429 Too Many Requests` | Al superar 100 req/min, responde 429 con `Retry-After` |

### 9.2 Escenarios de carga

#### Escenario LC-01 — Carga base (smoke)

**Propósito:** Verificar que el servicio responde correctamente con tráfico mínimo antes de cualquier prueba de mayor escala.

| Parámetro | Valor |
|-----------|-------|
| Usuarios virtuales (VUs) | 5 |
| Duración | 2 minutos |
| Endpoints | `POST /quotes`, `GET /quotes/{quoteId}` |
| Tasa objetivo | 10 req/min |
| Criterio de éxito | 0 errores, P95 ≤ 500 ms |

#### Escenario LC-02 — Carga nominal (steady state)

**Propósito:** Validar el comportamiento estable bajo la carga operacional esperada.

| Parámetro | Valor |
|-----------|-------|
| Usuarios virtuales (VUs) | 20 |
| Ramp-up | 0 → 20 VUs en 1 minuto |
| Duración estable | 10 minutos |
| Endpoints | Todos los endpoints (distribución por peso) |
| Tasa objetivo | 80 req/min total |

**Distribución de endpoints:**

| Endpoint | % de solicitudes |
|----------|-----------------|
| `POST /quotes` | 25% |
| `GET /quotes/{quoteId}` | 15% |
| `POST /policies` | 10% |
| `GET /policies` | 15% |
| `GET /policies/{policyId}` | 10% |
| `PATCH /policies/{policyId}` | 5% |
| `POST /claims` | 10% |
| `GET /claims/{claimId}` | 7% |
| `PUT /claims/{claimId}/status` | 3% |

| Criterio de éxito | Valor |
|-------------------|-------|
| Error rate | < 0.1% |
| P95 latencia | ≤ 800 ms |
| Throughput | ≥ 75 req/min sostenido |

#### Escenario LC-03 — Pico de tráfico (spike)

**Propósito:** Validar la resiliencia ante aumentos abruptos de tráfico.

| Parámetro | Valor |
|-----------|-------|
| VUs fase 1 (normal) | 20 VUs / 2 min |
| VUs fase 2 (pico) | 60 VUs / 3 min (aumento súbito) |
| VUs fase 3 (recuperación) | 20 VUs / 2 min |
| Endpoints | `POST /quotes`, `POST /policies`, `POST /claims` |

| Criterio de éxito | Valor |
|-------------------|-------|
| Durante el pico: errores ≠ 429 | < 1% |
| Los 429 incluyen `Retry-After` | 100% |
| P95 durante pico | ≤ 1,500 ms |
| Recuperación a P95 ≤ 800 ms | Dentro de 60 s post-pico |

#### Escenario LC-04 — Límite de tasa (rate limit)

**Propósito:** Verificar que el throttling a 100 req/min funciona correctamente en ACE v13.

| Parámetro | Valor |
|-----------|-------|
| VUs | 10 (mismo clientId) |
| Tasa inyectada | 120 req/min (supera límite) |
| Duración | 3 minutos |
| Endpoints | `GET /quotes/{quoteId}` (lectura ligera) |

| Criterio de éxito | Valor |
|-------------------|-------|
| Solicitudes 1–100 en el primer minuto | `200` o `2xx` |
| Solicitudes 101+ en el primer minuto | `429` con `Retry-After` presente |
| Después de `Retry-After` segundos, se permite de nuevo | `2xx` |

#### Escenario LC-05 — Resistencia (soak test)

**Propósito:** Detectar memory leaks, saturación de conexiones o degradación progresiva en ACE v13.

| Parámetro | Valor |
|-----------|-------|
| VUs | 15 |
| Duración | 60 minutos |
| Endpoints | Mix de lectura y escritura (misma distribución LC-02) |

| Criterio de éxito | Valor |
|-------------------|-------|
| Error rate estable | < 0.1% durante toda la prueba |
| P95 no se degrada | Variación ≤ 20% comparado con primeros 5 min |
| Sin memory leak observable | Memoria ACE v13 estable (monitorizar con IBM MQ/ACE admin) |

#### Escenario LC-06 — Flujo end-to-end de carga

**Propósito:** Simular el flujo realista completo: cotizar → emitir → reportar siniestro.

```
Virtual User Flow:
  1. POST /quotes           (cotización Auto)
  2. GET  /quotes/{quoteId} (verificar QUOTED)
  3. POST /policies         (emitir desde cotización)
  4. GET  /policies/{id}    (capturar ETag)
  5. POST /claims           (reportar siniestro)
  6. POST /claims/{id}/documents  (adjuntar PDF)
  7. PUT  /claims/{id}/status     (ADJUSTER: UNDER_REVIEW)
```

| Parámetro | Valor |
|-----------|-------|
| VUs | 10 |
| Iteraciones totales | 200 flujos completos |
| Duración estimada | 15 minutos |

| Criterio de éxito | Valor |
|-------------------|-------|
| Flujos completados sin error | ≥ 98% |
| Tiempo total por flujo P95 | ≤ 5,000 ms |

### 9.3 Configuración de k6 (referencia)

```javascript
// k6 — Escenario LC-02 (carga nominal)
import http from 'k6/http';
import { check, sleep } from 'k6';

const BASE_URL = 'https://api-test.seguros-aurora.example/v1';
const TOKEN    = __ENV.TOKEN_QUOTES_RW;

export const options = {
  stages: [
    { duration: '1m', target: 20 },   // ramp-up
    { duration: '10m', target: 20 },  // steady state
    { duration: '1m', target: 0 },    // ramp-down
  ],
  thresholds: {
    http_req_duration: ['p(95)<800'],
    http_req_failed:   ['rate<0.001'],
  },
};

export default function () {
  const headers = {
    'Authorization': `Bearer ${TOKEN}`,
    'Content-Type':  'application/json',
  };

  // POST /quotes
  const quoteBody = JSON.stringify({
    productType: 'AUTO',
    applicant: {
      firstName: 'Test', lastName: 'User',
      nationalId: '1-2345-6789', birthDate: '1990-05-10',
      email: 'test@example.com', phone: '+50688880000'
    },
    vehicle: {
      plate: 'XYZ123', make: 'Toyota', model: 'Yaris',
      year: 2020, insuredValue: 15000
    },
    claimsLast5Years: 0,
    paymentFrequency: 'MONTHLY',
  });

  const res = http.post(`${BASE_URL}/quotes`, quoteBody, { headers });
  check(res, {
    'POST /quotes → 201': (r) => r.status === 201,
    'quoteId presente':   (r) => JSON.parse(r.body).quoteId !== undefined,
  });

  sleep(1);
}
```

### 9.4 Configuración ACE v13 para pruebas de carga

| Componente ACE v13 | Configuración recomendada para pruebas |
|--------------------|----------------------------------------|
| Integration Server | Mínimo 2 réplicas activas durante LC-03/LC-04 |
| `threadPoolSize` | Ajustar a 50 threads para escenario pico |
| Rate Limiting Policy | Configurar `RateLimitPolicy` en ACE con 100 req/min por `client_id` |
| Logging | Desactivar logging de payload en pruebas de carga (impacto en latencia) |
| ACE Admin REST API | Monitorizar `statistics/threads` y `statistics/resource` durante soak |
| Health check | `GET /apiv2/servers/{server}/health` debe responder `healthy` durante toda la prueba |

---

## 10. Criterios de aceptación y métricas

### 10.1 Criterios de aceptación — Pruebas unitarias

| Criterio | Umbral |
|----------|--------|
| Casos de prueba ejecutados | 100% |
| Casos de prueba pasados | ≥ 95% |
| Cobertura de reglas de negocio (RN-COT, RN-POL, RN-SIN) | 100% de RNs con al menos 1 TC positivo y 1 negativo |
| Respuestas de error con formato RFC 7807 válido | 100% de errores 4xx/5xx |
| Cabeceras `Location` en respuestas 201 | 100% de POSTs exitosos |
| `ETag` en `GET /policies/{id}` | 100% |

### 10.2 Criterios de aceptación — Pruebas de carga

| Escenario | Criterio obligatorio |
|-----------|----------------------|
| LC-01 (smoke) | 0 errores, P95 ≤ 500 ms |
| LC-02 (nominal) | Error rate < 0.1%, P95 ≤ 800 ms |
| LC-03 (spike) | Recuperación dentro de 60 s, 429s con `Retry-After` |
| LC-04 (rate limit) | 429 en solicitud 101+, `Retry-After` siempre presente |
| LC-05 (soak) | Sin degradación P95 > 20%, sin memory leak |
| LC-06 (e2e) | ≥ 98% flujos completos, P95 flujo ≤ 5 s |

### 10.3 Métricas de monitoreo durante carga (ACE v13)

- CPU Integration Server: < 70% promedio, < 90% pico
- Memoria JVM: sin crecimiento sostenido (soak test)
- Cola de mensajes MQ (si aplica): profundidad < 100 mensajes
- Conexiones HTTP activas: dentro del pool configurado
- Tasa de GC JVM: < 5% del tiempo

---

## 11. Herramientas y configuración ACE v13

### 11.1 Herramientas recomendadas

| Propósito | Herramienta |
|-----------|-------------|
| Pruebas unitarias REST | **Postman** (colección) + **Newman** (CI/CD) |
| Pruebas de carga | **k6** (Grafana k6) |
| Validación de esquema OpenAPI | **openapi-schema-validator** / `oas-tools` |
| Monitoreo ACE en tiempo real | **IBM App Connect Enterprise Dashboard** / ACE Admin REST API |
| Reporte de resultados | k6 Cloud o InfluxDB + Grafana |
| Generación de tokens JWT de prueba | **Keycloak** (entorno de pruebas) o `jwt.io` |

### 11.2 Proyectos ACE v13 asociados

Los casos de prueba de integración deben validarse contra el Integration Server de ACE v13 que expone el servicio. Se recomienda:

1. Crear un **ACE Test Project** (`seguros-aurora-test`) con subflows de prueba para cada operación.
2. Usar el nodo **HTTPRequest** con variables de entorno para la URL base (`{BASE_URL}`).
3. Registrar el **API de Seguros Aurora** en el catálogo de APIs de ACE v13 usando el `seguros-api.openapi.yaml` como contrato.
4. Validar la política de seguridad JWT en ACE mediante el nodo **Validate** con el esquema del token.
5. Configurar la **Rate Limit Policy** (`RateLimitType=WINDOW`, `limit=100`, `interval=60s`) y verificar que el flujo devuelve 429 con el header `Retry-After`.

### 11.3 Variables de entorno para Postman/k6

```
BASE_URL          = https://api-test.seguros-aurora.example/v1
TOKEN_QUOTES_RW   = <JWT con scopes: quotes:read quotes:write>
TOKEN_POLICIES_RW = <JWT con scopes: policies:read policies:write>
TOKEN_CLAIMS_RW   = <JWT con scopes: claims:read claims:write>
TOKEN_ADJUSTER    = <JWT con scopes: claims:read claims:write claims:adjust, rol: ADJUSTER>
TOKEN_INVALID     = eyJhbGciOiJub25lIn0.e30.
QUOTE_VIGENTE     = Q-20261115-000001
POL_ACTIVA        = POL-2026-000045
CLM_SUBMITTED     = CLM-2026-000010
```

---

*Plan generado para IBM App Connect Enterprise v13 | Seguros Aurora API v1.0.0*
