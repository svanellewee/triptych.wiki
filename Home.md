Welcome to the triptych wiki!


Toml:
```toml
[package]
name = "red-json"
version = "0.1.0"
authors = ["Stephan van Ellewee <stephan.vanellewee@takealot.com>"]

[dependencies.serde_json]  
version = "1.0.17"

[dependencies.rusqlite]
version = "0.13.0"
features = ["bundled", "serde_json"]
~                                                                                                                                                            
~                                        
```
Rust code:
```rust
#[macro_use]
extern crate serde_json;

extern crate rusqlite;

use serde_json::{Value, Error};
use rusqlite::{Connection};


fn main() {
    let data: &'static str = r#"{
       "some_data": [1,"valid",3],
       "more": null,
       "is_this_so": false
    }"#;
    let parsed_data: Value = serde_json::from_str(data).unwrap();
    let more_data: Value = json!({
        "name": "Stephan",
        "age": 36,
        "numbers": ["0833121242", "23141231"],
        "alien": false
    });
    println!("Hello, world! {} {}", data, parsed_data);
    let db = Connection::open_in_memory().unwrap();
    db.execute_batch("CREATE TABLE hello (t text, b BLOB)").unwrap();
    db.execute("INSERT INTO hello (t, b) VALUES (?, ?)", &[&more_data, &more_data]).unwrap();
    let t: Value = db.query_row("SELECT t FROM hello", &[], |r| r.get(0))
        .unwrap();
    println!("...{} {}", t, t["name"]);
    let b: Value = db.query_row("SELECT b FROM hello", &[], |r| r.get(0))
        .unwrap();
    println!("...{} {}", b, b["name"]);
}
```

```rust
extern crate rusqlite;

use serde_json::{Value};
use rusqlite::{Connection};
use std::path::{Path};
#[derive(Debug)]
struct Node {
   id: u32,
   data: Value,
}

fn main() {
    let db = Connection::open(Path::new("/tmp/hackit.db"))
        .unwrap();

    let data = json!({
        "name": "Peter",
    });

    db.execute("
    CREATE TABLE IF NOT EXISTS node (
       id INTEGER PRIMARY KEY AUTOINCREMENT,
       data BLOB)", &[]).unwrap();

    db.execute("
    INSERT INTO node (data)
    VALUES (?)", &[&data]);

    println!("Hello, world!");
    let mut stmt = db.prepare("SELECT id, data FROM node").unwrap();
    let mut rows = stmt.query(&[]).unwrap();
    while let Some(result_row) = rows.next() {
        let row = result_row.unwrap();
        let result = Node{
            id: row.get(0),
            data: row.get(1)
        };
        println!("...{:?}, {}",
                 result,
                 result.data["name"]);
    }
}
```