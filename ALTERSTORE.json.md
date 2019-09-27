## The **`ALTERSTORE.json`** file

### What does this file do?

`ALTERSTORE.json` is the file that gets read by the client during the first time the repository is added to the client, or during repository refreshes. It shows:

- The client version that could access the repository (`compat_client_version`).

- The names of repository owners (`store_owners`).

- The repository's brief description (`store_description`).

- The types of restricted components that exist inside the repository (`store_restricted`).

It is (obviously) a JSON file.

### Documentation

**`compat_client_version`**

Type: String

Compatible values: "v1"

Description: The client version that could access the repository.

Example: "v1"


**`store_owners`**

Type: Array

Description: The names of repository owners.

Example: ["jkelol111", "bhackersmod", "someone2"]


**`store_description`**

Type: String

Description: The repository's brief description.

Example: "Homebrew apps for your KaiOS phones."


**`store_restricted`**

Type: Array

Compatible values: "ads", "non_free_net", "non_free_apps", "undetermined_license"

Description: The types of restricted components that exist inside the repository.

Example: ["non_free_net", "ads"]