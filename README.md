# Web Back End

Back-end exercises from Holberton School in Python, JavaScript and MongoDB.

## Python

| Folder | Topic |
| --- | --- |
| `python_variable_annotations` | Type hints |
| `python_async_function` | Coroutines and tasks with asyncio |
| `python_async_comprehension` | Async generators and comprehensions |
| `pagination` | Simple, hypermedia and deletion-resilient pagination |

## JavaScript

| Folder | Topic |
| --- | --- |
| `ES6_basic` | Modern syntax, arrow functions and iterators |
| `ES6_classes` | Classes and inheritance |
| `ES6_data_manipulation` | Array methods, sets, maps and typed arrays |
| `ES6_promise` | Promises and async/await |
| `Node_JS_basic` | File reading, HTTP servers and Express |

## Databases

| Folder | Topic |
| --- | --- |
| `NoSQL` | MongoDB queries and PyMongo |

## Examples

Run a pagination example:

```bash
cd pagination
python3 2-main.py
```

Start the Express server:

```bash
cd Node_JS_basic
npm install
node 7-http_express.js database.csv
```

Then open http://localhost:1245/students.

## Known issues

- `Node_JS_basic/full_server` returns an error on its `/students` routes.
- Two exercises in `ES6_promise` need a `utils.js` file that isn't included.
