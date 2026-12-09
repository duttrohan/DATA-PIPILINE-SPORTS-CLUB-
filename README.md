# Data Engineering Projects

This repository contains two XML-based data engineering projects developed using XML, XSD, XSLT, XPath and Python.

---

# Project 1: Cycling Tour Data Pipeline

## Overview

An XML-based database platform designed for a cycling tour operator. It manages destinations, cycling paths, rental bikes, activities, tour packages, bookings, clients and guides.

## Features

- XML data modeling and schema validation using XSD and DTD.
- XSLT transformations to generate HTML reports and JSON outputs.
- Dataset merging and data anonymization.
- Python scripts for XML validation and transformation.
- Tour listings, guide information, interactive maps and bike inventory reports.
- Business and operational analysis.

## Technologies

XML, XSD, DTD, XSLT, XPath, Python, Java and Saxon.

## Project Structure

- `dataset/` - Source XML datasets.
- `outputs/` - Generated HTML, JSON and XML files.
- `python/` - Python processing scripts.
- `schema/` - XML schemas and DTD.
- `xsl/` - XSLT transformation files.
- `group_1_data_pipeline_report.pdf` - Project report.

## Setup

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Python validation and transformation pipeline:

```bash
python python/11_validate_and_transform.py
```

Generate the tours map:

```bash
python python/12_generate_tours_map.py --xml dataset/merged_datasets.xml --out outputs/html/12_tours_map_py.html
```

For Saxon-based transformations, download Saxon-HE and XML Resolver JAR files and use the XSLT files in the `xsl/` directory.

---

# Project 2: Sports Club Data Pipeline

## Overview

An XML-based data engineering project that models a sports club management system. It stores structured information about teams, players, coaches, sessions, facilities and bookings.

## Features

- XML data modeling and validation using XSD.
- XSLT transformations for generating HTML reports.
- Python-based XML validation and processing.
- JSON exports and structured reports.
- Sports club data management and analysis.

## Technologies

XML, XSD, XSLT and Python.

## Project Structure

The Sports Club project is located in the `xml-data-pipeline/` directory.

- `data/` - XML data and schema.
- `src/` - Python pipeline scripts.
- `xslt/` - XSLT transformation files.
- `output/` - Generated HTML, JSON and XML reports.

---
