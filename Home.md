# Badger ORM Wiki

## Overview

Badger ORM is a lightweight Object-Relational Mapping (ORM) library for Go, built on top of the Badger key-value database. It simplifies data management by allowing developers to interact with their data using Go structs.

## Installation

To install Badger ORM, use the following command:

```bash
go get github.com/duds-fw/go-badger-orm/badgerorm
```

## Usage

### Initialization

```go
package main

import (
	"log"
	"github.com/duds-fw/go-badger-orm/badgerorm"
)

func main() {
	orm, err := badgerorm.NewBadgerORM("path/to/db")
	if err != nil {
		log.Fatalf("Failed to initialize BadgerORM: %v", err)
	}
	defer orm.Close()
}
```

## Features

### 1. CRUD Operations

**Save** : Store a record in the database.

**Function** : `Save(table string, key string, value interface{}, ttl time.Duration) error`

**Parameters** :

* `table`: The name of the table.
* `key`: The unique key for the record.
* `value`: The data to be stored.
* `ttl`: Time-to-live for the record.

**Example** :

```go
err := orm.Save("users", "1", User{Name: "Alice", Email: "alice@example.com"}, 0)
```

**Get** : Retrieve a record from the database.

**Function** : `Get(table string, key string) (interface{}, error)`

**Example** :

```go
user, err := orm.Get("users", "1")
```

**Delete** : Remove a record from the database.

**Function** : `Delete(table string, key string) error`

**Example** :

```go
err := orm.Delete("users", "1")
```

### 2. Indexing

**Index** : Create indexes for efficient querying.

**Function** : `Index(table string, indexKey string, recordKeys ...string) error`

**Example** :

```go
err := orm.Index("users", "alice@example.com", "1")
```

**QueryIndex** : Retrieve indexed record keys.

**Function** : `QueryIndex(table string, indexKey string) ([]string, error)`

**Example**

```go
recordKeys, err := orm.QueryIndex("users", "alice@example.com")
```

### 3. Querying Capabilities

**Prefix Search** : Retrieve records with keys that start with a given prefix.

**Function** : `QueryPrefix(table string, prefix string) ([]string, error)`

**Example** :

```go
results, err := orm.QueryPrefix("users", "alice")
```

**Range Query** : Retrieve records within a specified range of keys.

**Function** : `QueryRange(table string, startKey string, endKey string) ([]string, error)`

**Example** :

```go
results, err := orm.QueryRange("users", "1", "10")
```

**Pagination** : Retrieve a limited number of records with pagination support.

**Function** : `QueryWithPagination(table string, offset int, limit int) ([]string, error)`

**Example** :

```go
results, err := orm.QueryWithPagination("users", 0, 10)
```

**Filter by Field** : Retrieve records that match a specific field in the JSON data.

**Function** : `QueryPrefix(table string, prefix string) ([]string, error)`

**Example** :

```go
results, err := orm.FilterByField("users", "user")
```

### 4. Batch Operations

**Batch Insert** : Insert multiple records at once.

**Function** : `BatchInsert(table string, records []interface{}) error`

**Example** :

```go
err := orm.BatchInsert("users", []User{user1, user2})
```

**Batch Update** : Update multiple records at once.

**Function** : `BatchUpdate(table string, records []interface{}) error`

**Example** :

```go
err := orm.BatchUpdate("users", []User{user1, user2})
```

**Batch Delete** : Delete multiple records at once.

**Function** : `BatchDelete(table string, keys []string) error`

**Example** :

```go
err := orm.BatchDelete("users", []string{"1", "2"})
```

### 5. TTL Expiration Management

* **Set TTL** : Store records with a time-to-live.
* **Global TTL Cleanup** : Periodically clean up expired records.
* **Query Close to Expiration** : Retrieve records that are close to their expiration time.

### 6. Backup & Restore

**Export** : Export the entire database to a JSON file.

**Function** : `ExportToJSON(filePath string) error`

**Example** :

```go
err := orm.ExportToJSON("backup.json")
```

**Import** : Import data from a JSON file back into the database.

**Function** : `ImportFromJSON(filePath string) error`

**Example** :

```go
err := orm.ImportFromJSON("backup.json")
```

### 7. Configuration & Logging Improvements

* **Configuration Struct** : Specify database options and logging settings.
* **Dynamic Logging** : Adjust logging levels and outputs at runtime.

### 8. Concurrency & Performance

* **Read-Write Locks** : Improve concurrent access handling.
* **Background Index Rebuilding** : Rebuild indexes in the background if the indexing logic changes.

### 9. Utility Functions

**Count Total Records** : Count the total number of records in a specified table.

**Function** : `CountRecords(table string) (int, error)`

**Example** :

```go
count, err := orm.CountRecords("users")
```

**Get All Keys** : Retrieve all keys for a given table.

**Function** : `GetAllKeys(table string) ([]string, error)`

**Example** :

```go
keys, err := orm.GetAllKeys("users")
```


# Contributing

Contributions are welcome! Please open an issue or submit a pull request.

# License

This library is under **MIT** License.