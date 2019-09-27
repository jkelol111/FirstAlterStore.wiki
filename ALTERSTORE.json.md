## The **`ALTERSTORE.json`** file

### What does this file do?

`ALTERSTORE.json` is the file that gets read by the client during the first time a store is added to the client, or during store refreshes. It shows:

- The client version that could access the store (`compat_client_version`).

- The name of the store (`store_name`).

- The names of store owners (`store_owners`).

- The store's brief description (`store_description`).

- The types of restricted components that exist inside the store (`store_restricted`).

It is (obviously) a JSON file.

### Fields documentation

**`compat_client_version`**

Type: String

Compatible values: "v1"

Description: The client version that could access the store.

Example: "v1"


**`store_name`**

Type: String

Description: The name of the store.

Example: "iAKStore"


**`store_owners`**

Type: Array

Description: The names of store owners.

Example: ["jkelol111", "bhackersmod", "someone2"]


**`store_description`**

Type: String

Description: The store's brief description.

Example: "Homebrew apps for your KaiOS phones."


**`store_restricted`**

Type: Array

Compatible values: "ads", "non_free_net", "non_free_apps", "undetermined_license"

Description: The types of restricted components that exist inside the store.

Example: ["non_free_net", "ads"]