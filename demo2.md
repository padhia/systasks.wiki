# Demo 2

A sample tasklist that compares a PowerPoint with an embedded chart to compare a birth-date with some well-known dates. This tasklist demonstrates following capabilities:
- running arbitrary DDL and DML SQL statements
- import data from a CSV file into a table
- exporting results of a query to a CSV file
- creating chart and saving it as an image using data from a CSV file
- creating a PowerPoint presentation from a template by substituting data from CSV files
- uploading data to a volatile table on Transcend system
- calling a Transcend stored-procedure

# Inputs

## `data/demo_dates.csv`
Column     | Description
-----------|-----------------------------------
`cal_date` | A date signifying a historic event
`item`     | brief description of the event

## `data/stmt_charts.py`
A Python script that create a chart comparing birth date with some of the well-known dates

## `ppt/AgeReport.pptx`
A PowerPoint template that defines place-holders to be filled by data

# Outputs
Note: all outputs are created directly in the output directory.

## `birthday.csv`
A single row, single column data file containing the birth date

Column     | Description
-----------|------------
`cal_date` | Birth date

## `alldates.png`
An intermediate image file that is used as input in a later stage that creates a PowerPoint file. The image is a bar chart created by the Python script

## `AgeReport.pptx`

This is the final PowerPoint created by substituting place-holders with data and images created during the execution of tasklist
