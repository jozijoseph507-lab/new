# AlgoVisualizer API

A **Python FastAPI project** to visualize classic algorithms (sorting and searching) step-by-step. Designed as a **portfolio-ready backend** for understanding algorithm correctness, edge cases, and time complexity.

---

## Features

- **Sorting algorithms**: Bubble Sort, Merge Sort  
- **Searching algorithms**: Binary Search  
- **Step-by-step JSON responses** for each algorithm state  
- **Edge-case handling**: empty arrays, duplicates, target not found  
- **Time complexity information** included in API responses  

---

## Tech Stack

- **Python 3.12**  
- **FastAPI** for REST API  
- **Pydantic** for data validation  
- **Uvicorn** as ASGI server  
- **Nest-asyncio** for running in Jupyter/Colab notebooks  

---

## API Endpoints

### **Bubble Sort**
POST /visualize/sort/bubble

css
Copy code
**Request body:**
```json
{
  "array": [5, 2, 9, 1]
}
Response:

json
Copy code
{
  "algorithm": "Bubble Sort",
  "steps": [
    {"step": 1, "array_state": [2,5,9,1]},
    {"step": 2, "array_state": [2,5,1,9]},
    {"step": 3, "array_state": [2,1,5,9]},
    {"step": 4, "array_state": [1,2,5,9]}
  ],
  "time_complexity": "O(n^2)",
  "notes": []
}
Merge Sort
bash
Copy code
POST /visualize/sort/merge
Same request structure as Bubble Sort

Returns step-by-step merged arrays

time_complexity: O(n log n)

Binary Search
sql
Copy code
POST /visualize/search/binary
Request body:

json
Copy code
{
  "array": [5, 2, 9, 1],
  "target": 9
}
Returns array slices inspected at each step

Notes if target not found

time_complexity: O(log n)

Getting Started
Requirements
Python 3.8+

Install dependencies:

bash
Copy code
pip install fastapi uvicorn nest-asyncio requests
Run Locally
python
Copy code
# Inside a Python script or Jupyter/Colab
from threading import Thread
import uvicorn
import time
import nest_asyncio
nest_asyncio.apply()

# import your FastAPI app here
from your_module import app

def run_app():
    uvicorn.run(app, host="127.0.0.1", port=8000)

thread = Thread(target=run_app, daemon=True)
thread.start()
time.sleep(2)  # give server time to start
Test Example
python
Copy code
import requests
response = requests.post("http://127.0.0.1:8000/visualize/sort/bubble", json={"array":[5,2,9,1]})
print(response.json())
Edge Case Handling
Empty arrays

Arrays with duplicate values

Target not found in Binary Search

Portfolio / Resume Ready
This project demonstrates:

Backend API development

Algorithm implementation & visualization

Data validation & structured JSON responses

Handling edge cases & documenting complexity

Live Notebook / Demo: Colab Notebook

License
This project is MIT licensed.
