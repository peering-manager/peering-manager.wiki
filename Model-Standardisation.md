# Model Standardisation

All models should propose some actions for fields when adding/editing/filtering them. A standard for each model must be defined and implemented properly in the code.

For each model, we have to decide if a field should appear when adding/editing, bulk editing and filtering. This will be listed in table. The convention is the following:

  * :question: (code `:question:`), we don't know yet
  * :x: (code `:x:`), should not appear
  * :white_check_mark: (code `:white_check_mark:`), should appear

#### AutonomousSystem

| Field Name                                     | Add/Edit   | Bulk Edit  | Filter By  |
| ---------------------------------------------- | ---------- | ---------- | ---------- |
| `asn`                                          | :question: | :question: | :question: |
| `name`                                         | :question: | :question: | :question: |
| `contact_name`                                 | :question: | :question: | :question: |
| `contact_phone`                                | :question: | :question: | :question: |
| `contact_email`                                | :question: | :question: | :question: |
| `comment`                                      | :question: | :question: | :question: |
| `irr_as_set`                                   | :question: | :question: | :question: |
| `irr_as_set_peeringdb_sync`                    | :question: | :question: | :question: |
| `ipv6_max_prefixes`                            | :question: | :question: | :question: |
| `ipv6_max_prefixes_peeringdb_sync`             | :question: | :question: | :question: |
| `ipv4_max_prefixes`                            | :question: | :question: | :question: |
| `ipv4_max_prefixes_peeringdb_sync`             | :question: | :question: | :question: |
| `import_routing_policies`                      | :question: | :question: | :question: |
| `export_routing_policies`                      | :question: | :question: | :question: |
| `potential_internet_exchange_peering_sessions` | :question: | :question: | :question: |

#### Community

| Field Name | Add/Edit   | Bulk Edit  | Filter By  |
| ---------- | ---------- | ---------- | ---------- |
| `name`     | :question: | :question: | :question: |
| `value`    | :question: | :question: | :question: |
| `type`     | :question: | :question: | :question: |
| `comment`  | :question: | :question: | :question: |

#### ConfigurationTemplate

| Field Name  | Add/Edit   | Bulk Edit  | Filter By  |
| ----------- | ---------- | ---------- | ---------- |
| `name`      | :question: | :question: | :question: |
| `template ` | :question: | :question: | :question: |
| `comment`   | :question: | :question: | :question: |

#### Router

| Field Name          | Add/Edit   | Bulk Edit  | Filter By  |
| ------------------- | ---------- | ---------- | ---------- |
| `name`              | :question: | :question: | :question: |
| `hostname`          | :question: | :question: | :question: |
| `platform`          | :question: | :question: | :question: |
| `encrypt_passwords` | :question: | :question: | :question: |
| `comment`           | :question: | :question: | :question: |
| `netbox_device_id`  | :question: | :question: | :question: |
| `use_netbox`        | :question: | :question: | :question: |

#### RoutingPolicy

| Field Name       | Add/Edit   | Bulk Edit  | Filter By  |
| ---------------- | ---------- | ---------- | ---------- |
| `name`           | :question: | :question: | :question: |
| `slug `          | :question: | :question: | :question: |
| `type`           | :question: | :question: | :question: |
| `weight`         | :question: | :question: | :question: |
| `address_family` | :question: | :question: | :question: |
| `comment`        | :question: | :question: | :question: |