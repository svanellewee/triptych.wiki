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

```rust
#[macro_use]
extern crate serde_json;

extern crate rusqlite;

use serde_json::{Value};
use rusqlite::{Connection};
use std::path::{Path};


#[derive(Debug)]
struct Node {
   id: Option<u32>,
   data: Value,
}

impl Node {
   pub fn create(db: &Connection, data: Value) -> Node {
     db.execute("
     CREATE TABLE IF NOT EXISTS node (
       id INTEGER PRIMARY KEY AUTOINCREMENT,
       data BLOB)", &[]).unwrap();

     db.execute("
     INSERT INTO node (data)
      VALUES (?)", &[&data]);
     
     Node {
         id: Some(db.last_insert_rowid() as u32),
         data: data
     }
   }
}

#[derive(Debug)]
struct Triple {
  id: Option<u32>,
  subject: Node,
  predicate: Node,
  object: Node,
}

impl Triple {
  pub fn create(db: &Connection,
                subject: Node,
                predicate: Node,
                object: Node) -> Triple {
     db.execute("
     CREATE TABLE IF NOT EXISTS triple (
       id INTEGER PRIMARY KEY AUTOINCREMENT,
       subject_id INTEGER NOT NULL,
       predicate_id INTEGER NOT NULL,
       object_id INTEGER NOT NULL)", &[]).unwrap();

     let subject_id = subject.id.unwrap();
     let predicate_id = predicate.id.unwrap();
     let object_id = object.id.unwrap();
     db.execute("
        INSERT INTO triple (subject_id, predicate_id, object_id)
        VALUES (?, ?, ?)", &[&subject_id, &predicate_id, &object_id]);
        Triple {
                id: Some(db.last_insert_rowid() as u32),
                subject: subject,
                predicate: predicate,
                object: object,
         }
     }
}

fn main() {
    let db: Connection = Connection::open(Path::new("/tmp/hackit.db"))
        .unwrap();

    let data = json!({
        "name": "Jonah",
    });


    let subject = Node::create(&db, data);
    let predicate = Node::create(&db, json!({"hair": "colour"}));
    let object = Node::create(&db, json!({ "colour": "red"}));
    let relation = Triple::create(&db, subject, predicate, object);
    println!("..{:?}", subject);
    /*db.execute("
    CREATE TABLE IF NOT EXISTS node (
       id INTEGER PRIMARY KEY AUTOINCREMENT,
       data BLOB)", &[]).unwrap();

    db.execute("
    INSERT INTO node (data)
    VALUES (?)", &[&data]);
    */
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

```rust
#[macro_use]
extern crate serde_json;

extern crate rusqlite;

use serde_json::{Value};
use rusqlite::{Connection};
use std::path::{Path};


#[derive(Debug)]
struct Node {
   id: Option<u32>,
   data: Value,
}

impl Node {
   pub fn create(db: &Connection, data: Value) -> Node {
     db.execute("
     CREATE TABLE IF NOT EXISTS node (
       id INTEGER PRIMARY KEY AUTOINCREMENT,
       data BLOB)", &[]).unwrap();

     db.execute("
     INSERT INTO node (data)
      VALUES (?)", &[&data]);
     
     Node {
         id: Some(db.last_insert_rowid() as u32),
         data: data
     }
   }
   pub fn get(db: &Connection, id: u32) -> Option<Node> {
      let mut stmnt = db.prepare("SELECT id, data
                                  FROM node
                                  WHERE id = :id")
          .unwrap();
      let mut rows = stmnt.query_named(&[(":id", &id)])
          .unwrap();
      let row_result = rows.next()
          .unwrap();
      match row_result {
          Ok(row_result) => Some(Node{
              id: Some(row_result.get(0)),
              data: row_result.get(1),
          }),
          Err(_) => None,
      }
   }
}

#[derive(Debug)]
struct Triple {
  id: Option<u32>,
  subject: u32,
  predicate: u32,
  object: u32,
}

impl Triple {
  pub fn create(db: &Connection,
                subject_id: u32,
                predicate_id: u32,
                object_id: u32) -> Triple {
     db.execute("
     CREATE TABLE IF NOT EXISTS triple (
       id INTEGER PRIMARY KEY AUTOINCREMENT,
       subject_id INTEGER NOT NULL,
       predicate_id INTEGER NOT NULL,
       object_id INTEGER NOT NULL)", &[]).unwrap();

     db.execute("
        INSERT INTO triple (subject_id, predicate_id, object_id)
        VALUES (?, ?, ?)", &[&subject_id, &predicate_id, &object_id]);
        Triple {
                id: Some(db.last_insert_rowid() as u32),
                subject: subject_id,
                predicate: predicate_id,
                object: object_id,
         }
     }  
  pub fn get(db: &Connection, id: u32) -> Option<Triple> {
      let mut stmnt = db.prepare("SELECT id, subject_id, predicate_id, object_id
                              FROM triple
                              WHERE id = :id").unwrap();
      let mut rows = stmnt.query_named(&[(":id", &id)]).unwrap();
      let row_result = rows.next().unwrap();
      match row_result {
          Ok(row_result) => Some(Triple{
              id: Some(row_result.get(0)),
              subject: row_result.get(1),
              predicate: row_result.get(2),
              object: row_result.get(3),
          }),
          Err(_) => None,
      }
   }
}

fn main() {
    let db: Connection = Connection::open(Path::new("/tmp/hackit.db"))
        .unwrap();

    let data = json!({
        "name": "Jonah",
    });


    let subject = Node::create(&db, data);
    let predicate = Node::create(&db, json!({"attribute": "hair_colour"}));
    let object = Node::create(&db, json!({ "colour": "red"}));
    let relation = Triple::create(&db, subject.id.unwrap(), predicate.id.unwrap(), object.id.unwrap());
    println!("..{:?}......", subject);
    println!("Hello, world!...... {:?},,,", Node::get(&db, 2));
    println!("Hiya {:?}", Triple::get(&db, 3));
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
