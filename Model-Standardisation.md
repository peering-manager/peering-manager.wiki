# Model Standardisation

All models should propose some actions for fields when adding/editing/filtering them. A standard for each model must be defined and implemented properly in the code.

For each model, we have to decide if a field should appear when adding/editing, bulk editing and filtering. This will be listed in table. The convention is the following:

  * :question: (code `:question:`), we don't know yet
  * :x: (code `:x:`), should not appear
  * :white_check_mark: (code `:white_check_mark:`), should appear
  * :+1: (code: `:+1:`), appearing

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

#### BGPGroup

| Field Name                                     | Add/Edit   | Bulk Edit  | Filter By  |
| ---------------------------------------------- | ---------- | ---------- | ---------- |
| `name`                                         | :question: | :question: | :question: |
| `slug`                                         | :question: | :question: | :question: |
| `comment`                                      | :question: | :question: | :question: |
| `import_routing_policies`                      | :question: | :question: | :question: |
| `export_routing_policies`                      | :question: | :question: | :question: |
| `communities`                                  | :question: | :question: | :question: |
| `check_bgp_session_states`                     | :question: | :question: | :question: |
| `bgp_session_states_update`                    | :question: | :question: | :question: |

#### Community

| Field Name | Add/Edit | Bulk Edit          | Filter By           |
| ---------- | -------- | ------------------ | ------------------- |
| `name`     | :+1:     | :x:                | :+1: (via q filter) |
| `value`    | :+1:     | :x:                | :+1: (via q filter) |
| `type`     | :+1:     | :+1:               | :+1:                |
| `comments` | :+1:     | :+1:               | :+1: (via q filter) |
| `tags`     | :+1:     | :white_check_mark: | :white_check_mark:  |

#### DirectPeeringSession

| Field Name                                     | Add/Edit   | Bulk Edit  | Filter By  |
| ---------------------------------------------- | ---------- | ---------- | ---------- |
| `name`                                         | :question: | :question: | :question: |
| `slug`                                         | :question: | :question: | :question: |
| `comment`                                      | :question: | :question: | :question: |
| `import_routing_policies`                      | :question: | :question: | :question: |
| `export_routing_policies`                      | :question: | :question: | :question: |
| `communities`                                  | :question: | :question: | :question: |
| `check_bgp_session_states`                     | :question: | :question: | :question: |
| `bgp_session_states_update`                    | :question: | :question: | :question: |
| `peeringdb_id`                                 | :question: | :question: | :question: |
| `ipv6_address`                                 | :question: | :question: | :question: |
| `ipv4_address`                                 | :question: | :question: | :question: |
| `router`                                       | :question: | :question: | :question: |
| `autonomous_system`                            | :question: | :question: | :question: |
| `ip_address`                                   | :question: | :question: | :question: |
| `password`                                     | :question: | :question: | :question: |
| `multihop_ttl`                                 | :question: | :question: | :question: |
| `enabled`                                      | :question: | :question: | :question: |
| `import_routing_policies`                      | :question: | :question: | :question: |
| `export_routing_policies`                      | :question: | :question: | :question: |
| `bgp_state`                                    | :question: | :question: | :question: |
| `received_prefix_count`                        | :question: | :question: | :question: |
| `advertised_prefix_count`                      | :question: | :question: | :question: |
| `last_established_state`                       | :question: | :question: | :question: |
| `comment`                                      | :question: | :question: | :question: |
| `local_asn`                                    | :question: | :question: | :question: |
| `bgp_group`                                    | :question: | :question: | :question: |
| `relationship`                                 | :question: | :question: | :question: |
| `router`                                       | :question: | :question: | :question: |

#### InternetExchange

| Field Name                                     | Add/Edit   | Bulk Edit  | Filter By  |
| ---------------------------------------------- | ---------- | ---------- | ---------- |
| `name`                                         | :question: | :question: | :question: |
| `slug`                                         | :question: | :question: | :question: |
| `comment`                                      | :question: | :question: | :question: |
| `import_routing_policies`                      | :question: | :question: | :question: |
| `export_routing_policies`                      | :question: | :question: | :question: |
| `communities`                                  | :question: | :question: | :question: |
| `check_bgp_session_states`                     | :question: | :question: | :question: |
| `bgp_session_states_update`                    | :question: | :question: | :question: |
| `peeringdb_id`                                 | :question: | :question: | :question: |
| `ipv6_address`                                 | :question: | :question: | :question: |
| `ipv4_address`                                 | :question: | :question: | :question: |
| `router`                                       | :question: | :question: | :question: |

#### InternetExchangePeeringSession

| Field Name                                     | Add/Edit   | Bulk Edit  | Filter By  |
| ---------------------------------------------- | ---------- | ---------- | ---------- |
| `name`                                         | :question: | :question: | :question: |
| `slug`                                         | :question: | :question: | :question: |
| `comment`                                      | :question: | :question: | :question: |
| `import_routing_policies`                      | :question: | :question: | :question: |
| `export_routing_policies`                      | :question: | :question: | :question: |
| `communities`                                  | :question: | :question: | :question: |
| `check_bgp_session_states`                     | :question: | :question: | :question: |
| `bgp_session_states_update`                    | :question: | :question: | :question: |
| `peeringdb_id`                                 | :question: | :question: | :question: |
| `ipv6_address`                                 | :question: | :question: | :question: |
| `ipv4_address`                                 | :question: | :question: | :question: |
| `router`                                       | :question: | :question: | :question: |
| `autonomous_system`                            | :question: | :question: | :question: |
| `ip_address`                                   | :question: | :question: | :question: |
| `password`                                     | :question: | :question: | :question: |
| `multihop_ttl`                                 | :question: | :question: | :question: |
| `enabled`                                      | :question: | :question: | :question: |
| `import_routing_policies`                      | :question: | :question: | :question: |
| `export_routing_policies`                      | :question: | :question: | :question: |
| `bgp_state`                                    | :question: | :question: | :question: |
| `received_prefix_count`                        | :question: | :question: | :question: |
| `advertised_prefix_count`                      | :question: | :question: | :question: |
| `last_established_state`                       | :question: | :question: | :question: |
| `comment`                                      | :question: | :question: | :question: |
| `internet_exchange`                            | :question: | :question: | :question: |
| `is_route_server`                              | :question: | :question: | :question: |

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

| Field Name       | Add/Edit | Bulk Edit          | Filter By           |
| ---------------- | -------- | ------------------ | ------------------- |
| `name`           | :+1:     | :x:                | :+1: (via q filter) |
| `slug `          | :+1:     | :x:                | :+1: (via q filter) |
| `type`           | :+1:     | :+1:               | :+1:                |
| `weight`         | :+1:     | :+1:               | :+1:                |
| `address_family` | :+1:     | :+1:               | :+1:                |
| `comments`       | :+1:     | :+1:               | :+1: (via q filter) |
| `tags`           | :+1:     | :white_check_mark: | :white_check_mark:  |

#### Template

| Field Name  | Add/Edit | Bulk Edit | Filter By           |
| ----------- | -------- | --------- | ------------------- |
| `name`      | :+1:     | :x:       | :+1: (via q filter) |
| `type`      | :+1:     | :x:       | :+1:                |
| `template ` | :+1:     | :x:       | :+1: (via q filter) |
| `comments`  | :+1:     | :x:       | :+1: (via q filter) |
| `tags`      | :+1:     | :x:       | :white_check_mark:  |