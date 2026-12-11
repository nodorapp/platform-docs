# Data model

| Entity | Key fields | Relationship |
| --- | --- | --- |
| organizations | name, tax\_id, stripe\_customer\_id, settings (jsonb), deleted\_at | — |
| users | email, firebase\_uid, display\_name, phone, deleted\_at | — |
| permissions | key (ej. project.create), scope (organization/project), description | catálogo fijo, sin organización |
| roles | name, scope (organization/project), organization\_id (NULL = rol de sistema), is\_system, is\_owner | organización (si es personalizado) |
| role\_permissions | — | rol + permiso |
| org\_memberships | role\_id | organización + usuario |
| projects | name, address (jsonb), geolocalización, progreso histórico | pertenece a una organización |
| project\_organizations | ceiling\_role\_id (techo, antes access\_level) | organizaciones vinculadas a un proyecto |
| project\_memberships | role\_id, project\_organization\_id (techo de acceso) | usuario + proyecto + organización |
| observations | tipo, comentario, geolocalización, clasificación | proyecto |
| media\_assets | storage\_key, mime\_type, size\_bytes, checksum, status (pending/available) | observación, documento, ticket, etc. (polimórfico) |
| documents | titulo, categoría, tipo (premium) | proyecto |
| checklist\_templates | nombre, norma, is\_master, premium, stripe\_price\_id, root\_uuid/parent\_uuid/version/is\_current | organización (o plataforma si is\_master) |
| checklists | ubicación, finalizado, template\_version\_id (fijo), root\_uuid/version/is\_current | proyecto + plantilla (versión fija) |
| checklist\_items | concepto, cumple, comentario | checklist |
| minutes | tema, finalizada, root\_uuid/version/is\_current | proyecto |
| minute\_points | punto, conclusión | minuta |
| minute\_participants | signed | minuta + usuario |
| plans / plan\_features | projects\_limit, users\_limit, storage\_limit\_gb, photo\_limit, feature\_key/valor | plan |
| subscriptions | plan\_id, stripe\_subscription\_id, status, current\_period\_end, cancel\_at\_period\_end, trial\_ends\_at | organización (1:1, fuente de verdad del estado actual) |
| purchases | purchasable\_type/id (polimórfico), subscription\_id (opcional), stripe\_payment\_intent\_id/invoice\_id, amount, currency, status | usuario + organización; historial append-only (incluye cargos de suscripción) |
| usage\_counters | asset\_type, amount, used, purchase\_id (opcional) | organización |
| sessions | device\_info, refresh\_token\_hash, last\_used\_at, revoked\_at | usuario (1:1 con dispositivo) |
| device\_push\_tokens | fcm\_token, device\_id | usuario + dispositivo |
| sync\_sessions | status, manifest (jsonb), processed\_uuids, failed\_uuids | usuario |
| invites | email, role, project\_scopes (jsonb), token, expires\_at | organización/proyecto |
| tickets | titulo, estado | organización |
| ticket\_messages | mensaje, autor | ticket |
| audit\_log | acción, diff | cualquier entidad |
| platform\_admins | rol de plataforma | usuario (fuera de organizaciones) |
