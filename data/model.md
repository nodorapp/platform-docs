# Data model

| Entity | Key fields | Relationship |
| --- | --- | --- |
| organizations | name, tax\_id, stripe\_customer\_id, settings (jsonb), deleted\_at | — |
| users | email, firebase\_uid, display\_name, phone, deleted\_at | — |
| permissions | key (e.g. project.create), scope (organization/project), description | fixed catalog, no organization |
| roles | name, scope (organization/project), organization\_id (NULL = system role), is\_system, is\_owner | organization (if custom) |
| role\_permissions | — | role + permission |
| org\_memberships | role\_id | organization + user |
| projects | name, address (jsonb), geolocation, historical progress | belongs to an organization |
| project\_organizations | ceiling\_role\_id (ceiling, formerly access\_level) | organizations linked to a project |
| project\_memberships | role\_id, project\_organization\_id (access ceiling) | user + project + organization |
| observations | kind, comment, geolocation, classification | project |
| media\_assets | storage\_key, mime\_type, size\_bytes, checksum, status (pending/available) | observation, document, ticket, etc. (polymorphic) |
| documents | title, category, type (premium) | project |
| checklist\_templates | name, norm, is\_master, premium, stripe\_price\_id, root\_uuid/parent\_uuid/version/is\_current | organization (or platform if is\_master) |
| checklists | location, finished, template\_version\_id (fixed), root\_uuid/version/is\_current | project + template (fixed version) |
| checklist\_items | concept, passes, comment | checklist |
| minutes | topic, finished, root\_uuid/version/is\_current | project |
| minute\_points | point, conclusion | minute |
| minute\_participants | signed | minute + user |
| plans / plan\_features | projects\_limit, users\_limit, storage\_limit\_gb, photo\_limit, feature\_key/value | plan |
| subscriptions | plan\_id, stripe\_subscription\_id, status, current\_period\_end, cancel\_at\_period\_end, trial\_ends\_at | organization (1:1, source of truth for current state) |
| purchases | purchasable\_type/id (polymorphic), subscription\_id (optional), stripe\_payment\_intent\_id/invoice\_id, amount, currency, status | user + organization; append-only history (includes subscription charges) |
| usage\_counters | asset\_type, amount, used, purchase\_id (optional) | organization |
| webhook\_events | provider, event\_id (UNIQUE together) | none — global idempotency table for incoming webhooks |
| sessions | device\_info, refresh\_token\_hash, last\_used\_at, revoked\_at | user (1:1 with device) |
| device\_push\_tokens | fcm\_token, device\_id | user + device |
| sync\_sessions | status, manifest (jsonb), processed\_uuids, failed\_uuids | user |
| invites | email, role, project\_scopes (jsonb), token, expires\_at | organization/project |
| tickets | title, status | organization |
| ticket\_messages | message, author | ticket |
| audit\_log | action, diff | any entity |
| platform\_admins | platform role | user (outside organizations) |
