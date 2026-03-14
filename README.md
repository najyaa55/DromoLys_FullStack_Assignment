# DromoLys Full-Stack CSV Analyzer

## Overview

This project is a simple full-stack CSV analysis tool. Users can upload a CSV file, view the data in a table, select a column, compute statistics, and generate a histogram. The backend performs CSV parsing and statistical computations, while the frontend displays the data and visualizations.

---

## Tech Stack

### Backend

* Node.js
* Express.js
* csv-parser
* multer
* cors

### Frontend

* HTML
* CSS
* JavaScript
* Chart.js

---

## Setup & Run Instructions

### Run Locally

**1. Clone the repository**

```
git clone https://github.com/najyaa55/DromoLys_FullStack_Assignment.git
cd DromoLys_FullStack_Assignment
```

**2. Start Backend**

```
cd backend
npm install
node server.js
```

Backend runs at:

```
http://localhost:5000
```

**3. Start Frontend**

Open the frontend file in a browser:

```
frontend/index.html
```

Upload the provided CSV file to analyze the dataset.

---

## API Endpoints

### Upload CSV

```
POST /api/upload
```

Uploads a CSV file and returns dataset information.

Response example:

```
{
  "dataset_id": 1,
  "columns": [
    {"name":"Age","type":"numeric"},
    {"name":"City","type":"string"}
  ]
}
```

### Get Table Data

```
GET /api/dataset/{id}/table
```

Returns all rows of the dataset for display.

### Column Statistics

```
GET /api/dataset/{id}/column/{col}/stats
```

Returns statistics for a selected column.

Statistics returned:

* min
* max
* mean
* median
* mode
* missing_count

### Histogram Data

```
GET /api/dataset/{id}/column/{col}/hist
```

Returns histogram bins and counts for numeric columns.

---

## Assumptions

* Dataset size is approximately 1000 rows.
* Only one dataset is stored in memory during runtime.
* CSV file format is assumed to have headers.

---

## Limitations

* Uploaded datasets are not persisted to a database.
* Only one dataset can be processed at a time.
* Table pagination and search are not implemented.
* Column type detection uses simple numeric checks.

---

## Tie-Handling Logic

* For **numeric columns**, if multiple values have the same highest frequency, the mode returns an array of values.
* For **categorical columns**, the most frequent value is returned as the mode.

Example:

```
"mode": [12, 15]
```

---

## Author

Full-Stack Engineer Take-Home Assignment
DromoLys Research & Development Pvt. Ltd.
